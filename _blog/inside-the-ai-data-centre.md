---
layout: post
title: "Inside the AI Data Centre: How Your Data Travels, Where It Lives and How Safe It Really Is"
date: 2026-12-08
tags: [AI, data security, encryption, confidential computing, data classification, cyber security industry]
summary: "A detailed look at the journey of AI data from your device to the data centre, the storage tiers it passes through, how it is classified, the controls that protect it end to end and an honest view of how secure it really is. Plus what it all means for the security industry."
---

*A deep dive for security leaders, architects and anyone who has wondered what happens after they press enter*

Every day millions of people paste text, code and files into AI tools. Most have no idea where that data goes. Is it encrypted? Who can see it? How long does it stay? And when a provider says it is secure, how secure is that?

I want to answer those questions properly. This article follows a single prompt from your laptop to the data centre and back. It looks at every place your data is stored, how it is classified, the security controls wrapped around it and where those controls stop. It finishes with what this shift means for the security industry, which is being reshaped by it in real time.

<div class="stats">
  <div class="stat" style="--c:var(--cyan)"><b>TLS 1.2+</b><span>Encryption in transit used by major AI providers, with AES-256 at rest</span></div>
  <div class="stat" style="--c:var(--amber)"><b>5 min</b><span>Default lifetime of a cached prompt on some platforms, extendable to an hour or more</span></div>
  <div class="stat" style="--c:var(--red)"><b>8%</b><span>of organisations encrypt 80% or more of their sensitive cloud data</span></div>
  <div class="stat" style="--c:var(--green)"><b>$32bn</b><span>Google's purchase of Wiz, the largest security deal to date</span></div>
</div>

## Part 1. The journey from your device to the data centre

When you send a prompt, it passes through six distinct stages. Watch it travel:

<figure class="chart scroll">
  <p class="ct">The journey of a prompt</p>
  <p class="cs">From your device to the data centre, with the protection at each stage</p>
  <p class="swipe">Swipe sideways to see the whole diagram</p>
  <div class="scroller"><svg viewBox="0 0 520 210" role="img" aria-label="Animated diagram: data travels from your device through the provider edge and API gateway to the inference cluster, then to data stores and, only if permitted, to training. It is encrypted with TLS in transit and AES-256 at rest.">
    <text x="4" y="24" style="font-size:10px">YOUR DEVICE</text>
    <text x="91" y="24" style="font-size:10px">PROVIDER EDGE</text>
    <text x="265" y="24" style="font-size:10px">DATA CENTRE</text>
    <line class="grid" x1="91" y1="30" x2="252" y2="30"/><line class="grid" x1="265" y1="30" x2="513" y2="30"/>
    <line class="axis" x1="40" y1="100" x2="476" y2="100" style="stroke-dasharray:3 3"/>
    <g class="moving">
      <circle r="5" style="fill:var(--cyan)"><animateMotion dur="7s" repeatCount="indefinite" begin="0s" path="M40,100 H476"/></circle>
      <circle r="5" style="fill:var(--amber)"><animateMotion dur="7s" repeatCount="indefinite" begin="-2.33s" path="M40,100 H476"/></circle>
      <circle r="5" style="fill:var(--green)"><animateMotion dur="7s" repeatCount="indefinite" begin="-4.67s" path="M40,100 H476"/></circle>
    </g>
    <rect x="4" y="60" width="74" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar" x="4" y="60" width="74" height="4" rx="2"/>
    <text class="v" x="11" y="82" style="font-size:11px">1. Device</text><text x="11" y="100" style="font-size:9px">Browser, app</text><text x="11" y="114" style="font-size:9px">TLS starts</text>
    <rect x="91" y="60" width="74" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar" x="91" y="60" width="74" height="4" rx="2"/>
    <text class="v" x="98" y="82" style="font-size:11px">2. Edge</text><text x="98" y="100" style="font-size:9px">CDN and WAF</text><text x="98" y="114" style="font-size:9px">DDoS filter</text>
    <rect x="178" y="60" width="74" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar" x="178" y="60" width="74" height="4" rx="2"/>
    <text class="v" x="185" y="82" style="font-size:11px">3. Gateway</text><text x="185" y="100" style="font-size:9px">Auth, API key</text><text x="185" y="114" style="font-size:9px">Rate limits</text>
    <rect x="265" y="60" width="74" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar2" x="265" y="60" width="74" height="4" rx="2"/>
    <text class="v" x="272" y="82" style="font-size:11px">4. Inference</text><text x="272" y="100" style="font-size:9px">GPU memory</text><text x="272" y="114" style="font-size:9px">KV cache</text>
    <rect x="352" y="60" width="74" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar2" x="352" y="60" width="74" height="4" rx="2"/>
    <text class="v" x="359" y="82" style="font-size:11px">5. Stores</text><text x="359" y="100" style="font-size:9px">Logs, history</text><text x="359" y="114" style="font-size:9px">Backups</text>
    <rect x="439" y="60" width="74" height="80" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar3" x="439" y="60" width="74" height="4" rx="2"/>
    <text class="v" x="446" y="82" style="font-size:11px">6. Training</text><text x="446" y="100" style="font-size:9px">Only if</text><text x="446" y="114" style="font-size:9px">permitted</text>
    <circle class="pulse" cx="12" cy="168" r="5" style="fill:var(--cyan)"/><text x="22" y="172" style="font-size:10px">Encrypted in transit: TLS 1.2 or 1.3</text>
    <circle class="pulse" cx="300" cy="168" r="5" style="fill:var(--amber)"/><text x="310" y="172" style="font-size:10px">Encrypted at rest: AES-256</text>
    <text x="4" y="198" class="note" style="font-size:10px">Decrypted in memory while the model works on it</text>
  </svg></div>
  <figcaption>A typical path for a cloud AI service. Encryption standards from <a href="https://openai.com/business-data/">OpenAI's business data commitments</a>, which are representative of the major providers. Animation pauses if your device asks for reduced motion.</figcaption>
