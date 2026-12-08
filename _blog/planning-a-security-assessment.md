---
layout: post
title: "How to Plan a Security Assessment That Actually Changes Something"
date: 2026-12-08
tags: [security assessment, risk management, governance, NIST CSF, ISO 27001, NCSC CAF]
summary: "A research paper on planning a security overview and structuring a full security assessment. It compares the main frameworks, sets out a seven phase method and uses breach data to show where to look first."
---

*A research paper for security leaders, consultants and anyone asked to "take a look at our security"*

## Abstract

Most organisations know they should assess their security. Far fewer do it well. UK government data shows that only around three in ten businesses carry out a cyber risk assessment, even though more than four in ten identified a breach in the past year. This paper brings together guidance from NIST, ISO, the UK's National Cyber Security Centre (NCSC) and the Center for Internet Security (CIS) with current breach data. It offers a practical seven phase method for planning and running an assessment, explains how to choose a framework and shows how to turn findings into decisions that leaders will act on.

<div class="stats">
  <div class="stat" style="--c:var(--red)"><b>43%</b><span>of UK businesses identified a breach or attack in the last year</span></div>
  <div class="stat" style="--c:var(--amber)"><b>29%</b><span>carried out a risk assessment covering cyber security</span></div>
  <div class="stat" style="--c:var(--cyan)"><b>30%</b><span>of breaches worldwide involved a third party, double the year before</span></div>
  <div class="stat" style="--c:var(--green)"><b>22%</b><span>of breaches started with stolen or abused credentials</span></div>
</div>

## 1. Why so many assessments disappoint

I have read a lot of security assessments over the years. The weak ones share the same traits. They are long lists of findings with no sense of priority. They test whatever was easy to reach rather than what matters most to the business. They end with a report that nobody owns, so the same findings come back the following year.

The strong ones start somewhere else. They start with a decision. Someone senior needs to know whether a merger target is safe to connect, whether the board can sign off a regulatory return or where next year's budget should go. Everything in the assessment then serves that decision.

That is the single most important idea in this paper. **An assessment is not a measurement exercise. It is a decision support exercise.**

## 2. Overview, assessment, audit or test?

People use these words loosely. Being clear at the start avoids a lot of disappointment at the end.

| Activity | Question it answers | Depth | Typical length |
|---|---|---|---|
| Security overview | Where do we stand broadly? Where should we look harder? | Wide and shallow | 1 to 3 weeks |
| Security assessment | How well do our controls reduce our biggest risks? What should we fix first? | Wide and deep in priority areas | 4 to 10 weeks |
| Audit | Do we meet a defined standard, with evidence? | Deep against a fixed list | Varies by scope |
| Penetration test | Can an attacker get in here? How far can they go? | Very deep, very narrow | 1 to 4 weeks |

A security overview is often the right first step. It is quick, it gives leaders a picture and it tells you where a full assessment should focus. The rest of this paper covers both, because the overview is simply the first half of a good assessment done quickly.

## 3. Choosing a framework

You do not need to invent a structure. Several well tested frameworks exist. The right one depends on who will read the results and what they must comply with.

