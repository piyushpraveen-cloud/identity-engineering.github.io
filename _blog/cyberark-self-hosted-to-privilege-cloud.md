---
layout: post
title: "Migrating CyberArk PAM Self-Hosted to Privilege Cloud: A Step by Step Guide"
date: 2026-12-10
tags: [CyberArk, Privilege Cloud, PAM, migration, ISPSS, privileged access]
summary: "A detailed, practical guide to moving from CyberArk PAM Self-Hosted to Privilege Cloud on Shared Services. Twelve steps from planning to decommissioning, with the prerequisites, commands, checks and traps I watch for on real migrations."
---

*A practitioner's guide for PAM leads, CyberArk engineers and the architects who sign off the move*

Moving a CyberArk Vault to the cloud used to mean exporting accounts, rebuilding safes and hoping nothing was missed. That is no longer how it works. CyberArk now runs a guided migration that takes a replica of your Vault, encrypts it, uploads it and rebuilds it inside a Privilege Cloud tenant on the Identity Security Platform Shared Services (ISPSS). Safes, accounts, permissions, audits and even session recordings come across together.

The tooling is good. The migrations that go wrong do so because of everything around it: identity, networking, change freezes, integrations and people. This guide walks through the whole journey in twelve steps, built on CyberArk's official process and on what I have learned delivering Privilege Cloud migrations.

A quick note on names. CyberArk is now part of Palo Alto Networks and its documentation is published under the **Idira** name. In this post I use the product names most teams still know: **PAM Self-Hosted** for the on-premises Vault and **Privilege Cloud** for the SaaS service.

<div class="stats">
  <div class="stat" style="--c:var(--red)"><b>1 pass</b><span>The whole Vault moves in one migration. Partial moves are not supported</span></div>
  <div class="stat" style="--c:var(--amber)"><b>2 TB</b><span>Maximum PSM recordings that can be migrated</span></div>
  <div class="stat" style="--c:var(--cyan)"><b>1 to 3 days</b><span>Typical upload and import time in the cloud</span></div>
  <div class="stat" style="--c:var(--green)"><b>v12.2+</b><span>Version the migration DR Vault must run (up to v15.0)</span></div>
</div>

## How the migration works

The process never touches your production Vault directly. It runs against a **dedicated DR Vault** that holds a replica of your data. An **Upload server** connects to that DR Vault over SSH, exports the data with two layers of encryption and sends it to the CyberArk cloud over HTTPS. There it is decrypted in a sandbox, scanned and loaded into your new tenant's Vault. Meanwhile you build new **connector servers** running the CPM and PSM, managed through the Connector Management service.

