# Tiago Colo

Software Engineer · Montevideo, Uruguay

I build customer operations automation, zero-trust LLM backends (RAG, intent routing, evaluation harnesses), and offline-first TypeScript applications.

- Email: `colotiago8@gmail.com`
- LinkedIn: https://www.linkedin.com/in/tiago-colo-640057402/
- Live AI Demos: [CrediDesk](https://credidesk-core.vercel.app) · [VeriRAG](https://verirag-demo.vercel.app)

## Selected Projects

| Project | Focus | Highlights |
|---|---|---|
| [credidesk](https://github.com/tiagoccepp/credidesk) | AI Support & Sales Automation | 11-intent deterministic-first router, OTP auth gate, HMAC-signed session memory, 48-case eval harness (`100%` vs `31.3%` baseline), [live demo](https://credidesk-core.vercel.app) |
| [rag-docs-assistant](https://github.com/tiagoccepp/rag-docs-assistant) | Grounded Enterprise RAG | Hybrid BM25 + dense retrieval (RRF), verbatim quote offset verification, pre-retrieval RBAC, indirect injection sanitizer, 1-click PDF/DOCX ingestion, [live demo](https://verirag-demo.vercel.app) |
| [support-agent-tools](https://github.com/tiagoccepp/support-agent-tools) | Multi-Agent Orchestration | Triage, support, onboarding, and escalation handoffs with explicit tool-use loop and PII guardrails |
| [ticket-triage-ai](https://github.com/tiagoccepp/ticket-triage-ai) | Confidence-Gated Routing | Ticket classifier that auto-routes high-confidence items and queues uncertain or risky cases for human review |
| [fieldcrm](https://github.com/tiagoccepp/fieldcrm) | Full-Stack Offline-First CRM | React, TypeScript, Express, PostgreSQL, offline outbox sync, Stripe/Twilio webhooks |
| [support-ops-dashboard](https://github.com/tiagoccepp/support-ops-dashboard) | Operations Console | Next.js + TypeScript unified workbench for RAG, agent trajectories, and triage queues |
| [offline-outbox-js](https://github.com/tiagoccepp/offline-outbox-js) | Sync Primitives | Zero-dependency TypeScript offline mutation queue with backoff, jitter, and conflict resolution |

## Engineering Approach

- **Deterministic code over model guesswork:** Models classify and draft; code handles authentication, authorization, arithmetic (`Decimal`), and state mutations.
- **Spec-driven and test-gated:** Repositories include written specifications, decision records, strict type checking, secret scanning, and automated test/eval suites in CI.
- **Defense in depth:** PII redaction before model/log boundaries, prompt-injection firewalls, citation verification, and bounded token/cost controls.

## Core Stack

- **Backend & AI:** Python 3.12, FastAPI, Pydantic, SQLite/PostgreSQL, hybrid search (BM25 + embeddings), LLM evaluation harnesses
- **Frontend:** TypeScript, React, Next.js, Vite
- **Infrastructure & Quality:** Docker, GitHub Actions CI, `ruff`, `mypy`, `pytest`, `vitest`, Vercel
