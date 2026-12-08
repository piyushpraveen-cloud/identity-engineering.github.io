# Changelog

A running log of changes to piyushpraveen.com. Newest first.

## 2026-12-10

### Added
- **Guide:** `_blog/cyberark-self-hosted-to-privilege-cloud.md`, "Migrating CyberArk PAM Self-Hosted to Privilege Cloud: A Step by Step Guide". Twelve steps from planning to decommissioning, based on CyberArk's documented migration process, with an architecture diagram, an example timeline and a go and no go checklist. Live at `/blog/cyberark-self-hosted-to-privilege-cloud/`.

### Changed
- **`_config.yml`:** the homepage Featured highlight now shows the CyberArk migration guide.

## 2026-12-08

### Added
- **Research paper:** `_blog/planning-a-security-assessment.md`, "How to Plan a Security Assessment That Actually Changes Something". It compares NIST CSF 2.0, ISO/IEC 27001, the NCSC CAF and CIS Controls, sets out a seven phase method with a risk matrix and uses Verizon DBIR and UK breaches survey data. Live at `/blog/planning-a-security-assessment/`.

### Changed
- **`_config.yml`:** the homepage Featured highlight now shows the security assessment paper.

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
