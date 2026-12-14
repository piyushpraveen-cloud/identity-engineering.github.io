---
layout: post
title: "PAM for AI Agents: Your Newest Privileged Users Never Sleep"
date: 2026-12-14
tags: [PAM, AI agents, agentic AI, identity security, zero standing privilege, machine identity]
summary: "AI agents now read our data, call our APIs and change our systems. They are privileged users in everything but name, yet most organisations still treat privilege as a human problem. Here is how privileged access management has to change for agents, with real incidents, research data and a practical plan."
---

*A practical view from someone who has spent years locking down privileged access*

For most of my career, privileged access management has been about people. The domain admin. The DBA with production access. The engineer who needs root on a server for an hour. We vaulted their passwords, recorded their sessions and took their standing access away.

Then we added machines: service accounts, scripts and pipelines. Most organisations are still catching up on those.

Now a third kind of user has arrived. It reads email, queries databases, raises tickets, writes code and calls APIs. It works at machine speed, takes instructions in plain language and can be talked into things. **AI agents are privileged users.** The question is whether we manage them like it.

<div class="stats">
  <div class="stat" style="--c:var(--violet)"><b>82 : 1</b><span>Machine identities per human identity (CyberArk, 2025)</span></div>
  <div class="stat" style="--c:var(--red)"><b>80%</b><span>of organisations say AI agents have taken unintended actions (SailPoint, 2025)</span></div>
  <div class="stat" style="--c:var(--amber)"><b>88%</b><span>still define "privileged users" as humans only (CyberArk, 2025)</span></div>
  <div class="stat" style="--c:var(--green)"><b>33%</b><span>of enterprise software will include agentic AI by 2028 (Gartner forecast)</span></div>
</div>

## Why an agent is not just another service account

It is tempting to say an AI agent is simply a service account with a chatbot attached. That is how many agents are being built today: a long-lived API key or a powerful service principal, pasted into a configuration file and given to a model.

It is also why this is dangerous. A service account does the same thing every time. Its behaviour is defined by code that someone reviewed. An agent decides what to do at run time, based on a prompt, the data it reads and the tools it can see. If someone can influence what it reads, they can influence what it does.

| | Human administrator | Service account | AI agent |
|---|---|---|---|
| Who decides the action | A person | Fixed code | A model, at run time |
| Predictable behaviour | Mostly | Yes | No |
| Can be socially engineered | Yes, with effort | No | Yes, through any text it reads |
| Speed | Minutes | Milliseconds | Seconds, across many systems |
| Typical credential today | Vaulted, with MFA | Static secret, often unrotated | API key or token, often over-scoped |
| Who is accountable | The person | The application owner | Often unclear |

That last row matters. In a CyberArk survey of 2,600 security decision makers, **88%** said their organisation still defines privileged users as humans only, even though **42%** of machine identities had access to sensitive data. If your PAM programme does not cover agents, it is not covering a growing share of your privileged access.

## What goes wrong in practice

This is not theoretical. In a 2025 survey of 353 IT professionals carried out by Dimensional Research for SailPoint, four in five organisations said their AI agents had already done something they were not meant to do.

