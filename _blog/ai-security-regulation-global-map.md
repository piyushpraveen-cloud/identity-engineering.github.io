---
layout: post
title: "Who Regulates AI Security? A Global Map of the Rules, the Regulators and How Firms Are Complying"
date: 2026-12-19
topic: current
tags: [AI regulation, compliance, EU AI Act, DORA, agentic AI, ISO 42001, NIST, MAS, FCA, AI governance]
summary: "From the EU AI Act and DORA to Singapore's agentic AI framework, California's SB 53 and the FSB's new sound practices. A mapping of who sets the rules for AI security, who checks the evidence and what firms are actually doing to comply, with one live example running through five rulebooks."
---

Every week someone asks me the same question in a different way. "Which AI regulation do we actually have to follow?" The honest answer is: more than one. They do not agree on dates, words or even on what counts as AI.

So I spent the last few weeks mapping it. Who writes the rules for AI security around the world? Who checks the compliance reports? What do they ask for when an AI agent can take actions on its own? And what are firms really doing to pass?

This is the map I wish I had a year ago. It is current as of 19 December 2026.

<div class="stats">
  <div class="stat" style="--c:var(--violet)"><b>19</b><span>tech providers now directly overseen by EU financial supervisors under DORA</span></div>
  <div class="stat" style="--c:var(--red)"><b>3%</b><span>of global turnover: the top fine for general-purpose AI model providers in the EU</span></div>
  <div class="stat" style="--c:var(--amber)"><b>Dec 2027</b><span>new date for the EU's high-risk AI rules after the Digital Omnibus delay</span></div>
  <div class="stat" style="--c:var(--green)"><b>50</b><span>ISO/IEC 42001 certificates issued by BSI alone, up from 11 in 2025</span></div>
</div>

## Two different questions

Regulators are trying to answer two questions at once and it helps to keep them apart.

- **Security of AI.** Is the AI system itself protected? Can someone poison its data, steal the model, inject instructions or make an agent misuse its tools?
- **AI in a regulated business.** Is the firm still in control when AI makes or influences a decision? Is there an owner, a risk assessment, human oversight and evidence?

Agentic AI sits right where the two meet. An agent is software that holds credentials and takes actions. That makes it a security problem and an accountability problem on the same day.

## The landscape in one picture

There are three layers. Laws say what must happen. Supervisors write guidance on how they will judge it. Standards give firms a way to prove it.

| Layer | What it is | Examples | Who checks |
|---|---|---|---|
| Binding law | You can be fined | EU AI Act, DORA, NIS2, GDPR, Korea AI Basic Act, China's labelling measures, California SB 53 | Regulators and courts |
| Supervisory guidance | Not law, but your supervisor will test you against it | MAS AI guidelines, FCA and Bank of England statements, NYDFS AI letter, OSFI bulletin, FSB sound practices | Your supervisor, in reviews and inspections |
| Standards and frameworks | Voluntary, but they become the evidence | ISO/IEC 42001, NIST AI RMF, ETSI EN 304 223, OWASP agentic Top 10, HITRUST AI | Certification bodies and auditors |

The pattern I see everywhere: the law sets the outcome, the guidance sets the expectation and the standard becomes the evidence pack.

## How we got here

