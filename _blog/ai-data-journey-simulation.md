---
layout: post
title: "Follow Your Prompt: An Interactive Simulation of Data on Its Way to an AI Data Centre"
date: 2026-12-19
topic: current
tags: [AI security, data classification, privileged access, AAISM, ISACA, DLP, AI agents, simulation]
summary: "Watch a prompt travel from a laptop to an AI data centre. See how it is classified, when data counts as privileged, how actions are allowed or restricted and where each ISACA AAISM domain applies. Includes five animated scenarios and a classifier you can try yourself."
---

After I wrote about [where your AI data goes](/blog/where-your-ai-data-goes/) and [what happens inside the AI data centre](/blog/inside-the-ai-data-centre/), one question kept coming back. People wanted to see it. What actually happens to my prompt, one step at a time? Who decides what is allowed? When does data stop being "sensitive" and become "privileged"?

So I built a simulation. It runs in your browser. Nothing you type in it is sent anywhere.

I have also mapped every step to the three domains of ISACA's new Advanced in AI Security Management (AAISM) certification. I have been studying the AAISM outline and it reads far better when you can see it working.

<div class="stats">
  <div class="stat" style="--c:var(--red)"><b>34.8%</b><span>of the data employees put into AI tools is sensitive</span></div>
  <div class="stat" style="--c:var(--amber)"><b>97%</b><span>of organisations with an AI breach lacked proper AI access controls</span></div>
  <div class="stat" style="--c:var(--cyan)"><b>30 days</b><span>a typical abuse monitoring log keeps your prompt</span></div>
  <div class="stat" style="--c:var(--violet)"><b>3</b><span>AAISM domains that cover every step of the journey</span></div>
</div>

## Run the simulation

Pick one of five scenarios and press Play. The coloured pill is your data. Watch three things as it moves: the label it gets, whether it counts as privileged and the decision made about it. The purple chips show which AAISM domain is doing the work at each stop.

<div id="aisim"><noscript><p>The simulation needs JavaScript. The sections below explain every step in plain text.</p></noscript></div>

<script src="/assets/ai-data-sim.js" defer></script>

This is a simplified model. Real providers arrange these stops in different ways and some run several of them in one service. The order of the decisions is what matters.

## The seven stops

1. **Endpoint.** The laptop or the AI agent's runtime. Identity is checked with SSO and MFA, the device is checked and a DLP agent reads the prompt before it leaves.
2. **AI gateway.** Your organisation's front door to AI. It allows only approved providers, encrypts traffic with TLS 1.3 and inspects prompts a second time.
3. **Classifier.** Gives the data a label. This can run in your gateway, in the provider's platform or in both.
4. **Policy engine.** Turns the label and the context into a decision. NIST calls this the policy decision point. The gateway and the model guardrails are the enforcement points ([NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final)).
5. **Model on GPUs.** Runs the prompt. Input guardrails look for injected instructions. Output guardrails look for leaks and harmful content.
6. **Logs and stores.** Abuse monitoring logs, the vector store used for retrieval and the training pipeline. Each one is a copy of your data with its own retention period.
7. **PAM and approver.** The vault for secrets and the human who approves privileged actions, just in time.

## How the data centre classifies data

Classification is not one clever model. It is several simple checks layered together.

- **Patterns.** Regular expressions and checksums catch card numbers, National Insurance numbers, email addresses and keys. Google's Sensitive Data Protection calls these built-in detectors infoTypes ([Google Cloud](https://cloud.google.com/sensitive-data-protection/docs/infotypes-reference)).
- **Machine learning.** Named entity recognition finds names, addresses and medical terms that patterns miss.
- **Inherited labels.** If a file already carries a sensitivity label in Microsoft Purview, the AI tool inherits it. Purview's data security posture management for AI shows which labelled data went into which AI app ([Microsoft](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview)).
- **Context.** Who is asking, from which device, through which app and to which model. The same sentence can be fine in one context and not in another.

Most organisations end up with five labels for AI. This is how I would set them.

