---
layout: post
title: "AI Security in PAM: How the Gartner PAM Vendors Secure AI Agents"
date: 2026-12-18
topic: current
tags: [PAM, AI agents, agentic AI, Gartner, CyberArk, Idira, BeyondTrust, Delinea, Keeper, Saviynt, MCP]
summary: "Every major PAM vendor now has an answer for AI agents. I compared what Idira (CyberArk), BeyondTrust, Delinea, Keeper and Saviynt actually ship, using one realistic example to show how each would handle an AI agent that needs production access."
---

*A practitioner's comparison, not a buyer's guide*

In my last article I argued that [AI agents are privileged users](/blog/pam-for-ai-agents/) and that PAM has to cover them. The obvious follow-up question from several people was: **"Fine, but what do the PAM products actually do about it?"**

So I spent time reading the launches, documentation and research from the vendors in Gartner's 2026 Magic Quadrant for Privileged Access Management. This article is what I found.

Two things get mixed up in vendor marketing, so I have kept them apart:

- **AI for security:** AI built into the PAM product to help *us*. Session summaries, risk scoring, plain-language questions about who has access to what.
- **Security for AI agents:** controls that govern the *agents themselves*. Discovery, identity, just-in-time access, keeping secrets out of the model and checking each action before it runs.

The first makes a security team faster. The second is what stops an agent from deleting your production database. Both matter. Only the second is new.

<div class="stats">
  <div class="stat" style="--c:var(--violet)"><b>3</b><span>Leaders in Gartner's 2026 PAM Magic Quadrant: Idira, BeyondTrust and Delinea (vendor announcements)</span></div>
  <div class="stat" style="--c:var(--red)"><b>~10</b><span>shell commands requested by AI coding agents for every prompt (BeyondTrust Phantom Labs, 2026)</span></div>
  <div class="stat" style="--c:var(--amber)"><b>85%</b><span>of observed coding agent users had MCP server connections (BeyondTrust Phantom Labs, 2026)</span></div>
  <div class="stat" style="--c:var(--green)"><b>40%+</b><span>of agentic AI projects will be cancelled by the end of 2027 (Gartner forecast)</span></div>
</div>

## What Gartner does and does not tell us

Gartner published its 2026 Magic Quadrant for PAM on 21 October 2026. Based on the vendors' own announcements, the Leaders are:

- **Idira by Palo Alto Networks** (formerly CyberArk), positioned furthest for Completeness of Vision. Palo Alto Networks completed its roughly $25 billion acquisition of CyberArk in 2026.
- **BeyondTrust**, positioned highest for Ability to Execute.
- **Delinea**, which completed its acquisition of StrongDM in March 2026.

Saviynt says it was named a Challenger. Keeper Security, One Identity and WALLIX are among the other vendors evaluated.

One caution before going further. The Magic Quadrant assesses PAM as a whole. **It does not score vendors on AI agent security.** A Leader placement tells you a vendor is strong at PAM today. It does not tell you it is the best at governing agents. That is why I looked at the products themselves.

## One live example to test them all

Comparing feature lists is easy and rarely useful. So I used one scenario that I see versions of in almost every conversation about agents.

> **Monday, 09:10.** A payments application is running slowly. An engineer opens an AI coding agent on their laptop and types: *"Find out why the payments query is slow in production and fix it."*
>
> To do that, the agent needs to read the ticket through an MCP tool, connect to the production PostgreSQL database, run some diagnostic queries and possibly change an index. Halfway through, it decides the quickest fix is to **delete a large table of "old" records**.

The questions are always the same. Does anyone know this agent exists? Whose identity is it using? Does it hold a database password? Who decides whether that delete runs? Can we see what happened afterwards?

Here is how each vendor would handle it, based on what they have published. These are walkthroughs of documented capabilities, not results from my own testing.

## Idira by Palo Alto Networks (formerly CyberArk)

**Security for AI agents.** CyberArk announced its **Secure AI Agents** solution in November 2025, with general availability from December 2025. It is built around three ideas I recognise from classic PAM: discover the agents, give them least privilege and watch the session.

