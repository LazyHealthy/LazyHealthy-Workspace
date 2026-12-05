# 24 — System Architecture & Module Boundaries
v0.1 | Proposed

```mermaid
flowchart LR
 W[Web React] --> API
 M[Mobile Expo] --> API
 ID[OIDC provider] <--> API
 subgraph LH[LazyHealthy backend codebase]
 API[ASP.NET Core API / BFF] --> APP[Application use cases]
 APP --> DOM[Domain modules]
 DOM --> PG[(PostgreSQL)]
 APP --> PG
 PG --> WK[Worker / job dispatcher]
 WK --> APP
 WK --> AD[Provider adapters]
 end
 AD --> AI[AI service]
 AD --> GC[Google Calendar]
 AD --> PN[Push delivery]
 APP --> S3[Media storage]
```
API and worker are two host processes of the same modular backend, sharing domain/application libraries and database, not independent microservices. In development can cohost; production split isolates long AI calls from HTTP latency. Public HTTPS entry, DB/private worker network, media access controlled. No client calls AI with secret or writes DB directly.

## Module ownership
| ID | Module | Owns (logical, not final tables) | FR |
|---|---|---|---|
| MOD-01 | Identity & Profile | Account link, preferences, health profile, constraints, consent | 001,002,006,044 |
| MOD-02 | Goals & Planning | Goal, validated plan versions, section approvals, generation job metadata | 003–010,038 |
| MOD-03 | Calendar | Event/occurrence, recurrence, conflict, task log | 011–015 |
| MOD-04 | Catalog & Nutrition | Approved foods, recipes, exercise definitions/media, nutrient calculation; meal plan/log | 005,016–020,028 |
| MOD-05 | Pantry & Shopping | Lots, stock movements, reservations, shopping coverage/purchases | 023–027 |
| MOD-06 | Budget & Expenses | Period budget, actual transactions, cost allocations | 021,022 |
| MOD-07 | Workout | Program/phases, sessions, sets/actuals, equipment | 029–032 |
| MOD-08 | Progress & Lifestyle | Habits, measurements, trends, check-in feedback | 033–037 |
| MOD-09 | Integrations | Google consent/mapping/sync jobs, provider adapters | 039–041 |
| MOD-10 | Notifications | Preferences, device registrations, delivery records | 042 |
| MOD-11 | Platform | Authorization policy, idempotency, audit, outbox, dashboard read composition, cross-client versions | 043–046 |
 
Catalog owns shared definition versions; personal plans/logs snapshot quantities and versions, not mutate library. Module ownership enforced by code references and tests. Shared kernel only primitive value objects, clock, identity ID, result/event contracts. Commands/queries via application interfaces; no direct write into another module's repository. Cross-module operations use explicit coordinator and one transaction where invariants demand it (plan apply, purchase, meal change). Shared database schemas per module; initial single EF unit of work with module-specific mappings is a practical proposal; don't split DbContexts if it complicates atomic workflow without reason. External calls only after commit or during read-only candidate generation.

## Solution layout (proposed)
```text
LazyHealthy-Backend/
  src/
    LazyHealthy.Api/                 # controllers, auth, BFF, composition
    LazyHealthy.Worker/              # jobs, outbox dispatcher
    LazyHealthy.SharedKernel/
    Modules/
      Planning/
        Domain/
        Application/
        Infrastructure/
        Contracts/
      Calendar/ ...
      Nutrition/ ...
    LazyHealthy.Persistence/         # EF mapping, migrations, transaction composition
  tests/
    Unit/
    Integration/
    Architecture/
    Contract/
```
Within modules: Domain has no EF/HTTP/AI dependencies; Application references Domain and ports/contracts; Infrastructure implements ports; API/Worker compose via DI. Use case handlers organize features; no mandatory MediatR/CQRS framework or generic repository. Read models can use projected no-tracking queries; commands validate domain invariants. Avoid event sourcing for MVP; audit/version history sufficient.
 
## Runtime interactions
- UI requests date-range projection; one stable activity ID appears in daily and weekly views.
- Generate plan job returns 202/job ID; status poll; worker validates and persists draft batches; explicit apply creates live records transactionally.
- Meal change preview is read-only; confirmation verifies versions and applies calendar/stock/shopping effects; completed logs and paid cash retained.
- Worker consumes outbox IDs, not raw sensitive job payloads; provider delivery eventual, internal transaction immediate.
 
## Traceability
Module table maps all FRs; crosscutting NFRs mapped in document 29. Physical ERD and endpoints deferred to Phase 5. P2 open decisions remain explicit.