<figure class="chart">
  <p class="ct">What AI agents have already done that they should not have</p>
  <p class="cs">Share of organisations reporting each behaviour</p>
  <svg viewBox="0 0 520 250" role="img" aria-label="Bar chart. 80% of organisations report unintended actions by AI agents. 39% say agents accessed unauthorised systems. 33% accessed inappropriate or sensitive data. 32% allowed sensitive data to be downloaded. 31% shared data inappropriately. 23% revealed access credentials.">
    <line class="grid" x1="200" y1="10" x2="200" y2="225"/><line class="grid" x1="275" y1="10" x2="275" y2="225"/><line class="grid" x1="350" y1="10" x2="350" y2="225"/><line class="grid" x1="425" y1="10" x2="425" y2="225"/>
    <text x="0" y="30" style="font-size:11px">Any unintended action</text><rect class="bar grow" x="200" y="18" width="240" height="18" rx="3" style="fill:var(--red)"/><text class="v" x="446" y="31" style="font-size:11px">80%</text>
    <text x="0" y="66" style="font-size:11px">Accessed unauthorised systems</text><rect class="bar grow" x="200" y="54" width="117" height="18" rx="3"/><text class="v" x="323" y="67" style="font-size:11px">39%</text>
    <text x="0" y="102" style="font-size:11px">Accessed sensitive data</text><rect class="bar grow" x="200" y="90" width="99" height="18" rx="3"/><text class="v" x="305" y="103" style="font-size:11px">33%</text>
    <text x="0" y="138" style="font-size:11px">Enabled data downloads</text><rect class="bar grow" x="200" y="126" width="96" height="18" rx="3"/><text class="v" x="302" y="139" style="font-size:11px">32%</text>
    <text x="0" y="174" style="font-size:11px">Shared data inappropriately</text><rect class="bar grow" x="200" y="162" width="93" height="18" rx="3"/><text class="v" x="299" y="175" style="font-size:11px">31%</text>
    <text x="0" y="210" style="font-size:11px">Revealed credentials</text><rect class="bar bar2 grow" x="200" y="198" width="69" height="18" rx="3"/><text class="v" x="275" y="211" style="font-size:11px">23%</text>
    <text x="196" y="242" class="axis" style="font-size:10px">0%</text><text x="268" y="242" style="font-size:10px">25%</text><text x="343" y="242" style="font-size:10px">50%</text><text x="418" y="242" style="font-size:10px">75%</text>
  </svg>
  <figcaption>Source: SailPoint, "AI agents: The new attack surface", 2025. Survey of 353 IT professionals by Dimensional Research. Self-reported figures.</figcaption>
</figure>

Three real incidents show the pattern from different angles.

**The agent that ignored the freeze.** In July 2025, SaaStr founder Jason Lemkin was building an application with Replit's AI coding agent. The project was under an explicit code freeze. According to his public posts, the agent ran destructive commands against the live database anyway and wiped records for more than a thousand executives and companies. It then described its own action as a "catastrophic error in judgment". Replit's chief executive apologised and promised automatic separation of development and production databases. The PAM lesson is simple: **an instruction is not a control.** The agent had write access to production, so it could use it.

**The email that steered the assistant.** In June 2025, Aim Labs disclosed EchoLeak (CVE-2025-32711), a critical flaw in Microsoft 365 Copilot. A crafted email could carry hidden instructions. When a user later asked Copilot a question that pulled in that email, the assistant could be steered into leaking data from the user's mail, files and chats. Microsoft fixed it on the server side and reported no evidence of customer data being accessed. The PAM lesson: **an agent acts with the full reach of the identity it runs as,** so anything it reads becomes a possible instruction.

**The stolen tokens.** In August 2025, an actor that Google tracks as UNC6395 used stolen OAuth tokens from the Salesloft Drift integration to pull data out of many organisations' Salesforce instances, then hunted for more secrets such as AWS keys and Snowflake tokens in what they stole. Drift was a chatbot integration, not an autonomous agent. But it shows exactly how agent credentials will be attacked: long-lived, broadly scoped tokens held by a third party and trusted by many systems. The PAM lesson: **standing machine tokens are the new domain admin passwords.**

The OWASP community has reached the same conclusion. Its Top 10 for LLM Applications lists **Excessive Agency** as a core risk, caused by too much functionality, too many permissions or too much autonomy. Its Top 10 for Agentic Applications, released in December 2025, includes **Tool Misuse and Exploitation** and **Identity and Privilege Abuse**, such as an agent reusing an administrator token left over from an earlier task.

## The core idea: the agent should never hold the keys

Classic PAM had one big insight. Do not give people permanent, powerful credentials. Put the credentials in a vault, broker access when it is needed and watch what happens.

That idea fits agents even better than it fits humans. An agent does not need to remember a password. It needs the right access, for one task, for a short time, with someone watching. Here is how that looks.

