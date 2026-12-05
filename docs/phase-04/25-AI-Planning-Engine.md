# 25 — AI Planning Engine
v0.1 | Proposed | FR-003–010,017,029,032,037,038,045
No medical rules invented. Production actionable plans blocked until reviewed safety methodology, eligibility and catalog sources are available. Structured outputs enforce supported schema shape, not factual correctness or safety.

```mermaid
sequenceDiagram
 participant U as Web/Mobile
 participant API as API
 participant DB as PostgreSQL
 participant W as Worker
 participant AI as Candidate AI
 U->>API: Request full-duration draft
 API->>DB: Snapshot + job + outbox
 API-->>U: 202 / job ID
 W->>DB: Claim job and read verified context
 loop Date batches (internal)
 W->>AI: Minimized inputs + allowed IDs + schema
 AI-->>W: Candidate or refusal/error
 W->>W: Parse, recalculate and validate
 W->>DB: Save validated staging batch
 end
 W->>W: Cross-batch coverage and global constraints
 W->>DB: ReadyForReview or Failed/NeedsInput
 U->>API: Read draft and select sections
 U->>API: Explicit confirm version + idempotency
 API->>DB: Atomic apply + outbox
 API-->>U: Applied / external sync pending
```

## Pipeline
1. Goal/profile/constraints snapshot (version, local timezone, inclusive dates). Screen using reviewed rules. Missing required data -> NeedsInput; unsupported goal -> block with explanation. Nutrition service computes targets from versioned method; no hardcoded deficit for all goals.
2. Build master outline: nine sections and phases, meal mode, fixed activities, rest, shopping cadence, equipment, budgets. Use catalog only approved versions. User's custom target preserved if safe.
3. Partition dates into internal chunks e.g. 7–14 days as initial tuning hypothesis. Not a visible rolling plan; whole selected duration must be represented. Each chunk gets phase goals, relevant prior constraints, remaining budget horizon, catalog options and typed schema. Deterministic schedule allocator and nutrition/portion calculator own exact quantities; AI proposes candidates and explains alternatives. Do not send entire raw calendar, names, account IDs or detailed health history unnecessarily.
4. Persist staging by job ID + batch index + input hash; resume validated batches on retry, invalidate if snapshot/rules changed. Bound attempts, per-user concurrent jobs, token/cost budgets; cancel between calls; timeout, refusal, malformed or truncated outputs explicit. No provider call while transaction open.
5. Validate each candidate and whole plan: schema/types/IDs, date coverage, duplicates, time overlap and duration, allergy/restriction, unit conversions, nutrition from catalog, budget, exercise readiness, cross-batch progression/rest, shopping forecasts and nine-section completeness. Invalid result gets bounded repair or failed/needs input. Budget constraint classification and safety tolerances open. No fabricated data when price/calorie unknown.
6. Mark ReadyForReview only after all required components valid. Store model/schema/prompt template version, data and rules version, metrics (redacted), validation findings; keep sensitive content under account policy not logs. Review displays coverage, sections, date ranges, predicted costs and uncertainty. Apply rechecks current inputs/calendar/stock/version and explicit dependencies, atomic transaction, no auto-sync without consent.
7. Weekly check-in / changes generate new future-only draft using logs/missingness; keep past actual and baseline. Never compel diet/exercise compensation. Partial approvals retain unaccepted sections as draft.

## Candidate contract example (illustrative, not finalized JSON schema)
```json
{
 "schemaVersion":"1",
 "batchIndex":0,
 "dateFrom":"2026-12-07",
 "dateTo":"2026-12-07",
 "days":[{"date":"2026-12-07","mealCandidates":[{"slot":"lunch","recipeVersionId":"catalog-fixture-001","mode":"HomeCooked"}],"workoutCandidate":{"type":"Rest","exerciseVersionIds":[]},"activities":[]}],
 "warnings":[]
}
```
Example only one day, not a complete plan or health prescription. Real schema enforces required fields, supported schema subset, bounded arrays and explicit enums; rejects unapproved IDs. Backend adds final amounts, times, nutrient estimates, cost and source provenance. AI cannot choose database IDs outside allowed catalog. Prompt injection defense: external text data treated as untrusted, no tools that mutate state, no secrets, allowed IDs and independent validation. Use plain safe text rendering, not raw HTML.
 
## Job lifecycle
Queued → Running → ReadyForReview / NeedsInput / Failed / Cancelled. Progress = validated unique date coverage / requested days; final cross-check pending shown separately, not declare ready at 100% staging. Job claim leases and heartbeat/recovery; optimistic version check; duplicate enqueue uses idempotency. Fairness/rate limit and dead-letter review. Use synthetic fixtures for 1 day, multi-month, leap day, invalid allergy, timeout, unknown prices, conflicting schedule and partial acceptance.
 
## Cost planning
Total estimated generation cost = sum(input tokens × input rate + output tokens × output rate) across calls + retries. Rate per token/model verified at selection; no invented price or quota. Measure token use and p95 time in spike. No unbounded duration promise; capacity limit set by test with PO review, never silently truncate.
 
Reference: OpenAI structured outputs https://developers.openai.com/api/docs/guides/structured-outputs and Responses API https://developers.openai.com/api/reference/resources/responses/methods/create.