</figure>

Here is what happens at each stage and where it can go wrong.

| Stage | What happens | Main protection | Where it can fail |
|---|---|---|---|
| 1. Device | Your app or browser builds the request and opens an encrypted connection | TLS, certificate checks, device security | Malware, rogue browser extensions, shared or lost devices |
| 2. Edge | A global network receives the traffic close to you and filters attacks | Web application firewall, DDoS protection | Corporate proxies that break and inspect TLS |
| 3. Gateway | Your identity or API key is checked and usage is limited | Authentication, rate limiting, abuse checks | Stolen API keys and weak account security |
| 4. Inference | The model reads your prompt on GPUs and writes an answer | Tenant isolation, short lived memory, optional confidential computing | Data is in clear text in memory while being processed |
| 5. Stores | Logs, chat history and caches are written to disk | AES-256 encryption, access controls, retention limits | Misconfigured databases and over privileged staff access |
| 6. Training | Data may be used to improve models if terms allow | Opt outs, business terms that exclude training | Consumer settings left on by default |

The most important line is stage 4. **Data has to be decrypted to be processed.** Encryption protects data on the wire and on disk, but a model cannot read ciphertext. That moment in memory is where the hardest security problems live. It is also where the newest defences are aimed.

## Part 2. Where the data lives: storage tiers

Data centres store information in tiers, from very fast and short lived to slow and long lasting. AI services follow the same pattern. The tier decides how long your data exists and who could reach it.