<figure class="chart scroll">
  <p class="ct">Migration architecture</p>
  <p class="cs">What runs where during the migration</p>
  <p class="swipe">Swipe sideways to see the whole diagram</p>
  <div class="scroller"><svg viewBox="0 0 520 260" role="img" aria-label="Architecture: the production Vault replicates to a dedicated DR Vault. The Upload server connects to the DR Vault over SSH port 22 then sends encrypted data over HTTPS 443 to the CyberArk cloud. New connector servers running CPM, PSM and the Connector Management agent connect to the Privilege Cloud tenant over HTTPS 443.">
    <defs><marker id="ah3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--muted)"/></marker></defs>
    <rect x="4" y="10" width="300" height="240" rx="8" style="fill:none;stroke:var(--line);stroke-dasharray:5 4"/>
    <text x="14" y="30" style="font-size:11px">YOUR ENVIRONMENT</text>
    <rect x="330" y="10" width="186" height="240" rx="8" style="fill:none;stroke:var(--cyan);stroke-dasharray:5 4"/>
    <text x="340" y="30" style="font-size:11px">CYBERARK CLOUD</text>
    <rect x="18" y="44" width="122" height="58" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar muted" x="18" y="44" width="122" height="4" rx="2"/>
    <text class="v" x="28" y="68" style="font-size:12px">Production</text><text class="v" x="28" y="84" style="font-size:12px">Vault</text><text x="28" y="97" style="font-size:9px">keeps running</text>
    <rect x="18" y="170" width="122" height="62" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar2" x="18" y="170" width="122" height="4" rx="2"/>
    <text class="v" x="28" y="194" style="font-size:12px">DR Vault</text><text x="28" y="210" style="font-size:10px">v12.2 to v15.0</text><text x="28" y="224" style="font-size:10px">migration only</text>
    <rect x="172" y="170" width="122" height="62" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar2" x="172" y="170" width="122" height="4" rx="2"/>
    <text class="v" x="182" y="194" style="font-size:12px">Upload server</text><text x="182" y="210" style="font-size:10px">Win Server 2022</text><text x="182" y="224" style="font-size:10px">CM agent</text>
    <rect x="172" y="44" width="122" height="58" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar" x="172" y="44" width="122" height="4" rx="2"/>
    <text class="v" x="182" y="68" style="font-size:12px">Connectors</text><text x="182" y="84" style="font-size:10px">CPM, PSM,</text><text x="182" y="97" style="font-size:10px">PSM for SSH</text>
    <rect x="344" y="44" width="160" height="58" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar3" x="344" y="44" width="160" height="4" rx="2"/>
    <text class="v" x="354" y="68" style="font-size:12px">Privilege Cloud</text><text x="354" y="84" style="font-size:10px">Vault, portal and</text><text x="354" y="97" style="font-size:10px">Identity Administration</text>
    <rect x="344" y="170" width="160" height="62" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar3" x="344" y="170" width="160" height="4" rx="2"/>
    <text class="v" x="354" y="194" style="font-size:12px">Migration sandbox</text><text x="354" y="210" style="font-size:10px">Decrypt, scan,</text><text x="354" y="224" style="font-size:10px">import to tenant</text>
    <line x1="79" y1="104" x2="79" y2="166" class="axis" marker-end="url(#ah3)"/><text x="86" y="140" class="note" style="font-size:10px">Replicate</text>
    <line x1="142" y1="200" x2="168" y2="200" class="axis" marker-end="url(#ah3)"/><text x="128" y="247" class="note" style="font-size:10px">SSH 22</text>
    <line x1="296" y1="200" x2="340" y2="200" class="axis" marker-end="url(#ah3)"/><text x="302" y="190" class="note" style="font-size:10px">443</text>
    <line x1="296" y1="72" x2="340" y2="72" class="axis" marker-end="url(#ah3)"/><text x="302" y="62" class="note" style="font-size:10px">443</text>
    <line x1="424" y1="168" x2="424" y2="106" class="axis" marker-end="url(#ah3)"/><text x="430" y="140" class="note" style="font-size:10px">Import</text>
  </svg></div>
  <figcaption>Based on CyberArk's documented migration process from PAM Self-Hosted to Privilege Cloud on Shared Services. All outbound traffic is HTTPS on port 443. The only inbound connection is SSH from the Upload server to the DR Vault.</figcaption>
</figure>

Two design choices make this safe. First, your **production Vault keeps working** for most of the migration. Second, the export uses a **temporary key pair and a temporary administrator password** on the DR Vault, then puts the originals back. CyberArk states that customer secrets stay encrypted end to end and that its staff have no access to them.

## What moves and what does not

Before any planning, be clear about scope. This table is the one I put in front of every steering group.

| Category | Migrated by default | Optional | Not migrated |
|---|---|---|---|
| Safes and accounts | Current account details, safe members, platforms, master policy | Deleted accounts and historical secret versions | Safes using Object Level Access Control (OLAC) |
| Audit and reports | Audit data (last 6 months by default), report definitions and history | More or less audit history | Privileged Threat Analytics records |
| Sessions | | PSM recordings up to 2 TB (last 6 months by default) | Recordings held on external storage |
| Users | Vault users and LDAP mappings converted to roles | | SCIM configuration and integration users |
| Vendor access | | | Remote Access users, which must be redefined |
| Discovery | Classic scans and rules, imported switched off | | Pending accounts |