- **Discovery:** it finds agents across SaaS, cloud and developer environments and builds a profile with ownership, roles and access.
- **AI Agent Gateway:** an enforcement point between agents and the tools they call through MCP.
- **Zero standing privilege:** CyberArk says agents get permissions only for a specific task and at the right level. Those permissions are then revoked automatically.

**AI for security.** **CORA AI** adds AI-generated summaries of privileged sessions, session analysis and secrets anomaly detection.

**In our example.** The agent appears in the discovery dashboard with a named owner. When it needs the database, the gateway grants task-scoped access and removes it afterwards, so nothing is left in the agent to steal. The security team reviews the session the next morning using a CORA AI summary instead of watching a recording.

**My view.** This is the most complete "classic PAM applied to agents" story of the group and it fits organisations that already run CyberArk for human privilege. The open question is how quickly the product roadmap settles under Palo Alto Networks, so ask about it directly.

## BeyondTrust

**Security for AI agents.** BeyondTrust made **AI Agent Security** generally available on its Pathfinder platform in autumn 2026, for Windows and macOS endpoints. It starts somewhere the others mostly do not: **the laptop**.

- It separates what the AI agent does from what the human does on the same machine.
- It records the context around each agent: the human owner, the device, the session, the **skills** it uses and the **MCP servers** it connects to.
- It checks agent actions at runtime, **before** they run.

**AI for security.** **PathfinderAI** lets analysts ask questions in plain language about privilege relationships, attack paths and anomalies. The **Pathfinder MCP gateway** lets AI tools query BeyondTrust data. An agent can only reach what the token owner is allowed to reach. No extra privilege is granted through MCP.

**In our example.** The coding agent is visible as an agent, not as the engineer. Its MCP connections and skills are on record. When it proposes a destructive command, the endpoint policy can stop it before it executes. Later, an analyst asks PathfinderAI which agents touched production systems this week.

**My view.** BeyondTrust's own Phantom Labs research explains the focus. Over four weeks, coding agents requested around **1.28 million shell commands from roughly 132,000 prompts**. That is where a lot of agent risk lives today. It is the strongest option here for developer endpoints. Check how it also covers agents that run in the cloud with no laptop involved.

## Delinea (with StrongDM)

**Security for AI agents.** Delinea has moved quickly and in clear steps:

- **September 2025:** a free, open-source **MCP server** that acts as an intermediary, so agents never handle the passwords themselves. It uses short-lived credentials for specific requests and checks policy on each one.
- **March 2026:** completed the **StrongDM** acquisition, adding just-in-time access and authorisation at the moment of action rather than at login.
- **July 2026:** **runtime authorisation for AI agents.** Each tool call is evaluated before it executes and can be allowed, blocked or sent to a human. Delinea says it covers databases, SSH hosts, Kubernetes, cloud consoles and MCP connections.

**AI for security.** **Delinea Iris AI**, launched in August 2025, scores the risk of access requests using behaviour, justification, device and location. Its auditing feature analyses recorded sessions for deletions, file transfers and failed authorisations.

**In our example.** This is where the delete matters most. The agent connects to the database through Delinea and never sees the password. Its diagnostic queries are allowed. The bulk delete is a separate action, so it is evaluated on its own and sent to a human for approval before anything is removed. Iris AI then flags the deletion attempt in the audit.

**My view.** Delinea has the sharpest answer to the question I care about most: **who decides on each action, not just on the login?** An approved session that can then do anything is exactly the gap agents exploit. Ask how mature the combined Delinea and StrongDM platform is in your environment, since the integration is still recent.

## Keeper Security

**Security for AI agents.** Keeper has focused on developers and secrets:

- **2025:** MCP support in **Keeper Secrets Manager**, limiting agents to designated folders.
- **April 2026:** the **Keeper Agent Kit**, connecting KeeperPAM with coding agents such as Claude Code, Cursor, Codex and GitHub Copilot, with role-based access control and audit logging.
- **December 2026:** a **Developer Center** in the vault app. Agents stay within the user's existing permissions. Tools can be narrowed to specific records, folders or KeeperPAM resources. Agents can also request **just-in-time access without receiving the underlying credentials**.
- Its Endpoint Privilege Manager adds an **Agentic AI Policy** (who can run agents) and an **Agentic Access Policy** (what those agents can do).