<figure class="chart scroll">
  <p class="ct">How long AI data lives in each tier</p>
  <p class="cs">Typical retention on a logarithmic time scale</p>
  <p class="swipe">Swipe sideways to see the whole chart</p>
  <div class="scroller"><svg viewBox="0 0 520 260" role="img" aria-label="Animated bar chart on a log time scale: GPU memory and KV cache last seconds to a minute; prompt caches last minutes to an hour, sometimes a day; abuse monitoring logs up to 30 days; chat history until deleted, months to years; reviewed chats and training data up to several years.">
    <line class="grid" x1="150" y1="20" x2="150" y2="222"/><line class="grid" x1="228" y1="20" x2="228" y2="222"/><line class="grid" x1="306" y1="20" x2="306" y2="222"/><line class="grid" x1="367" y1="20" x2="367" y2="222"/><line class="grid" x1="431" y1="20" x2="431" y2="222"/><line class="grid" x1="479" y1="20" x2="479" y2="222"/>
    <text x="0" y="40" style="font-size:11px">HOT: GPU memory</text><rect class="bar grow" x="150" y="28" width="78" height="16" rx="3" style="fill:var(--red)"/>
    <text x="0" y="80" style="font-size:11px">WARM: prompt cache</text><rect class="bar bar2 grow" x="150" y="68" width="156" height="16" rx="3"/><rect class="bar2 grow" x="306" y="68" width="61" height="16" rx="3" style="fill:var(--amber);opacity:.35"/>
    <text x="0" y="120" style="font-size:11px">COOL: abuse logs</text><rect class="bar grow" x="150" y="108" width="281" height="16" rx="3"/>
    <text x="0" y="160" style="font-size:11px">COOL: chat history</text><rect class="bar grow" x="150" y="148" width="329" height="16" rx="3" style="opacity:.8"/>
    <text x="0" y="200" style="font-size:11px">COLD: review, training</text><rect class="bar bar3 grow" x="150" y="188" width="360" height="16" rx="3"/>
    <text x="150" y="240" text-anchor="middle" style="font-size:10px">1s</text><text x="228" y="240" text-anchor="middle" style="font-size:10px">1m</text><text x="306" y="240" text-anchor="middle" style="font-size:10px">1h</text><text x="367" y="240" text-anchor="middle" style="font-size:10px">1d</text><text x="431" y="240" text-anchor="middle" style="font-size:10px">1mo</text><text x="479" y="240" text-anchor="middle" style="font-size:10px">1y</text>
  </svg></div>
  <figcaption>Indicative ranges drawn from published provider terms: <a href="https://platform.claude.com/docs/en/build-with-claude/prompt-caching">Anthropic prompt caching</a> (5 minutes by default, 1 hour optional), <a href="https://learn.microsoft.com/azure/foundry/openai/how-to/prompt-caching">Azure OpenAI prompt caching</a> (up to 24 hours with extended retention), <a href="https://developers.openai.com/api/docs/guides/your-data">OpenAI API abuse logs</a> (up to 30 days) and <a href="https://support.google.com/gemini/answer/13594961?hl=en">Gemini reviewed chats</a> (up to three years). The faded bar shows extended cache options.</figcaption>
</figure>

| Tier | What is stored | Typical life | Who could reach it | Key risk |
|---|---|---|---|---|
| Hot | Your prompt and the model's working state (the KV cache) in GPU memory | Seconds to minutes | The inference host while the request runs | Memory exposure on a compromised host |
| Warm | Prompt caches that speed up repeated requests | Minutes to an hour, up to a day on some platforms | The provider's serving systems | Cached content outliving the request |
| Cool | Abuse monitoring logs, chat history, files and vector stores | Days to months, often until you delete | Provider operations, your own admins | Database misconfiguration and access creep |
| Cold | Backups, human review samples and training datasets | Months to years | Small specialist teams, training pipelines | Long exposure window, memorisation by models |

The rationale for tiering is cost and speed. Fast memory is expensive, so data moves to cheaper storage as it gets older. The security consequence is that **each tier extends the exposure window**. A prompt that lives only in GPU memory for two seconds is a very different risk from one that sits in a training dataset for three years.

## Part 3. How the data is classified

There are two classification systems at work. Both matter.

