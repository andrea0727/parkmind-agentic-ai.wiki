# ParkMind — Implementation Backlog v2.3

**Basis:** ParkMind Architecture v2.2 (Working Baseline)
**Supersedes:** Backlog v2.2
**Estimation assumption:** developer is already familiar with Python and LangGraph and uses code-assistants routinely for scaffolding, boilerplate, test generation, refactoring, typing, documentation and straightforward integration work. Estimates are **active engineering hours** and include implementation, code review, debugging, basic testing and integration; they exclude project-management meetings and presentation work.

> **Estimation note:** code-assistants reduce repetitive implementation effort substantially, but they do not remove the need for architectural decisions, provider/API validation, debugging, integration testing, evaluation design or safety review. Complex core logic therefore receives a smaller reduction than boilerplate-heavy work.

> **Review pass (2026-09-15).** Reconciled with architecture C23; affected items carry `**[v2.3 · C23]**`. No estimate changed.

> **Review pass (2026-09-24).** One Done-when bullet added to P0-35, from the PR #57 (P0-12) review: the `session_only` accessibility store is process-local, so the API layer must own the multi-worker answer. It is marked `**[v2.3 · decided 2026-09-24]**`. No estimate changed.

> **Review pass (2026-09-27, agreed 2026-09-28).** P0-17..P0-35 reconciled with the code on `main` (P0-07..P0-12) and the reviews of PRs #61, #62 and #63. New item **P0-26a** (split from P0-26 and sequenced before P0-16). Changed descriptions, dependency lines and Done-when bullets end with `**[2026-09-28]**`. No total changed: P0-26's 7 h is split into P0-26a (4 h) and P0-26 (3 h).
>
> **Pending decisions** (named explicitly in the items that depend on them):
> - **Per-attraction operating windows.** Meet-and-greets are open for a window (e.g. 09:00–17:30), but §33 has no per-attraction hours and `LiveContext.showtimes` holds instants only. Needs an ADR and a §49 entry.
> - **Per-reading freshness.** ThemeParks `lastUpdated` can be months old, but `WaitEstimate` has no timestamp, so a stale reading looks current. Needs an ADR and a §49 entry.
> - **`Event` contract fix** (P0-05 follow-up). `EventType` lacks `ATTRACTION_AVAILABLE`; `delta_minutes` / `minutes_behind` are `int` (§33: `float`); `affected_hours` is a float (§33: `list[datetime]`).

> **How changes are flagged (v2.3).** Items changed from v2.2 carry `**[v2.3]**` in their title with the architecture traceability reference (C10–C22). Estimates changed are shown as `old → new`. Item IDs are **stable**: P0-24..27 (MCP) keep their numbers even though they move later in the sequence (§18). New items are P1-22 and P1-23. The duplicated "Section 20" of v2.2 is collapsed into a single reconciled table.

## 1. Priority model

| Priority | Meaning |
|---|---|
| **P0 — Must have** | Required for the functional MVP and end-to-end demo. |
| **P1 — Should have** | Required to substantiate personalization, resilience, agency and evaluation claims. |
| **P2 — Stretch** | Only implement after P0/P1 are stable and measured. |

### Definition of Done — global

An item is considered done only when:

1. The implementation is located in the correct architectural layer.
2. Contracts are typed and validated.
3. Critical behavior has automated tests.
4. Failure handling is defined for expected failure modes.
5. Provenance is preserved whenever the result contributes to a planning decision.
6. The acceptance criteria for the item are demonstrably satisfied.
7. The implementation does not violate a frozen architecture baseline.
8. The change is runnable from the repository's documented development environment.
9. **[v2.3 · C22]** The import-boundary check (P0-04) passes.

For `core`, the implementation must remain executable without the LLM, MCP, HTTP layer, or database.

---

# 2. P0 — Foundations and repository

## P0-01 — Freeze implementation charter and ADRs **[v2.3 · C21, C22]**

**Estimate:** 3 h → 4 h

**Description**

Create the implementation charter and the initial ADR set covering:

- LLM boundary (including the two bounded discretions: tool selection, event typing);
- deterministic planning;
- hard constraints (11 rules);
- Guest Model (`PreferenceValue`, separate `BehaviorLog`);
- group preference resolution (`GroupObjective`);
- PostgreSQL + pgvector, **and the ADR deciding pgvector vs in-memory `KnowledgeStore` adapter for the demo**;
- single MCP server with namespaces, **as the published capability boundary over in-process use-cases** (demo loader and LLM-only baseline consume it; the graph's correctness does not depend on it);
- human approval (three interrupts: approval, hard-constraint confirmation, event confirmation);
- provenance (contract, not example);
- graceful degradation;
- evaluation baselines and evaluation independence;
- migrations strategy (Alembic vs `init.sql` + seed);
- P2 items are conditional, each gated on a measured limitation.

**Dependencies:** None

**Done when**

- The architecture baseline (v2.2) is versioned in the repository under `docs/decisions/`.
- Every frozen architectural decision has an ADR or explicit section.
- Any unresolved architectural question is clearly marked as unresolved rather than silently decided.
- Backlog, architecture and folder structure agree on: knowledge store adapter, migrations, dependency manager, MCP position.

---

## P0-02 — Repository and Python environment

**Estimate:** 5 h

**Description**

Create the monorepo, Poetry configuration, environment management, formatting/linting/type checking, test configuration, and development commands. **[v2.3 · C21]** Regular packages (`__init__.py` in every package); no `pytest.ini` path hacks — the package is installed.

**Dependencies:** P0-01

**Done when**

- `poetry install` succeeds on a clean checkout.
- Lint and type-check commands work.
- `pytest` discovers and runs the test suite.
- `.env.example` documents required configuration.
- A clean checkout can execute the basic project command successfully.

---

## P0-03 — Docker Compose development environment

**Estimate:** 4 h

**Description**

Provide the local infrastructure needed by the MVP, primarily PostgreSQL and pgvector, with configuration suitable for local development and tests.

**Dependencies:** P0-02

**Done when**

- `docker compose up` starts the required infrastructure.
- Database connectivity works from the application.
- Startup/configuration failures are diagnosable from logs.
- A documented reset procedure exists.

---

## P0-04 — CI pipeline **[v2.3 · C22]**

**Estimate:** 4 h → 5 h

**Description**

Add CI for formatting/linting, type checking, unit tests and basic integration tests. **Add an import-boundary check** (import-linter or an AST test) asserting that `models`, `services/planning`, `services/personalization` and `services/ports` never import `clients`, `graph`, `agents`, `tools`, `langgraph`, `mcp`, `fastapi`, `streamlit` or any DB driver.

**Dependencies:** P0-02

**Done when**

- Every pull request runs automated checks.
- A failing test or type error fails CI.
- An import from an adapter/framework into core fails CI with the offending module named.
- Tests are reproducible in CI without developer-specific paths.

---

# 3. P0 — Domain contracts

## P0-05 — Core domain models **[v2.3 · C12, C13, C15]**

**Estimate:** 9 h → 14 h

**Description**

Implement the typed domain contracts of Architecture v2.2 §33:

- `Guest` *(new)*
- `PreferenceValue` *(new)*
- `GuestProfile` *(revised: `PreferenceValue` per dimension, typed sensitivities, no embedded log)*
- `AccessibilityRequirements` *(revised: closed enums)*
- `BehaviorLog` / `BehaviorEntry` *(separate aggregate)*
- `PartyConstraints` *(revised: `Guest` list, `party_walking_budget_minutes`, `TimeWindow` with aware datetimes)*
- `GroupObjective`, `FairnessConfig`, `EventThresholds` *(new)*
- `LiveContext`, `CoverageReport`, `ToolCall`, `AccessibilityCheck` *(new; `accessibility_results` is a list of records, not tuple-keyed)* **[C23]**
- `Attraction` (with `outdoor`), `Park`
- `Stop` *(revised: `node_id`, `kind`)*
- `Plan` *(revised: `unmet_must_do`)*
- `PlanExecutionState` *(new; includes `remaining_walking_cap_minutes`)* **[C23]**
- `Event` *(revised: `source`, `guest_id`, `location_node_id`, typed optional fields `delta_minutes` / `minutes_behind` / `affected_hours`, types incl. `ATTRACTION_AVAILABLE`, `GUEST_FATIGUE`, `PARTY_RELOCATED`)* **[C23]**
- `Proposal` *(revised: `SUPERSEDED`, `triggering_event_id`)*
- `CheckResult`, `WaitEstimate`, `PlanDiff`
- `Provenance` *(new as a contract)*

Use Pydantic. All datetimes timezone-aware.

**Dependencies:** P0-01, P0-02

**Done when**

- Models validate required fields and invalid ranges (tolerances 0..1, confidence 0..1, naive datetimes rejected).
- Serialization/deserialization works and is stable (JSON round-trip test on every model, including `LiveContext`).
- `PreferenceValue.stated_value` cannot be changed by a learned update (test).
- Core contracts do not import framework adapters.
- Unit tests cover valid and invalid examples for every model.

---

## P0-06 — Constraint taxonomy and typed rule identifiers **[v2.3 · C14, C15]**

**Estimate:** 4 h → 5 h

**Description**

Define canonical identifiers for hard constraints (**the 11 rule ids of Architecture §20**: `OPENING_HOURS`, `HEIGHT`, `SHOW_ARRIVAL`, `MUST_DO`, `AVOID`, `WALKING_BUDGET`, `LUNCH_WINDOW`, `DEPARTURE`, `ACCESSIBILITY`, `RIDE_RESTRICTION`, `DATA_FRESHNESS`) **[C23]**, repair-move ids, recommendation rejection reasons, event types, approval states (including `SUPERSEDED`), provenance strategies, and the closed enums `RideRestriction` (aligned one-to-one to the published notice taxonomy; guest-side values only, e.g. `USES_SERVICE_ANIMAL`) **[C23]**, `MobilityRequirement`, `SensitivityKind`/`Level`, `AttractionCategory`, `StopKind`, `EventSource`.

**Dependencies:** P0-05

**Done when**

- Rules, statuses and restrictions are represented by stable enums/literals.
- Constraint violations are machine-readable and carry a repair-move hint.
- Rejection reasons are stable enough to be aggregated in evaluation.
- `RideRestriction` values are documented against the notice text they map to.

---

# 4. P0 — Park State and data ingestion

## P0-07 — ThemeParks adapter

**Estimate:** 9 h

**Description**

Implement the external adapter for attraction catalog, live waits/status, schedules and showtimes. Convert external responses into ParkMind's internal models. Standby queues only for planning; other queue types kept raw.

**Dependencies:** P0-05

**Done when**

- Catalog can be loaded into the internal domain model.
- Live waits/status can be retrieved and normalized.
- Schedules/showtimes are represented with correct timestamps/timezone handling.
- Retries and expected API errors are handled.
- Fixture-based tests work without network access.
- Raw provider schema does not leak into `core`.

---

## P0-08 — Open-Meteo adapter

**Estimate:** 4 h

**Description**

Implement hourly weather retrieval for the park's planning horizon.

**Dependencies:** P0-05

**Done when**

- Temperature and precipitation are mapped to the internal weather model.
- Timezones are normalized.
- API failure is represented as a recoverable data-quality condition.
- Fixtures cover at least normal and unavailable responses.

---

## P0-09 — Routing adapter / walking estimates

**Estimate:** 6 h

**Description**

Create the routing port and initial implementation used to estimate walking time between planning nodes (attractions, shows, meal/rest nodes, land nodes).

**Dependencies:** P0-05

**Done when**

- `walk_minutes(a, b)` is available through a port.
- The core does not know which routing provider is used.
- Missing routes have explicit fallback behavior.
- Tests cover normal, missing and invalid route responses.

---

## P0-10 — Normalization and stable internal IDs

**Estimate:** 6 h

**Description**

Normalize provider identifiers, attraction statuses, timestamps and timezone values; maintain an `id_mapping` layer.

**Dependencies:** P0-07, P0-08, P0-09

**Done when**

- The same attraction has a stable internal ID across snapshots.
- Provider IDs can be traced back through provenance.
- Status and timestamps use canonical values.
- Duplicate/missing mapping cases are surfaced rather than silently merged.

---

## P0-11 — Snapshot collector **[v2.3 · C21]**

**Estimate:** 7 h → 8 h

**Description**

Persist periodic park snapshots for live data and future historical profiles. The collector must be idempotent. **Store the raw provider payload (jsonb) beside the normalized rows** so ID-mapping bugs can be re-normalized instead of re-collected.

**Dependencies:** P0-03, P0-07, P0-10

**Done when**

- Re-running the same snapshot does not create unintended duplicates.
- Each snapshot has retrieval time, provenance and raw payload.
- The application can retrieve the most recent valid snapshot and its age.
- A re-normalization command rebuilds normalized rows from raw payloads.
- A simple scheduled/local execution path is documented.

---

## P0-12 — PostgreSQL schema and repositories **[v2.3 · C19]**

**Estimate:** 9 h

**Description**

Implement migrations (per P0-01 ADR) and repository abstractions for guests, profiles, behavior logs, plans, execution state, proposals, events, snapshots, attraction data, ID mappings and provenance. Accessibility requirements are held in a **session store** that honors `retention_policy`; they are never written to the checkpoint tables.

**Dependencies:** P0-03, P0-05

**Done when**

- Fresh database migrations create the complete MVP schema.
- Repositories are testable independently of the HTTP layer.
- Seed data can populate a reproducible development scenario.
- Active plan vs candidate/proposal state is persisted distinctly.
- A `session_only` accessibility record is absent from every persisted table after the session ends (test).

---

## P0-13 — ParkGraph **[v2.3 · C10, C13]**

**Estimate:** 8 h → 9 h

**Description**

Implement the planning graph containing attractions, show nodes, **meal and rest nodes, land/location nodes with aliases**, opening windows, walking relationships, `outdoor` flags and eligibility metadata.

**Dependencies:** P0-09, P0-10, P0-12

**Done when**

- `walk_minutes(a,b)` works through the graph/routing abstraction.
- Opening-time checks work.
- Showtimes can be queried.
- `resolve_location("near Frontierland")` returns a node id; unknown aliases return an explicit miss.
- Candidate nodes can be filtered by known eligibility metadata.
- Unit tests cover temporal and graph edge cases.

---

# 5. P0 — Guest Intelligence

## P0-14 — GuestProfile service **[v2.3 · C12]**

**Estimate:** 6 h

**Description**

Implement storage, retrieval and validation of per-guest profiles, separating preferences from accessibility requirements. Profiles are versioned; `BehaviorLog` is a separate repository.

**Dependencies:** P0-05, P0-12

**Done when**

- Multiple guests can be stored independently.
- A profile can be retrieved and updated without overwriting unrelated dimensions.
- Confidence values are validated.
- Stated and learned values are distinguishable on every dimension; `stated_value` survives any update.

---

## P0-15 — Accessibility requirements as hard constraints

**Estimate:** 6 h

**Description**

Implement accessibility/safety requirements as a separate domain object and ensure they are never converted into soft utility penalties.

**Dependencies:** P0-05, P0-14

**Done when**

- Per-guest accessibility requirements are represented separately from preferences.
- An applicable restriction causes candidate rejection, not a utility penalty.
- Missing safety requirement data causes the candidate to be excluded/fail closed.
- Tests demonstrate that a high preference score cannot override a hard restriction.

---

## P0-26a — KnowledgeStore port and `check_accessibility` **[2026-09-28]**

**Estimate:** 4 h

**Description**

Split from P0-26 and sequenced before P0-16: eligibility (rules 2, 9 and 10), `GroupObjective.per_guest_eligible` (P0-16), rule 10 in the ConstraintChecker (P0-20) and the accessibility part of the context coverage report (P0-30) all need `check_accessibility`, which P0-26 only delivered after the MCP work. Implement the `KnowledgeStore` port, a versioned corpus of the park's published safety notices with an in-memory adapter, and `check_accessibility`, which matches a guest's `RideRestriction` and `MobilityRequirement` flags against an attraction's notices and fails closed (Architecture §12, §20 rule 10, §43). Semantic search, the pgvector adapter and the MCP tools stay in P0-26.

**Dependencies:** P0-03, P0-12. Must be done before P0-16.

**Done when**

- `KnowledgeStore` is a port in `services/ports/`; adapters live in `services/clients/`; the core never imports an adapter.
- The notice corpus is versioned and reports its coverage over the curated attraction catalog.
- `check_accessibility` returns a typed `AccessibilityCheck` (eligible, conflicting requirement) plus provenance (corpus version).
- An attraction with no notice on file returns *not eligible* (fail closed) (test).
- Matching uses the closed `RideRestriction` / `MobilityRequirement` enums only, never free text or a medical inference (§12) (test).
- No `AccessibilityRequirements` value is written to any table, log or trace by this code path (C19) (test).
- Fixture-based tests run offline.

---

## P0-16 — GroupPreferenceResolver **[v2.3 · C12, C20, C23]**

**Estimate:** 8 h

**Description**

Combine individual profiles into a `GroupObjective` while retaining per-guest hard constraints, per-guest eligible sets, and event thresholds derived from the most sensitive guest. Configurable `FairnessConfig`, not a fixed rule. **[C23]** The resolver takes `LiveContext` as input: rule-2 eligibility comes from catalog height metadata, rule-10 eligibility from `LiveContext.accessibility_results` (missing result ⇒ not eligible). It runs after `LOAD CONTEXT` in both graphs.

**Dependencies:** P0-14, P0-15

**Done when**

- Individual hard constraints are preserved (union).
- `per_guest_eligible` excludes attractions with no accessibility result for a restricted guest (test).
- Soft preferences are aggregated deterministically; `weight_provenance` records stated/learned/default per weight.
- Fairness parameters are explicit and testable.
- Event thresholds equal the most sensitive guest's tolerance (test).
- Conflicting-persona tests show that the resolver does not silently erase one guest.

---

## P0-17 — PreferenceScorer **[v2.3 · C20]**

**Estimate:** 7 h

**Description**

Convert the `GroupObjective` and attraction metadata into deterministic utility values. Per-guest satisfaction is computed over each guest's eligible set.

Per-guest eligible sets come from the hard rules 2, 9 and 10, so the scorer needs `check_accessibility` results from P0-26a. **[2026-09-28]**

**Dependencies:** P0-13, P0-16, P0-26a **[2026-09-28]**

**Done when**

- Same inputs produce the same score.
- Preference weights affect candidate ranking in expected directions.
- Hard constraints are not encoded as ordinary score penalties.
- A guest with a smaller eligible set is not penalized structurally in the fairness gap (test).
- Tests cover sensitivity for intensity, queue tolerance, walking comfort and thematic affinities.

---

# 6. P0 — Deterministic planning

## P0-18 — ForecastService MVP

**Estimate:** 7 h

**Description**

Implement a forecast strategy interface with API forecast and historical-profile fallback hooks.

The API strategy can start from the per-entity `forecast` field ThemeParks already returns in `/live` (not parsed yet; verify its shape against the live API first). Until enough snapshots exist to build historical profiles, the fallback is the most recent valid snapshot (`latest_valid_snapshot`, P0-11): the §43 "recent cached snapshot" step. **[2026-09-28]**

**Dependencies:** P0-07, P0-11, P0-13. Pending decision: per-reading freshness **[2026-09-28]**

**Done when**

- Forecasts are returned through a stable internal interface.
- The selected strategy is recorded in provenance.
- API failure can fall back to the available historical strategy.
- Forecast output is deterministic for fixture inputs.
- When no historical profile exists, the fallback is the latest valid snapshot (P0-11), and provenance records it. **[2026-09-28]**
- A reading older than the freshness window is never used as a current forecast (test). **[2026-09-28]**
- `now` is passed in as a parameter; the component never reads the system clock. **[2026-09-28]**

---

## P0-19 — GreedyInsertionOptimizer **[v2.3 · C13]**

**Estimate:** 11 h

**Description**

Implement the MVP optimizer for attraction sequencing, fixed windows (shows, meals, rest stops), walking, wait estimates, utility and remaining time. Rest stops are inserted per `rest_frequency_minutes`.

MEAL stops are placed at restaurant nodes: the 23 ThemeParks RESTAURANT entities are already mapped to internal ids (P0-10) and become ParkGraph nodes in P0-13. REST insertion reads each guest's `rest_frequency_minutes` from `AccessibilityRequirements`, loaded per run from the SessionStore and never from graph state (C19). **[2026-09-28]**

**Dependencies:** P0-13, P0-17, P0-18. Pending decision: per-attraction operating windows **[2026-09-28]**

**Done when**

- A valid candidate itinerary can be generated from deterministic inputs.
- The optimizer respects the provided hard-constraint inputs.
- MEAL and REST stops appear as typed stops.
- Plans are reproducible for identical inputs.
- The optimizer exposes its selected objective value.
- The implementation does not import LangGraph, MCP or FastAPI.
- The party moves together (C20): a guest's walking is the party's walking in every walking computation. **[2026-09-28]**
- A walk with no known route is never silently estimated: it is flagged, or the stop is not inserted (test). **[2026-09-28]**
- A meet-and-greet is never scheduled outside its operating window (needs the per-attraction operating-window decision). **[2026-09-28]**
- `now` is passed in as a parameter; the component never reads the system clock. **[2026-09-28]**

---

## P0-20 — ConstraintChecker **[v2.3 · C14]**

**Estimate:** 11 h → 12 h

**Description**

Implement the hard validation gate for:

1. park opening hours;
2. height constraints (per guest, via `Guest.height_cm`);
3. show schedule/arrival windows;
4. must-do attractions;
5. avoid attractions;
6. party walking budget;
7. lunch window;
8. departure time;
9. per-guest accessibility limits, remaining walking cap, rest requirements and **heat exposure on `outdoor` stops** **[C23]**;
10. ride safety restrictions per guest (no notice on file ⇒ fail);
11. **data freshness** — status-dependent stops fail if `LiveContext` age exceeds the window or is unknown.

**[C23] Rule 4 semantics:** passes when every must-do is scheduled or listed in `unmet_must_do` with an unavailability reason traceable to `LiveContext.statuses` for the whole remaining horizon; anything else is a violation.

**Dependencies:** P0-15, P0-26a. P0-13 and P0-19 for integration tests only: the checker consumes a `Plan` and can be built and unit-tested before them **[2026-09-28]**

**Done when**

- Every rule has positive and negative tests.
- Violations return machine-readable rule IDs, useful context and a repair-move hint.
- A safety violation is never converted into a score or warning-only condition.
- A plan containing a closed attraction fails validation.
- A plan checked against a stale or unknown-age snapshot fails rule 11.
- A plan violating a guest-specific limit fails validation.
- A plan with a must-do in `unmet_must_do` passes rule 4 only when the attraction is unavailable for the whole horizon; an `OPERATING` attraction listed as unmet fails (test) **[C23]**.
- A heat-sensitive guest is not in `served_guests` of an outdoor stop above the temperature threshold (test) **[C23]**.
- Rule 11 age is measured at check time from a `now` parameter, never from plan stops (test: a snapshot 7 h old at `now` fails even if the plan's first stop is early). **[2026-09-28]**
- A closed, down or under-refurbishment attraction **or show** fails rule 1 `OPENING_HOURS` (C23 canonical id), not `DATA_FRESHNESS`, because the rule id selects the §21 repair move (test). **[2026-09-28]**
- An ATTRACTION or SHOW stop whose attraction metadata is missing fails closed for height and heat (test). **[2026-09-28]**
- Rule 10 applies only to ATTRACTION and SHOW stops; MEAL and REST stops never require a safety notice (test). **[2026-09-28]**
- Rule 3 enforces the §21 arrival buffer (arrival ≤ show start − 5 min), and a SHOW stop with no showtimes on file fails closed (test). **[2026-09-28]**
- The party moves together (C20): a guest's daily walking is the party's total, and `remaining_walking_cap_minutes` is enforced (test). **[2026-09-28]**
- The freshness window and the heat threshold are configuration, not hard-coded constants (§12, §20). **[2026-09-28]**

---

## P0-21 — Planner re-solve loop **[v2.3 · C18]**

**Estimate:** 5 h → 6 h

**Description**

Create the deterministic cycle that sends failed plans back to the planner using the **repair-move table of Architecture §21**, one move per rule id. A must-do unavailable for the whole horizon yields a valid plan with `unmet_must_do`, not a failure. **[C23]** `DATA_FRESHNESS` is not a planner move: the graph reloads `LiveContext` and re-checks once, then fails closed; the optimizer never sees rule 11.

Rule ids must be the canonical ones from P0-20: a closed attraction is `OPENING_HOURS` (forbid the node and re-solve), never `DATA_FRESHNESS`. The `DATA_FRESHNESS` reload reuses P0-11 (`latest_valid_snapshot`, or a fresh collection). **[2026-09-28]**

**Dependencies:** P0-11, P0-19, P0-20 **[2026-09-28]**

**Done when**

- Checker failure triggers the repair move mapped to the rule.
- The number of attempts is bounded.
- An unavailable must-do produces a valid plan with `unmet_must_do` populated (test).
- A genuinely infeasible constraint set returns an explicit no-valid-plan result.
- No LLM call is required to repair a deterministic constraint failure.

---

## P0-22 — PlanDiff

**Estimate:** 4 h

**Description**

Compare two plan versions and identify added, removed, moved and time-shifted stops.

Use the §33 `PlanDiff` fields: added → `stops_added`, removed → `stops_removed`, moved → `stops_reordered`, time-shifted → `stops_modified`; no new fields. **[2026-09-28]**

**Dependencies:** P0-19

**Done when**

- Diff output is deterministic.
- Added/removed/moved stops are correctly identified.
- Time-only changes are distinguishable from attraction substitutions.
- Unit tests cover empty, identical and substantially changed plans.

---

## P0-23 — Replanner **[v2.3 · C13]**

**Estimate:** 9 h

**Description**

Re-optimize from an approved/current plan plus `PlanExecutionState`, event, remaining constraints and current context. Minimize unnecessary plan changes; start from the party's current location.

A replan produces a new plan with a new `plan_id` (not a new `version` of the same id), because `Proposal` references `plan_id` alone (P0-12). Execution state is already persisted by `ExecutionStateRepository` (P0-12); the starting point `current_location_node_id` is a ParkGraph land/location node (P0-13). **[2026-09-28]**

**Dependencies:** P0-13, P0-19, P0-20, P0-22 **[2026-09-28]**

**Done when**

- An attraction closure produces a valid alternative plan.
- Completed stops are preserved; the replan starts from `current_location_node_id`.
- The result passes `ConstraintChecker`.
- `PlanDiff` identifies what changed.
- The system never keeps a currently unavailable attraction as an active stop.

---

# 7. P0 — MCP

> **[v2.3 · C22]** Items P0-24..27 keep their IDs but move **after** P0-34 in the implementation sequence (§18). The graph's correctness does not depend on them; they expose the same use-cases as the published capability boundary, consumed by the demo loader and the LLM-only baseline.

## P0-24 — Single MCP server foundation

**Estimate:** 5 h

**Description**

Create the single `parkmind-mcp` server with namespaces/capability groups `data.*`, `knowledge.*`, `planner.*`, publishing the same tool registry the agentic context loader uses (with read-only flags).

**Dependencies:** P0-02, P0-12, P0-30

**Done when**

- MCP server starts locally.
- Tools expose typed input/output contracts.
- Server code delegates to application use-cases instead of duplicating business logic.
- Errors are structured.
- The context loader can be configured to call `data.*` / `knowledge.*` through the MCP client, with in-process fallback through the same port **[C23]**.
- The LLM-only baseline harness (P1-15) can connect to `parkmind-mcp` as an MCP client **[C23]**.
- No MCP tool can activate or mutate the active plan (test) **[C23]**.

---

## P0-25 — Data MCP tools

**Estimate:** 7 h

**Description**

Expose `get_live_waits`, `get_attraction_status`, `get_schedule`, `get_showtimes`, `get_weather`, `get_walking_time`, `get_attraction_info`.

**Dependencies:** P0-07, P0-08, P0-09, P0-11, P0-24 **[2026-09-28]**

**Done when**

- Each tool has typed request/response schemas.
- Responses include provenance where relevant.
- Fixtures allow offline integration tests.
- Provider-specific response formats do not leak through the MCP contract.
- `get_showtimes` returns scheduled performances only: availability windows (provider type `Operating`, e.g. meet-and-greets) and separately ticketed events (`Special Ticketed Event`) are never returned as showtimes (test). **[2026-09-28]**
- `get_walking_time` marks a route as estimated or unknown instead of returning a silent default (test). **[2026-09-28]**
- Responses based on live data carry the snapshot id and its age (P0-11). **[2026-09-28]**

---

## P0-26 — Knowledge MCP MVP: semantic search and MCP exposure **[v2.3 · C21]**

**Estimate:** 7 h → 3 h **[2026-09-28]**

**Description**

Implement semantic retrieval for policies, attraction descriptions, accessibility information and FAQs on the `KnowledgeStore` port, with a pgvector adapter, and expose the knowledge capabilities as MCP tools (`search_policies`, `find_similar_attractions`, `check_accessibility`). The `KnowledgeStore` port, the safety-notice corpus and `check_accessibility` itself are built earlier in P0-26a, because eligibility, rule 10 and context coverage need them before the MCP work. **[2026-09-28]**

**Dependencies:** P0-03, P0-12, P0-24, P0-26a **[2026-09-28]**

**Done when**

- A small seed corpus is indexed; the corpus has a version and a coverage report over the attraction catalog.
- `search_policies` works.
- `find_similar_attractions` works for the defined MVP corpus.
- The `check_accessibility` MCP tool delegates to P0-26a and keeps its fail-closed result (*not eligible* when no notice is on file). **[2026-09-28]**
- Retrieval failure is handled without corrupting transactional guest state.
- Compose and CI run a pgvector-enabled Postgres image. **[2026-09-28]**

---

## P0-27 — Planner MCP tools

**Estimate:** 7 h

**Description**

Expose `build_plan`, `check_plan`, `replan`, `score_preferences`, `forecast_waits`.

**Dependencies:** P0-18 through P0-23, P0-24

**Done when**

- All planner tools delegate to existing deterministic use-cases.
- No planner logic is duplicated inside MCP handlers.
- Tool results include provenance and useful diagnostics.
- Integration tests verify end-to-end invocation.

---

# 8. P0 — LangGraph agent and human approval

## P0-28 — LangGraph state **[v2.3 · C10, C13, C19, C22]**

**Estimate:** 7 h

**Description**

Implement the typed LangGraph state of Architecture v2.2 §34, including `execution_state`, `events: list[Event]` **[C23]**, `event_confirmation`, `pending_hard_constraint_confirmation` and `accessibility_ref` (ids only). Approval and confirmation statuses use the same upper-case literals as `Proposal`.

Open decision (C19): `LiveContext.accessibility_results`, the derived accessibility flags per guest, currently sits in checkpointed state through `live_context`. Either keep only ids in state and load the results per run, or record explicitly why derived results are acceptable in checkpoints. **[2026-09-28]**

**Dependencies:** P0-05, P0-12. The state only needs the contracts and the persistence layer, not the replanner **[2026-09-28]**

**Done when**

- State can be checkpointed and resumed.
- `current_plan` and `candidate_plan` are distinct.
- An unapproved candidate cannot become the active plan.
- State serialization is stable for persistence.
- Checkpoint payloads never contain `AccessibilityRequirements` (test).
- Approval and confirmation statuses use the upper-case `ApprovalStatus` literals (test). **[2026-09-28]**
- No node except the approval node sets `APPROVED` or makes a plan active (test). **[2026-09-28]**
- The graph wires exactly one process-wide `SessionMemory` into every `PostgresSessionStore` (P0-12). **[2026-09-28]**

---

## P0-29 — `elicit` prompt and structured extraction **[v2.3 · C15]**

**Estimate:** 6 h → 7 h

**Description**

Convert natural language into structured guest and planning information. Separate preference statements from accessibility/safety statements. Any newly extracted **hard** constraint is listed in `pending_hard_constraint_confirmation` and confirmed via interrupt before use.

**Dependencies:** P0-05, P0-14, P0-15, P0-28

**Done when**

- Valid structured output is produced for representative scenarios.
- Missing required information is explicitly surfaced.
- Accessibility statements do not get silently stored as soft preferences.
- A newly extracted hard constraint cannot reach the checker without confirmation (test).
- Hard/soft classification accuracy is measured over a labeled fixture set.
- Schema-validation failure is recoverable.
- Accessibility statements capture consent and `retention_policy` (default `session_only`); persisting without consent is refused (`SessionStore` raises `ConsentRequiredError`) (test). **[2026-09-28]**

---

## P0-30 — Initial planning graph **[v2.3 · C11, C22]**

**Estimate:** 9 h

**Description**

Implement the end-to-end LangGraph flow:

`ELICIT → BUILD GUEST STATE → CONFIRM HARD CONSTRAINTS → VALIDATE → LOAD CONTEXT → RESOLVE GROUP → BUILD PLAN → CHECK → EXPLAIN → PROPOSE → APPROVAL` **[C23: context before resolution]**

`LOAD CONTEXT` in P0 is the **deterministic loader** (`use_cases/load_context`) with the coverage check; the agentic loader (P1-22) slots in front of it later. Graph nodes call use-cases in-process; the loader's data/knowledge port can be bound to the MCP client once P0-24 exists (configuration, not code) **[C23]**.

A collected snapshot's coverage is park-wide and deliberately leaves `accessibility_checks_complete` false, because the collector knows no party; `use_cases/load_context` completes it per party with `check_accessibility` (P0-26a). When live data is unavailable, `LOAD CONTEXT` falls back to the latest valid snapshot (P0-11, §43). **[2026-09-28]**

**Dependencies:** P0-11, P0-16, P0-18 through P0-23, P0-26a, P0-28, P0-29 **[2026-09-28]**

**Done when**

- A user can start from natural language and receive a valid candidate plan.
- `LiveContext` carries a complete `coverage` report.
- Candidate passes the deterministic checker before proposal.
- Explanation occurs only after validation.
- Human approval is required before activating the plan.
- The graph runs with the MCP server stopped.

---

## P0-31 — `explain` prompt with provenance grounding **[v2.3 · C17]**

**Estimate:** 5 h

**Description**

Generate explanations using validated plan data, provenance, plan diff and relevant preference signals. Groundedness is enforced by a **deterministic numeral check** (numerals in output ⊆ numerals in payload) with one retry and a template fallback.

**Dependencies:** P0-22, P0-30

**Done when**

- No numerical value can be introduced unless present in the supplied data (test on the deterministic check, not on an LLM judge).
- Preference-derived values are labelled as stated or learned where applicable.
- The explanation can answer why a recommendation was selected, including `unmet_must_do`.
- A test fixture verifies grounded output requirements.

---

## P0-32 — Human approval: approve/edit/reject

**Estimate:** 7 h

**Description**

Implement LangGraph interrupt/resume and the three decision paths.

Edit does not activate a plan directly: the edited plan becomes a new candidate, goes through the checker and is proposed again as a new PENDING proposal; an `EDITED` proposal never activates a plan (§23, P0-12). **[2026-09-28]**

**Dependencies:** P0-28, P0-30, P0-31

**Done when**

- Approve activates the candidate.
- Edit re-checks the edited plan before activation.
- Reject stores the rejection reason.
- No direct LLM path can activate or mutate the production plan.
- Activation happens only through `PlanRepository.activate`, which atomically requires an `APPROVED` proposal (test). **[2026-09-28]**
- Every decision writes a `BehaviorEntry` (§23: "behavior log: ACCEPTED") (test). **[2026-09-28]**

---

# 9. P0 — Monitoring and replanning

## P0-33 — Event detection and monitor **[v2.3 · C10, C13, C18]**

**Estimate:** 7 h → 8 h

**Description**

Create snapshot-to-event detection for attraction down, **attraction available** **[C23]**, meaningful wait spike, relevant weather change (`outdoor` attractions), and behind-schedule condition (from `PlanExecutionState`). Implement `EventPolicy` in core with the per-type effect table of Architecture §25: severity and `requires_replan` from `GroupObjective.event_thresholds`; `GUEST_FATIGUE` sets `remaining_walking_cap_minutes`; `PARTY_RELOCATED` is applied to `execution_state` before policy. Idempotency keys cover both `monitor` and `user` sources; a significant event supersedes a pending proposal.

Detection compares consecutive stored snapshots (P0-11). `EventRepository` idempotency and `ProposalRepository.supersede_pending` already exist (P0-12). **[2026-09-28]**

**Dependencies:** P0-11, P0-12, P0-16, P0-20. Pending decisions: `Event` contract fix, per-reading freshness **[2026-09-28]**

**Done when**

- Unimportant changes do not trigger replanning.
- Duplicate events are suppressed across sources.
- Events have type, source, severity, confidence and `requires_replan`; only `EventPolicy` sets the last two.
- A pending proposal is marked `SUPERSEDED` when a new significant event arrives (test).
- `ATTRACTION_AVAILABLE` for a must-do in `unmet_must_do` requires replan; for any other attraction it does not (test) **[C23]**.
- `PARTY_RELOCATED` alone never sets `requires_replan` (test) **[C23]**.
- Event generation is deterministic for fixture inputs.
- A reading older than the freshness window never produces an event, so a months-old `DOWN` status never raises a false alarm (test). **[2026-09-28]**
- `now` is passed in as a parameter; the component never reads the system clock. **[2026-09-28]**

---

## P0-34 — Replanning LangGraph workflow

**Estimate:** 9 h

**Description**

Implement:

`EVENTS → APPLY EXECUTION UPDATES → POLICY → LOAD CONTEXT → RESOLVE GROUP (refresh) → REPLAN → CHECK → DIFF → EXPLAIN → PROPOSE → APPROVAL` **[C23]**

A replan produces a new `plan_id` (see P0-23); superseding a pending proposal uses `ProposalRepository.supersede_pending` (P0-12). **[2026-09-28]**

**Dependencies:** P0-23, P0-28, P0-31, P0-33

**Done when**

- A significant event creates a proposal.
- Insignificant events are ignored.
- Proposed replans pass the same constraint gate as initial plans.
- Human approval is required before applying the change.
- Rejection leaves the current active plan unchanged.

---

# 10. P0 — API and MVP interface

## P0-35 — FastAPI application layer

**Estimate:** 6 h

**Description**

Expose minimal endpoints for party/profile setup, conversation/messages, plan state, execution state updates, decisions and events (under `src/parkmind/api/`).

**Dependencies:** P0-12, P0-30, P0-34

**Done when**

- OpenAPI documentation is generated.
- Requests/outputs map to application contracts.
- No planner business logic lives in route handlers.
- API tests cover successful and invalid requests.
- **[v2.3 · decided 2026-09-24]** Exactly one `SessionMemory` is created per process at startup and passed to every `PostgresSessionStore`; a multi-worker deployment either fails loudly at startup or uses sticky sessions / a shared non-table store, so `session_only` accessibility records are never silently lost between workers (test).

---

## P0-36 — Streamlit MVP

**Estimate:** 11 h

**Description**

Build the demonstration interface with chat, party/profile summary, itinerary timeline, current plan, proposal card, approve/edit/reject actions, hard-constraint confirmation prompt, and basic explanation.

**Dependencies:** P0-32, P0-35

**Done when**

- A complete initial-planning flow can be demonstrated visually.
- Approval state is clearly visible.
- Candidate and active plans are visually distinguishable.
- Replanning proposals can be reviewed and approved/rejected.

---

# 11. P1 — Personalization and behavioral learning

## P1-01 — BehaviorEvent model and persistence **[v2.3 · C12]**

**Estimate:** 5 h

**Description**

Persist user behavior such as proposal accepted, rejected, edited, attraction completed, skipped and alternative requested, with context, in the standalone `BehaviorLog` aggregate (never inside the profile).

**Dependencies:** P0-12, P0-32

**Done when**

- Behavior events have stable types.
- Events reference the proposal/plan context that generated them.
- Events are queryable for a guest.
- Event creation is idempotent (`entry_id`).
- A `SUPERSEDED` proposal produces no behavior entry.

---

## P1-02 — Rejection reason taxonomy

**Estimate:** 4 h

**Description**

Standardize rejection reasons for analysis and personalization.

**Dependencies:** P1-01

**Done when**

- Reasons are typed and validated.
- UI and agent can record them.
- Aggregation by reason is reproducible.

---

## P1-03 — Deterministic PreferenceUpdater **[v2.3 · C12]**

**Estimate:** 7 h

**Description**

Update `PreferenceValue.value`/`confidence` from observed behavior, setting `source = learned`, without ever touching `stated_value`.

**Dependencies:** P0-14, P1-01, P1-02

**Done when**

- Stated preferences remain separately traceable.
- Repeated behavior changes confidence according to defined rules.
- A single noisy interaction cannot radically overwrite a profile.
- Updated values are versioned/provenanced.

---

## P1-04 — Feedback loop

**Estimate:** 6 h

**Description**

Connect behavior capture to profile update and make future planning consume the updated effective preference state.

**Dependencies:** P1-03, P0-17

**Done when**

- An accepted/rejected proposal can affect a subsequent recommendation.
- Before/after profile state can be inspected.
- The loop is deterministic for identical event sequences.

---

## P1-05 — Preference model versioning

**Estimate:** 4 h

**Description**

Introduce explicit versions for preference configurations/models so plans can be reproduced later.

**Dependencies:** P1-03, P0-12

**Done when**

- Each plan records the preference model/configuration version used.
- A historical plan can be reconstructed with its original version metadata.

---

# 12. P1 — Resilience, knowledge and historical data

## P1-06 — Queue-Times secondary data adapter

**Estimate:** 6 h

**Description**

Add a secondary live source for waits and a discrepancy comparison mechanism.

**Dependencies:** P0-07, P0-10, P0-11

**Done when**

- Secondary wait data can be queried through the same internal contract.
- Primary/secondary discrepancies are recorded.
- Fallback behavior is testable.
- Provenance identifies the selected source.

---

## P1-07 — Historical profiles

**Estimate:** 7 h

**Description**

Build historical wait profiles from collected snapshots, keyed by attraction, day-of-week and time block.

**Dependencies:** P0-11, P0-12, P0-18

**Done when**

- Historical profiles can be generated from stored snapshots.
- Forecasting can consume them as fallback.
- Missing history produces an explicit low-confidence/fallback state.

---

## P1-08 — Knowledge corpus ingestion **[v2.3 · C14]**

**Estimate:** 6 h

**Description**

Create a reproducible ingestion pipeline for policies, attraction descriptions, accessibility notices and FAQs into the `KnowledgeStore`. Notice coverage over the catalog is reported at ingestion.

**Dependencies:** P0-26a **[2026-09-28]**

**Done when**

- Corpus ingestion is repeatable and versioned.
- Documents have source/version metadata.
- Stored embeddings can be rebuilt.
- Search returns source references/provenance.
- A coverage report lists attractions with no safety notice on file.

---

# 13. P1 — Simulator and synthetic users

## P1-09 — Park-day simulator **[v2.3 · C10, C13]**

**Estimate:** 9 h

**Description**

Implement accelerated execution of a park day using snapshots, plans, `PlanExecutionState` and deterministic event generation, with the ability to **inject user-reported events** as typed `Event`s.

**Dependencies:** P0-13, P0-19, P0-23, P0-33

**Done when**

- A day can be replayed without LLM dependency.
- Monitor and injected user events can trigger replanning.
- The same scenario produces the same deterministic outcome.

---

## P1-10 — Synthetic personas

**Estimate:** 6 h

**Description**

Create at least five personas with distinct pacing, queue tolerance, affinities and conflict profiles, plus group scenarios with intentional conflicts, including **similar-profile pairs** for the credible Personalization Lift number.

**Dependencies:** P1-09, P0-16

**Done when**

- Personas are versioned and reproducible.
- At least two strongly opposing profiles generate measurably different objectives.
- At least two similar profiles exist for the similar-pair lift measurement.
- Group-conflict scenarios are available for regression tests.

---

## P1-11 — Synthetic behavior generation **[v2.3 · C20]**

**Estimate:** 7 h

**Description**

Use the simulator to generate accept/reject/edit/completion interactions for preference-learning experiments; persona ground-truth weights are kept in a separate artifact.

**Dependencies:** P1-01, P1-09, P1-10

**Done when**

- Synthetic sessions generate valid behavior events.
- Persona ground-truth preferences remain separate from learned outputs.
- Learning datasets are reproducible from a seed/configuration.

---

# 14. P1 — Evaluation and baselines

## P1-12 — Formalize evaluation dataset/scenarios **[v2.3 · C10, C16, C17]**

**Estimate:** 5 h → 7 h

**Description**

Freeze a controlled scenario set varying guest profile, group conflict, wait conditions, closure events, weather events, user-reported events and hard constraints. Each scenario pins a `LiveContext` snapshot and carries **hand-authored expected outcomes** written independently of the checker (expected violations for baselines, eligible sets, unmet must-dos). Freeze the **evaluation output schema** and a **labeled user-message set** (~20 messages → expected typed events) here.

**Dependencies:** P1-09, P1-10

**Done when**

- Each scenario has fixed inputs and expected evaluation outputs.
- ParkMind and all baselines can consume the same scenario format and emit the same output schema.
- Labeled message set is versioned.

---

## P1-13 — Popular-first baseline

**Estimate:** 4 h

**Description**

Implement the simple popularity/history-first baseline.

**Dependencies:** P1-12

**Done when**

- Baseline runs automatically over the scenario suite.
- It produces the output schema frozen in P1-12.

---

## P1-14 — Static optimized baseline

**Estimate:** 4 h

**Description**

Run the deterministic optimizer once and explicitly disable replanning.

**Dependencies:** P0-19, P1-12

**Done when**

- Baseline uses the same scenario context as ParkMind.
- It can be evaluated against the same metrics.

---

## P1-15 — LLM-only baseline protocol **[v2.3 · C10, C17]**

**Estimate:** 6 h

**Description**

Create a controlled single-LLM baseline with documented fairness conditions: same user information, same park context, same read-only tools (including `check_accessibility`) **provided through `parkmind-mcp`** **[C23]**, same events **including user reports as text**, a replanning turn per event, same output format. The baseline does not use ParkMind's optimizer or constraint gate during generation.

**Dependencies:** P1-12, P0-24..27

**Done when**

- Prompt, model/version and temperature are fixed for the experiment.
- Tool access is documented.
- Baseline outputs can be re-evaluated offline with the same evaluator.
- Non-reproducibility across identical runs is measured.

---

## P1-16 — Evaluation metrics engine **[v2.3 · C10, C11, C14, C16, C17, C20]**

**Estimate:** 9 h → 10 h

**Description**

Implement the project's primary, gate, diagnostic and agent-quality metrics as defined in Architecture v2.2 §45, including: Personalization Lift with the combination rule and ≥ 3 common-stop threshold, reported for opposing and similar pairs; fairness gap over eligible sets; stated-vs-revealed drift from `PreferenceValue`; stale-data recommendation rate; checker/expectation agreement; notice-corpus coverage; event interpretation accuracy; tool-call coverage/precision; hard/soft classification accuracy.

**Dependencies:** P1-12 *(fixed: was a self-reference)*

**Done when**

- Metrics are calculated automatically from the frozen output schema.
- Gate metrics clearly identify release-blocking failures.
- Results are reproducible.
- Synthetic ground truth is kept separate from model predictions.
- A checker/expectation disagreement is surfaced as a release blocker.

---

## P1-17 — Evaluation report and comparison runner

**Estimate:** 8 h

**Description**

Run the same scenarios through all baselines and ParkMind and produce comparison tables/charts.

**Dependencies:** P1-13, P1-14, P1-15, P1-16

**Done when**

- One command runs the complete benchmark.
- Results are stored with scenario/configuration versions.
- ParkMind vs. baselines can be compared on identical scenarios.

---

# 15. P1 — Observability and data quality

## P1-18 — Langfuse observability **[v2.3 · C11, C19]**

**Estimate:** 6 h

**Description**

Instrument graph runs, LLM calls, **tool selection by the context loader**, MCP calls, planner, checker and proposal generation with the `Provenance` metadata. **Mask raw user turns** in traces; trace typed outputs verbatim.

**Dependencies:** P0-30, P0-34

**Done when**

- A complete planning run can be traced end to end.
- Trace metadata includes plan/thread/snapshot/strategy/prompt/model versions where applicable.
- Failures can be correlated with the responsible component.
- No raw user message text appears in stored traces (test).

---

## P1-19 — Data quality and freshness monitoring

**Estimate:** 5 h

**Description**

Expose freshness, missing data, source discrepancies and fallback usage.

**Dependencies:** P0-11, P1-06, P1-07, P1-18

**Done when**

- The system can report whether it used live, secondary, cached or historical data.
- Source discrepancies are visible.
- Stale/invalid data cannot silently appear as fresh data.

---

# 16. P1 — UI provenance and safety UX

## P1-20 — Provenance panel

**Estimate:** 5 h

**Description**

Show the source/version supporting a recommendation, the key rules/preferences involved, and (when present) which tools the context loader chose.

**Dependencies:** P0-31, P0-36, P1-18

**Done when**

- Users can inspect why a recommendation was made.
- Source, retrieval/snapshot version and relevant decision metadata are visible.
- No provenance is fabricated by the UI.

---

## P1-21 — Accessibility-safe failure UX

**Estimate:** 4 h

**Description**

Provide clear UI behavior when safety/accessibility data is unavailable: exclude the attraction and explain why it cannot be validated.

**Dependencies:** P0-15, P0-26a, P0-36 **[2026-09-28]**

**Done when**

- Unsafe/unverified attractions are not offered as executable stops.
- The user sees a clear, non-medical explanation.
- Tests cover missing knowledge retrieval.

---

# 16b. P1 — Bounded LLM agency **[v2.3 · new section]**

## P1-22 — Agentic context loader **[v2.3 · C11]**

**Estimate:** 6 h

**Description**

Implement the LLM tool-calling `LOAD CONTEXT` node in `agents/context_loader.py`: read-only allowlist from the tool registry, iteration cap, deterministic coverage check, fallback to the deterministic loader (P0-30), tool-selection trace into `LiveContext.tool_trace` and provenance.

**Dependencies:** P0-25 (tool registry), P0-30

**Done when**

- Allowlist is enforced; a planner tool call from this node is rejected (test).
- Iteration cap is enforced.
- Incomplete coverage triggers the deterministic loader, and the final `LiveContext` is always complete.
- Tool selection is recorded in provenance.
- Fixture-tool tests run offline.
- The resulting plan is identical to the deterministic-loader plan for the same recorded `LiveContext` (reproducibility given context).
- Tool-call coverage/precision are computable from the trace.

---

## P1-23 — `interpret` prompt and user-reported events **[v2.3 · C10]**

**Estimate:** 7 h

**Description**

Implement the `interpret` prompt and the `USER REPORT → INTERPRET → SCHEMA VALIDATE → CONFIRM → EVENT POLICY` entry into the replanning graph. Output is enum-only (`Event` types, guest ids, location node ids); a constraint-change report routes to ELICIT; low-confidence or hard-constraint-adjacent events interrupt for confirmation; only typed events are persisted.

**Dependencies:** P0-05, P0-13, P0-28, P0-33, P0-34

**Done when**

- The labeled message set (P1-12) produces valid typed events at the target accuracy.
- Low-confidence reports ask instead of guessing (test).
- A `GUEST_FATIGUE` for a guest with an accessibility limit interrupts for confirmation, and on confirmation sets `remaining_walking_cap_minutes` without touching `daily_walking_limit_minutes` (test) **[C23]**.
- A single report yielding two events produces two entries in `state.events`, and `PARTY_RELOCATED` updates `execution_state` before policy (test) **[C23]**.
- "We want to leave at five" routes to ELICIT, not to the event path (test).
- `EventPolicy` — not the LLM — sets severity and `requires_replan` (test).
- No raw report text is persisted or traced.
- Streamlit shows the confirmation prompt.

> **Demo note.** P1-23 is the more visible of the two and should be pulled into the demo as soon as the P0 gate (§19) holds. Neither item is part of the MVP gate.

---

# 17. P2 — Optional advanced capabilities

> **[v2.3 · C21]** All P2 items are **conditional**: each requires a measured limitation from P1-17 before work starts (§22).

## P2-01 — ML preference prediction

**Estimate:** 10 h

**Description**

Train a simple preference model, such as logistic regression, over synthetic/observed interaction features to predict acceptance probability or attraction/category preference.

**Dependencies:** P1-11, P1-16, P1-17

**Done when**

- A held-out evaluation protocol exists.
- The model demonstrably improves a defined preference metric over the deterministic updater/baseline.
- Model version and features are tracked.
- ML failure falls back to stated/deterministic preferences.

---

## P2-02 — Contextual bandit / advanced preference learning

**Estimate:** 13 h

**Description**

Experiment with a contextual recommendation learner only if P2-01 establishes enough signal.

**Dependencies:** P2-01

**Done when**

- Exploration/exploitation behavior is controlled.
- Evaluation compares it against the simpler model.
- It does not bypass hard constraints or deterministic scheduling.

---

## P2-03 — Advanced optimizer

**Estimate:** 12 h

**Description**

Introduce CP-SAT or another optimization strategy only if the greedy optimizer with repair moves demonstrates a measurable limitation (e.g. avoidable no-valid-plan or unmet must-do rates in P1-17).

**Dependencies:** P1-17

**Done when**

- A benchmark proves the improvement.
- The optimizer remains behind the same strategy interface.
- ConstraintChecker and external contracts remain unchanged.

---

## P2-04 — Advanced wait forecasting

**Estimate:** 10 h

**Description**

Only if the available API/historical strategy is demonstrably insufficient, evaluate a wait-time ML model as a residual improvement.

**Dependencies:** P1-07, P1-17

**Done when**

- Backtesting demonstrates a statistically meaningful improvement.
- Data licensing/access is documented.
- The model cannot be a dependency for operating the planner.

---

## P2-05 — Advanced routing

**Estimate:** 7 h

**Description**

Replace or supplement walking estimates with a more precise routing solution only if current routing materially affects evaluation results.

**Dependencies:** P0-09, P1-17

**Done when**

- Routing accuracy is evaluated.
- Improvement is visible in planning metrics.
- The domain still depends only on the routing port.

---

# 18. Recommended implementation sequence **[v2.3 · C22]**

```text
P0-01  Charter / ADRs
   ↓
P0-02..04  Repo / Compose / CI (+ import-boundary check)
   ↓
P0-05..06  Domain contracts + enums
   ↓
P0-07..13  Park State + PostgreSQL + ParkGraph
   ↓
P0-14..15, P0-26a, P0-16..17  Guest Intelligence (P0-26a: accessibility checks)   [2026-09-28]
   ↓
P0-18..23  Deterministic Planner (11 rules, repair moves)
   ↓
P0-28..32  LangGraph + approval (in-process use-cases, deterministic loader)
   ↓
P0-33..34  Monitor + EventPolicy + replanning
   ↓
P0-35..36  API + UI                                   ← MVP gate (§19)
   ↓
P0-24..27  MCP (published capability boundary over the same use-cases; P0-26 = semantic search + MCP tools)
   ↓
P1-01..11  Behavior + simulator + synthetic personas
   ↓
P1-12..17  Scenarios + baselines + metrics + evaluation
   ↓
P1-22..23  Agentic loader + user-reported events       ← pull P1-23 into the demo once the gate holds
   ↓
P1-18..21  Observability + provenance UX
   ↓
P2       Conditional ML / advanced optimization
```

---

# 19. MVP acceptance gate

The project should **not** be considered MVP-complete until the following scenario works end to end:

```text
Natural-language request
        ↓
Guest profiles + accessibility requirements (hard constraints confirmed)
        ↓
Park context (LiveContext with complete coverage)
        ↓
Group preference resolution (eligible sets from context)   [C23]
        ↓
Deterministic plan
        ↓
ConstraintChecker (11 rules)
        ↓
Grounded explanation
        ↓
Human approval
        ↓
Active plan
        ↓
Meaningful simulated event
        ↓
Event detection + EventPolicy
        ↓
Deterministic replanning (from execution state)
        ↓
ConstraintChecker
        ↓
PlanDiff + explanation
        ↓
Human approval
        ↓
Behavior event
        ↓
Preference update (stated_value untouched)
```

### MVP must demonstrate

- zero hard-constraint violations in the controlled test scenarios, against both the checker and the hand-authored expectations;
- no executable recommendation for a closed attraction, and none against a stale snapshot;
- per-guest accessibility constraints enforced as hard constraints;
- at least two opposing guest profiles produce measurably different plans;
- initial and replanning proposals require human approval;
- planner logic can run without an LLM;
- the same scenario is reproducible given its `LiveContext`;
- provenance is available for important planning decisions;
- at least one complete simulated event triggers a valid replan.

---

# 20. Effort summary with code-assistant support **[v2.3 reconciled]**

| Priority | v2.2 (item sum) | v2.3 | Delta |
|---|---:|---:|---:|
| P0 — Must have | 245 h | **258 h** | +13 h (P0-01 +1, P0-04 +1, P0-05 +5, P0-06 +1, P0-11 +1, P0-13 +1, P0-20 +1, P0-21 +1, P0-29 +1) |
| P1 — Should have | 123 h *(v2.2 table said 118)* | **139 h** | +16 h (P1-12 +2, P1-16 +1, P1-22 +6, P1-23 +7) |
| P2 — Stretch (conditional) | 52 h | **52 h** | — |
| **Total** | 420 h | **449 h** | +29 h |

Critical path to the MVP gate: **~229 h** (P0 minus MCP; includes P0-26a, 4 h, split from P0-26 on 2026-09-28), versus ~245 h in v2.2, because P0-24..27 no longer sit in front of the graph.

These estimates assume an engineer already comfortable with Python and LangGraph and using code-assistants as a normal development tool. They are planning estimates, not guarantees; external API behavior and integration discoveries can still move individual tasks.

## How the reduction was applied

- Boilerplate, scaffolding and repetitive configuration: approximately **25–40% faster**.
- Straightforward adapters, schemas and repetitive tests: approximately **20–30% faster**.
- Core algorithms, hard constraints, replanning and evaluation design: approximately **10–20% faster**.
- External integrations, prompt work with confirmation flows, and debugging: kept comparatively conservative.

The engineer remains responsible for architecture, correctness, safety, review and acceptance of generated code.

---

# 21. Critical path

```text
Domain Contracts (incl. GroupObjective, LiveContext, PlanExecutionState)
      ↓
Park State
      ↓
Guest Model
      ↓
Preference Scorer
      ↓
Forecast
      ↓
Greedy Optimizer
      ↓
Constraint Checker (11 rules)
      ↓
Replanner
      ↓
LangGraph State
      ↓
Initial Planning Flow (deterministic loader)
      ↓
Human Approval
      ↓
Monitor + EventPolicy
      ↓
Replanning Flow
```

**[v2.3 · C22]** MCP is off the critical path. The evaluation stack can be developed in parallel once deterministic planning produces stable outputs; the agentic loader and user-reported events attach to a finished graph.

---

# 22. Scope discipline

Do **not** move to P2 because a technology is interesting. Move to P2 only when:

1. P0 is stable.
2. P1 metrics expose a real limitation.
3. The proposed addition has a measurable acceptance criterion.
4. The addition does not weaken the deterministic constraint gate or reproducibility.

**[v2.3]** The same discipline applies to P1-22/P1-23: they are pulled into the demo only after the §19 gate holds, and they never become a dependency of the gate.

The project should prefer a smaller, measurable system over a larger architecture with unverified claims.
