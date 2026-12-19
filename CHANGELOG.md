# Changelog

A running log of changes to piyushpraveen.com. Newest first.

## 2026-12-19

### Added
- **Article:** `_blog/ai-security-regulation-global-map.md`, "Who Regulates AI Security? A Global Map of the Rules, the Regulators and How Firms Are Complying". Maps AI security and agentic AI requirements across the EU, UK, US, Canada, Singapore, the rest of Asia Pacific and global bodies, with a timeline, a master mapping table, a control crosswalk, one live example through five rulebooks and evidence of how firms are complying. Marked as a current topic. Live at `/blog/ai-security-regulation-global-map/`.
- **Article:** `_blog/ai-data-journey-simulation.md`, "Follow Your Prompt: An Interactive Simulation of Data on Its Way to an AI Data Centre". Five animated scenarios show how a prompt is classified, when data counts as privileged and how actions are allowed, masked, blocked or held for a human. Every step is mapped to the three ISACA AAISM domains. Marked as a current topic. Live at `/blog/ai-data-journey-simulation/`.
- **`assets/ai-data-sim.js`:** the script behind the simulation and the in-browser prompt classifier. It runs entirely in the reader's browser and sends nothing anywhere.

### Changed
- **`_config.yml`:** the homepage Featured highlight showed the simulation first. It now shows the global AI regulation map, with a "New" badge, a teaser line and a button that jumps to the master mapping table.

## 2026-12-18

### Added
- **Article:** `_blog/pam-vendors-ai-agent-security-compared.md`, "AI Security in PAM: How the Gartner PAM Vendors Secure AI Agents". Compares the AI agent controls of Idira (CyberArk), BeyondTrust, Delinea, Keeper and Saviynt using one live example, with a comparison table, a chart separating AI for security from security for AI agents and eight questions to ask vendors. Live at `/blog/pam-vendors-ai-agent-security-compared/`.

### Changed
- **`_config.yml`:** the homepage Featured highlight now shows the PAM vendor comparison article, with a "New" badge, a teaser line and a button that jumps to the comparison table.
- **Homepage Current topics:** the card is now live and sits at the top of the hub. It shows the newest post marked `topic: current` in its front matter. Current topics no longer appear as the Blog card's latest post.
- **`assets/style.css`:** styles for the "New" badge, the teaser line and a soft glow on the featured card, switched off for readers who prefer reduced motion.

## 2026-12-14

### Added
- **Article:** `_blog/pam-for-ai-agents.md`, "PAM for AI Agents: Your Newest Privileged Users Never Sleep". Explains why AI agents are privileged users, with survey data from CyberArk, SailPoint and Gartner, three real incidents (Replit, EchoLeak, Salesloft Drift), an animated just-in-time access diagram, eight controls, a classic PAM mapping and a 90-day plan. Live at `/blog/pam-for-ai-agents/`.

### Changed
- **`_config.yml`:** the homepage Featured highlight now shows the PAM for AI Agents article.

## 2026-12-08

### Added
- **Article:** `_blog/inside-the-ai-data-centre.md`, "Inside the AI Data Centre: How Your Data Travels, Where It Lives and How Safe It Really Is". Covers the journey from device to data centre, storage tiers, data classification, end to end controls, an assessment of how secure it is and what it means for the security industry. Includes animated diagrams. Live at `/blog/inside-the-ai-data-centre/`.
- **Guide:** `_blog/cyberark-self-hosted-to-privilege-cloud.md`, "Migrating CyberArk PAM Self-Hosted to Privilege Cloud: A Step by Step Guide". Twelve steps from planning to decommissioning, based on CyberArk's documented migration process, with an architecture diagram, an example timeline and a go and no go checklist. Live at `/blog/cyberark-self-hosted-to-privilege-cloud/`.
- **Research paper:** `_blog/planning-a-security-assessment.md`, "How to Plan a Security Assessment That Actually Changes Something". It compares NIST CSF 2.0, ISO/IEC 27001, the NCSC CAF and CIS Controls, sets out a seven phase method with a risk matrix and uses Verizon DBIR and UK breaches survey data. Live at `/blog/planning-a-security-assessment/`.
- **Chart animations:** bars that grow, a turning ring and pulsing markers, all switched off for readers who prefer reduced motion (`assets/style.css`).

### Changed
- **`_config.yml`:** the homepage Featured highlight now shows the AI data centre article. Earlier the same day it showed the security assessment paper, then the CyberArk guide.

### Fixed
- **Inline code:** code and long URLs now wrap on phones instead of widening the page (`assets/style.css`).
- **CyberArk guide date:** corrected from 10 December to 8 December.

## 2026-12-01

### Added
- **Blog post:** `_blog/where-your-ai-data-goes.md`, "Where Does Your Data Go When You Talk to AI?". It covers where prompts are stored (device, transit, provider logs, vector stores, agent memory, training), provider retention terms, research on sensitive data in prompts, four real incidents and a risk to control map. Live at `/blog/where-your-ai-data-goes/`.

### Changed
- **`_config.yml`:** the homepage Featured highlight now shows the new AI data storage article.
- **Wide diagrams on phones:** diagrams marked `chart scroll` keep their full size and scroll sideways on small screens, with a swipe hint (`assets/style.css`).

## 2026-11-29

### Added
- **Blog post:** `_blog/superintelligence-and-the-workforce.md`, "Will Superintelligence Take Our Jobs? A Security Person's View". Live at `/blog/superintelligence-and-the-workforce/`.
- **Homepage Featured highlight:** a section under the search bar that shows one chosen post with a pull quote. Set in `_config.yml` under `featured`.
- **Post styles:** tables, charts and key figure cards for every post (`assets/style.css`).
- **CHANGELOG.md:** this file.

### Changed
- **Superintelligence post:** rewritten shorter with four sourced charts, six tables and a linked research list.

### Fixed
- **`_layouts/post.html`:** blog posts now link back to "All blog posts" instead of "All breach analyses".
- **`_layouts/default.html`:** the stylesheet link carries a version stamp so browsers load new styles straight after each update.

## 2026-10-14
- Blog post: "Independent Breakglass for Critical Access".

## 2026-10-12
- Breach analysis: "The Uber Breach of 2022: One Tired Employee and One Careless Script".