<figure class="chart scroll">
  <p class="ct">AI security and governance milestones, 2024 to 2028</p>
  <p class="cs">Dates when rules started to apply or were published. Later dates are scheduled.</p>
  <p class="swipe">Swipe sideways to see the whole timeline</p>
  <div class="scroller"><svg viewBox="0 0 760 250" role="img" aria-label="Timeline from August 2024 to August 2028 showing the EU AI Act, DORA, UK AI code, China labelling, OWASP agentic Top 10, Korea AI Basic Act, Singapore agentic framework, EU enforcement powers, FSB sound practices, DORA critical providers list, Colorado and the delayed EU high-risk dates">
    <line class="axis" x1="20" y1="125" x2="740" y2="125"/>
    <circle class="bar" cx="30" cy="125" r="6"/><text x="30" y="98" text-anchor="middle" style="font-size:10px">Aug 2024</text><text class="v" x="30" y="84" text-anchor="middle" style="font-size:11px">EU AI Act</text><text x="30" y="70" text-anchor="middle" style="font-size:10px">in force</text>
    <circle class="bar" cx="95" cy="125" r="6"/><text x="95" y="152" text-anchor="middle" style="font-size:10px">Jan 2025</text><text class="v" x="95" y="166" text-anchor="middle" style="font-size:11px">DORA applies</text><text x="95" y="180" text-anchor="middle" style="font-size:10px">UK AI code</text>
    <circle class="bar" cx="160" cy="125" r="6"/><text x="160" y="98" text-anchor="middle" style="font-size:10px">Aug 2025</text><text class="v" x="160" y="84" text-anchor="middle" style="font-size:11px">EU GPAI rules</text><text x="160" y="70" text-anchor="middle" style="font-size:10px">China labels Sep</text>
    <circle class="bar" cx="225" cy="125" r="6"/><text x="225" y="152" text-anchor="middle" style="font-size:10px">Dec 2025</text><text class="v" x="225" y="166" text-anchor="middle" style="font-size:11px">OWASP agentic</text><text x="225" y="180" text-anchor="middle" style="font-size:10px">NIST Cyber AI draft</text>
    <circle class="bar bar2" cx="290" cy="125" r="6"/><text x="290" y="98" text-anchor="middle" style="font-size:10px">Jan 2026</text><text class="v" x="290" y="84" text-anchor="middle" style="font-size:11px">Korea AI Act</text><text x="290" y="70" text-anchor="middle" style="font-size:10px">SG agentic, SB 53</text>
    <circle class="bar bar2" cx="355" cy="125" r="6"/><text x="355" y="152" text-anchor="middle" style="font-size:10px">Aug 2026</text><text class="v" x="355" y="166" text-anchor="middle" style="font-size:11px">EU enforcement</text><text x="355" y="180" text-anchor="middle" style="font-size:10px">powers start</text>
    <circle class="bar bar2" cx="420" cy="125" r="6"/><text x="420" y="98" text-anchor="middle" style="font-size:10px">Oct 2026</text><text class="v" x="420" y="84" text-anchor="middle" style="font-size:11px">FSB practices</text><text x="420" y="70" text-anchor="middle" style="font-size:10px">MAS AI guidelines</text>
    <circle class="bar bar2" cx="485" cy="125" r="6"/><text x="485" y="152" text-anchor="middle" style="font-size:10px">Dec 2026</text><text class="v" x="485" y="166" text-anchor="middle" style="font-size:11px">19 DORA CTPPs</text><text x="485" y="180" text-anchor="middle" style="font-size:10px">you are here</text>
    <circle class="bar bar3" cx="550" cy="125" r="6"/><text x="550" y="98" text-anchor="middle" style="font-size:10px">Jan 2027</text><text class="v" x="550" y="84" text-anchor="middle" style="font-size:11px">Colorado law</text><text x="550" y="70" text-anchor="middle" style="font-size:10px">replacement</text>
    <circle class="bar bar3" cx="615" cy="125" r="6"/><text x="615" y="152" text-anchor="middle" style="font-size:10px">Dec 2027</text><text class="v" x="615" y="166" text-anchor="middle" style="font-size:11px">EU high-risk</text><text x="615" y="180" text-anchor="middle" style="font-size:10px">Annex III</text>
    <circle class="bar bar3" cx="700" cy="125" r="6"/><text x="700" y="98" text-anchor="middle" style="font-size:10px">Aug 2028</text><text class="v" x="700" y="84" text-anchor="middle" style="font-size:11px">EU high-risk</text><text x="700" y="70" text-anchor="middle" style="font-size:10px">AI in products</text>
  </svg></div>
  <figcaption>Sources: European Commission, ESAs, UK Government, OWASP, NIST, IMDA, FSB, MAS and law firm briefings listed in the references.</figcaption>
</figure>

## The regulators, region by region

### European Union

**EU AI Act.** The European Commission's AI Office supervises general-purpose AI (GPAI) models directly. National market surveillance authorities supervise everything else. Notified bodies carry out conformity assessments for some high-risk systems.

