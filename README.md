<div align="center">

# Ikrame Ibn Hayoun

**Data, AI & Software Engineer**

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-ikrame.dev-4A0E0E?style=for-the-badge&labelColor=1A1A1A)](https://ikrame.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ikrame--ih-4A0E0E?style=for-the-badge&logo=linkedin&logoColor=F5F1EB&labelColor=1A1A1A)](https://www.linkedin.com/in/ikrame-ih/)
[![Email](https://img.shields.io/badge/Email-write_me-4A0E0E?style=for-the-badge&logo=gmail&logoColor=F5F1EB&labelColor=1A1A1A)](mailto:ikihga2223@gmail.com)

<!-- DEVTO-FOLLOWERS-COUNT:START -->
[DEV.to](https://dev.to/ikrame-ih) followers: **274**
<!-- DEVTO-FOLLOWERS-COUNT:END -->

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)

</div>

---

Data, AI and Software Engineer in Málaga, open to remote or hybrid. I bring engineering rigor to data, AI and software projects: data quality from ingestion, models evaluated with real metrics, and software tested and deployed with CI/CD. +3 years of professional experience and production projects. I build with Python and SQL, REST APIs, ETL pipelines with Spark and Kafka, machine learning and generative AI with LLMs and agents, always backed by tests and evals.

Applied AI starts with **ReckonFlow**: structured LLM outputs through closed schemas, deterministic validation in code, and zero authority for the model to approve or pay. I work from written specs, with AI-assisted coding and a human merge (Spec-Driven Development).

Detailed write-ups and screenshots live on [ikrame.dev](https://ikrame.dev).

### Python Backends & SaaS

- **[ReckonFlow](https://github.com/ikrame-ih/reckon-flow)**: Expense and bank reconciliation REST API for corporate travel. Append-only double-entry ledger, Redis idempotency keys, PostgreSQL row locks (`FOR UPDATE`), background LLM receipt extraction (HTTP 202), and hybrid reconciliation with SQL, RapidFuzz, vector similarity computed in Python (deterministic hashed-token vectors in JSONB; pgvector-ready) and RRF (Reciprocal Rank Fusion).  
  [API Docs (Live)](https://reckon-flow.onrender.com/docs)

- **Validata**: B2B SaaS that verifies Spanish companies against the BORME (Official Gazette of the Commercial Registry). Batch lookup by company name: the system infers the name column, keeps the original columns on export and flags REVISION_SUGERIDA when the legal form does not match (S.L. vs S.A.). Python, FastAPI, Celery, Redis atomic quotas, PostgreSQL, React, HMAC download tokens, and Stripe Checkout in test mode. Co-developed with [Jairo García Antolín](https://jagardev.com/): we started with me on the frontend and Jairo on the backend; over time he planned and decided and I implemented both front and back.  
  *Private repository*

### Published Tools

- **[import-resolve-cli](https://github.com/ikrame-ih/import-resolve-cli)**: CLI and Git merge driver that resolves Python import conflicts. Zero runtime dependencies, atomic writes, syntax validation, 40 tests, and a CI/CD release workflow with pytest, mypy, and Ruff. Published on [PyPI](https://pypi.org/project/import-resolve-cli/).
- **[english-spanish-web-localization](https://www.skills.sh/ikrame-ih/english-spanish-web-localization/english-spanish-web-localization)**: Agent skill with public source on [skills.sh](https://skills.sh). `locale_guard` validates tone and formatting across JSON catalogs (en-GB, en-US, es-ES, es-419).

### Other Work

- **[Live Event Radar](https://github.com/ikrame-ih/live-event-radar)**: Real-time venue operations dashboard. Next.js, React 19, TypeScript, and pure telemetry state derivations with Zustand.  
  [Live Demo](https://live-event-radar.vercel.app)
- **[MyPlaythrough](https://github.com/ikrame-ih/my-playthrough)**: Video game library manager with community features. Full-stack PERN application (PostgreSQL, Express, React, Node.js, Docker Compose, Vitest), 43 Vitest tests. Final project for the Higher Vocational Degree in Web Application Development (DAW), graded 10/10.  
  [Live Demo](https://my-playthrough.vercel.app)
- **Málaga Onboarding**: Relocation guide for expats joining the PTA (Andalusia Technology Park). Deterministic, LLM-free production plan engine (topological sort, €0 inference), with three local LangGraph.js and Groq agent workflows for content research and fact-checking, UX audits and user-needs analysis.  
  [Live Demo](https://malaga-onboarding.pages.dev/)

---

<div align="center">

### Stack & Tooling

**Backend:** Python, FastAPI, PostgreSQL, MySQL, Redis, Celery, SQLAlchemy, Alembic, Pydantic, JWT, REST APIs, SQL, Node.js / Express  
**Applied AI:** LLMs, PydanticAI, Groq, LangChain, LangGraph.js, hybrid retrieval / RRF, structured outputs, closed schemas, prompt engineering, guardrails against prompt injection, Spec-Driven Development (SDD)  
**Delivery & Ops:** pytest, mypy, Ruff, Docker, Docker Compose, GitHub Actions CI/CD, Prometheus, React, TypeScript, Vitest  
**Coursework in progress:** Specialization Course in Artificial Intelligence and Big Data (vocational master's, Máster FP), IES Zaidín-Vergeles, Sep 2026 to present. Machine learning, deep learning, big data with Hadoop and Spark, NoSQL, natural language processing and responsible AI.

<img src="https://skillicons.dev/icons?i=python,postgres,redis,docker,githubactions,react,typescript,nodejs&theme=light" alt="Stack icons" />

</div>