| Label | Examples | Privileged? | What the AI policy does |
|---|---|---|---|
| Public | Press releases, general questions | No | Allow to any approved model |
| Internal | Roadmaps, supplier contracts, meeting notes | No | Allow to the company tenant only. No training |
| Confidential | Customer names, emails, phone numbers | No | Mask before the model sees it. Keep in region. No training |
| Restricted | Card numbers, health data, NI numbers | No | Block, unless a dedicated approved tenant exists |
| Privileged | Passwords, keys, tokens, admin commands | Yes | Secrets are blocked and rotated. Actions are held for a human |

Providers already offer the building blocks for the mask and block decisions. Amazon Bedrock Guardrails, for example, can either block a prompt that contains personal data or mask it with a placeholder ([AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-sensitive-filters.html)).

## Privileged or not privileged

This is the part I find people mix up most often. Sensitive and privileged are not the same thing.

My test is one question: **can this data or this action unlock access, change a system or get around a control?**

- A customer's email address is sensitive. If it leaks, it is a data breach and a GDPR problem. It cannot log in to anything. **Not privileged.**
- A health record is even more sensitive. UK GDPR treats it as special category data ([ICO](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/special-category-data/)). It still cannot change a system. **Not privileged, but restricted.**
- A database password is short and looks harmless. It can open every record in that database. **Privileged.**
- A command such as `DROP TABLE` holds no personal data at all. It can destroy a production system in a second. **Privileged action.**

That is why privileged data gets a different treatment. You do not mask a password and carry on. You block it, then you rotate it, because once it has been typed into a prompt you cannot prove where else it went.

## Allowing and restricting actions

Every stop in the simulation ends in one of four decisions.

| Decision | When | Example from the simulation |
|---|---|---|
| Allow | Public or internal data going to an approved model | The zero trust question |
| Mask | Personal data the task genuinely needs | The refund reply to a customer |
| Block | Secrets, restricted data, injected instructions | The leaked password and the poisoned contract |
| Hold | Privileged actions above the risk threshold | The AI agent's DROP TABLE |

For AI agents the rules come straight from PAM.

- **ZSP.** The agent holds no standing rights. In the simulation the ops agent cannot touch the database until someone approves a task.
- **JIT.** Rights are granted for one task and expire on their own. The DBA's approval came with a 15 minute credential.
- **JEP.** Only the rights that task needs. The DBA rejected the drop and approved a narrower move to cold storage.
- **Recording.** Every command is captured so the decision can be checked later.