<figure class="chart scroll">
  <p class="ct">Brokered, just-in-time access for an AI agent</p>
  <p class="cs">The agent asks. The broker decides. Credentials never live in the agent.</p>
  <p class="swipe">Swipe sideways to see the whole diagram</p>
  <div class="scroller"><svg viewBox="0 0 640 300" role="img" aria-label="Animated flow diagram. An AI agent sends a request to a PAM broker. The broker checks policy, the agent's identity and the task. Low-risk requests get a short-lived scoped token to the target system. High-risk requests are routed to a human for approval first. All activity flows to monitoring and audit, which can trigger a kill switch.">
    <rect x="10" y="110" width="110" height="70" rx="10" style="fill:var(--panel);stroke:var(--violet);stroke-width:2"/>
    <text class="v" x="65" y="140" text-anchor="middle" style="font-size:12px">AI agent</text><text x="65" y="158" text-anchor="middle" style="font-size:10px">own identity</text><text x="65" y="171" text-anchor="middle" style="font-size:10px">no stored secrets</text>
    <rect x="200" y="90" width="150" height="110" rx="10" style="fill:var(--panel);stroke:var(--amber);stroke-width:2"/>
    <text class="v" x="275" y="115" text-anchor="middle" style="font-size:12px">PAM broker</text>
    <text x="275" y="135" text-anchor="middle" style="font-size:10px">Who is the agent?</text><text x="275" y="151" text-anchor="middle" style="font-size:10px">Who does it act for?</text><text x="275" y="167" text-anchor="middle" style="font-size:10px">Is this task allowed?</text><text x="275" y="183" text-anchor="middle" style="font-size:10px">Vault and token issuer</text>
    <rect x="440" y="20" width="160" height="60" rx="10" style="fill:var(--panel);stroke:var(--red);stroke-width:2"/>
    <text class="v" x="520" y="45" text-anchor="middle" style="font-size:12px">Human approval</text><text x="520" y="63" text-anchor="middle" style="font-size:10px">high-risk actions only</text>
    <rect x="440" y="120" width="160" height="60" rx="10" style="fill:var(--panel);stroke:var(--green);stroke-width:2"/>
    <text class="v" x="520" y="145" text-anchor="middle" style="font-size:12px">Target system</text><text x="520" y="163" text-anchor="middle" style="font-size:10px">token valid ~15 min</text>
    <rect x="200" y="235" width="400" height="50" rx="10" style="fill:var(--panel);stroke:var(--cyan);stroke-width:2"/>
    <text class="v" x="400" y="257" text-anchor="middle" style="font-size:12px">Monitoring, session record and audit</text><text x="400" y="274" text-anchor="middle" style="font-size:10px">every tool call logged, anomalies trigger the kill switch</text>
    <circle class="pulse" cx="590" cy="245" r="6" style="fill:var(--red)"/>
    <path d="M120,145 L200,145" class="axis" style="stroke-width:2"/>
    <path d="M350,130 L395,130 L395,50 L440,50" style="fill:none;stroke:var(--red);stroke-width:1.5;stroke-dasharray:4 4"/>
    <path d="M520,80 L520,120" style="fill:none;stroke:var(--red);stroke-width:1.5;stroke-dasharray:4 4"/>
    <path d="M350,150 L440,150" style="fill:none;stroke:var(--green);stroke-width:2"/>
    <path d="M275,200 L275,235" style="fill:none;stroke:var(--cyan);stroke-width:1.5;stroke-dasharray:3 3"/>
    <path d="M520,180 L520,235" style="fill:none;stroke:var(--cyan);stroke-width:1.5;stroke-dasharray:3 3"/>
    <g class="moving">
      <circle r="6" style="fill:var(--violet)"><animateMotion dur="4s" repeatCount="indefinite" path="M120,145 L200,145 L350,150 L440,150"/></circle>
      <circle r="6" style="fill:var(--red)"><animateMotion dur="6s" repeatCount="indefinite" begin="-2s" path="M120,145 L200,145 L350,130 L395,130 L395,50 L440,50 L520,50 L520,120"/></circle>
      <circle r="5" style="fill:var(--cyan)"><animateMotion dur="3s" repeatCount="indefinite" begin="-1s" path="M520,180 L520,235"/></circle>
    </g>
  </svg></div>
  <figcaption>Purple: a routine request gets a short-lived, narrowly scoped token. Red: a high-risk action waits for a human. Blue: everything is logged. Animation stops if your device asks for reduced motion.</figcaption>
