---
layout: post
title: "Where Does Your Data Go When You Talk to AI?"
date: 2026-12-01
tags: [AI, data security, privacy, identity, AI agents, data protection]
summary: "A prompt feels like a private conversation. In reality it can be copied into logs, caches, vector databases and training pipelines. Here is where AI data is stored, what the research says about the risks and what to do about it."
---

Most people treat an AI chat window like a private notebook. You type, it answers and the conversation seems to vanish when you close the tab. It doesn't. Every prompt starts a journey through several systems. Some of them keep a copy for days. Others keep it for years.

I spend my working life asking one question about systems: where are the secrets and who can reach them? It turns out to be exactly the right question for AI.

<div class="stats">
  <div class="stat" style="--c:var(--red)"><b>34.8%</b><span>of the data employees put into AI tools is sensitive</span></div>
  <div class="stat" style="--c:var(--amber)"><b>97%</b><span>of organisations with an AI breach lacked proper AI access controls</span></div>
  <div class="stat" style="--c:var(--cyan)"><b>92%</b><span>of short texts rebuilt word for word from their embeddings</span></div>
  <div class="stat" style="--c:var(--green)"><b>$670k</b><span>extra breach cost where shadow AI use is high</span></div>
</div>

## The journey of a single prompt

When you press enter, your words do not go to one place. They pass through a chain of systems. Each one is a place where data can be stored and each store is something an attacker can target.

<figure class="chart scroll">
  <p class="ct">Where a prompt can be stored</p>
  <p class="cs">A typical path for a business AI assistant, with the main risk at each stop</p>
  <p class="swipe">Swipe sideways to see the whole diagram</p>
  <div class="scroller"><svg viewBox="0 0 520 270" role="img" aria-label="Diagram of six places a prompt can be stored: your device, the network, the provider's logs, a retrieval store of embeddings, agent memory and tools, then training and human review">
    <defs><marker id="ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" style="fill:var(--muted)"/></marker></defs>
    <rect x="5" y="10" width="150" height="96" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar" x="5" y="10" width="150" height="4" rx="2"/>
    <text class="v" x="16" y="36" style="font-size:13px">1. Your device</text><text x="16" y="58" style="font-size:11px">App history, cache</text><text class="note" x="16" y="84" style="font-size:11px">Lost or shared device</text>
    <rect x="185" y="10" width="150" height="96" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar" x="185" y="10" width="150" height="4" rx="2"/>
    <text class="v" x="196" y="36" style="font-size:13px">2. In transit</text><text x="196" y="58" style="font-size:11px">Encrypted with TLS</text><text class="note" x="196" y="84" style="font-size:11px">Proxies, extensions</text>
    <rect x="365" y="10" width="150" height="96" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar2" x="365" y="10" width="150" height="4" rx="2"/>
    <text class="v" x="376" y="36" style="font-size:13px">3. Provider logs</text><text x="376" y="58" style="font-size:11px">Often kept 30 days</text><text class="note" x="376" y="84" style="font-size:11px">Exposed databases</text>
    <rect x="365" y="164" width="150" height="96" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar2" x="365" y="164" width="150" height="4" rx="2"/>
    <text class="v" x="376" y="190" style="font-size:13px">4. Vector store</text><text x="376" y="212" style="font-size:11px">Embeddings for RAG</text><text class="note" x="376" y="238" style="font-size:11px">Inversion, leaks</text>
    <rect x="185" y="164" width="150" height="96" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar2" x="185" y="164" width="150" height="4" rx="2"/>
    <text class="v" x="196" y="190" style="font-size:13px">5. Agent memory</text><text x="196" y="212" style="font-size:11px">Tools, files, notes</text><text class="note" x="196" y="238" style="font-size:11px">Prompt injection</text>
    <rect x="5" y="164" width="150" height="96" rx="6" style="fill:var(--bg);stroke:var(--line)"/><rect class="bar bar3" x="5" y="164" width="150" height="4" rx="2"/>
    <text class="v" x="16" y="190" style="font-size:13px">6. Training</text><text x="16" y="212" style="font-size:11px">Human review too</text><text class="note" x="16" y="238" style="font-size:11px">Memorisation</text>
    <line x1="157" y1="58" x2="181" y2="58" class="axis" marker-end="url(#ah)"/><line x1="337" y1="58" x2="361" y2="58" class="axis" marker-end="url(#ah)"/>
    <line x1="440" y1="108" x2="440" y2="160" class="axis" marker-end="url(#ah)"/>
    <line x1="363" y1="212" x2="339" y2="212" class="axis" marker-end="url(#ah)"/><line x1="183" y1="212" x2="159" y2="212" class="axis" marker-end="url(#ah)"/>
  </svg></div>
  <figcaption>Amber text shows the main risk at each stop. Stops 4 to 6 only apply when a tool uses retrieval, agents or training on your data.</figcaption>