Two consequences catch people out. **The migration is all or nothing**, so you cannot move one business unit first. And **anything not migrated must be rebuilt**, which needs its own plan and owner.

## What changes after the move

Privilege Cloud on Shared Services is not just your Vault in someone else's data centre. Identity moves to Identity Administration. Some features behave differently or disappear.

| Area | Self-Hosted today | After migration |
|---|---|---|
| User management | Vault users and LDAP directory mappings | Identity Administration users and roles |
| Authentication | RADIUS, smart card, DUO, QR code, FIDO2 and others | Identity Administration MFA. Several PSM authentication methods are no longer supported |
| PSM for SSH | Permanent SSH keys, AD Bridge, ticketing, session caching | Short lived MFA keys only. AD Bridge, ticketing and session caching are discontinued |
| Threat analytics | Privileged Threat Analytics (PTA) | Identity Security Intelligence |
| Business users | PVWA business user capability | Identity Workforce Password Management |
| Custom URL | Your own PVWA address | Tenant address on cyberark.cloud. Vanity URLs are not supported |
| APIs | PVWA REST endpoints and Vault tokens | Privilege Cloud endpoints with Identity Administration tokens |
| Password rotation | CPM | CPM at first, with an optional later move to the Secrets Rotation Service |

Read CyberArk's [limitations page](https://docs.cyberark.com/setup/latest/en/setup-space/migrate/migratepam-limitations/) line by line against your own configuration. Every row that applies to you becomes a task in the plan.

## A realistic timeline

The data migration itself is quick. The preparation is not. This is a typical shape for a single Vault with a few thousand accounts and a handful of integrations.

<figure class="chart scroll">
  <p class="ct">Example migration plan</p>
  <p class="cs">Indicative timeline in weeks for a mid-sized estate</p>
  <p class="swipe">Swipe sideways to see the whole chart</p>
  <div class="scroller"><svg viewBox="0 0 520 250" role="img" aria-label="Gantt chart over 12 weeks: assess and plan weeks 1 to 2; tenant and identity weeks 2 to 4; network and connectors weeks 3 to 6; Upload server and DR Vault weeks 4 to 7; readiness checks and fixes weeks 6 to 8; change freeze and migration week 9; validate and finalise weeks 9 to 10; decommission and optimise weeks 10 to 12">
    <text x="175" y="18" style="font-size:11px">W1</text><text x="231" y="18" style="font-size:11px">W3</text><text x="287" y="18" style="font-size:11px">W5</text><text x="343" y="18" style="font-size:11px">W7</text><text x="399" y="18" style="font-size:11px">W9</text><text x="455" y="18" style="font-size:11px">W11</text>
    <line class="grid" x1="175" y1="24" x2="175" y2="240"/><line class="grid" x1="231" y1="24" x2="231" y2="240"/><line class="grid" x1="287" y1="24" x2="287" y2="240"/><line class="grid" x1="343" y1="24" x2="343" y2="240"/><line class="grid" x1="399" y1="24" x2="399" y2="240"/><line class="grid" x1="455" y1="24" x2="455" y2="240"/>
    <text x="0" y="44" style="font-size:12px">Assess and plan</text><rect class="bar bar3" x="175" y="32" width="56" height="16" rx="3"/>
    <text x="0" y="70" style="font-size:12px">Tenant and identity</text><rect class="bar" x="203" y="58" width="84" height="16" rx="3"/>
    <text x="0" y="96" style="font-size:12px">Network, connectors</text><rect class="bar" x="231" y="84" width="112" height="16" rx="3"/>
    <text x="0" y="122" style="font-size:12px">Upload server, DR Vault</text><rect class="bar" x="259" y="110" width="112" height="16" rx="3"/>
    <text x="0" y="148" style="font-size:12px">Readiness and fixes</text><rect class="bar bar2" x="315" y="136" width="84" height="16" rx="3"/>
    <text x="0" y="174" style="font-size:12px">Freeze and migrate</text><rect x="399" y="162" width="28" height="16" rx="3" style="fill:var(--red)"/>
    <text x="0" y="200" style="font-size:12px">Validate and finalise</text><rect class="bar bar2" x="399" y="188" width="56" height="16" rx="3"/>
    <text x="0" y="226" style="font-size:12px">Decommission</text><rect class="bar bar3" x="427" y="214" width="84" height="16" rx="3"/>
  </svg></div>
  <figcaption>An indicative plan, not a CyberArk commitment. The red bar is the only period when password rotation stops. Upload and import in the cloud typically take one to three days.</figcaption>