The OWASP Top 10 for LLM applications lists the two failures these rules prevent: prompt injection (LLM01) and excessive agency (LLM06), where a model has more rights or tools than its task needs ([OWASP](https://genai.owasp.org/llm-top-10/)). The poisoned contract scenario shows both. The instruction came from data, not from the user. It failed only because the model had no right to send email.

## Try the classifier yourself

Type any made-up prompt or press one of the examples. The rules are simple patterns, much like the first layer of a real DLP engine. Please do not paste real secrets or personal data, even though nothing leaves your browser.

<div id="aiclass"><noscript><p>The classifier needs JavaScript.</p></noscript></div>

Try writing a prompt with both an email address and a password. You will see that the strictest label wins. That is how real policy engines resolve conflicts too.

## Where the AAISM domains fit

ISACA's AAISM exam has three domains ([ISACA](https://www.isaca.org/credentialing/aaism/aaism-exam-content-outline)).

<figure class="chart">
  <p class="ct">AAISM exam domain weights</p>
  <p class="cs">Share of the 90 exam questions in each domain</p>
  <svg viewBox="0 0 520 150" role="img" aria-label="Bar chart. Domain 1, AI Governance and Program Management, 31 percent. Domain 2, AI Risk Management, 31 percent. Domain 3, AI Technologies and Controls, 38 percent.">
    <text x="0" y="28" style="font-size:12px">D1 Governance</text><rect class="bar grow" x="150" y="14" width="248" height="20" rx="3"/><text class="v" x="406" y="29" style="font-size:12px">31%</text>
    <text x="0" y="74" style="font-size:12px">D2 Risk</text><rect class="bar bar2 grow" x="150" y="60" width="248" height="20" rx="3"/><text class="v" x="406" y="75" style="font-size:12px">31%</text>
    <text x="0" y="120" style="font-size:12px">D3 Tech and controls</text><rect class="bar bar3 grow" x="150" y="106" width="304" height="20" rx="3"/><text class="v" x="462" y="121" style="font-size:12px">38%</text>
  </svg>
  <figcaption>Source: ISACA, AAISM Exam Content Outline. ISACA says the outline will be updated from 18 May 2027.</figcaption>
</figure>

**Domain 1: AI Governance and Program Management (31%).** The rules of the road. Who may use which AI, which data may go where, how long it is kept and what happens when something goes wrong. In the simulation this is the classification scheme, the retention period, the coaching message and the incident raised for the poisoned file.

**Domain 2: AI Risk Management (31%).** Deciding how much risk is acceptable and checking the suppliers. In the simulation this is the risk threshold that held the agent's command, the check that the provider has a data processing agreement and a UK region and the review of the supplier who sent the poisoned contract.

**Domain 3: AI Technologies and Controls (38%).** The controls that actually run. DLP, the gateway, masking, guardrails, PAM, monitoring. In the simulation this is almost every animation you watched.

| Stop | Main AAISM domain | Task area in the ISACA outline |
|---|---|---|
| Endpoint | D3 | Security controls and monitoring |
| AI gateway | D2 and D3 | AI vendor and supply chain management. AI security architecture and design |
| Classifier | D1 and D3 | AI asset and data life cycle management. Data management controls |
| Policy engine | D1 and D2 | AI-related strategies, policies and procedures. AI risk assessment, thresholds and treatment |
| Model | D3 | Privacy, ethical, trust and safety controls |
| Logs and stores | D1 | AI asset and data life cycle management. Business continuity and incident response |
| PAM and approver | D3 and D1 | Security controls and monitoring. Risk-based human oversight |

The lesson I took from this mapping is simple. Domain 3 has the most weight, but none of its controls work without Domain 1 deciding the labels and Domain 2 deciding the thresholds. A DLP agent with no classification scheme behind it is just a very expensive pop-up.

## What I would do on Monday

1. **Agree five labels for AI** and write down what each one may do. Keep it to one page.
2. **Put an AI gateway in front of every approved tool** and block the rest. You cannot classify what you cannot see.
3. **Run secret detection on prompts** and connect it to your vault, so a leaked password is rotated automatically.
4. **Give every AI agent its own identity with ZSP.** Route its privileged actions through PAM with JIT approval.
5. **Treat retrieved documents as untrusted input.** Limit the tools a model may call, whatever the documents say.

## Final thoughts

Building this changed how I explain AI security. On a slide, classification, privilege and governance look like three separate topics. In the simulation they are one journey. The label decides the policy. The policy decides the action. The privileged actions go to a human.

If you are studying for AAISM, run each scenario and try to name the domain before the chips light up. If you are designing an AI platform, check that every stop in the simulation exists in yours and that someone owns it.

## References

| # | Source | Used for |
|---|---|---|
| 1 | ISACA, [AAISM Exam Content Outline](https://www.isaca.org/credentialing/aaism/aaism-exam-content-outline) | Domains, weights and task areas |
| 2 | NIST, [SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) | Policy decision and enforcement points |
| 3 | NIST, [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | AI risk thresholds and treatment |
| 4 | OWASP, [Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | Prompt injection and excessive agency |
| 5 | Google Cloud, [Sensitive Data Protection infoTypes](https://cloud.google.com/sensitive-data-protection/docs/infotypes-reference) | Pattern based classification |
| 6 | Microsoft, [Purview data security for AI](https://learn.microsoft.com/en-us/purview/ai-microsoft-purview) | Inherited sensitivity labels |
| 7 | AWS, [Bedrock Guardrails sensitive information filters](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-sensitive-filters.html) | Masking and blocking personal data |
| 8 | ICO, [Special category data](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/special-category-data/) | Health data under UK GDPR |
| 9 | OpenAI, [Your data (API)](https://developers.openai.com/api/docs/guides/your-data) | 30 day abuse monitoring retention |
| 10 | Microsoft, [Azure OpenAI data privacy](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy) | Retention and no training by default |
| 11 | Cyberhaven, [Sensitive data flowing into AI tools](https://www.cyberhaven.com/blog/sensitive-data-flowing-into-ai-tools) | Share of sensitive data in AI tools |
| 12 | IBM, [Cost of a Data Breach Report 2025](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls) | AI access control gaps |
| 13 | ISO, [ISO/IEC 42001 AI management systems](https://www.iso.org/standard/81230.html) | Governance framework behind Domain 1 |
