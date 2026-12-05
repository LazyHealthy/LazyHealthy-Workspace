# 23 — Technology Stack & Architecture Decision Records
v0.1 | Proposed | 05/12/2026

| Area | Recommended | Rationale / alternatives |
|---|---|---|
| Web | React + TypeScript + Vite; Tailwind/shadcn; TanStack Query; Recharts | SPA with same-origin API/BFF, rich calendar; Next.js if SSR becomes necessary |
| Calendar UI | FullCalendar evaluation or custom proportional grid | Spike 1/3/4/5h and activity-boundary axis, accessibility and license; not assume plugin solves custom view |
| Mobile | React Native + Expo, Android/iOS | TypeScript across clients, native notifications; Flutter/.NET MAUI alternatives; actual OS/build constraints open |
| Backend | ASP.NET Core .NET 10 LTS, C# | Familiar C#; support through 14 Nov 2028; current security patches |
| Data | EF Core 10 + Npgsql 10, PostgreSQL 18 candidate | Relational transactions/constraints; validate provider/database compatibility; no MongoDB needed |
| Auth | Standards-based OIDC/OAuth code flow + PKCE; ASP.NET Core authorization | Evaluate managed IdP or vetted server with Identity user store; no home-grown token issuer |
| API | REST / OpenAPI, generated TypeScript clients | Shared contract, independent UI; versioned DTOs |
| AI | OpenAI Responses API via server adapter and strict structured outputs | Candidate only; model configurable, no model version committed |
| Jobs | Hangfire + community PostgreSQL storage candidate | Durable jobs; compatibility/license/locking spike before selection; alternative DB-backed worker |
| Integration | Google Calendar API; Expo Notifications | Provider adapters, scoped OAuth, push opt-in |
| Media | S3-compatible object storage | Approved catalog assets; signed/private URL if private, no user photos required in MVP |
| Testing | xUnit, Testcontainers, Vitest, Playwright, RN Testing Library, Maestro | Unit, integration and client flows; verify platform support |
| Operations | Docker, GitHub Actions, managed DB, OpenTelemetry | Portable development; hosting provider/cost pending |
 
## ADRs (all Proposed, not Approved)
| ID | Decision | Alternatives rejected for now / tradeoff |
|---|---|---|
| ADR-001 | Modular Monolith, same backend codebase API/worker hosts | Microservices add distributed transactions and operations; enforce module boundaries to prevent tightly coupled monolith |
| ADR-002 | Clean dependency rule, module use cases and owned data | Global generic repository or pure CRUD layers obscure domain invariants; avoid unnecessary abstractions |
| ADR-003 | PostgreSQL relational source of truth, one physical DB initially | Separate DB per module makes cross-module atomic operations hard; use schemas and ownership |
| ADR-004 | React Web + Expo Mobile, shared OpenAPI client contract | PWA only does not fulfill mobile scope; separate native apps increase maintenance |
| ADR-005 | Standards-based auth; browser same-origin secure cookie/BFF, mobile code+PKCE | Browser long-lived tokens in localStorage or homemade JWT issuer rejected |
| ADR-006 | AI candidate adapter + deterministic calculations/validator | Direct AI calendar/DB writes or raw text as source of truth rejected |
| ADR-007 | Durable jobs + transactional outbox, at-least-once processing | Synchronous external API during DB transaction and fire-and-forget in memory rejected |
| ADR-008 | Internal calendar authoritative for app-managed tasks, external sync via mappings | Full bidirectional policy pending P2-D05; never overwrite unrelated events |
| ADR-009 | Versioned plan snapshot, full-duration batch generation, explicit apply | Rolling 7 days violates approved D-10; no partial readiness |
| ADR-010 | Monorepo per backend codebase, separate Web/Mobile repos, workspace docs | One giant repo possible; separation adds contract coordination; no repos created yet |
| ADR-011 | Object storage for approved assets; no user media in MVP | DB blobs/AI-generated exercise guidance not default |
| ADR-012 | Online-first clients, version checks, no silent offline writes | Offline-first conflict engine deferred pending P2-D08; preserve MVP access online |

## Verified technical references (consulted 05/12/2026)
- Microsoft .NET support policy: https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core
- Microsoft common web architectures: https://learn.microsoft.com/en-us/dotnet/standard/modern-web-apps-azure-architecture/common-web-application-architectures
- Npgsql EF Core 10: https://www.npgsql.org/efcore/release-notes/10.0.html
- OpenAI structured outputs: https://developers.openai.com/api/docs/guides/structured-outputs
- Hangfire job best practices: https://docs.hangfire.io/en/latest/best-practices.html
- Expo notifications: https://docs.expo.dev/versions/latest/sdk/notifications/
- ASP.NET JWT validation: https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication?view=aspnetcore-10.0
Package versions (other than proposed major runtime/provider), hosting prices, licenses and real compatibility tests are not finalized. No claim that these technical references validate clinical or nutritional safety.
