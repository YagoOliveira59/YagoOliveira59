<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Yago Oliveira, Tech Lead and Senior Software Engineer" src="./assets/header-light.svg" width="100%">
</picture>

<p>
  <a href="https://yagooliveira59.github.io/"><b>Case studies</b></a> &nbsp;·&nbsp;
  <a href="https://yagooliveira59.github.io/security-platform/">Security platform</a> &nbsp;·&nbsp;
  <a href="https://yagooliveira59.github.io/device-platform/">Device platform</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/yagooliveira599/">LinkedIn</a>
</p>

---

### `001` / CASE STUDIES

Both repositories are private. Each link below is a design doc: the problem, the architecture, the key decisions and what each one cost, the measured results and the known limits.

| Study | Scope | Key metrics |
| :--- | :--- | :--- |
| [**Security engineering platform**](https://yagooliveira59.github.io/security-platform/) | Deterministic AppSec evidence engine: source code (AST), scanner output (SARIF), live probes and documents mapped to 95 controls across 14 frameworks. AI agents connect through MCP, behind a grounding guard that checks every cited ID. | **96–100%** gap detection · **92–100%** precision · **0** silent zeros in CI · [benchmark data](https://github.com/YagoOliveira59/security-platform-benchmark) |
| [**Multi-tenant SaaS for connected devices**](https://yagooliveira59.github.io/device-platform/) | Built solo: Express 5 API, two React dashboards and an offline-first device app. Time-partitioned PostgreSQL, deduplication by unique event ID and zero-traffic canary releases on Cloud Run. | **~8 days** offline, no event lost · **1,530** tests in CI · **0%** traffic before the smoke test |

---

### `002` / SELECTED PRODUCTION WORK

- **Mog Design Brasil** *(Tech Lead, now consultant)*: led the architecture and built most of a digital signage platform for cinemas in 13 countries, with thousands of connected players (.NET, CQRS, SQL Server, Vue 3). As a consultant, cut API response time from **~2 s to 200–400 ms** with database indexing and leaner payloads.
- **Abbiamo** *(Tech Lead and Senior Software Engineer)*: tech lead for a 30+ service logistics SaaS (NestJS, React, AWS Lambda, SQS). Unified login for 4 products with Amazon Cognito SSO, built RBAC with 7 roles and a shadow mode, designed a 10+ carrier integration hub over SQS FIFO queues, and root-caused 20+ production incidents (Datadog, Sentry).
- **Inspira** *(Full Stack Developer)*: built the subscriptions and billing service (Express, Prisma, PostgreSQL) and its audit trail end to end: PostgreSQL triggers with field-level diffs, actor and trace ID, plus integrity checksums. Integrated it with the GraphQL API (Apollo Server, MongoDB) to enforce per-plan quotas, and set up unit, integration and E2E tests.

---

### `003` / PUBLIC REPOSITORIES

- [`security-platform-benchmark`](https://github.com/YagoOliveira59/security-platform-benchmark) [![score](https://github.com/YagoOliveira59/security-platform-benchmark/actions/workflows/score.yml/badge.svg)](https://github.com/YagoOliveira59/security-platform-benchmark/actions/workflows/score.yml): blind labels, engine output and a dependency-free scorer behind the security platform's numbers. CI recomputes them and checks every cited file:line at the pinned commits.
- [`rest-boilerplate`](https://github.com/YagoOliveira59/rest-boilerplate) [![CI](https://github.com/YagoOliveira59/rest-boilerplate/actions/workflows/ci.yml/badge.svg)](https://github.com/YagoOliveira59/rest-boilerplate/actions/workflows/ci.yml): REST API template with Clean Architecture, Express 5, Prisma and OpenTelemetry.
- [`graphql-boilerplate`](https://github.com/YagoOliveira59/graphql-boilerplate) [![CI](https://github.com/YagoOliveira59/graphql-boilerplate/actions/workflows/ci.yml/badge.svg)](https://github.com/YagoOliveira59/graphql-boilerplate/actions/workflows/ci.yml): GraphQL API template with Apollo Server 5, MongoDB and Firebase Auth.
- [`yagooliveira59.github.io`](https://github.com/YagoOliveira59/YagoOliveira59.github.io): source of the case-study site.

---

### `004` / STACK

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js · TypeScript · Express 5 · NestJS · .NET (ASP.NET Core, CQRS) · REST · GraphQL · Zod · Prisma · TypeORM |
| **Data & messaging** | PostgreSQL · SQL Server · MySQL · MongoDB · Redis · Amazon SQS · Pub/Sub · RabbitMQ · Kafka · Socket.IO |
| **Frontend & devices** | React 19 · Next.js · Vue 3 / Quasar · Nuxt · Tailwind CSS · IndexedDB · Tauri |
| **Cloud & observability** | AWS (Lambda, SQS, Cognito) · Google Cloud (Cloud Run) · Azure · Docker · GitHub Actions · OpenTelemetry · Datadog · Sentry |
| **AppSec & AI** | OWASP · ISO 27001 · LGPD · CodeQL · Semgrep · Trivy · KICS · MCP · RAG · Claude / OpenAI / Gemini APIs |

---

<sub>The production code is private; the walkthrough is not. Message me on <a href="https://www.linkedin.com/in/yagooliveira599/">LinkedIn</a> or at ygocontato@gmail.com for a live architecture walkthrough.</sub>
