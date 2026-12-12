# Felix A. Torrenegra Gamarra
## Senior Software Engineer | Ruby on Rails & AI Systems · Colombia (Remote)

**Language / Idioma:** English (this file) | [Español](./README.es.md)  
**Links:** [LinkedIn](https://www.linkedin.com/in/felix-a-t-46b80a123/) | [Ankora (Live Product)](https://ankorafinance.com) | [Contact Form](https://forms.gle/Q9DMjUNfF6cyRtrq6)  
**Web CV:** [CV (EN)](https://ftorrenegrag.github.io/FTorrenegraG/cv/en/) | [CV (ES)](https://ftorrenegrag.github.io/FTorrenegraG/cv/es/)

---

### Profile

Senior Ruby on Rails & Backend Engineer with 9+ years designing, modernizing, and scaling production systems. Proven track record leading zero-downtime legacy Rails modernizations (four major Ruby/Rails upgrades across production microservices), optimizing high-volume PostgreSQL and SQL workloads, and serving as Tech Lead on a team turnaround — mentoring a developer into a Tech Lead role. Independently architects and operates a live Rails 8 + LLM financial ingestion platform end-to-end (Cloudflare Workers AI, native iOS/Android apps, automated CI/CD).

---

### Experience

1. **Senior Ruby on Rails Engineer — Lone Wolf Technologies** · *Jan 2023 – Present · Remote*
   - Own end-to-end architecture, code review, and autonomous feature delivery across a portfolio of production Rails microservices, serving as primary owner and decision-maker for the three highest-activity services within a lean microservices team.
   - Led four major Ruby/Rails upgrades in production (2023–2026), migrating legacy microservices from Ruby 2.x and Rails 5.x to Ruby 3.x and Rails 7 with full ActiveRecord-level database migrations and zero downtime.
   - Refactored high-volume SQL and data processing paths — eliminating N+1 queries and replacing bulk `IN(...)` queries with joins — reducing database load and memory footprint.
   - Built and maintain background jobs with Sidekiq for event and campaign workloads; own CI/CD, Heroku monitoring, on-call incident response, and org-wide RuboCop standards across five microservices.
   - *Stack:* Ruby, Ruby on Rails, Sinatra, Elixir, PostgreSQL, SQL, Sidekiq, Redis, Salesforce (Restforce), Heroku.

2. **Tech Lead (Part-Time Advisory) — Skydropx** · *Jul 2025 – Mar 2026 · Remote*
   - Led a part-time advisory engagement for a 5-engineer team, owning technical direction, engineering execution, and Agile/Scrum cadence to turn around inconsistent delivery into a predictable cadence.
   - Partnered with Engineering Managers on system design and cross-functional roadmap decisions, aligning architecture with business priorities.
   - Mentored a developer on the team who subsequently transitioned into a Tech Lead role.
   - Introduced AI-assisted engineering workflows for technical documentation, unit test generation, and RuboCop/Sorbet resolution.
   - *Stack:* Ruby on Rails, PostgreSQL (multi-tenant), ViewComponent, TypeScript, Vite, Docker, Kafka (Karafka), Message Queues, Redis, Sidekiq, Sorbet, AWS, Semaphore CI.

3. **Full-Stack Software Engineer (Ruby on Rails & Vue.js) — BairesDev** · *Oct 2021 – Oct 2022 · Remote*
   - Owned end-to-end delivery from PO requirements to launch for a life insurance platform that sold its first policies during tenure, including core external provider integrations.
   - *Stack:* Ruby on Rails, Vue 3, Tailwind CSS, RSpec, Capybara, FactoryBot, Sidekiq, Redis, ActiveAdmin, Storybook.

4. **Mid-Level Full-Stack Developer — Teravision Technologies** · *May 2021 – Oct 2021 · Remote*
   - Modernized Versapay's legacy Ruby on Rails ARC platform for improved reliability and maintainability.
   - *Stack:* Ruby on Rails, RSpec, Docker, JavaScript.

5. **Mid-Level Backend Developer (Ruby on Rails) — TEAM International** · *Sep 2020 – May 2021 · Remote*
   - Owned backend development for IndigoAg, optimizing production APIs and integrating AWS, Docker, and CircleCI into deployment pipelines.
   - *Stack:* Ruby on Rails, PostgreSQL, AWS, Docker, CircleCI.

6. **Backend Developer — Koombea** · *Jun 2018 – Sep 2020 · Barranquilla, Colombia*
   - Designed and delivered Rails backends across multiple client engagements, notably the e-commerce backend for a leading Colombian furniture retailer expanding to every major city nationwide.
   - *Stack:* Ruby on Rails, Sidekiq, Pundit, JWT, Devise, AASM, Shopify, ActionCable.

7. **Earlier & Advisory Experience** · *Jan 2015 – Dec 2022 · Remote & Colombia*
   - **Lead Web Developer & External Technical Advisor — Secretariat of Culture, Heritage & Tourism of Barranquilla** (*Jan 2017 – Jun 2018 Full-Time; Jul 2018 – Dec 2022 Part-Time Contractor via partner foundations*): Built and sustained a citizen-facing Rails administrative and educational platform (~150,000 users since 2017) plus a cultural grants portal; after transitioning to advisor, hired and mentored an on-site engineer while owning technical requirements intake and release reviews.
   - **Web Developer — Universidad del Norte & Freelance** (*Jan 2015 – Dec 2016*): Built Rails educational web apps for university teaching staff.

---

### Projects

**Ankora — Personal Finance & AI Ingestion Platform ([ankorafinance.com](https://ankorafinance.com))** · *Live in Production · 2026 – Present*  
*Solo-Built Multi-Tenant Platform · Web/PWA, iOS & Android*

- Architected and operate a live Rails 8.1 / Ruby 4.0 multi-tenant platform (interactive landing preview & invite-only beta) across 4 deployable surfaces (Web/PWA, Cloudflare Worker, iOS App Store, and signed Android APK), enforcing forced PostgreSQL Row-Level Security across **35+ tables**, **70+ AES-256-GCM encrypted columns** (HKDF-SHA256), keyed HMAC blind-index digests, OAuth 2.0 / WebAuthn Passkeys / MFA (TOTP), per-device token revocation/re-pairing, and rate limiting.
- Built a resilient 5-channel ingestion pipeline supporting **10+ financial & wallet issuers** (native iOS/Android push, iOS Shortcuts, Gmail, Telegram, and PDF bank statements) with a **50 ms deterministic L1 budget** and **Cloudflare Workers** as an edge security boundary (HMAC-signed requests, anti-replay KV nonces, two-phase zero-downtime credential rotation).
- Engineered multimodal LLM extraction and adaptive multi-bank pattern recognition on **Cloudflare Workers AI** (Whisper speech-to-text, Llama Vision OCR, and structured JSON extraction) with fail-closed PII redaction before inference, deterministic issuer-conflict detection, cross-channel deduplication, and human-in-the-loop review queues.
- Backed production operations with **7,500+ automated tests** across the monorepo (Rails Minitest, Cloudflare Worker, iOS, and Android), Sentry monitoring, Architecture Decision Records (ADRs), Chrome DevTools Protocol (CDP) mobile system tests, automated CI privacy/classification gates, and self-hosted CI/CD runners powering continuous web deployments and automated App Store & signed APK mobile releases.
- *Stack:* Ruby 4.0, Rails 8.1, PostgreSQL (RLS), Solid Queue, Hotwire, Tailwind CSS v4, Cloudflare Workers & Workers AI, R2, Heroku, Sentry, Minitest, GitHub Actions, REST `/api/v1`.

---

### Core Technologies

- **Backend & Data:** Ruby, Ruby on Rails, Sinatra, Elixir, PostgreSQL (RLS, SQL query optimization), Sidekiq, Solid Queue, Background Jobs, Redis, Kafka (Karafka), Message Queues, REST APIs, Sorbet, Salesforce (Restforce).
- **AI & Automation:** Cloudflare Workers AI, LLM structured extraction, Whisper speech-to-text, Vision OCR, PII redaction, deterministic guardrails, human-in-the-loop workflows, AI-assisted multi-agent engineering workflows (Claude Code, Gemini / Antigravity), agent-agnostic context handoff & cross-model review.
- **Frontend & Mobile:** Hotwire (Turbo/Stimulus), ViewComponent, TypeScript, Vue.js, Tailwind CSS, iOS/Android API integration.
- **Infra, Security & Quality:** Docker, AWS, Heroku, Cloudflare Workers/R2, GitHub Actions, Semaphore CI, Automated CI Privacy/Quality Gates, Sentry, RSpec, Minitest, Capybara, FactoryBot, RuboCop, Brakeman, OAuth 2.0, MFA, WebAuthn/TOTP, Rate Limiting, Code Review, Agile/Scrum, Jira.

---

### Education & Languages

- **B.Eng. in Computer Engineering** — Universidad del Norte, Barranquilla, Colombia (*2012 – 2016*)
- **Languages:** Spanish (Native) · English (Professional Working Proficiency)