</figure>

Now the detail. Steps 1 to 6 build everything. Steps 7 to 10 move the data. Steps 11 and 12 make it yours.

## Step 1. Assess the estate and plan the migration

Everything later depends on knowing exactly what you have. I spend the first week or two on a structured discovery.

**Inventory the CyberArk estate.**
- Vault version, server layout and whether you run a **distributed Vault** architecture. Distributed Vaults are supported only with a dedicated DR Vault for the migration.
- PVWA, CPM, PSM and PSM for SSH servers, their versions and load balancers. **PVWA must be v12.1 or later.**
- Whether the master key sits in an **HSM**. Moving from HSM keys to local keys is a change you will need to schedule before export.
- Where PSM recordings are stored. Recordings on **external storage cannot be migrated**.
- Total Vault disk used, which drives the DR Vault size later.

**Inventory everything that talks to CyberArk.** SIEM forwarding, ITSM ticketing, Credential Providers and Secrets Manager, SCIM, IGA connectors such as SailPoint, Remote Access, PTA and every API script. Each one needs a post-migration owner.

**Find the blockers early.**
- Safes using **OLAC**, which must be recreated with OLAC switched off before migration.
- Accounts with **special characters** in the username, which must be renamed.
- Users without an **email address** in the Vault. Email is how users are matched in Identity Administration.
- **Complex LDAP queries** in directory mappings. The migration reports unsupported queries, which you then replace with dedicated roles.
- Authentication methods that will no longer work, such as smart card or FIDO2 for PSM.

**Agree the decisions.** How much PSM recording and audit history to bring across, whether to migrate deleted accounts and secret versions, which directory to use going forward and when the change freeze will happen.

**Plan the people side.** Admins need training on Identity Administration. End users need to know that their access link will change. Build a communication plan now.

## Step 2. Register and receive your ISPSS tenant

Contact CyberArk or your account executive to register for the migration. A migration representative will agree the process with you. At this point **check your licence**: the migration needs an extra DR Vault. You may need a temporary licence for it. You can check capacity in PrivateArk under Tools, Reports, License Capacity Report.

When the tenant is ready you receive two emails: a welcome email with the tenant URL and first user plus an introduction to ISPSS with training links. Sign in, set the password and secure that first account with MFA straight away. It is a highly privileged account.

## Step 3. Build the identity foundation

This is the step I see underestimated most. In Privilege Cloud on Shared Services, **Identity Administration replaces Vault user management**. **Roles replace directory mappings**.

1. **Learn the role model.** Built-in roles such as Privilege Cloud Administrators, Safe Managers, Users and Auditors control access to the service. Users only reach Privilege Cloud through a role.
2. **Map every LDAP group to a role.** Take each directory mapping in the Self-Hosted Vault and decide the equivalent role. This mapping is applied during the migration, so get it right now.
3. **Prepare Active Directory.** Groups must be **Global or Universal** in scope and of type **Security**. Users and groups must be identified by **SID**. Directories not based on SID cannot be used.
4. **Connect the directory.** Install the **Identity Connector** to proxy Active Directory, or connect Microsoft Entra ID, Google or the CyberArk Cloud Directory. If you are changing directory, create the users there first with **exactly the same email addresses** as in the Vault.
5. **Set authentication policies.** Define MFA policies in Identity Administration. If you enforce **Network Level Authentication** for Windows sessions through PSM, the PSM must be domain joined to the AD integrated with Identity Administration. The first authentication challenge must also be a password.