| Framework | From | Shape | Best when |
|---|---|---|---|
| [Cybersecurity Framework 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) | NIST (US) | 6 functions, 22 categories, 106 subcategories | You want a common language for the board and a current versus target profile |
| [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) | ISO | Management system plus 93 Annex A controls in 4 themes | You need certification or a formal management system |
| [Cyber Assessment Framework v4.0](https://www.ncsc.gov.uk/collection/cyber-assessment-framework) | NCSC (UK) | 4 objectives, 14 principles, outcome based | You run essential services or work with UK regulators |
| [CIS Controls v8.1](https://www.cisecurity.org/controls/implementation-groups) | CIS | 18 controls, 153 safeguards in 3 implementation groups | You want specific, testable technical checks |
| [SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) | NIST (US) | Planning, execution and post-execution for technical testing | You are planning the hands-on testing part |
| [SP 800-30 Rev 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) | NIST (US) | Prepare, conduct, communicate and maintain a risk assessment | You need a defensible way to rate risk |

In practice I rarely use just one. A pattern that works well has three parts. **Structure the report around NIST CSF 2.0** because executives understand its six functions. **Test against CIS safeguards** because they are concrete. **Rate risk using the SP 800-30 approach** of likelihood and impact. Where an organisation is regulated in the UK, I map the results to the CAF as well.

CSF 2.0 deserves a special mention. Its new **Govern** function puts strategy, roles, policy and supply chain risk at the centre of the framework. That matches what breach data keeps telling us: many failures are failures of ownership rather than technology.

The CIS implementation groups are useful for sizing the work. A small organisation can start with the 56 essential safeguards in IG1 rather than all 153.

<figure class="chart">
  <p class="ct">CIS Controls v8.1 safeguards by implementation group</p>
  <p class="cs">Each group builds on the one before it</p>
  <svg viewBox="0 0 520 130" role="img" aria-label="Stacked bar: 56 safeguards in IG1, 74 more in IG2 and 23 more in IG3, making 153 in total">
    <rect class="bar bar3" x="0" y="40" width="168" height="34" rx="3"/><rect class="bar" x="170" y="40" width="222" height="34"/><rect class="bar bar2" x="394" y="40" width="69" height="34" rx="3"/>
    <text class="v" x="0" y="28">IG1: 56</text><text class="v" x="170" y="28">IG2: +74</text><text class="v" x="394" y="28">IG3: +23</text>
    <text x="0" y="100">Essential hygiene</text><text x="170" y="100">Moderate risk, some specialist staff</text>
    <text class="v" x="470" y="62">153</text>
  </svg>
  <figcaption>Source: Center for Internet Security, <a href="https://www.cisecurity.org/controls/implementation-groups">CIS Controls Implementation Groups</a>.</figcaption>
</figure>

## 4. A seven phase method

The frameworks tell you what to look at. They say less about how to run the work. NIST SP 800-115 splits technical testing into planning, execution and post-execution. I have expanded that into seven phases that cover the whole assessment, from the first conversation to the retest.

<figure class="chart scroll">
  <p class="ct">The assessment lifecycle</p>
  <p class="cs">Seven phases, repeated on a regular cycle</p>
  <p class="swipe">Swipe sideways to see the whole diagram</p>
  <div class="scroller"><svg viewBox="0 0 520 240" role="img" aria-label="Diagram of seven phases: purpose, scope, discover, assess, analyse risk, report, then fix and repeat, which loops back to purpose">
    <defs><marker id="ah2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--muted)"/></marker></defs>
    <rect x="5" y="10" width="110" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar3" x="5" y="10" width="110" height="4" rx="2"/>
    <text class="v" x="14" y="36" style="font-size:12px">1. Purpose</text><text x="14" y="58" style="font-size:10px">The decision it</text><text x="14" y="72" style="font-size:10px">must support</text>
    <rect x="140" y="10" width="110" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar3" x="140" y="10" width="110" height="4" rx="2"/>
    <text class="v" x="149" y="36" style="font-size:12px">2. Scope</text><text x="149" y="58" style="font-size:10px">Boundaries and</text><text x="149" y="72" style="font-size:10px">rules of play</text>
    <rect x="275" y="10" width="110" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar" x="275" y="10" width="110" height="4" rx="2"/>
    <text class="v" x="284" y="36" style="font-size:12px">3. Discover</text><text x="284" y="58" style="font-size:10px">Assets, data,</text><text x="284" y="72" style="font-size:10px">identities</text>
    <rect x="410" y="10" width="105" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar" x="410" y="10" width="105" height="4" rx="2"/>
    <text class="v" x="419" y="36" style="font-size:12px">4. Assess</text><text x="419" y="58" style="font-size:10px">Interview, read,</text><text x="419" y="72" style="font-size:10px">test controls</text>
    <rect x="410" y="150" width="105" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar2" x="410" y="150" width="105" height="4" rx="2"/>
    <text class="v" x="419" y="176" style="font-size:12px">5. Analyse</text><text x="419" y="198" style="font-size:10px">Likelihood</text><text x="419" y="212" style="font-size:10px">times impact</text>
    <rect x="275" y="150" width="110" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar2" x="275" y="150" width="110" height="4" rx="2"/>
    <text class="v" x="284" y="176" style="font-size:12px">6. Report</text><text x="284" y="198" style="font-size:10px">Findings and</text><text x="284" y="212" style="font-size:10px">a roadmap</text>
    <rect x="140" y="150" width="110" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar2" x="140" y="150" width="110" height="4" rx="2"/>
    <text class="v" x="149" y="176" style="font-size:12px">7. Fix, repeat</text><text x="149" y="198" style="font-size:10px">Track owners,</text><text x="149" y="212" style="font-size:10px">then retest</text>
    <line x1="117" y1="50" x2="136" y2="50" class="axis" marker-end="url(#ah2)"/><line x1="252" y1="50" x2="271" y2="50" class="axis" marker-end="url(#ah2)"/><line x1="387" y1="50" x2="406" y2="50" class="axis" marker-end="url(#ah2)"/>
    <line x1="462" y1="92" x2="462" y2="146" class="axis" marker-end="url(#ah2)"/>
    <line x1="408" y1="190" x2="389" y2="190" class="axis" marker-end="url(#ah2)"/><line x1="273" y1="190" x2="254" y2="190" class="axis" marker-end="url(#ah2)"/>
    <path class="arc" d="M138,190 L60,190 L60,96" marker-end="url(#ah2)"/>
    <text x="68" y="150" class="note" style="font-size:11px">Repeat</text>
  </svg></div>
  <figcaption>Phases 1 to 3 form a quick security overview. Phases 4 to 7 turn it into a full assessment. Adapted from the planning, execution and post-execution stages in NIST SP 800-115.</figcaption>
</figure>

### Phase 1. Purpose: agree the decision

Before anything technical, sit down with the sponsor and agree three things in writing: the decision the assessment supports, who will receive the results and what "good" looks like for them. A board wanting assurance needs a different report from an engineering team wanting a fix list. If nobody can name the decision, stop and find it. An assessment without one becomes a list of findings that nobody acts on.

### Phase 2. Scope: draw the boundaries

Scope is where most assessments quietly fail. Too wide and the team skims everything. Too narrow and the real risk sits just outside the line.

| Scoping question | Why it matters |
|---|---|
| Which business services matter most if they stop? | Focuses depth where impact is highest |
| Which sites, clouds, networks and applications are in and out? | Prevents surprises and arguments later |
| Which suppliers hold our data or access our systems? | Third parties were involved in 30% of breaches last year |
| Is technical testing allowed? If so, where, when and how? | Rules of engagement protect live services and the testers |
| Which standard or regulation must the results map to? | Saves rewriting the report afterwards |
| Who owns each area and will make time for interviews? | Access to people is usually the real bottleneck |

Write the answers into a short **terms of reference** and get the sponsor to sign it. It becomes your defence against scope creep.

### Phase 3. Discover: build the picture

You cannot assess what you cannot see. In this phase the team builds four inventories, even if they start rough:

1. **Assets:** devices, servers, cloud accounts and applications
2. **Data:** what is sensitive, where it lives and who can reach it
3. **Identities:** people, admins, service accounts, API keys and AI agents
4. **Suppliers:** who connects in, who holds data and how they are checked

In my experience the identity inventory is where the biggest surprises hide. Organisations routinely find far more privileged and machine accounts than anyone expected. Phases 1 to 3 together make a perfectly good **security overview** in a week or two.

### Phase 4. Assess: gather evidence

Good assessors use four sources of evidence and trust none of them on its own.

| Method | What it shows | Watch out for |
|---|---|---|
| Interviews | How things really work day to day | People describe the policy, not the practice |
| Document review | What is meant to happen | Documents that are out of date |
| Configuration review | What systems are actually set to do | Sampling too little to be representative |
| Technical testing | Whether a control holds under attack | Testing without clear rules of engagement |

A useful rule: **every significant finding should be backed by at least two kinds of evidence.** An interview that says MFA is everywhere, confirmed by a configuration export, is a finding you can defend in front of a board.

### Phase 5. Analyse: rate the risk

NIST SP 800-30 describes risk as a combination of the **likelihood** that a threat exploits a weakness and the **impact** if it does. A simple five by five matrix is enough for most organisations, as long as you define the scales in words everyone understands.

<figure class="chart">
  <p class="ct">A simple risk rating matrix</p>
  <p class="cs">Score equals likelihood multiplied by impact, each rated 1 to 5</p>
  <svg viewBox="0 0 520 260" role="img" aria-label="Five by five risk matrix. Scores 1 to 4 are low, 5 to 12 are medium and 15 to 25 are high">
    <text x="20" y="115" transform="rotate(-90 20 115)" text-anchor="middle">Likelihood</text>
    <text x="275" y="250" text-anchor="middle">Impact</text>
    <g style="font-size:12px">
      <rect x="90" y="10" width="68" height="38" style="fill:var(--amber);opacity:.35"/><rect x="160" y="10" width="68" height="38" style="fill:var(--amber);opacity:.35"/><rect x="230" y="10" width="68" height="38" style="fill:var(--red);opacity:.42"/><rect x="300" y="10" width="68" height="38" style="fill:var(--red);opacity:.42"/><rect x="370" y="10" width="68" height="38" style="fill:var(--red);opacity:.42"/>
      <rect x="90" y="50" width="68" height="38" style="fill:var(--green);opacity:.32"/><rect x="160" y="50" width="68" height="38" style="fill:var(--amber);opacity:.35"/><rect x="230" y="50" width="68" height="38" style="fill:var(--amber);opacity:.35"/><rect x="300" y="50" width="68" height="38" style="fill:var(--red);opacity:.42"/><rect x="370" y="50" width="68" height="38" style="fill:var(--red);opacity:.42"/>
      <rect x="90" y="90" width="68" height="38" style="fill:var(--green);opacity:.32"/><rect x="160" y="90" width="68" height="38" style="fill:var(--amber);opacity:.35"/><rect x="230" y="90" width="68" height="38" style="fill:var(--amber);opacity:.35"/><rect x="300" y="90" width="68" height="38" style="fill:var(--amber);opacity:.35"/><rect x="370" y="90" width="68" height="38" style="fill:var(--red);opacity:.42"/>
      <rect x="90" y="130" width="68" height="38" style="fill:var(--green);opacity:.32"/><rect x="160" y="130" width="68" height="38" style="fill:var(--green);opacity:.32"/><rect x="230" y="130" width="68" height="38" style="fill:var(--amber);opacity:.35"/><rect x="300" y="130" width="68" height="38" style="fill:var(--amber);opacity:.35"/><rect x="370" y="130" width="68" height="38" style="fill:var(--amber);opacity:.35"/>
      <rect x="90" y="170" width="68" height="38" style="fill:var(--green);opacity:.32"/><rect x="160" y="170" width="68" height="38" style="fill:var(--green);opacity:.32"/><rect x="230" y="170" width="68" height="38" style="fill:var(--green);opacity:.32"/><rect x="300" y="170" width="68" height="38" style="fill:var(--green);opacity:.32"/><rect x="370" y="170" width="68" height="38" style="fill:var(--amber);opacity:.35"/>
    </g>
    <text class="v" x="124" y="34" text-anchor="middle">5</text><text class="v" x="194" y="34" text-anchor="middle">10</text><text class="v" x="264" y="34" text-anchor="middle">15</text><text class="v" x="334" y="34" text-anchor="middle">20</text><text class="v" x="404" y="34" text-anchor="middle">25</text>
    <text class="v" x="124" y="74" text-anchor="middle">4</text><text class="v" x="194" y="74" text-anchor="middle">8</text><text class="v" x="264" y="74" text-anchor="middle">12</text><text class="v" x="334" y="74" text-anchor="middle">16</text><text class="v" x="404" y="74" text-anchor="middle">20</text>
    <text class="v" x="124" y="114" text-anchor="middle">3</text><text class="v" x="194" y="114" text-anchor="middle">6</text><text class="v" x="264" y="114" text-anchor="middle">9</text><text class="v" x="334" y="114" text-anchor="middle">12</text><text class="v" x="404" y="114" text-anchor="middle">15</text>
    <text class="v" x="124" y="154" text-anchor="middle">2</text><text class="v" x="194" y="154" text-anchor="middle">4</text><text class="v" x="264" y="154" text-anchor="middle">6</text><text class="v" x="334" y="154" text-anchor="middle">8</text><text class="v" x="404" y="154" text-anchor="middle">10</text>
    <text class="v" x="124" y="194" text-anchor="middle">1</text><text class="v" x="194" y="194" text-anchor="middle">2</text><text class="v" x="264" y="194" text-anchor="middle">3</text><text class="v" x="334" y="194" text-anchor="middle">4</text><text class="v" x="404" y="194" text-anchor="middle">5</text>
    <text x="80" y="34" text-anchor="end">5</text><text x="80" y="74" text-anchor="end">4</text><text x="80" y="114" text-anchor="end">3</text><text x="80" y="154" text-anchor="end">2</text><text x="80" y="194" text-anchor="end">1</text>
    <text x="124" y="226" text-anchor="middle">1</text><text x="194" y="226" text-anchor="middle">2</text><text x="264" y="226" text-anchor="middle">3</text><text x="334" y="226" text-anchor="middle">4</text><text x="404" y="226" text-anchor="middle">5</text>
    <rect x="452" y="20" width="14" height="14" style="fill:var(--red);opacity:.42"/><text x="472" y="32">High</text>
    <rect x="452" y="44" width="14" height="14" style="fill:var(--amber);opacity:.35"/><text x="472" y="56">Med</text>
    <rect x="452" y="68" width="14" height="14" style="fill:var(--green);opacity:.32"/><text x="472" y="80">Low</text>
  </svg>
  <figcaption>Scores of 15 or more are high, 5 to 12 are medium and 1 to 4 are low. Based on the likelihood and impact approach in <a href="https://csrc.nist.gov/pubs/sp/800/30/r1/final">NIST SP 800-30 Rev 1</a>.</figcaption>
</figure>

Two tips make the matrix far more useful. First, describe impact in business terms such as hours of outage, number of customers affected or regulatory reporting, not in technical terms. Second, use real threat data to judge likelihood rather than gut feeling, which brings us to the next section.

### Phase 6. Report: write for the reader

A good report has three layers, each written for a different audience.

| Layer | Reader | What it contains |
|---|---|---|
| One page summary | Board and executives | Overall position, top five risks, decisions needed, cost of doing nothing |
| Findings | Security and IT leads | Each finding with evidence, risk score, owner and recommended fix |
| Roadmap | Everyone | Fixes grouped into 30, 90 and 365 day horizons, with owners |

If the summary does not fit on one page, it is not a summary. If a finding has no owner, it will not be fixed.

### Phase 7. Fix and repeat

The value of an assessment shows up months later, when the findings are closed. Track every finding to an owner and a date. Retest the high risks. Then repeat the whole cycle at least once a year, or after a major change such as a merger, a new cloud platform or a serious incident. With CSF 2.0 this is easy to show: you compare this year's profile with last year's and the target.

## 5. What to look at: the core domains

Whatever framework you choose, most assessments cover the same ground. This table maps the domains to the CSF 2.0 functions and lists the evidence I look for first.

| Domain | CSF 2.0 function | First evidence to ask for |
|---|---|---|
| Governance and risk ownership | Govern | Board reporting, risk register, named security owner |
| Supply chain | Govern | Supplier list, security clauses, third party access review |
| Asset and data inventory | Identify | Asset register, data classification, cloud account list |
| Identity and privileged access | Protect | MFA coverage, admin account list, PAM and access reviews |
| Vulnerability and patch management | Protect | Scan results, patch timelines for internet facing systems |
| Data protection and backups | Protect | Encryption settings, backup restore test results |
| Logging and monitoring | Detect | What is logged, retention, alert handling times |
| Incident response | Respond | Tested plan, last exercise, contact lists |
| Recovery and resilience | Recover | Recovery time objectives, last disaster recovery test |

## 6. Let the threat data set your priorities

Time is always short, so spend it where attackers actually get in. Verizon's 2025 Data Breach Investigations Report gives a clear view of the most common first steps in a breach.

<figure class="chart">
  <p class="ct">How breaches started</p>
  <p class="cs">Most common initial access vectors in confirmed breaches</p>
  <svg viewBox="0 0 520 150" role="img" aria-label="Bar chart: credential abuse 22%, exploitation of vulnerabilities 20%, phishing 16%">
    <text x="190" y="35" text-anchor="end">Credential abuse</text><rect class="bar bar2" x="200" y="15" width="264" height="30" rx="3"/><text class="v" x="472" y="35">22%</text>
    <text x="190" y="80" text-anchor="end">Vulnerability exploit</text><rect class="bar bar2" x="200" y="60" width="240" height="30" rx="3"/><text class="v" x="448" y="80">20%</text>
    <text x="190" y="125" text-anchor="end">Phishing</text><rect class="bar" x="200" y="105" width="192" height="30" rx="3"/><text class="v" x="400" y="125">16%</text>
  </svg>
  <figcaption>Source: Verizon, <a href="https://www.verizon.com/about/news/2025-data-breach-investigations-report">2025 Data Breach Investigations Report</a>. Exploitation of vulnerabilities grew by 34% on the previous year.</figcaption>
</figure>

The lesson for planning is straightforward. Every assessment, however small, should look closely at **identity** (how credentials are protected and how privileged access is controlled), **internet facing systems** (how quickly edge devices and VPNs are patched) and **suppliers** (who connects in and with what rights). Those three areas cover most of the ways real attackers start.

## 7. The UK reality check

The UK government's annual Cyber Security Breaches Survey shows how far many organisations still have to go. The gap between being attacked and assessing the risk is striking.

<figure class="chart">
  <p class="ct">The assessment gap in UK businesses</p>
  <p class="cs">Share of UK businesses, Cyber Security Breaches Survey 2025</p>
  <svg viewBox="0 0 520 250" role="img" aria-label="Bar chart: 43% identified a breach or attack; 29% carried out a cyber risk assessment; 27% have a board member responsible for cyber security; 14% reviewed risks from immediate suppliers">
    <text x="0" y="16">Identified a breach or attack in the last year</text><rect class="bar bar2" x="0" y="24" width="223.6" height="18" rx="3"/><text class="v" x="231.6" y="38">43%</text>
    <text x="0" y="74">Carried out a cyber risk assessment</text><rect class="bar" x="0" y="82" width="150.8" height="18" rx="3"/><text class="v" x="158.8" y="96">29%</text>
    <text x="0" y="132">Have a board member responsible for cyber</text><rect class="bar" x="0" y="140" width="140.4" height="18" rx="3"/><text class="v" x="148.4" y="154">27%</text>
    <text x="0" y="190">Reviewed risks from immediate suppliers</text><rect class="bar" x="0" y="198" width="72.8" height="18" rx="3"/><text class="v" x="80.8" y="212">14%</text>
  </svg>
  <figcaption>Source: DSIT, <a href="https://www.gov.uk/government/statistics/cyber-security-breaches-survey-2025/cyber-security-breaches-survey-2025">Cyber Security Breaches Survey 2025</a>. The 2025/26 edition found 30% carried out a risk assessment.</figcaption>
</figure>

The board figure worries me most. It has fallen from 38% in 2021 to 27% in 2025. Without a senior owner, an assessment has nobody to report to and nobody to fund the fixes. That is exactly why the first phase of the method is about purpose and sponsorship.

The NCSC's own guidance points the same way. Its [Cyber Assessment Framework](https://www.ncsc.gov.uk/collection/cyber-assessment-framework) is built around outcomes rather than checklists. Smaller organisations can start with [Cyber Essentials](https://www.ncsc.gov.uk/cyberessentials/overview), which covers five basic technical controls and is a sensible baseline before a fuller assessment.

## 8. An example eight week plan

This is a realistic shape for a mid-sized organisation. A security overview would stop at the end of week two.

| Weeks | Phase | Main activities | Output |
|---|---|---|---|
| 1 | Purpose and scope | Sponsor meeting, terms of reference, rules of engagement | Signed terms of reference |
| 2 | Discover | Inventories of assets, data, identities and suppliers | Overview briefing |
| 3 to 5 | Assess | Interviews, document and configuration review, technical testing | Evidence log |
| 6 | Analyse | Risk scoring, workshop with owners to agree findings | Agreed risk register |
| 7 | Report | Executive summary, findings, roadmap | Draft report |
| 8 | Close | Board briefing, owners and dates agreed, retest plan | Final report and tracker |

## 9. Common mistakes to avoid

1. **No decision at the start.** The result is a report nobody needs.
2. **Treating the framework as the goal.** A perfect CSF score means little if the crown jewels are exposed.
3. **Trusting one source of evidence.** Policies describe intent, not reality.
4. **Ignoring identities and suppliers.** These are where most breaches begin.
5. **Scores without business impact.** "High" must mean something the board recognises.
6. **Findings without owners.** No owner means no fix.
7. **Assessing once.** Security changes every month. A yearly cycle is the minimum.

## 10. Conclusion

A security assessment is only as good as the decisions it changes. Start with the decision, scope tightly around what matters, gather evidence from more than one source, rate risk in business terms and write a report each reader can act on. Use the frameworks for structure, not as the destination. Above all, follow through. An assessment that leads to ten fixed findings is worth more than one that lists a hundred.

## References

| # | Source | Used for |
|---|---|---|
| 1 | NIST, [The NIST Cybersecurity Framework 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf), 2024 | Functions, profiles and the Govern function |
| 2 | NIST, [SP 800-115 Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final), 2008 | Planning, execution and post-execution of testing |
| 3 | NIST, [SP 800-30 Rev 1 Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final), 2012 | Likelihood and impact risk rating |
| 4 | ISO, [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) | Management system and Annex A controls |
| 5 | NCSC, [Cyber Assessment Framework](https://www.ncsc.gov.uk/collection/cyber-assessment-framework) | UK outcome based assessment |
| 6 | NCSC, [Cyber Essentials](https://www.ncsc.gov.uk/cyberessentials/overview) | UK baseline technical controls |
| 7 | CIS, [CIS Controls Implementation Groups](https://www.cisecurity.org/controls/implementation-groups) | Safeguard counts and sizing |
| 8 | Verizon, [2025 Data Breach Investigations Report](https://www.verizon.com/about/news/2025-data-breach-investigations-report) | Initial access vectors and third party breaches |
| 9 | DSIT, [Cyber Security Breaches Survey 2025](https://www.gov.uk/government/statistics/cyber-security-breaches-survey-2025/cyber-security-breaches-survey-2025) | UK breach and governance figures |
| 10 | DSIT, [Cyber Security Breaches Survey 2025/26](https://www.gov.uk/government/statistics/cyber-security-breaches-survey-20252026/cyber-security-breaches-survey-20252026) | Updated risk assessment figure |

*Framework details and survey figures are as published by their authors at the time of writing. The method and views are my own.*
