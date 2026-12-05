# 28 — DevOps & Repository Strategy
v0.1 | Proposed

## Repositories
| Repository | Contents | Status |
|---|---|---|
| LazyHealthy-Workspace | Requirements, design, ADRs, diagrams, backlog and review | Exists |
| LazyHealthy-Backend | ASP.NET Core API, worker, modules, EF migrations, OpenAPI, tests, Dockerfiles | Proposed, not created |
| LazyHealthy-FrontEnd-Web | React/TS, design tokens/components, calendar, test suite | Proposed, not created |
| LazyHealthy-Mobile | React Native/Expo, native config, secure auth/push, tests | Proposed, not created |
No additional infra repo until complexity justifies it. Backend publishes versioned OpenAPI artifact; clients generate typed clients and run contract checks. Do not hand-copy DTOs or share DB access. Keep dependency lockfiles and exact supported versions. No personal health data, API secrets, OAuth refresh tokens, private media in public repositories. Recommend private application repos pending PO choice.

## Environments
| Environment | Topology | Data |
|---|---|---|
| Local | Docker Compose PostgreSQL + API + worker; web dev server; Expo development build/device | Synthetic fixtures, fake AI/calendar/push by default |
| CI | Ephemeral containers, build/tests and mock provider contracts | Synthetic test data only |
| Staging | Isolated API/worker, separate DB, storage and provider test credentials | Synthetic or appropriately approved test data, restricted access |
| Production | HTTPS reverse proxy/load balancer, API, worker, managed PostgreSQL, object storage, secret manager, telemetry | Restricted production; retention/backup policies |

Start with one API and one worker deployment where resources allow; scale independently within same codebase. No Kubernetes, Kafka, Redis or microservices required in MVP; add only measured need. Redis optional caching later; PostgreSQL authoritative. Managed hosting provider, domain, region, cost and legal/privacy review open.

## CI/CD
PR: restore locked deps → lint/format/build → unit → integration with PostgreSQL → architecture and OpenAPI contract → client tests → secret/dependency scan → build images/artifacts. Require review and passing required checks once branch protection configured. No deploy on arbitrary PR. On approved main release: immutable tag/image → staging migration job (single runner) → smoke and E2E → manual production approval → backup/restore readiness, backward-compatible migration → deploy API/worker → smoke/monitor → rollback app if safe; destructive DB change needs explicit recovery plan. No auto migrations by every API instance; expand/contract for schema change. Expo build credentials isolated; Android/iOS distribution, signing and app-store review separate. 
   
## Observability and operations
OpenTelemetry logs/metrics/traces with correlation IDs, HTTP p95, DB connection/lock time, queue age, job success/coverage and token use/cost (no raw prompts), sync retries/conflicts, reminder failures. Alert thresholds based on pilot load. Backups encrypted, restore tested; RPO 24h/RTO 8h are SRS proposals to validate. No production SLA or price commitment yet. 
   
## Implementation sequence
1. Phase 5 logical/physical ERD + API contracts + migrations plan.
2. Foundation repos and local CI skeleton, auth provider spike, versioned safety/catalog sources.
3. Calendar and catalog, pantry/expense transactional flows, workout.
4. AI job and review/apply, Google integration, mobile parity, notifications/progress.
5. Release gates: safety/security, data/media rights, load, accessibility, backup and real device tests. All approved MVP scope retained; incremental delivery is not feature deferral.