**AI for security.** **KeeperAI** provides real-time monitoring and response for privileged sessions.

**In our example.** The agent requests just-in-time access to the database resource in KeeperPAM and connects without ever being given the password. Its tools only reach the folder for the payments team. KeeperAI watches the session and can flag the risky command.

**My view.** A practical, developer-friendly option, especially for mid-sized organisations already using Keeper. It is lighter on discovering agents you do not already know about.

## Saviynt

**Security for AI agents.** Saviynt comes from identity governance rather than classic PAM. In March 2026 it launched **Identity Security for AI**, which it describes as an identity control plane for agents:

- **Posture management** that discovers authorised and unauthorised agents and highlights excessive access.
- **Lifecycle governance** from registration to decommissioning.
- An **Agent Access Gateway** that evaluates every agent interaction in real time.
- Risk signals from partners including CrowdStrike, Zscaler, Wiz and Cyera.

**In our example.** If the engineer had built this agent without telling anyone, Saviynt is the one most likely to find it as a "shadow" agent. It then gets an owner, a purpose and an end date. Its access becomes part of normal access reviews.

**My view.** The strongest on **governance**: knowing which agents exist, who owns them and when they should be retired. Pair it with strong session and credential controls if you are using it for high-risk production access.

## The comparison table

This is my reading of each vendor's published capabilities as of December 2026. "Not the focus" means I could not find it as a headline capability, not that it is impossible.

| | Idira (CyberArk) | BeyondTrust | Delinea | Keeper | Saviynt |
|---|---|---|---|---|---|
| **Gartner 2026 PAM MQ** | Leader, furthest in vision | Leader, highest in execution | Leader | Evaluated | Challenger |
| **Headline agent product** | Secure AI Agents | AI Agent Security on Pathfinder | MCP server and runtime authorisation | Agent Kit and Developer Center | Identity Security for AI |
| **Generally available** | December 2025 | Autumn 2026 | September 2025 onwards | April 2026 onwards | March 2026 |
| **Agent discovery** | SaaS, cloud and developer environments | Agents, MCP servers and skills on endpoints | Not the focus | Not the focus | Authorised and shadow agents |
| **Zero standing privilege** | Task-scoped, revoked automatically | Endpoint least privilege | Short-lived credentials per request | Just-in-time without the credential | Through lifecycle and gateway |
| **Secrets kept from the model** | Through the gateway | Token owner scope only | Yes, by design | Yes, by design | Through the gateway |
| **MCP control** | AI Agent Gateway | Pathfinder MCP gateway | Open-source MCP server | Local MCP service | Agent Access Gateway |
| **Check each action before it runs** | Gateway and session monitoring | Yes, on the endpoint | Yes, per tool call | Role-based, with monitoring | Yes, each interaction |
| **Human approval in the flow** | Not the focus | Not the focus | Yes, built in | Through workflow | Not the focus |
| **AI for security** | CORA AI | PathfinderAI | Iris AI | KeeperAI | Not covered here |
| **Best fit** | Existing CyberArk estates | Developer endpoints | Per-action control on production | Developer secrets | Agent governance |

## AI for security vs security for AI agents

Here is the same picture, simplified. Every vendor now uses AI inside its product. The real difference is how far each has gone in controlling the agents themselves.