</figure>

Three of those stops deserve a closer look because they surprise people.

**Provider logs.** Even business APIs usually keep prompts for a while to spot abuse. OpenAI's API keeps abuse monitoring logs for up to 30 days by default. Microsoft's Azure OpenAI does the same. Zero retention is possible but only by agreement.

**Vector stores.** Many company assistants use retrieval augmented generation, or RAG. Your documents are turned into lists of numbers called embeddings and stored in a vector database. Those numbers look meaningless. They are not. Researchers at Cornell showed they could rebuild **92% of 32 token texts exactly** from their embeddings, including full names from clinical notes ([Morris et al., 2023](https://arxiv.org/abs/2310.06816)). An embedding deserves the same protection as the text it came from.

**Training and human review.** On some consumer services your chats can be read by reviewers or used to train future models. That can extend how long they live from days to years.

## How long do the big services keep your data?

Retention depends on the product, the plan and the settings you choose. These are the published positions as I write.

| Service | What is kept | For how long | Used for training? |
|---|---|---|---|
| OpenAI API | Prompts and outputs in abuse monitoring logs | Up to 30 days by default; zero retention by approval | No, unless you opt in ([OpenAI](https://developers.openai.com/api/docs/guides/your-data)) |
| Azure OpenAI | Prompts and outputs for abuse monitoring | Up to 30 days | No ([Microsoft](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy)) |
| Claude consumer apps | Chats and coding sessions | 30 days, or five years if you allow training | Only if you allow it ([Anthropic](https://www.anthropic.com/news/updates-to-our-consumer-terms)) |
| Gemini apps | Chats reviewed by humans | Up to three years, even after you delete your activity | Used to improve Google's products ([Google](https://support.google.com/gemini/answer/13594961?hl=en)) |

Business and education plans usually have stricter terms than free consumer apps. That difference matters more than most people realise, as the next section shows.

## What people are actually putting into AI

The honest answer is a lot of things they shouldn't. Cyberhaven tracks how data moves between employees and AI tools across millions of workers. The sensitive share has more than tripled in two years.

<figure class="chart">
  <p class="ct">Sensitive data going into AI tools</p>
  <p class="cs">Share of corporate data sent to AI tools that was sensitive</p>
  <svg viewBox="0 0 520 250" role="img" aria-label="Bar chart: 10.7% of data sent to AI tools was sensitive in 2023, 27.4% in 2024 and 34.8% in 2025">
    <line class="grid" x1="50" y1="30" x2="510" y2="30"/><line class="grid" x1="50" y1="120" x2="510" y2="120"/><line class="axis" x1="50" y1="210" x2="510" y2="210"/>
    <text x="42" y="34" text-anchor="end">50%</text><text x="42" y="124" text-anchor="end">25%</text>
    <rect class="bar muted" x="80" y="171.5" width="90" height="38.5" rx="3"/><rect class="bar muted" x="235" y="111.4" width="90" height="98.6" rx="3"/><rect class="bar bar2" x="390" y="84.7" width="90" height="125.3" rx="3"/>
    <text class="v" x="125" y="163.5" text-anchor="middle">10.7%</text><text class="v" x="280" y="103.4" text-anchor="middle">27.4%</text><text class="v" x="435" y="76.7" text-anchor="middle">34.8%</text>
    <text x="125" y="232" text-anchor="middle">2023</text><text x="280" y="232" text-anchor="middle">2024</text><text x="435" y="232" text-anchor="middle">2025</text>
  </svg>
  <figcaption>Source: Cyberhaven AI Adoption and Risk Reports, <a href="https://www.cyberhaven.com/blog/sensitive-data-flowing-into-ai-tools">2024</a> and 2025. Source code was the most common sensitive type in 2025.</figcaption>
</figure>

Harmonic Security looked at the content of business prompts in late 2024. About 8.5% put sensitive information at risk. This is what those prompts contained.

<figure class="chart">
  <p class="ct">What sensitive prompts contained</p>
  <p class="cs">Share of risky prompts by type of data</p>
  <svg viewBox="0 0 520 215" role="img" aria-label="Bar chart: customer data 45.8%, employee data 26.8%, legal and finance 14.9%, security data 6.9%, sensitive code 5.6%">
    <text x="150" y="30" text-anchor="end">Customer data</text><rect class="bar bar2" x="160" y="10" width="300" height="28" rx="3"/><text class="v" x="468" y="30">45.8%</text>
    <text x="150" y="72" text-anchor="end">Employee data</text><rect class="bar bar2" x="160" y="52" width="175.5" height="28" rx="3"/><text class="v" x="343.5" y="72">26.8%</text>
    <text x="150" y="114" text-anchor="end">Legal and finance</text><rect class="bar" x="160" y="94" width="97.6" height="28" rx="3"/><text class="v" x="265.6" y="114">14.9%</text>
    <text x="150" y="156" text-anchor="end">Security data</text><rect class="bar" x="160" y="136" width="45.2" height="28" rx="3"/><text class="v" x="213.2" y="156">6.9%</text>
    <text x="150" y="198" text-anchor="end">Sensitive code</text><rect class="bar" x="160" y="178" width="36.7" height="28" rx="3"/><text class="v" x="204.7" y="198">5.6%</text>
  </svg>
  <figcaption>Source: Harmonic Security, Q4 2024 study of business prompts, as reported by <a href="https://siliconangle.com/2025/01/16/study-finds-nearly-one-ten-generative-ai-prompts-business-disclose-potentially-sensitive-data/">SiliconANGLE</a>. In the same study 63.8% of ChatGPT users were on free plans.</figcaption>
</figure>

Customer and employee records make up almost three quarters of it. In UK terms that is personal data under UK GDPR. Pasting it into an unapproved tool can be a reportable incident in its own right.

## When stored AI data leaks

None of this is theoretical. Each of these incidents involved data stored around an AI system rather than a clever attack on the model itself.

| When | What happened | The store that failed |
|---|---|---|
| Mar 2023 | A bug in an open source Redis library showed some ChatGPT users other people's chat titles. Payment details of 1.2% of active Plus subscribers may have been visible. | Application cache ([OpenAI](https://openai.com/index/march-20-chatgpt-outage/)) |
| Apr 2023 | Samsung engineers pasted confidential source code and meeting notes into ChatGPT. Samsung then banned generative AI on company devices. | Employee prompts ([The Register](https://www.theregister.com/2023/05/02/samsung_generative_ai_ban/)) |
| Sep 2023 | Microsoft AI researchers shared training data through an Azure link scoped to a whole storage account. It exposed 38TB including passwords, keys and 30,000 Teams messages. | Training data storage ([Wiz](https://www.wiz.io/blog/38-terabytes-of-private-data-accidentally-exposed-by-microsoft-ai-researchers)) |
| Jan 2025 | DeepSeek left a ClickHouse database open to the internet with no password. It held over a million log lines including chat history in plain text and API keys. | Provider logs ([Wiz](https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak)) |

The pattern will look familiar to anyone in identity security. Two came down to access: a link with far too much scope and a database with no authentication at all. One was people sharing confidential data with an outside service. Only one was a software bug.

Researchers have also shown that models can give back what they were trained on. A team led by Google DeepMind got ChatGPT to output memorised training data by asking it to repeat a single word forever. The trick made it leak training data 150 times more often than normal ([Nasr et al., 2023](https://arxiv.org/abs/2311.17035)). If personal data goes into training, assume it might one day come back out.

## The bigger picture from breach data

IBM's 2025 Cost of a Data Breach Report gave us the first large scale numbers on AI breaches.

<figure class="chart">
  <p class="ct">AI breaches and the governance gap</p>
  <p class="cs">Organisations studied in IBM's 2025 report</p>
  <svg viewBox="0 0 520 250" role="img" aria-label="Bar chart: 13% reported a breach of AI models or apps; of those 97% lacked proper AI access controls; 20% suffered a breach involving shadow AI; 63% have no policy to manage AI or detect shadow AI">
    <text x="0" y="16">Reported a breach of AI models or apps</text><rect class="bar" x="0" y="24" width="54.6" height="18" rx="3"/><text class="v" x="62.6" y="38">13%</text>
    <text x="0" y="74">Of those, lacked proper AI access controls</text><rect class="bar bar2" x="0" y="82" width="407.4" height="18" rx="3"/><text class="v" x="415.4" y="96">97%</text>
    <text x="0" y="132">Suffered a breach involving shadow AI</text><rect class="bar bar2" x="0" y="140" width="84" height="18" rx="3"/><text class="v" x="92" y="154">20%</text>
    <text x="0" y="190">No policy to manage AI or detect shadow AI</text><rect class="bar bar2" x="0" y="198" width="264.6" height="18" rx="3"/><text class="v" x="272.6" y="212">63%</text>
  </svg>
  <figcaption>Source: IBM, <a href="https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls">Cost of a Data Breach Report 2025</a>. The 97% applies only to organisations that reported an AI breach.</figcaption>
</figure>

Two numbers stand out to me. Almost every organisation that had an AI breach lacked proper access controls on it. Organisations with high levels of shadow AI paid on average **USD 670,000 more** per breach. Shadow AI is simply staff using AI tools the business has not approved. It is the AI version of a password written on a sticky note.

## The risks in one place

OWASP's Top 10 for LLM Applications names two risks that sit directly on top of AI data storage: sensitive information disclosure (LLM02) and vector and embedding weaknesses (LLM08). This is how I map the risks to the stores and the controls.

| Where data sits | What can go wrong | Control that helps most |
|---|---|---|
| Prompts and chat history | Staff paste customer or employee data into personal accounts | Approved enterprise tools, single sign on, data loss prevention on AI sites |
| Provider logs | Logs are exposed, kept too long or demanded in court | Contracts with short or zero retention, regional hosting, clear deletion terms |
| Vector databases | Embeddings are inverted or the assistant retrieves files a user should not see | Permission aware retrieval, encryption, the same access reviews as the source files |
| Agent memory and tools | Hidden instructions in a document trick an agent into sending data out | Least privilege for agents, no standing secrets, human approval for actions |
| Training data | The model memorises personal data and repeats it later | Opt out of training, remove personal data before fine tuning |
| Keys and tokens | An API key in code gives access to every conversation | Keep keys in a vault, rotate them and alert on unusual use |

## What I would do this quarter

**Find out where the data already is.** List every AI tool in use, approved or not. Your proxy and expense logs will surprise you.

**Give people a safe option.** Bans push usage into personal accounts, which is where most of the risk lives. An approved enterprise tool with sign on, logging and short retention beats a blanket ban.

**Treat embeddings as the data itself.** If a document is confidential, its vectors are too. Apply the same permissions, encryption and deletion rules.

**Lock down the identities.** AI services run on API keys, service accounts and agent permissions. Put them in your PAM programme, rotate them and watch how they are used.

**Read the retention terms before you sign.** Ask three questions: how long is my data kept, who can read it and is it used for training?

**Follow the UK guidance.** The NCSC's [Guidelines for secure AI system development](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) cover design through to operation. The ICO's [guidance on AI and data protection](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/artificial-intelligence/guidance-on-ai-and-data-protection/) explains your UK GDPR duties.

## Research worth reading

| Research | From | Why read it |
|---|---|---|
| [Cost of a Data Breach Report 2025](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls) | IBM | The first large scale data on AI breaches and shadow AI |
| [Sensitive data flowing into AI tools](https://www.cyberhaven.com/blog/sensitive-data-flowing-into-ai-tools) | Cyberhaven | How much sensitive data employees share with AI |
| [Text Embeddings Reveal (Almost) As Much As Text](https://arxiv.org/abs/2310.06816) | Morris et al., Cornell | Why vector databases need protecting |
| [Scalable Extraction of Training Data](https://arxiv.org/abs/2311.17035) | Nasr et al. | How models leak what they were trained on |
| [Exposed DeepSeek database](https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak) | Wiz Research | A real AI provider log exposure |
| [38TB exposed by Microsoft AI researchers](https://www.wiz.io/blog/38-terabytes-of-private-data-accidentally-exposed-by-microsoft-ai-researchers) | Wiz Research | How one over scoped link exposed training data |
| [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | OWASP | The standard list of AI application risks |
| [Guidelines for secure AI system development](https://www.ncsc.gov.uk/collection/guidelines-secure-ai-system-development) | NCSC | UK government guidance for building AI safely |

AI does not make data security new. It makes it bigger. Every prompt is data, every log is a database and every agent is an identity. If we protect them that way, we can use AI with confidence.

*Retention terms change often. Check each provider's current policy before relying on it. Survey figures are as reported by their publishers. The views are my own.*