## Step 4. Open the network paths

Privilege Cloud components only make **outbound** connections. That simplifies firewall changes, but proxies and TLS inspection still cause most connector failures I see.

| From | To | Port | Purpose |
|---|---|---|---|
| Upload server | *.cyberark.cloud (dynamic) or the static upload address | 443 TCP | Upload the encrypted export |
| Upload server | Identity Administration tenant | 443 TCP | Authentication and checks |
| Upload server | DR Vault | 22 TCP | SSH control of the export |
| Upload server | Self-Hosted PVWA | 443 TCP | Validate users and groups |
| Connector servers | Privilege Cloud and Connector Management services | 443 TCP | CPM, PSM and agent traffic |
| Connector servers | Target systems | As today | Password management and sessions |

CyberArk recommends the **dynamic** configuration using the wildcard domain. If your security team only allows fixed addresses, use the **static** list from the documentation. Ask your migration representative for IP addresses if you need them. If you use an outbound proxy, configure it as part of the Connector Management setup. Exclude CyberArk traffic from TLS inspection.

## Step 5. Deploy new connector servers

**Do not reuse your existing CPM and PSM servers.** CyberArk is explicit about this. Build new connector machines and let the old components retire with the Self-Hosted estate.

1. **Check prerequisites** for the connector machines in the Privilege Cloud connector requirements. Windows Server 2022 is the current target.
2. **Set up Connector Management.** Generate a **Connector Management agent**, install it on each connector server, then define **networks** and **connector pools** in the portal. Pools let you route sessions and rotation to the right part of the network.
3. **Deploy CPM and PSM** from Connector Management, plus PSM for SSH where you use it. Size them on today's load plus growth. Plan high availability the way you want it, not the way it was.
4. **Prepare load balancing** for PSM if you use it. You will update the PSM load balancer addresses after migration.

The new CPM stays effectively idle until after migration. It takes over password management once the data has landed.

## Step 6. Build the Upload server and the DR Vault

These two machines exist only for the migration, so build them cleanly.

**The Upload server**

| Requirement | Value |
|---|---|
| Operating system | Windows Server 2022, fully patched |
| Memory and CPU | 8 GB RAM or more, two quad core processors |
| Software | PowerShell 5.0 or later, its own Connector Management agent |
| Access | Local or domain administrator, SSH to the DR Vault, HTTPS out to the cloud |

The Connector Management agent on this server must serve **only** the migration. Do not install one that also runs CPM or PSM.

**The DR Vault**

| Requirement | Value |
|---|---|
| Vault version | v12.2 to v15.0 for export. Production must be v12.1 or later |
| Disk | At least double the production Vault's used space, with 50% free |
| Memory | At least the same as the production Vault |
| CPU | 32 cores recommended, or the production figure if higher |
| Location | Same data centre or network as production, time synchronised |
| Security tools | Antivirus and similar agents removed or disabled for the migration |

Then work through the setup carefully:

1. **Use a new DR Vault**, not your existing one. CyberArk strongly recommends a dedicated machine. Take a snapshot before you start.
2. **Plan the upgrade path** if production is older than v12.2. Upgrades are stepwise, for example 10.10 to 11.7 to 12.2, so involve a Self-Hosted specialist.
3. **For a distributed Vault**, stop the Disaster Recovery and PrivateArk Server services, set `DistributedVaultMode` to `No` in the dbparm.ini file, then start PrivateArk Server.
4. **Remove the DR Vault from every component's Vault.ini** so nothing fails over to it by accident.
5. **Run the initial replication.** You will refresh it just before export.
6. **Clean the DR and Backup groups.** Any user in those groups who is not genuinely there for backup or DR **will be deleted** by the migration.
7. **Copy the keys** to the DR Vault: Master Private Key (Recovery Key), Operator Key and Emergency Key. The migration updates dbparm.ini with their location.
8. **Check the Administrator password** contains no special characters that the tooling cannot handle.
9. **Clear pending accounts.** In PrivateArk open the `PasswordManager_Pending` safe, delete all items, then clear the safe history.
10. **Restart the primary Vault** before the full replication to release any locked files.

## Step 7. Prepare the migration in the portal

Now the guided wizard takes over. In the Setup space, open the migration steps and work through the preparation tabs.

1. **Select the Upload server agent.** Scan for Connector Management agents, select the one on the Upload server and click **Test connectivity**.
2. **Set up SSH to the DR Vault.** Install the SSH package on the Upload server, download the SSH utility package, copy it to the DR Vault and run the generated script there as Administrator. Choose the data drive with the most free space. Upload or paste the `dr_ssh_key.pub` key, then click **Test SSH connectivity**.
3. **Run the DR machine prerequisites check** and fix anything it flags.
4. **Offboard the Secrets Rotation Service.** New tenants have SRS switched on by default. The migration uses the CPM, so SRS is offboarded here. You can move to SRS after the migration.
5. **Enter additional services.** Provide your production PVWA address so users and groups can be validated. If you use Remote Access, enter its directory mapping names from PrivateArk under Tools, Administrative Tools, Directory Mapping.

Changing some of these choices later resets the steps after them, so take your time.

## Step 8. Run the system readiness checks

Two health checks gate the migration:

| Check | What it validates |
|---|---|
| Users and Groups | User accounts, group memberships, permissions, Identity Connector health, the migration scenario and the PVWA version |
| Data Export Prerequisites | Data integrity, configuration readiness and the conditions needed for export on the DR Vault |

Run each one with Vault administrator credentials. A green result means move on. A **warning** needs reading and explicit approval. A **failure** comes with a downloadable report and logs. Fix the cause and run it again. I treat every warning as a decision for the steering group, not something an engineer approves alone.

## Step 9. Freeze changes and run the final replication

This is the start of the cutover window. From here, changes in Self-Hosted are **not** carried to the cloud. Password rotation also stops.

1. **Announce the change freeze.** No new safes, accounts, platform or policy changes. During the freeze, adding accounts, changing passwords, one time passwords and exclusive access are not supported.
2. **Stop and disable the CPM and Scanner** services on every CPM: CyberArk Password Manager and Central Policy Manager Scanner.
3. **Stop and disable the Vault Disaster Recovery service** on the DR Vault.
4. **Run a full replication.** On the DR Vault, stop the PrivateArk Server service. In `PrivateArk\PADR\PADR.ini` set `Failovermode=no` and delete the `NextBinaryLogNumberToStartAt` and `LastDataReplicationTimestamp` entries. Start the Disaster Recovery service.
5. **Confirm success** in PADR.log. Wait for `PADR00101 Replicate ended`, then stop the PADR service.
6. If you upgraded the DR Vault for export, keep it at the **production version for replication** and upgrade only after replication completes.
7. If you changed anything on the DR Vault, **rerun the Data Export Prerequisites check**.

## Step 10. Set the scope and migrate the data

1. **Set the scope** in the migration wizard:
   - **Session recordings:** switch on and choose a time period (six months by default) or a size, up to the 2 TB maximum.
   - **Audit data:** six months by default. Adjust if your retention policy needs more.
   - **Account versions:** include deleted accounts and historical secret versions if you need them. Both are off by default.
2. **Start the migration.** Tick each confirmation in the checklist, click **Start** and enter the Vault administrator credentials. The steps then run in order:

| Stage | What happens | Typical duration |
|---|---|---|
| Connectivity check | Confirms the Upload server can reach the cloud | Minutes |
| Data export | Rotates the DR Vault to temporary keys, exports and encrypts the data | Several hours, depending on Vault size |
| Upload to cloud | Sends the encrypted files using a time limited upload space | Depends on bandwidth. Recordings typically 2 to 4 hours |
| Data import | Decrypts in a sandbox, scans, imports to the tenant Vault and provisions users | 1 day or more, up to 3 days |

You can **pause after the current step** until import begins. If a step fails, download the log, fix the cause, then choose **Retry failed step** to continue from the point of failure or **Rerun and continue** to restart that step. Until you finalise, CyberArk support can help you roll back.

## Step 11. Validate everything, then finalise

Do not rush this step. Once you finalise, it cannot be undone.

**Download the summary report** from the Finalize the migration tab and reconcile it against your inventory from Step 1: safe counts, account counts and recordings.

**Validate users and roles.**
- Sign in at your tenant address and open the Manage space.
- Check that users from LDAP groups received the right roles. Users who had permissions assigned directly may need them re-added.
- Former **Vault local users** are now **CyberArk Cloud Directory** users with a domain suffix and **no password**. Add any missing email addresses, then select the users showing **Not Invited** and send the portal invitation.
- Open safe properties and confirm the expected AD users and groups are members.

**Compare configuration.** Check the master policy, platforms and PSM connection components against Self-Hosted.

**Bring the CPM online.**
- Switch from the legacy CPM to the new one using the documented primary and DR CPM switch procedure.
- Run the **Privileged Accounts Compliance Status** report filtered to recent changes. Confirm nothing changed between the end of replication and the moment the new CPM connected.
- Reactivate your migrated **discovery scans and rules**, which arrive switched off. Pending accounts from classic discovery are not carried over.

**Bring the PSM online.** Update PSM addresses to FQDNs where you use certificates. Add the new PSMs to load balancing and update the PSM load balancer addresses in Setup, Configuration Options, Privileged Session Management.

**Update every API script.**
- Create a dedicated **service user** in Identity Administration and generate a token for it.
- Change endpoints from `https://<server>/PasswordVault/API/` to `https://<subdomain>.privilegecloud.cyberark.cloud/PasswordVault/`.
- Replace user, group and LDAP calls with Identity Administration APIs. In Add Safe Member, `memberType` is now mandatory and can be set to `Role`.

**Reconnect integrations.** SCIM, SIEM, ticketing, IGA, Credential Providers and Remote Access users, which must be defined again. Bring Your Own Key, Secrets Manager SaaS and Secrets Hub are added **after** the migration, not before.

**Run functional tests** with real users:

| Test | Pass when |
|---|---|
| Verify a password | The CPM marks the account verified at the next cycle |
| Change a password | The secret changes and the account still connects |
| Launch an RDP session | The PSM service is running and the session opens and records |
| Launch an SSH session | PSM for SSH connects using MFA |
| Review a recording | An auditor can find and play back the session |
| Run a report | The report completes and the email notification arrives |

**Finalise.** When the steering group signs off, confirm the three acknowledgements and click **Finalize migration**. The tenant becomes a normal ISPSS tenant. This action is **permanent**.

## Step 12. Decommission and optimise

1. **Remove migration components.** If the DR Vault was not dedicated to the migration, remove the SSH service, files and firewall rules the setup script added.
2. **Ask CyberArk to remove legacy components** that came across in the configuration from Self-Hosted.
3. **Retire Self-Hosted carefully.** Keep it read only and powered off for an agreed period in line with your audit retention, then decommission it securely. Remember its keys and backups are still sensitive.
4. **Update runbooks and DR plans.** Breakglass, incident response and disaster recovery procedures all change. If you followed my guide to [independent breakglass](/blog/breakglass-whitepaper/), update the Vault recovery section for the cloud model.
5. **Plan the next improvements.** Consider moving from CPM to the **Secrets Rotation Service**, replace PTA with **Identity Security Intelligence** and review whether SaaS Discovery and Secure Infrastructure Access can reduce standing privilege.