<figure class="chart">
  <p class="ct">Where each vendor puts its effort</p>
  <p class="cs">My assessment from published capabilities, December 2026. Longer bar means more coverage.</p>
  <svg viewBox="0 0 520 270" role="img" aria-label="Paired bar chart comparing AI for security and security for AI agents for five vendors. Idira: AI for security 4 of 5, agent security 4 of 5. BeyondTrust: 4 and 4. Delinea: 4 and 5. Keeper: 3 and 3. Saviynt: 2 and 4.">
    <line class="grid" x1="130" y1="10" x2="130" y2="230"/><line class="grid" x1="200" y1="10" x2="200" y2="230"/><line class="grid" x1="270" y1="10" x2="270" y2="230"/><line class="grid" x1="340" y1="10" x2="340" y2="230"/><line class="grid" x1="410" y1="10" x2="410" y2="230"/><line class="grid" x1="480" y1="10" x2="480" y2="230"/>
    <text x="0" y="34" style="font-size:11px">Idira (CyberArk)</text>
    <rect class="bar bar2 grow" x="130" y="16" width="280" height="12" rx="3"/><rect class="bar grow" x="130" y="31" width="280" height="12" rx="3"/>
    <text x="0" y="78" style="font-size:11px">BeyondTrust</text>
    <rect class="bar bar2 grow" x="130" y="60" width="280" height="12" rx="3"/><rect class="bar grow" x="130" y="75" width="280" height="12" rx="3"/>
    <text x="0" y="122" style="font-size:11px">Delinea</text>
    <rect class="bar bar2 grow" x="130" y="104" width="280" height="12" rx="3"/><rect class="bar grow" x="130" y="119" width="350" height="12" rx="3"/>
    <text x="0" y="166" style="font-size:11px">Keeper</text>
    <rect class="bar bar2 grow" x="130" y="148" width="210" height="12" rx="3"/><rect class="bar grow" x="130" y="163" width="210" height="12" rx="3"/>
    <text x="0" y="210" style="font-size:11px">Saviynt</text>
    <rect class="bar bar2 grow" x="130" y="192" width="140" height="12" rx="3"/><rect class="bar grow" x="130" y="207" width="280" height="12" rx="3"/>
    <text x="127" y="246" style="font-size:10px">0</text><text x="197" y="246" style="font-size:10px">1</text><text x="267" y="246" style="font-size:10px">2</text><text x="337" y="246" style="font-size:10px">3</text><text x="407" y="246" style="font-size:10px">4</text><text x="477" y="246" style="font-size:10px">5</text>
    <rect class="bar bar2" x="130" y="256" width="12" height="10" rx="2"/><text x="148" y="265" style="font-size:10px">AI for security</text>
    <rect class="bar" x="270" y="256" width="12" height="10" rx="2"/><text x="288" y="265" style="font-size:10px">Security for AI agents</text>
  </svg>
  <figcaption>These scores are my own judgement from public documentation and announcements, not Gartner ratings or test results. Use them to start a conversation with a vendor, not to end one.</figcaption>
</figure>

## What I would ask every vendor

Demos of AI agent security look impressive because the agent is well behaved. These are the questions I use to get past the demo:

1. **Show me an agent I did not register.** Can you find it? Who do you say owns it?
2. **Where is the credential at every step?** If the answer includes "in the agent's configuration", stop there.
3. **Is authorisation checked once at login or on every action?** Ask them to show a single risky action being blocked inside an approved session.
4. **What happens when the agent acts for a person?** Its access should be the overlap of the agent's and the person's rights, never the sum.
5. **Can a human approve one action without approving the whole session?**
6. **What does the audit show?** I want the prompt, the tool called, the parameters, the identity used and the result.
7. **How fast is the kill switch?** Revoke tokens, disable the identity and stop running tasks. Ask for it in seconds.
8. **Does it cover cloud-hosted agents as well as agents on laptops?** Most products are stronger on one than the other.

## Final thoughts

A year ago most PAM vendors talked about AI agents in slides. Today every vendor I looked at ships something. That is real progress.

But the products have started from different places. Idira brings classic PAM discipline to agents. BeyondTrust starts on the endpoint, where coding agents actually run. Delinea makes the decision on each action. Keeper keeps secrets away from developers' agents. Saviynt governs the whole population of agents.

No single product covers everything yet. In my experience, the right choice depends less on the Magic Quadrant and more on where your agents run, what they can touch and which controls you already own. Start with the agents that can change production. Put them behind a broker. Make sure a human decides on anything destructive. Then widen the net.

*Product capabilities change quickly and the details here are based on public information as of December 2026. I have no commercial relationship with any of these vendors and the views are my own. If you have run any of these in production, I would really like to hear how it went.*

## References

