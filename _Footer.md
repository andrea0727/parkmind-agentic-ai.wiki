
These items should be completed before serious agent development begins.

| ID | Work item | Description | Depends on | Definition of Done |
|---|---|---|---|---|
| **P0-01** | Freeze domain contracts | Implement `GuestProfile`, `AccessibilityRequirements`, `BehaviorLog`, `PartyConstraints`, `Stop`, `Plan`, `Event`, `Proposal`, `Provenance`, `CheckResult`, `PlanDiff`, `GroupObjective`. | — | Pydantic/domain contracts exist, are versioned, validated, and covered by contract tests. |
| **P0-02** | Define `ParkMindState` | Implement the LangGraph state contract, keeping `current_plan`, `candidate_plan`, `proposal`, and `approval` separate. | P0-01 | State can represent every transition in the initial and replanning state machines. |
| **P0-03** | Establish `parkmind_core` package | Create the framework-independent deterministic core using the agreed hexagonal architecture. | — | Core imports do not depend on LangGraph, MCP, FastAPI, LLM, or pgvector. |
| **P0-04** | Build `ParkGraph` | Implement attractions, coordinates, operating hours, walking edges, shows, and accessibility metadata. | P0-01 | `walk_minutes`, `open_at`, `showtimes`, and accessibility lookup work deterministically. |
| **P0-05** | Implement `GroupResolver` | Resolve per-guest preferences into a `GroupObjective`. Hard constraints are unioned; soft preferences use fairness-aware aggregation. | P0-01 | Conflicting guest profiles generate deterministic objective weights and fairness metrics. |
| **P0-06** | Implement `PreferenceScorer` | Convert group preferences and optional learned weights into attraction utility. | P0-05 | Same inputs always produce the same utility scores. |
| **P0-07** | Implement `ConstraintChecker` | Implement all 10 hard rules, including per-guest accessibility and ride-safety restrictions. | P0-04, P0-01 | Valid and invalid plans are deterministically classified; accessibility violations are never treated as soft penalties. |
| **P0-08** | Implement `GreedyInsertionOptimizer` | MVP optimizer for deterministic itinerary construction. | P0-04, P0-05, P0-06 | Given identical inputs, optimizer produces reproducible plans. |
| **P0-09** | Implement `ForecastService` abstraction | Create interchangeable forecast interface with API forecast + historical-profile fallback. | P0-01 | Planner can request a forecast without knowing which strategy produced it. |
| **P0-10** | Implement `Replanner` + `PlanDiff` | Support replanning from an approved plan, event, remaining constraints and current context. | P0-07, P0-08 | Replanning produces a candidate plan and explicit diff against the active plan. |
| **P0-11** | Core test suite | Unit/integration tests for graph, scoring, group resolution, optimizer, constraints and replanning. | P0-04 → P0-10 | Core behavior is reproducible and regression-tested before agent integration. |