- Prohibited practices and the AI literacy duty have applied since February 2025.
- GPAI obligations have applied since August 2025. Providers of models with systemic risk must assess and mitigate those risks, report serious incidents and keep **adequate cyber security protection** for the model and its infrastructure.
- The AI Office gained its enforcement powers on 2 August 2026. It can request documents, get access to models for evaluation and fine up to 3% of global turnover or €15 million ([AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/en/ai-act/faq/commissions-enforcement-powers-related-ai-act-obligations-providers-most-advanced-models)).
- The Digital Omnibus on AI, agreed in May 2026 and adopted in June, pushed the high-risk rules back. Standalone Annex III systems now start on 2 December 2027. AI built into regulated products starts on 2 August 2028 ([European Commission](https://transition-pathways.europa.eu/adv-man/legislation/ai-act-digital-omnibus-high-risk-deadlines-postponed-machinery-carved-out)).
- For high-risk systems, Article 15 asks for accuracy, robustness and cyber security, naming data poisoning, model poisoning and adversarial examples. Article 12 asks for automatic logging. Article 14 asks for human oversight.

**DORA.** The Digital Operational Resilience Act has applied to banks, insurers, investment firms and other financial entities since 17 January 2025 ([EUR-Lex](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)). It does not mention AI by name. It does not need to. An AI model, an agent platform and the cloud underneath them are all ICT services. That means:

- they belong in the ICT risk framework, with identity and access controls
- they go into the register of information for third parties
- major incidents they cause must be reported
- they fall within threat-led penetration testing

The European Supervisory Authorities (EBA, EIOPA and ESMA) oversee critical providers directly. On 16 December 2026 they designated 19 critical ICT third-party providers, including AWS, Accenture and Bloomberg ([EBA](https://eba.europa.eu/publications-and-media/press-releases/eba-eiopa-and-esma-designate-19-ict-third-party-providers-critical-based-their-2026-dora-designation)). The ESAs are clear that designation does not move responsibility. The bank still owns its risk.

**NIS2 and GDPR** sit underneath both. NIS2 covers cyber risk management in essential sectors. GDPR covers any personal data in prompts, training sets or outputs. Data protection authorities have been the most active AI enforcers in Europe so far.

### United Kingdom

The UK has no AI Act. It regulates through existing regulators.

- **DSIT and the NCSC** published the voluntary AI Cyber Security Code of Practice in January 2025. It has 13 principles across the AI lifecycle. It became the basis of the European standard **ETSI EN 304 223**, the baseline cyber security requirements for AI models and systems ([NCSC](https://www.ncsc.gov.uk/blog-post/new-etsi-standard-protects-ai-systems-from-evolving-cyber-threats)).
- **The FCA** runs AI Live Testing, where firms test AI in real markets with the regulator watching. Its technical partner is Advai and a second cohort is running now ([FCA](https://www.fca.org.uk/firms/ai-lab)).
- **The FCA, the Bank of England and HM Treasury** issued a joint statement on frontier AI and cyber resilience on 15 May 2026 ([Baker McKenzie](https://www.bakermckenzie.com/en/insight/publications/2026/05/united-kingdom-fca-reinforces-supervisory-expectations-for-frontier-ai)).
- **The PRA's SS1/23** on model risk management applies to banks' AI models. The Senior Managers and Certification Regime means a named person is accountable when AI goes wrong.
- **The ICO** enforces UK GDPR, including on automated decisions.
- **The UK Government** has also published a useful map of global AI security standards and guidance ([GOV.UK](https://www.gov.uk/government/publications/mapping-global-ai-security-standards-regulations-and-guidance)).

### United States

The US picture is the most fragmented.

- **Federal.** There is no federal AI law. Executive Order 14365 of December 2025 tells agencies to challenge state AI laws, but it does not override them by itself. Only Congress or the courts can do that.
- **NIST** sets the de facto standards. The AI Risk Management Framework is the reference most firms use ([NIST](https://www.nist.gov/itl/ai-risk-management-framework)). The Cyber AI Profile, NIST IR 8596, maps AI risks onto the Cybersecurity Framework 2.0 and is still in draft ([NIST CSRC](https://csrc.nist.gov/pubs/ir/8596/iprd)).
- **Banking supervisors.** In April 2026 the OCC and the Federal Reserve replaced SR 11-7 with new model risk guidance, SR 26-2. Notably, generative and agentic AI are outside its scope ([PwC](https://www.pwc.com/us/en/industries/financial-services/library/our-take/model-risk-guidance-private-fund-reporting-apr-24-2026.html)). Treasury has published a separate AI risk management framework for financial services ([Grant Thornton](https://www.grantthornton.com/insights/articles/banking/2026/treasury-guidance-brings-urgency-to-ai-governance)).
- **New York DFS** told regulated firms in October 2024 how AI changes cyber risk under its Part 500 rules, from AI-enabled social engineering to protecting the data AI systems hold ([NYDFS](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20241016-cyber-risks-ai-and-strategies-combat-related-risks)).
- **States.** California's SB 53 has applied since 1 January 2026. Large frontier developers must publish a safety framework and transparency reports. They must also report critical safety incidents to the state. Colorado repealed its 2024 AI Act and replaced it with a new law that starts on 1 January 2027 ([GC AI](https://gc.ai/blog/state-ai-laws)).

### Canada

**OSFI** issued a bulletin on 13 July 2026 on the technology, cyber, resilience and third-party risks of generative and agentic AI for federally regulated financial institutions ([McCarthy Tétrault](https://www.mccarthy.ca/en/insights/blogs/techlex/managing-the-ai-risks-in-the-financial-sector-osfi-s-bulletin-on-generative-and-agentic-artificial-intelligence)).

### Singapore

Singapore is the most practical regulator on agentic AI.

- **IMDA** published the world's first Model AI Governance Framework for Agentic AI in January 2026 and updated it in May 2026 ([MDDI](https://www.mddi.gov.sg/newsroom/singapore-launches-new-model-ai-governance-framework-for-agentic-ai--/)). It treats access controls, guardrails, human approvals and logging as part of what an agent is. It also covers risks from several agents working together ([Baker McKenzie](https://www.bakermckenzie.com/en/insight/publications/2026/06/singapore-imda-updates-model-ai-governance-framework-for-agentic-ai)).
- **MAS** finalised its Guidelines on Artificial Intelligence Risk Management for all financial institutions in October 2026. They cover board oversight, an AI inventory, risk materiality, lifecycle controls and capability ([MAS](https://www.mas.gov.sg/-/media/mas-media-library/regulation/guidelines/bd/guidelines-on-artificial-intelligence-risk-management-for-financial-institutions/guidelines-on-artificial-intelligence-risk-management.pdf)).

### Rest of Asia Pacific

- **South Korea.** The AI Basic Act took effect on 22 January 2026. It is Asia's first comprehensive AI law. It reaches overseas firms that affect Korean users and includes transparency and labelling duties for generative AI ([IAPP](https://iapp.org/news/a/south-korea-s-ai-basic-act-puts-another-ai-governance-regulation-on-the-map)).
- **China.** The Cyberspace Administration of China's labelling measures took effect on 1 September 2025. They require visible and hidden labels on AI-generated content. They sit alongside the 2023 generative AI measures and algorithm filing ([Bird & Bird](https://www.twobirds.com/en/insights/2025/new-ai-content-labelling-rules-in-china-what-are-they-and-how-do-they-compare-to-the-eu-ai-act)).
- **Japan.** The AI Promotion Act of May 2025 is a light touch law focused on coordination rather than penalties ([FPF](https://fpf.org/wp-content/uploads/2025/07/Comparative-table_-EU-AI-Act-South-Korea-AI-Framework-Act-Japan-AI-Promotion-Act.pdf)).
- **India.** The Reserve Bank of India's FREE-AI framework of August 2025 sets expectations for banks and other regulated entities. National AI governance guidelines build on its principles ([DLA Piper](https://intelligence.dlapiper.com/artificial-intelligence?c=IN)).
- Latham & Watkins has a good comparison of how differently these countries approach it ([Latham & Watkins](https://www.lw.com/en/insights/2026/09/ai-regulation-in-apac-diverging-approaches-across-the-region)).

### Global bodies

The **Financial Stability Board** finalised 12 sound practices for responsible AI adoption on 15 October 2026. The final version expands the guidance on agentic AI. It warns that highly autonomous agents may act outside their intended boundaries ([FSB](https://www.fsb.org/2026/10/fsb-finalises-sound-practices-for-the-responsible-adoption-of-artificial-intelligence/)). It is not binding, but national supervisors tend to follow the FSB.

## The master mapping

This table puts everything in one place. "Agentic AI" shows whether the instrument says something specific about agents today.

| Jurisdiction | Regulator or body | Instrument | Binding? | What it asks for on AI security | Agentic AI | Status |
|---|---|---|---|---|---|---|
| EU | AI Office, national authorities | AI Act | Yes | Robustness, cyber security, logging, oversight, incident reporting | Indirect | GPAI enforced. High-risk from Dec 2027 |
| EU | EBA, EIOPA, ESMA, national supervisors | DORA | Yes | ICT risk, access control, testing, incidents, third parties | Indirect | In force since Jan 2025 |
| EU | National cyber authorities | NIS2 | Yes | Cyber risk management, supply chain, reporting | No | In force |
| UK | DSIT, NCSC, ETSI | AI Cyber Security Code, EN 304 223 | No | 13 lifecycle security principles | Partly | Published |
| UK | FCA, PRA, Bank of England | SS1/23, SM&CR, joint statement | Guidance | Model risk, accountability, cyber resilience | Partly | In force |
| US | NIST | AI RMF, IR 8596 draft | No | Govern, map, measure, manage. CSF 2.0 for AI | Partly | Draft profile |
| US | OCC, Federal Reserve, Treasury | SR 26-2, FS AI RMF | Guidance | Model risk (gen and agentic AI out of scope) | No | In force |
| US | NYDFS | Part 500 AI letter | Guidance on binding rule | AI threats, access control, data protection | No | In force |
| US | California | SB 53 | Yes | Frontier safety frameworks, incident reporting | No | In force |
| Canada | OSFI | Gen and agentic AI bulletin | Guidance | Cyber, resilience and third-party risk | Yes | Published |
| Singapore | IMDA | Agentic AI framework | No | Bound risks, access controls, human approvals, logging | Yes | Updated May 2026 |
| Singapore | MAS | AI risk management guidelines | Guidance | Inventory, materiality, lifecycle controls | Partly | Final Oct 2026 |
| South Korea | MSIT | AI Basic Act | Yes | Transparency, labelling, high-impact AI duties | No | In force |
| China | CAC | Labelling measures | Yes | Labels on generated content | No | In force |
| India | RBI | FREE-AI framework | Guidance | Governance, assurance, protection | No | Published |
| Global | FSB | Sound practices | No | 12 practices, governance to third parties | Yes | Final Oct 2026 |
| Global | ISO, IEC | ISO/IEC 42001 | Voluntary | AI management system | Partly | Certifiable |
| Global | OWASP | Top 10 for Agentic Applications | Voluntary | Goal hijack, tool misuse, identity and privilege abuse | Yes | Published Dec 2025 |

## The crosswalk: what they all ask for

Strip away the different words and most of these documents ask for the same nine things. This is my own reading of each text, so treat it as a starting point rather than legal advice.

<figure class="chart scroll">
  <p class="ct">Control themes across eight frameworks</p>
  <p class="cs">● explicit requirement, ◐ partly covered or implied, ○ not really addressed</p>
  <p class="swipe">Swipe sideways to see every framework</p>
  <div class="scroller">
  <table>
    <thead><tr><th>Control theme</th><th>EU AI Act</th><th>DORA</th><th>UK code / ETSI</th><th>NIST</th><th>ISO 42001</th><th>MAS</th><th>IMDA agentic</th><th>FSB</th></tr></thead>
    <tbody>
      <tr><td>AI inventory and owner</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td><td style="color:var(--amber)">◐</td></tr>
      <tr><td>Risk tiering</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td><td style="color:var(--amber)">◐</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td></tr>
      <tr><td>Data governance</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td><td style="color:var(--amber)">◐</td></tr>
      <tr><td>Security and robustness testing</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td></tr>
      <tr><td>Third-party and supply chain</td><td style="color:var(--amber)">◐</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td><td style="color:var(--green)">●</td></tr>
      <tr><td>Human oversight</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td></tr>
      <tr><td>Logging and audit trail</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td><td style="color:var(--amber)">◐</td><td style="color:var(--amber)">◐</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td></tr>
      <tr><td>Incident reporting</td><td style="color:var(--green)">●</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td><td style="color:var(--amber)">◐</td><td style="color:var(--amber)">◐</td><td style="color:var(--amber)">◐</td><td style="color:var(--amber)">◐</td><td style="color:var(--amber)">◐</td></tr>
      <tr><td>Agent identity and least privilege</td><td style="color:var(--amber)">◐</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td><td style="color:var(--amber)">◐</td><td style="color:var(--muted)">○</td><td style="color:var(--amber)">◐</td><td style="color:var(--green)">●</td><td style="color:var(--amber)">◐</td></tr>
    </tbody>
  </table>
  </div>
  <figcaption>My assessment of each text. DORA scores well on agent identity because its ICT risk rules require access management and least privilege for every ICT system, which includes an agent's credentials.</figcaption>
</figure>

Two things jump out for me.

First, **logging and incident reporting** are where the hard laws are strongest. That makes sense. A supervisor cannot supervise what it cannot see.

Second, **agent identity and least privilege** is the weakest row. Only IMDA's framework and DORA's general access control rules really bite. Most AI texts were written for models that answer questions, not agents that hold credentials. As a PAM person, this is the gap I would close first, because it is where an agent's mistake turns into an incident.

## One live example through five rulebooks

Let me make this real. A UK bank has an EU subsidiary and a Singapore branch. Its operations team deploys an AI agent built on a model from a major cloud provider. The agent reconciles payments. It reads the payments database, opens tickets and has asked for write access so it can fix breaks itself.

Who cares about that agent?

| Rulebook | What it asks the bank to show for this agent |
|---|---|
| DORA (EU subsidiary) | The agent and the cloud model are in the ICT risk framework and the register of information. Access follows least privilege. A major incident gets an initial report within 4 hours of classification and no later than 24 hours after detection. The model provider's contract has DORA terms. |
| EU AI Act | Payment reconciliation is not an Annex III high-risk use, unlike credit scoring. Staff need AI literacy. The GPAI duties sit with the model provider, not the bank. |
| PRA and FCA (UK) | The agent is treated as a model under SS1/23 if it drives decisions. A senior manager owns it under SM&CR. The firm can show cyber resilience in line with the May 2026 joint statement. |
| MAS (Singapore) | The agent is in the AI inventory with a materiality rating. Lifecycle controls and human oversight match that rating. |
| IMDA agentic framework | The agent's actions are bounded up front. It has its own identity, guardrails and logs. A human approves anything irreversible. |

Now look at what actually satisfies all five at once:

1. **One inventory entry** with a named owner and a risk tier.
2. **One identity** for the agent with no standing write access (ZSP).
3. **Write access issued JIT** through PAM, scoped to the task (JEP), with a human approval for anything destructive.
4. **One audit trail** that records every tool call, approval and credential.
5. **One incident playbook** that already knows the DORA clock.
6. **One vendor file** with the model provider's ISO 42001 certificate, DORA clauses and its GPAI documentation.

That is the main lesson of this whole map. You do not need five compliance programmes. You need one good control set and a way to show it five times.

## How firms are actually complying

Here is what I can see firms doing, with evidence you can check.

| Who | What they are doing | Evidence |
|---|---|---|
| Model and cloud providers | Signing the EU GPAI Code of Practice. Early signatories included Amazon, Anthropic, Google, IBM, Microsoft, Mistral AI, OpenAI and Aleph Alpha. Meta declined. | [Euronews](https://www.euronews.com/2025/08/01/some-26-tech-companies-sign-up-to-eu-commissions-ai-code), [European Commission](https://digital-strategy.ec.europa.eu/en/policies/gpai-code-practice) |
| Cloud providers | Certifying AI services to ISO/IEC 42001. AWS was first among the major clouds in November 2024, audited by Schellman. It has since passed surveillance audits. | [AWS](https://aws.amazon.com/blogs/machine-learning/aws-achieves-iso-iec-420012023-artificial-intelligence-management-system-accredited-certification) |
| Consultancies and service firms | Certifying their own AI management systems so clients can rely on them. BCG certified in January 2026. BSI issued its 50th ISO/IEC 42001 certificate in October 2026, up from 11 in all of 2025. | [BCG](https://www.bcg.com/news/27january2026-bcg-certified-international-standard-ai-management-systems), [BSI](https://www.bsigroup.com/en-GB/insights-and-media/media-centre/press-releases/2026/november/bsi-awards-its-50th-iso-iec-42001-certificate/) |
| Healthcare and SaaS | Adding the HITRUST AI Security certification, with up to 44 AI-specific controls on top of an existing HITRUST assessment. | [HITRUST](https://hitrustalliance.net/ai-security) |
| UK financial firms | Testing AI in live markets with the FCA through AI Live Testing. | [FCA](https://www.fca.org.uk/firms/ai-lab) |
| Frontier developers in California | Publishing safety frameworks and transparency reports to meet SB 53. | [GC AI](https://gc.ai/blog/state-ai-laws) |
| Banks generally | Extending model risk management to AI, building AI inventories and putting cloud AI providers into DORA registers. In the US they need separate controls because SR 26-2 leaves generative and agentic AI out of scope. | [PwC](https://www.pwc.com/us/en/industries/financial-services/library/our-take/model-risk-guidance-private-fund-reporting-apr-24-2026.html) |

In my experience the firms doing this well share one habit. They map each control once to many frameworks, then collect evidence automatically: logs, approvals, test results and certificates. The firms struggling are writing a separate policy for every new regulation.

## Who checks the compliance reports

It helps to know who will actually read your evidence.

- **Regulators and supervisors** read it in inspections, thematic reviews and after incidents. In the EU that means the AI Office, national market surveillance authorities and, for DORA, your national supervisor or the ECB.
- **Notified bodies** will assess some high-risk AI systems under the AI Act before they reach the market.
- **Accredited certification bodies** such as BSI, Schellman and SGS certify ISO/IEC 42001. In the UK they are accredited by UKAS. In the US, ANAB accredits them.
- **External auditors and assessors** cover SOC 2 reports, HITRUST assessments and DORA reviews. The Big Four do much of this work.
- **Internal audit** is the third line. In most banks I know, AI has now been added to the audit plan.
- **Government AI institutes**, such as the UK AI Security Institute, test frontier models, often before release.

## My view

After mapping all of this, I take five things away.

1. **The dates move but the direction does not.** The EU delayed its high-risk rules. It did not cancel them. Use the extra time to build the evidence.
2. **DORA is already an AI regulation for finance.** It does not say AI, but it covers every agent, model and cloud AI service a bank uses.
3. **ISO/IEC 42001 is becoming the common currency.** It is the one certificate that most regulators, clients and auditors recognise.
4. **Agentic AI is ahead of the rulebooks.** Singapore, the FSB, OSFI and OWASP are leading. Most laws still assume AI answers questions rather than takes actions.
5. **Identity is the control that ties it together.** Least privilege, JIT access and an audit trail per agent satisfy more requirements across more jurisdictions than any other single control.

## What I would do on Monday

1. **Build one AI inventory** that includes agents, the models behind them and their providers. Add an owner and a risk tier to each entry.
2. **Pick one control framework as your spine.** ISO/IEC 42001 plus the NIST AI RMF works well. Map every regulation to it rather than the other way round.
3. **Give every agent its own identity**, with no standing privilege and JIT access through PAM.
4. **Wire AI into your incident process** with the DORA and local reporting clocks built in.
5. **Ask every AI vendor for the same pack**: ISO/IEC 42001 certificate, GPAI or Code of Practice status, DORA contract terms and their incident contacts.

## Final thoughts

When I started this map I expected to find a mess. I found something closer to a pattern. The words differ from Brussels to Singapore to Sacramento, but they all want the same proof: you know what AI you run, you know what it can touch, a human is accountable and you can show the logs.

If you have that, each new regulation becomes a mapping exercise rather than a new project. If you do not, no amount of policy writing will save you at your next inspection.

If you want to see how these controls work step by step, try my [interactive simulation of a prompt's journey to an AI data centre](/blog/ai-data-journey-simulation/). For the PAM side, see [how the Gartner PAM vendors secure AI agents](/blog/pam-vendors-ai-agent-security-compared/).

## References

| # | Source | Used for |
|---|---|---|
| 1 | European Commission, [AI Act Digital Omnibus: high-risk deadlines postponed](https://transition-pathways.europa.eu/adv-man/legislation/ai-act-digital-omnibus-high-risk-deadlines-postponed-machinery-carved-out) | New high-risk dates |
| 2 | AI Act Service Desk, [Commission enforcement powers for advanced models](https://ai-act-service-desk.ec.europa.eu/en/ai-act/faq/commissions-enforcement-powers-related-ai-act-obligations-providers-most-advanced-models) | GPAI enforcement and fines |
| 3 | European Commission, [General-Purpose AI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/gpai-code-practice) | Code of Practice and signatories |
| 4 | Euronews, [Some 26 tech companies sign up to the AI code](https://www.euronews.com/2025/08/01/some-26-tech-companies-sign-up-to-eu-commissions-ai-code) | Early signatories |
| 5 | EUR-Lex, [Regulation (EU) 2022/2554 (DORA)](https://eur-lex.europa.eu/eli/reg/2022/2554/oj) | DORA requirements |
| 6 | EBA, [19 ICT third-party providers designated as critical](https://eba.europa.eu/publications-and-media/press-releases/eba-eiopa-and-esma-designate-19-ict-third-party-providers-critical-based-their-2026-dora-designation) | DORA critical providers |
| 7 | UK Government, [AI Cyber Security Code of Practice](https://www.gov.uk/government/publications/ai-cyber-security-code-of-practice) | UK code |
| 8 | NCSC, [New ETSI standard protects AI systems](https://www.ncsc.gov.uk/blog-post/new-etsi-standard-protects-ai-systems-from-evolving-cyber-threats) | ETSI EN 304 223 |
| 9 | UK Government, [Mapping global AI security standards, regulations and guidance](https://www.gov.uk/government/publications/mapping-global-ai-security-standards-regulations-and-guidance) | Cross-framework mapping |
| 10 | FCA, [AI Lab and AI Live Testing](https://www.fca.org.uk/firms/ai-lab) | FCA approach |
| 11 | Baker McKenzie, [FCA reinforces supervisory expectations for frontier AI](https://www.bakermckenzie.com/en/insight/publications/2026/05/united-kingdom-fca-reinforces-supervisory-expectations-for-frontier-ai) | UK joint statement |
| 12 | NIST, [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | NIST AI RMF |
| 13 | NIST, [IR 8596 Cyber AI Profile (draft)](https://csrc.nist.gov/pubs/ir/8596/iprd) | NIST Cyber AI Profile |
| 14 | PwC, [Model risk guidance (SR 26-2)](https://www.pwc.com/us/en/industries/financial-services/library/our-take/model-risk-guidance-private-fund-reporting-apr-24-2026.html) | US model risk |
| 15 | Grant Thornton, [Treasury guidance brings urgency to AI governance](https://www.grantthornton.com/insights/articles/banking/2026/treasury-guidance-brings-urgency-to-ai-governance) | US Treasury framework |
| 16 | NYDFS, [Cybersecurity risks arising from AI](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20241016-cyber-risks-ai-and-strategies-combat-related-risks) | NYDFS guidance |
| 17 | GC AI, [State AI laws in 2026](https://gc.ai/blog/state-ai-laws) | SB 53, Colorado and preemption |
| 18 | McCarthy Tétrault, [OSFI bulletin on generative and agentic AI](https://www.mccarthy.ca/en/insights/blogs/techlex/managing-the-ai-risks-in-the-financial-sector-osfi-s-bulletin-on-generative-and-agentic-artificial-intelligence) | Canada |
| 19 | MDDI, [Model AI Governance Framework for Agentic AI](https://www.mddi.gov.sg/newsroom/singapore-launches-new-model-ai-governance-framework-for-agentic-ai--/) | Singapore agentic framework |
| 20 | Baker McKenzie, [IMDA updates agentic AI framework](https://www.bakermckenzie.com/en/insight/publications/2026/06/singapore-imda-updates-model-ai-governance-framework-for-agentic-ai) | May 2026 update |
| 21 | MAS, [Guidelines on AI Risk Management](https://www.mas.gov.sg/-/media/mas-media-library/regulation/guidelines/bd/guidelines-on-artificial-intelligence-risk-management-for-financial-institutions/guidelines-on-artificial-intelligence-risk-management.pdf) | MAS guidelines |
| 22 | IAPP, [South Korea's AI Basic Act](https://iapp.org/news/a/south-korea-s-ai-basic-act-puts-another-ai-governance-regulation-on-the-map) | South Korea |
| 23 | Bird & Bird, [China's AI content labelling rules](https://www.twobirds.com/en/insights/2025/new-ai-content-labelling-rules-in-china-what-are-they-and-how-do-they-compare-to-the-eu-ai-act) | China |
| 24 | FPF, [EU, Korea and Japan comparison](https://fpf.org/wp-content/uploads/2025/07/Comparative-table_-EU-AI-Act-South-Korea-AI-Framework-Act-Japan-AI-Promotion-Act.pdf) | Japan |
| 25 | DLA Piper, [AI in India](https://intelligence.dlapiper.com/artificial-intelligence?c=IN) | India |
| 26 | Latham & Watkins, [AI regulation in APAC](https://www.lw.com/en/insights/2026/09/ai-regulation-in-apac-diverging-approaches-across-the-region) | Asia Pacific comparison |
| 27 | FSB, [Sound practices for the responsible adoption of AI](https://www.fsb.org/2026/10/fsb-finalises-sound-practices-for-the-responsible-adoption-of-artificial-intelligence/) | Global sound practices |
| 28 | OWASP, [Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/) | Agentic AI risks |
| 29 | AWS, [ISO/IEC 42001 certification](https://aws.amazon.com/blogs/machine-learning/aws-achieves-iso-iec-420012023-artificial-intelligence-management-system-accredited-certification) | Provider compliance |
| 30 | BSI, [50th ISO/IEC 42001 certificate](https://www.bsigroup.com/en-GB/insights-and-media/media-centre/press-releases/2026/november/bsi-awards-its-50th-iso-iec-42001-certificate/) | Certification growth |
| 31 | BCG, [ISO/IEC 42001 certification](https://www.bcg.com/news/27january2026-bcg-certified-international-standard-ai-management-systems) | Firm compliance |
| 32 | HITRUST, [AI Security Assessment and Certification](https://hitrustalliance.net/ai-security) | Sector certification |