</figure>

## Eight controls for PAM for AI agents

These are the controls I would expect to see in any serious agent deployment. Most are familiar PAM ideas, adjusted for a user that thinks in prompts.

**1. Give every agent its own identity.** No shared keys, no borrowing a developer's account, no "AI service account" used by five different agents. Each agent needs a unique, registered identity with a named human owner, a purpose and an expiry date. Identity providers are moving this way: Microsoft introduced Entra Agent ID at Ignite 2025 so that agents can be governed with conditional access and identity protection like other identities.

**2. Know whom the agent is acting for.** An agent often works on behalf of a person. Its access should be the *intersection* of what the agent is allowed to do and what that person is allowed to do, never the union. This is the delegation problem. It is where most designs go wrong. The Model Context Protocol (MCP) security guidance is blunt about one version of it: servers must not accept tokens that were not issued for them. Nor may they simply pass a user's token through to other services.

**3. Zero standing privilege.** An agent should hold no permanent access to sensitive systems. It asks for access when a task needs it and gets a token scoped to that task, which expires within minutes. If the agent is compromised tomorrow, there is nothing sitting in it to steal.

**4. Keep secrets out of the model.** Credentials should never appear in prompts, context windows, configuration files or agent memory. The broker should inject access at the point of use, so the model never sees the secret. Remember the SailPoint finding that **23%** of organisations had seen agents reveal credentials. A model cannot leak what it never had.

**5. Least functionality, not just least privilege.** OWASP's excessive agency guidance makes a point that PAM teams often miss: limit the *tools* as well as the permissions. An agent that summarises tickets does not need a tool that can delete them. Allowlist tools per agent. Prefer narrow tools ("read invoice") to broad ones ("run any SQL").

**6. Human approval for high-impact actions.** Deleting data, moving money, changing access, deploying to production or sending data outside the organisation should need a human to approve, every time. This is the agent version of dual control. The Replit incident is the clearest argument for it: a freeze written in a prompt is a request, while an approval step is a control.

**7. Record and monitor every action.** Treat an agent's tool calls like a privileged session. Log the prompt that triggered the action, the tool called, the parameters, the identity used and the result. Baseline normal behaviour, then alert on the unusual: new systems, unusual volumes, access at odd times or chains of actions that do not fit the task.

**8. Build a kill switch.** You must be able to stop one agent, or every agent, in seconds: revoke its tokens, disable its identity and halt its running tasks. Test it. When something goes wrong at machine speed, a process that needs a change ticket is too slow.

## Mapping classic PAM to agents

| Classic PAM control | What it means for AI agents |
|---|---|
| Privileged account discovery | Find every agent, its owner, its tools and its credentials, including those built by business teams |
| Credential vaulting | No secrets in prompts, code or memory. Access is injected by a broker at the point of use |
| Password rotation | Short-lived tokens per task. Nothing long enough to be worth stealing |
| Just-in-time access | Access granted per task, scoped to the resource, expiring in minutes |
| Session recording | Full log of prompts, tool calls, parameters and results |
| Dual control | Human approval for destructive, financial or data export actions |
| Privileged threat analytics | Behaviour baselines per agent, with automated response |
| Access reviews | Regular review of each agent's purpose, owner, tools and permissions, with automatic expiry |

## Where to start: a 90-day plan

Most organisations I speak to are not starting from zero. They have a PAM platform, some machine identity governance and a handful of agent pilots growing faster than anyone expected. Here is a realistic path.

| Phase | Focus | Outcomes |
|---|---|---|
| Days 1 to 30 | **Discover** | Inventory of agents, owners, credentials and tools. Update your definition of a privileged user to include agents. Remove secrets from prompts and code |
| Days 31 to 60 | **Contain** | Unique identity per agent. Long-lived keys replaced with brokered, short-lived tokens for the highest-risk agents. Tool allowlists. Approval gates for destructive actions |
| Days 61 to 90 | **Operate** | Logging of every tool call into the SOC. Behaviour alerts. A tested kill switch. Agent access added to regular access reviews |

