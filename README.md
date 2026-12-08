# Ali Raza

**Product Manager | AI Builder | Maintainer of Receipts**

I build AI product prototypes and maintain [Receipts](https://github.com/aliraza2025/receipts), an MIT-licensed collection of evidence-first product management skills for AI coding agents. My work connects product discovery, implementation, evaluation, and measurable decisions.

Based in the San Francisco Bay Area and completing an M.S. in Business Analytics at California State University, East Bay.

[Portfolio](https://alirazaai.page/) | [Work with me](https://alirazaai.page/services) | [Field notes](https://alirazaai.page/notes/) | [LinkedIn](https://www.linkedin.com/in/ali-raza-2548880/) | [Email](mailto:axraza55@gmail.com)

---

## Open Source: Receipts

**Maintainer and author · MIT license · Six skills for Claude Code, Codex, and Cursor**

[Receipts](https://github.com/aliraza2025/receipts) helps product documents distinguish sourced claims, scoped measurements, assumptions, and unsupported statements. It covers PRDs, metric definitions, experiment plans, AI evaluation criteria, and launch copy.

- **My contribution:** skill instructions, worked examples, the installer, a Python experiment-planning utility, validation, and maintenance, with AI-assisted implementation.
- **Inspect the work:** [skills](https://github.com/aliraza2025/receipts/tree/main/skills), [worked claim audit](https://github.com/aliraza2025/receipts/blob/main/examples/claim-receipts-on-this-readme.md), [CI checks](https://github.com/aliraza2025/receipts/actions), and [releases](https://github.com/aliraza2025/receipts/releases).
- **Contribute:** [contribution guide](https://github.com/aliraza2025/receipts/blob/main/CONTRIBUTING.md) and [roadmap](https://github.com/aliraza2025/receipts/blob/main/ROADMAP.md). Useful contributions include reproducible failure cases, documented compatibility checks, and sourced examples.
- **Current scope:** an early-stage developer tool. Repository checks validate structure and utility behavior; they do not establish model accuracy, adoption, or ecosystem dependence.

## Upstream patches submitted for review

| Project | Contribution | Local validation |
|---|---|---|
| [GrowthBook Python #178](https://github.com/growthbook/growthbook-python/pull/178) | Correct typed-client generation for a valid feature named `encryptedFeatures` | 1,955 SDK tests passed, plus typing and lint checks |
| [Ragas #3212](https://github.com/vibrantlabsai/ragas/pull/3212) | Restore metric scores and explanations after a Pydantic JSON round trip | Full CI: 975 tests passed, 104 skipped; formatting, lint, and type checks passed |
| [Ragas #3213](https://github.com/vibrantlabsai/ragas/pull/3213) | Prevent cached results from leaking between same-named functions in different modules | Full CI: 952 tests passed, 104 skipped; sync/async regression tests and cache migration notes |

These patches include reproductions, regression tests, and AI-assistance disclosure. Review and merge status are available in the linked PRs; submitted work is distinct from accepted contributions.

## AI and product prototypes

| Project | What to inspect | Evidence boundary |
|---|---|---|
| [Raasta](https://github.com/aliraza2025/serviceops-agent) | Human-reviewed workflow, GrowthBook assignment, PostHog SDK transport, and an [experiment plan](https://alirazaai.page/notes/raasta-product-experiment) | Synthetic delivery checks; no measured conversion uplift |
| [Raza Mentor](https://github.com/aliraza2025/raza-mentor) | Source-grounded practice with a local DeepTutor BM25 component | Retrieval prototype; no measured learning improvement |
| [Parakh](https://github.com/aliraza2025/agent-release-lab) | Evaluation fixtures, local deterministic Opik metrics, and failure cases | Fixture results; no full Opik backend or production-quality claim |

Original application code and product decisions are distinguished from credited upstream libraries in each repository. These independent prototypes are separate from employers' private systems.

---

## Featured Build: CrediClip

**AI-powered credibility analysis for TikTok, Instagram Reels, and YouTube Shorts**

Short-form videos often spread faster than viewers can verify them. I built CrediClip as a 0-to-1 capstone product that converts a public video link into a credibility score, risk signals, evidence coverage, and claim-level notes.

- **My role:** Product Owner and Builder, from problem definition and workflow design through prototyping, testing, deployment, and technical documentation
- **System:** FastAPI control plane, SQLite-backed job queue, platform-specific worker lanes, OCR/ASR extraction, browser-assisted recovery, heuristic scoring, and LLM-supported analysis
- **Engineering focus:** Separating lightweight request handling from resource-intensive evidence collection so one platform's failures do not block the full pipeline
- **Output:** Compact credibility results covering misinformation, scam, AI-content, manipulation, confidence, and evidence quality

[Live Demo](https://crediclip-axraza-msba.fly.dev/) | [Portfolio Case Study](https://alirazaai.page/crediclip) | [Technical Article](https://alirazaai.page/notes/crediclip-data-plane) | [Source Code](https://github.com/aliraza2025/CrediClip)

---

## Product and Operations Work

### Blue Ocean Window Cleaning Operations Systems

Turned operational data and staff requirements into an internal quoting system and incident-management workflow. The estimator processes 11,000+ historical Housecall Pro jobs, enriches addresses with parcel data, blends regression and comparable-job signals, explains each quote, and captures staff corrections for future calibration.

- [Estimator Engineering Article](https://alirazaai.page/notes/estimator-data-plane)
- [Portfolio Experience](https://alirazaai.page/experience)

### Analogic AVA RF Generator Launch

Supported the launch of three semiconductor RF generators by translating technical product details into positioning, visual identity, launch collateral, website strategy, and a working Next.js product-marketing prototype. The SEMICON West program supported 170+ booth demos, 60+ product-information requests, and 20+ high-priority leads.

- [Launch Strategy and Presentation](https://alirazaai.page/presentations#analogic)
- [Website Source Code](https://github.com/aliraza2025/AVA-RF-Plasma-Generator-Website)

---

## Strategy and Creative Proposals

### Deel Local XI

Designed an independent six-week Bay Area growth experiment showing how a football partnership could be measured by sales-accepted B2B meetings rather than impressions. The proposal includes target-account screening, an activation plan, economics, guardrails, and a decision scorecard.

- [Interactive Proposal](https://ali-raza-deel-local-growth-hack.netlify.app/)

### San Francisco 49ers Global Content Strategy

Created an independent prospective-intern pitch covering seven growth markets and more than 12 culturally adapted content concepts inspired by global football, cricket, and basketball brands.

- [Presentation and Summary](https://alirazaai.page/presentations#49ers)

---

## Analytics and Optimization

### YouTube Engagement Analysis

Analyzed 250 MrBeast uploads, compared four models with five-fold cross-validation, and used SHAP to explain how controllable metadata such as timing, duration, and title length influences predicted engagement.

- [Presentation and Findings](https://alirazaai.page/presentations#mrbeast)
- [Source Code](https://github.com/aliraza2025/MrBeast-as-a-Case-Study)

### Logistics Optimization

Built an integer-programming model for truck deployment, pricing, routing, demand coverage, and profit under operational constraints.

- [Source Code](https://github.com/aliraza2025/-Burrito-Game-Analysis-Logistics-Optimization-Sensitivity-Study)

---

## What I Bring

- **Product:** Discovery, requirements, prioritization, positioning, messaging, and go-to-market strategy
- **Analytics:** Python, SQL, experimentation, forecasting, optimization, Tableau, and Power BI
- **AI and engineering:** FastAPI, Next.js, LLM workflows, data pipelines, automation, and system architecture
- **Business translation:** Turning technical findings into decisions, workflows, and customer-facing narratives

---

## Experience Highlights

- Product Management Intern, Analogic
- Product Management Intern, AtlasNova AI, UC Berkeley SkyDeck
- Product Development Manager, TECNO Mobile
- Digital Product Manager, Telenor
- Product Associate, Garena Free Fire
- Product Associate, OPPO Mobile

---

## Education

**M.S. Business Analytics, CSU East Bay, 2026**

Focus areas: machine learning, data engineering, optimization, business intelligence, and marketing analytics.

---

I am open to product, analytics, and AI-focused roles and to contract projects with founders and small teams. See [Work with me](https://alirazaai.page/services).