| # | Source | Used for |
|---|---|---|
| 1 | Gartner, [Magic Quadrant for Privileged Access Management, 2026](https://www.gartner.com/en/documents/8528809) | Report date and vendors evaluated |
| 2 | Palo Alto Networks, [Named a Leader in the 2026 Gartner Magic Quadrant for PAM](https://www.paloaltonetworks.com/blog/2026/10/palo-alto-networks-named-a-leader-in-the-2026-gartner-magic-quadrant-for-privileged-access-management/) | Idira placement |
| 3 | BeyondTrust, [Leader in the 2026 Gartner Magic Quadrant for PAM](https://www.beyondtrust.com/press/2026-gartner-magic-quadrant-privileged-access-management-leader) | BeyondTrust placement |
| 4 | Delinea, [Gartner Magic Quadrant for PAM 2026](https://delinea.com/resources/gartner-magic-quadrant-pam) | Delinea placement |
| 5 | Saviynt, [Gartner Magic Quadrant for PAM 2026](https://saviynt.com/analyst-report/gartner-magic-quadrant-pam-2026) | Saviynt placement |
| 6 | Palo Alto Networks, [Completes acquisition of CyberArk](https://www.paloaltonetworks.com/company/press/2026/palo-alto-networks-completes-acquisition-of-cyberark-to-secure-the-ai-era) | CyberArk acquisition |
| 7 | CyberArk, [Secure AI Agents solution announcement](https://www.businesswire.com/news/home/20251104815025/en/CyberArk-Introduces-First-Identity-Security-Solution-Purpose-Built-to-Protect-AI-Agents-with-Privilege-Controls) | Launch and availability |
| 8 | CyberArk, [Secure AI Agents: a closer look](https://www.cyberark.com/resources/product-insights-blog/cyberark-secure-ai-agents) | Discovery, AI Agent Gateway, zero standing privilege |
| 9 | CyberArk, [CORA AI announcement](https://www.cyberark.com/press/cyberark-supercharges-identity-security-platform-with-cyberark-cora-ai/) | AI for security |
| 10 | BeyondTrust, [AI Agent Security generally available](https://www.beyondtrust.com/press/ai-agent-security-general-availability) | Endpoint agent controls and Phantom Labs data |
| 11 | Help Net Security, [BeyondTrust PathfinderAI and MCP Server](https://www.helpnetsecurity.com/2026/04/28/beyondtrust-pathfinderai/) | PathfinderAI |
| 12 | BeyondTrust, [Pathfinder MCP gateway documentation](https://docs.beyondtrust.com/bt-docs/docs/welcome-to-pathfinder-mcp-gateway) | MCP scope and token owner permissions |
| 13 | Delinea, [Open-source MCP server for AI agents](https://delinea.com/news/delinea-mcp-server-to-provide-secure-credential-access-for-ai-agents) | Credential brokering for agents |
| 14 | Delinea, [Completes StrongDM acquisition](https://delinea.com/news/delinea-acquires-strongdm-to-secure-ai-with-continuous-authorization) | Continuous authorisation |
| 15 | Delinea, [Runtime authorisation for AI agents](https://delinea.com/news/delinea-delivers-runtime-authorization-for-ai-agents) | Per-action policy enforcement |
| 16 | Delinea, [Iris AI announcement](https://delinea.com/news/delinea-iris-ai-makea-identity-security-simpler-stronger-and-smarter) | AI for security |
| 17 | Security Boulevard, [Keeper launches Developer Center for AI agent access](https://securityboulevard.com/2026/12/keeper-security-launches-developer-center-to-govern-ai-agent-access-and-centralize-integrations-within-the-keeper-vault/) | Keeper agent controls |
| 18 | Keeper Security, [Agentic AI governance](https://www.keepersecurity.com/solutions/secure-ai-agents/) | Agent Kit and endpoint policies |
| 19 | MSSP Alert, [KeeperAI adds real-time threat detection](https://www.msspalert.com/news/keeperai-adds-real-time-threat-detection-to-privileged-access-management) | AI for security |
| 20 | Channel Insider, [Saviynt identity control plane for AI agents](https://www.channelinsider.com/security/tools-and-platforms/saviynt-debuts-identity-control-plane-ai-agents/) | Saviynt Identity Security for AI |
| 21 | Gartner, [Over 40% of agentic AI projects will be cancelled by end of 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) | Cancellation forecast |

*Magic Quadrant placements are taken from vendor announcements because the full Gartner report is behind a paywall. Gartner does not endorse any vendor. Product claims come mainly from vendor sources and have not been independently tested.*