**Yours.** Most organisations use four levels, sometimes mapped to government schemes. In the UK, the [Government Security Classifications Policy](https://www.gov.uk/government/publications/government-security-classifications) uses three tiers: OFFICIAL, SECRET and TOP SECRET. Your classification should decide which AI service the data may enter.

**The provider's.** Providers effectively sort your data by product tier. A free consumer app, a business plan and a zero retention API can handle the same prompt in very different ways.

| Your classification | Example | Consumer AI app | Business or enterprise AI | Zero retention or private deployment |
|---|---|---|---|---|
| Public | Published marketing copy | Allowed | Allowed | Allowed |
| Internal | Meeting notes, process documents | Avoid | Allowed | Allowed |
| Confidential | Customer records, contracts, source code | Never | Allowed with data loss prevention and approved tools | Allowed |
| Restricted | Credentials, health data, M&A plans, classified material | Never | Only with explicit approval and customer managed keys | Case by case, often on private or confidential compute |

The rationale is simple. The more harm a leak would cause, the more control you need over **where the data goes, how long it stays and who holds the keys**. A consumer app gives you very little of that control. An enterprise contract with zero retention and your own keys gives you most of it.

## Part 4. How security is maintained end to end

Good AI platforms use defence in depth: several independent layers, so that one failure does not expose everything.

<figure class="chart scroll">
  <p class="ct">Defence in depth for AI data</p>
  <p class="cs">Each ring is an independent layer of protection</p>
  <p class="swipe">Swipe sideways to see the whole diagram</p>
  <div class="scroller"><svg viewBox="0 0 520 300" role="img" aria-label="Concentric rings around your data: identity and access, encryption in transit, encryption at rest with key management, isolation, confidential computing plus monitoring with governance on the outside">
    <circle class="spin" cx="150" cy="150" r="138" style="fill:none;stroke:var(--cyan);stroke-width:2;stroke-dasharray:6 8"/>
    <circle cx="150" cy="150" r="118" style="fill:var(--panel);stroke:var(--violet);stroke-width:1.5"/>
    <circle cx="150" cy="150" r="98" style="fill:var(--bg);stroke:var(--amber);stroke-width:1.5"/>
    <circle cx="150" cy="150" r="78" style="fill:var(--panel);stroke:var(--green);stroke-width:1.5"/>
    <circle cx="150" cy="150" r="58" style="fill:var(--bg);stroke:var(--cyan);stroke-width:1.5"/>
    <circle cx="150" cy="150" r="38" style="fill:var(--panel);stroke:var(--red);stroke-width:1.5"/>
    <circle class="pulse" cx="150" cy="150" r="20" style="fill:var(--amber)"/>
    <text class="v" x="150" y="146" text-anchor="middle" style="font-size:10px">Your</text><text class="v" x="150" y="158" text-anchor="middle" style="font-size:10px">data</text>
    <circle cx="300" cy="40" r="6" style="fill:var(--red)"/><text class="v" x="314" y="44" style="font-size:11px">Confidential computing</text><text x="314" y="58" style="font-size:9px">Protects data while in use</text>
    <circle cx="300" cy="82" r="6" style="fill:var(--cyan)"/><text class="v" x="314" y="86" style="font-size:11px">Isolation</text><text x="314" y="100" style="font-size:9px">Tenants and workloads separated</text>
    <circle cx="300" cy="124" r="6" style="fill:var(--green)"/><text class="v" x="314" y="128" style="font-size:11px">Encryption at rest and keys</text><text x="314" y="142" style="font-size:9px">AES-256, customer managed keys</text>
    <circle cx="300" cy="166" r="6" style="fill:var(--amber)"/><text class="v" x="314" y="170" style="font-size:11px">Encryption in transit</text><text x="314" y="184" style="font-size:9px">TLS between every hop</text>
    <circle cx="300" cy="208" r="6" style="fill:var(--violet)"/><text class="v" x="314" y="212" style="font-size:11px">Identity and access</text><text x="314" y="226" style="font-size:9px">SSO, MFA, least privilege, keys</text>
    <circle cx="300" cy="250" r="6" style="fill:var(--cyan)"/><text class="v" x="314" y="254" style="font-size:11px">Monitoring and governance</text><text x="314" y="268" style="font-size:9px">Audit logs, retention, contracts</text>
  </svg></div>
  <figcaption>The outer ring turns to show that monitoring and governance never stop. Order runs from the innermost technical control to the outermost organisational one.</figcaption>
</figure>

Each layer exists for a reason and each has a limit. This is the part most marketing pages leave out.

| Layer | What it does | Rationale | Its limit |
|---|---|---|---|
| Identity and access | Single sign on, MFA, role based access, API key controls | Most breaches start with stolen credentials | Only as strong as the weakest account or leaked key |
| Encryption in transit | TLS 1.2 or higher on every hop | Stops eavesdropping on networks you do not control | Corporate TLS inspection reopens the data mid path |
| Encryption at rest | AES-256 on disks, databases and backups | Makes stolen disks and snapshots useless | Anyone with access to the running system sees clear text |
| Key management | Customer managed keys (for example OpenAI Enterprise Key Management) | Lets you revoke access by withdrawing your key | You now own key availability and rotation |
| Isolation | Separate tenants, networks and workloads | Limits the blast radius of one compromise | Shared hardware still carries side channel risk |
| Retention controls | Zero data retention, configurable deletion | Data that does not exist cannot leak | Not every feature supports zero retention |
| Confidential computing | Hardware enclaves on CPUs and GPUs that encrypt memory and prove what code runs | Protects data in use, the one gap encryption leaves | Newer technology, some performance cost and smaller choice of services |
| Assurance | SOC 2, ISO 27001 and similar audits, residency options | Independent checking and legal clarity | Audits confirm processes, not the absence of bugs |

### The frontier: protecting data while it is being used

Two developments show where this is heading.

**Confidential GPUs.** In September 2024 Microsoft made [Azure confidential VMs with NVIDIA H100 GPUs](https://techcommunity.microsoft.com/t5/azure-confidential-computing/general-availability-azure-confidential-vms-with-nvidia-h100/ba-p/4242644) generally available. The CPU and GPU both run in trusted execution environments, so data stays encrypted in memory and the platform can prove which code is running before you send it anything. Microsoft describes the performance impact as minimal, although it also lists operational limits such as resizing.

**Apple Private Cloud Compute.** Apple built [Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/) on custom servers with the same Secure Enclave and Secure Boot protections as an iPhone. It publishes software images for researchers to inspect, released a virtual research environment and added the system to its bug bounty. Apple has since [extended the design](https://security.apple.com/blog/expanding-pcc) to Google Cloud systems running NVIDIA GPUs. Security firm Trail of Bits called the conventional security design excellent, while noting that cloud AI still requires unencrypted access to data. That is exactly the stage 4 problem from Part 1.

These approaches matter because they change the question from "do you trust the provider's staff?" to "can you verify what the machine is doing?". That is a far stronger position.

## Part 5. So how secure is it really?

My honest answer: **the big AI platforms are well engineered, but most real world exposure comes from how customers use them.**

The core infrastructure of the major providers is mature. Encryption in transit and at rest is standard, certifications are in place and enterprise terms exclude training on your data. The breaches covered in my earlier article on [where AI data goes](/blog/where-your-ai-data-goes/) were mostly ordinary failures: an exposed database, an over scoped storage link and staff pasting secrets into the wrong tool.

The wider cloud data shows the same pattern. Thales surveyed nearly 3,200 organisations for its 2025 Cloud Security Study.

<figure class="chart">
  <p class="ct">The customer side of the gap</p>
  <p class="cs">Share of organisations, Thales 2025 Cloud Security Study and Data Threat Report</p>
  <svg viewBox="0 0 520 250" role="img" aria-label="Animated bar chart: 85% say at least 40% of their cloud data is sensitive; nearly 70% see the fast pace of AI as their top generative AI security risk; 52% say AI security spending is displacing traditional security budgets; only 8% encrypt 80% or more of their sensitive cloud data">
    <text x="0" y="16">Say 40% or more of their cloud data is sensitive</text><rect class="bar bar2 grow" x="0" y="24" width="357" height="18" rx="3"/><text class="v" x="365" y="38">85%</text>
    <text x="0" y="74">See the pace of AI as their top GenAI risk</text><rect class="bar bar2 grow" x="0" y="82" width="294" height="18" rx="3"/><text class="v" x="302" y="96">~70%</text>
    <text x="0" y="132">Say AI security spend displaces other budgets</text><rect class="bar grow" x="0" y="140" width="218.4" height="18" rx="3"/><text class="v" x="226.4" y="154">52%</text>
    <text x="0" y="190">Encrypt 80% or more of sensitive cloud data</text><rect class="bar grow" x="0" y="198" width="33.6" height="18" rx="3" style="fill:var(--red)"/><text class="v" x="41.6" y="212">8%</text>
  </svg>
  <figcaption>Sources: Thales, <a href="https://www.thalesgroup.com/en/news-centre/press-releases/thales-2025-global-cloud-security-study-reveals-organizations-struggle">2025 Global Cloud Security Study</a> and <a href="https://cpl.thalesgroup.com/about-us/newsroom/2025-thales-data-threat-report-reveals-nearly-70-percent-of-organizations-identify-ais-fast-moving-ecosystem-as-top-genai-related-security-risk">2025 Data Threat Report</a>.</figcaption>
</figure>

Gartner predicted years ago that the vast majority of cloud security failures would be the customer's fault, mainly through misconfiguration. The figure is widely quoted and the logic holds for AI too. Under the shared responsibility model the provider secures the platform, but you decide what goes into it, who can reach it and how keys and settings are managed.

This is my overall assessment, layer by layer:

| Area | Strength today | Why |
|---|---|---|
| Encryption in transit and at rest | Strong | Mature, standard and independently audited |
| Provider infrastructure and isolation | Strong | Large, specialist security teams and constant testing |
| Data in use | Improving | Confidential computing exists but is not yet the default for most services |
| Retention and deletion | Moderate | Good controls exist, but defaults vary and some data lives for years |
| Customer identity and access | Weak to moderate | Shared accounts, leaked API keys and weak MFA remain common |
| Customer data handling | Weak | Sensitive data still enters free tools. Much cloud data is unencrypted |
| Agentic AI with tools and memory | Emerging risk | New attack paths such as prompt injection that standard controls do not stop |

## Part 6. What this means for the security world

AI has not just added a new thing to protect. It is reshaping the security industry itself.

**Spending is rising. AI is a big reason.** Gartner forecasts worldwide information security spending of $213 billion in 2025, rising to around $244 billion in 2026.

<figure class="chart">
  <p class="ct">Worldwide information security spending</p>
  <p class="cs">End user spending, US dollars</p>
  <svg viewBox="0 0 520 230" role="img" aria-label="Bar chart: 213 billion dollars in 2025 and 244 billion dollars forecast for 2026">
    <line class="axis" x1="60" y1="190" x2="500" y2="190"/>
    <rect class="bar muted" x="120" y="62.2" width="110" height="127.8" rx="3"/><rect class="bar bar3" x="300" y="43.6" width="110" height="146.4" rx="3"/>
    <text class="v" x="175" y="54" text-anchor="middle">$213bn</text><text class="v" x="355" y="35" text-anchor="middle">$244bn</text>
    <text x="175" y="212" text-anchor="middle">2025</text><text x="355" y="212" text-anchor="middle">2026 forecast</text>
  </svg>
  <figcaption>Source: Gartner, <a href="https://www.gartner.com/en/newsroom/press-releases/2025-07-29-gartner-forecasts-worldwide-end-user-spending-on-information-security-to-total-213-billion-us-dollars-in-2025">July 2025 forecast</a> ($213bn for 2025) and its February 2026 forecast ($244bn for 2026).</figcaption>
</figure>

**The big platforms are buying AI security.** In 2025 many of the best known standalone AI security start-ups were bought by larger security companies. The pattern is clear: securing AI is becoming a feature of the major platforms rather than a separate market.

| Buyer | Target | What the target did | Reported value |
|---|---|---|---|
| Google | Wiz | Cloud security, including AI workloads | $32bn, completed March 2026 |
| Palo Alto Networks | CyberArk | Identity security and privileged access | About $25bn equity value |
| Palo Alto Networks | Protect AI | Securing AI models and the AI supply chain | Not disclosed, estimated at about $650m to $700m |
| Check Point | Lakera | Real time protection against prompt injection | Not disclosed |
| SentinelOne | Prompt Security | Securing employee use of generative AI | About $250m reported |
| CrowdStrike | Pangea | AI guardrails and data protection | About $260m estimated |
| F5 | CalypsoAI | AI inference security and red teaming | $180m announced |

Values marked as estimates come from press reports rather than company announcements. See [Forrester's analysis](https://www.forrester.com/blogs/securing-ais-ma-feeding-frenzy-is-on/) of the buying spree and [TechCrunch](https://techcrunch.com/2026/03/11/google-completes-32b-acquisition-of-wiz/) on the Wiz completion.

**What this means in practice:**

1. **Identity becomes the control plane for AI.** Palo Alto Networks buying CyberArk tells you that. AI agents need credentials. Whoever controls those credentials controls what the agents can do.
2. **Data security and AI security merge.** Data loss prevention, data security posture management and AI guardrails are converging into one discipline: knowing where sensitive data is and stopping it going where it should not.
3. **Confidential computing moves from niche to normal.** As regulators and customers ask for proof rather than promises, verifiable processing becomes a selling point.
4. **Smaller vendors face a choice.** With many standalone AI security firms already acquired, the rest must either specialise deeply or partner with a platform.
5. **Skills shift.** Security teams need people who understand models, data pipelines and agent behaviour as well as networks and endpoints.

## Part 7. What I would do now

- **Classify before you prompt.** Map your data classes to approved AI services, as in the table in Part 3. Then publish it.
- **Buy the controls, not the brand.** Insist on business terms that exclude training, short or zero retention, customer managed keys and data residency where you need it.
- **Lock down identities.** Single sign on and MFA for every AI service, API keys in a vault and AI agents treated as privileged identities.
- **Inspect without exposing.** If you inspect TLS for data loss prevention, protect that inspection point as carefully as the AI service itself.
- **Ask about data in use.** For restricted workloads, ask providers whether they offer confidential computing and verifiable attestation.
- **Plan for the long tail.** Know which of your data might sit in cold storage or training sets for years. Set deletion policies accordingly.

## Conclusion

Your data's journey to an AI data centre is better protected than most people assume. It is encrypted on the wire and on disk, it is isolated from other customers and, on the best platforms, it can now be protected even while it is being processed. The weak points are mostly on our side: what we choose to send, which tools we send it to and how we manage the accounts and keys around them.

For the security industry, AI is not a side topic any more. It is driving the biggest deals, reshaping product strategies and moving identity and data security to the centre of everything. The organisations that do well will treat AI data the way they should have treated all data: classified, minimised, encrypted and guarded by strong identity.

## References

| # | Source | Used for |
|---|---|---|
| 1 | OpenAI, [Business data privacy, security and compliance](https://openai.com/business-data/) | Encryption, key management, residency, training terms |
| 2 | OpenAI, [Your data (API)](https://developers.openai.com/api/docs/guides/your-data) | Abuse monitoring retention and zero retention |
| 3 | Anthropic, [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | Cache lifetimes |
| 4 | Microsoft, [Azure OpenAI prompt caching](https://learn.microsoft.com/azure/foundry/openai/how-to/prompt-caching) | Extended cache retention |
| 5 | Google, [Gemini Apps privacy hub](https://support.google.com/gemini/answer/13594961?hl=en) | Human review retention |
| 6 | Microsoft, [Azure confidential VMs with NVIDIA H100](https://techcommunity.microsoft.com/t5/azure-confidential-computing/general-availability-azure-confidential-vms-with-nvidia-h100/ba-p/4242644) | Confidential GPU computing |
| 7 | Apple, [Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/) and [Expanding PCC](https://security.apple.com/blog/expanding-pcc) | Verifiable private AI processing |
| 8 | Trail of Bits, [PCC: Bold step forward, not without flaws](https://blog.trailofbits.com/2024/06/14/pcc-bold-step-forward-not-without-flaws/) | Independent assessment |
| 9 | UK Government, [Government Security Classifications](https://www.gov.uk/government/publications/government-security-classifications) | UK classification tiers |
| 10 | Thales, [2025 Global Cloud Security Study](https://www.thalesgroup.com/en/news-centre/press-releases/thales-2025-global-cloud-security-study-reveals-organizations-struggle) | Cloud encryption and AI spending figures |
| 11 | Thales, [2025 Data Threat Report](https://cpl.thalesgroup.com/about-us/newsroom/2025-thales-data-threat-report-reveals-nearly-70-percent-of-organizations-identify-ais-fast-moving-ecosystem-as-top-genai-related-security-risk) | Top AI security concerns |
| 12 | Gartner, [Information security spending forecast](https://www.gartner.com/en/newsroom/press-releases/2025-07-29-gartner-forecasts-worldwide-end-user-spending-on-information-security-to-total-213-billion-us-dollars-in-2025) | Market size |
| 13 | Forrester, [Securing AI's M&A feeding frenzy](https://www.forrester.com/blogs/securing-ais-ma-feeding-frenzy-is-on/) | Acquisition trend |
| 14 | TechCrunch, [Google completes $32B acquisition of Wiz](https://techcrunch.com/2026/03/11/google-completes-32b-acquisition-of-wiz/) | Wiz deal |
| 15 | Palo Alto Networks, [Agreement to acquire CyberArk](https://www.paloaltonetworks.com/company/press/2025/palo-alto-networks-announces-agreement-to-acquire-cyberark--the-identity-security-leader) | CyberArk deal |

*Provider terms change often. Figures are as published by their sources. Deal values marked as estimates come from press reports. The assessments are my own.*