## Go and no go checklist

I use this as the final gate before Step 9.

| Check | Owner | Ready? |
|---|---|---|
| Inventory complete and blockers closed (OLAC, special characters, emails, LDAP queries) | PAM lead | |
| Role mappings agreed and tested with pilot users | Identity lead | |
| Connector servers built, registered and healthy | Infrastructure | |
| Upload server and DR Vault meet every prerequisite | Infrastructure | |
| Both readiness checks green or warnings formally accepted | PAM lead | |
| Integrations and API scripts updated and tested against the tenant | Application owners | |
| Change freeze approved and communicated | Change manager | |
| Users told about the new access link and sign-in | Communications | |
| Rollback plan and CyberArk contacts confirmed | Programme manager | |

## Lessons from the field

- **Identity is the critical path.** Email mismatches, non security groups and complex LDAP queries cause more delay than anything technical.
- **Treat the DR and Backup groups with respect.** Clean them deliberately. Anything left there is deleted.
- **Size the DR Vault generously.** Disk and CPU directly control export time.
- **Keep the freeze short.** Do all your preparation first so the window where rotation stops lasts days, not weeks.
- **Test integrations early.** A forgotten API script running against the old Vault is the classic first week incident.
- **Never finalise on a Friday.** Give yourself working days with the right people available.

## References

| # | Source | Used for |
|---|---|---|
| 1 | CyberArk (Idira) Docs, [Learn about the migration process](https://docs.cyberark.com/setup/latest/en/setup-space/migrate/migratepam-intro/) | Process, security model, durations and scope |
| 2 | CyberArk (Idira) Docs, [Limitations](https://docs.cyberark.com/setup/latest/en/setup-space/migrate/migratepam-limitations/) | Unsupported features and non-migrated items |
| 3 | CyberArk (Idira) Docs, [Step 1: Set up your environment](https://docs.cyberark.com/setup/latest/en/setup-space/migrate/migratepam-step1-environment-setup/) | Tenant, identity, network and DR Vault setup |
| 4 | CyberArk (Idira) Docs, [Machine requirements](https://docs.cyberark.com/setup/latest/en/setup-space/migrate/migratepam-dr-requirements/) | DR Vault and Upload server requirements |
| 5 | CyberArk (Idira) Docs, [Step 2: Prepare for migration](https://docs.cyberark.com/setup/latest/en/setup-space/migrate/migratepam-step2-prepare-migration/) | Agent, SSH and SRS steps |
| 6 | CyberArk (Idira) Docs, [Step 3: Check system readiness](https://docs.cyberark.com/setup/latest/en/setup-space/migrate/migratepam-step3-check-readiness/) | Health checks |
| 7 | CyberArk (Idira) Docs, [Step 4: Migrate your data](https://docs.cyberark.com/setup/latest/en/setup-space/migrate/migratepam-step4-migrate/) | Change freeze, replication, scope and finalisation |
| 8 | CyberArk (Idira) Docs, [Step 5: Post-migration steps](https://docs.cyberark.com/setup/latest/en/setup-space/migrate/migratepam-post-migration-steps/) | Validation, components and integrations |
| 9 | CyberArk (Idira) Docs, [Update your system APIs](https://docs.cyberark.com/setup/latest/en/setup-space/migrate/migratepam-api-update/) | API endpoint and token changes |
| 10 | Palo Alto Networks, [Agreement to acquire CyberArk](https://www.paloaltonetworks.com/company/press/2025/palo-alto-networks-announces-agreement-to-acquire-cyberark--the-identity-security-leader) | Company context |

*Product names, versions and steps reflect CyberArk's published documentation at the time of writing. Always check the current documentation and work with your CyberArk migration representative. The views are my own.*