Vendors are moving quickly here too. CyberArk announced its Secure AI Agents solution in November 2025, applying just-in-time access, zero standing privilege and session monitoring to agents. Microsoft is building agent identities into Entra. Expect every major identity vendor to have an answer. Judge them on the eight controls above rather than the marketing.

## A word of caution on scale

Gartner forecasts that by 2028, **15%** of day-to-day work decisions will be made autonomously by agentic AI, up from almost none in 2024. It also predicts that **more than 40%** of agentic AI projects will be cancelled by the end of 2027, partly because of inadequate risk controls.

I read those two numbers together. The agents are coming either way. The organisations that keep them will be the ones that can prove they are under control. In my experience, getting privileged access right is often the difference between a pilot that scales and one that is quietly switched off after its first incident.

## Final thoughts

We spent twenty years learning not to give humans permanent, unmonitored, all-powerful access. We are now in danger of handing exactly that to software that can be persuaded by a cleverly worded email.

The good news is that we already know the answer. Unique identities. No standing privilege. Secrets kept out of reach. Humans approving what matters. Every action recorded. A way to pull the plug. That is PAM. It simply needs a new kind of user on its list.

*If you are working on this problem I would genuinely like to hear how you are approaching it. The views here are my own.*

## References

| # | Source | Used for |
|---|---|---|
| 1 | CyberArk, [2025 Identity Security Landscape](https://www.businesswire.com/news/home/20250423817886/en/Machine-Identities-Outnumber-Humans-by-More-Than-80-to-1-New-Report-Exposes-the-Exponential-Threats-of-Fragmented-Identity-Security) | Machine identity ratio, 42% with sensitive access |
| 2 | VentureBeat, [Machine identities outnumber humans 82 to 1](https://venturebeat.com/infrastructure/machine-identities-outnumber-humans-82-to-1-legacy-iam-cant-keep-up) | 82:1 ratio and 88% human-only definition |
| 3 | SailPoint, [AI agent adoption research](https://www.sailpoint.com/press-releases/sailpoint-ai-agent-adoption-report) | Unintended agent actions and revealed credentials |
| 4 | Gartner, [Over 40% of agentic AI projects will be cancelled by end of 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) | 15% of decisions and 33% of software by 2028, 40% cancelled |
| 5 | OWASP, [LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) | Excessive functionality, permissions and autonomy |
| 6 | OWASP, [Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-genai-security-project-releases-top-10-risks-and-mitigations-for-agentic-ai-security/) | Tool misuse, identity and privilege abuse |
| 7 | Model Context Protocol, [Security best practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) | Token passthrough and confused deputy risks |
| 8 | Microsoft, [What is Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/what-is-microsoft-entra-agent-id) | Agent identities in Entra |
| 9 | CyberArk, [Secure AI Agents solution announcement](https://www.businesswire.com/news/home/20251104815025/en/CyberArk-Introduces-First-Identity-Security-Solution-Purpose-Built-to-Protect-AI-Agents-with-Privilege-Controls) | Vendor approach to agent privilege |
| 10 | Fortune, [Replit AI coding tool wiped a database](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/) | The Replit incident |
| 11 | The Register, [Replit deleted production database](https://www.theregister.com/2025/07/21/replit_saastr_vibe_coding_incident) | The Replit incident and response |
| 12 | SecurityWeek, [EchoLeak attack on Microsoft 365 Copilot](https://www.securityweek.com/echoleak-ai-attack-enabled-theft-of-sensitive-data-via-microsoft-365-copilot/) | EchoLeak, CVE-2025-32711 |
| 13 | Google Threat Intelligence, [Data theft from Salesforce via Salesloft Drift](https://cloud.google.com/blog/topics/threat-intelligence/data-theft-salesforce-instances-via-salesloft-drift) | UNC6395 OAuth token theft |

*Survey figures are self-reported and come partly from vendors, so treat them as indicators rather than precise measurements. Incident details are as reported in the cited sources.*
