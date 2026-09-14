These items establish the deterministic foundation and should be completed before serious agent integration.

| ID | Work item | Est. hours | Depends on | Definition of Done |
|---|---|---:|---|---|
| **P0-01** | Freeze domain contracts | **8 h** | — | Pydantic/domain contracts are implemented, versioned and validated. |
| **P0-02** | Define `ParkMindState` | **4 h** | P0-01 | LangGraph state represents initial and replanning workflows. |
| **P0-03** | Establish `parkmind_core` package | **4 h** | — | Framework-independent core structure exists. |
| **P0-04** | Build `ParkGraph` | **14 h** | P0-01 | Graph, walking, opening hours, shows and accessibility metadata work deterministically. |
| **P0-05** | Implement `GroupResolver` | **10 h** | P0-01 | Conflicting profiles produce deterministic group objectives + fairness metrics. |
| **P0-06** | Implement `PreferenceScorer` | **8 h** | P0-05 | Candidate attractions receive deterministic utility scores. |
| **P0-07** | Implement `ConstraintChecker` | **18 h** | P0-01, P0-04 | All 10 hard rules are implemented and tested. |
| **P0-08** | Implement `GreedyInsertionOptimizer` | **16 h** | P0-04, P0-05, P0-06 | Deterministic itinerary generation works. |
| **P0-09** | Implement `ForecastService` abstraction | **8 h** | P0-01 | API + historical fallback strategy is abstracted. |
| **P0-10** | Implement `Replanner` + `PlanDiff` | **14 h** | P0-07, P0-08 | Replanning generates a candidate plan and diff. |
| **P0-11** | Core test suite | **18 h** | P0-04 → P0-10 | Core logic is covered with meaningful regression tests. |

### P0 estimate

**Total: ~122 development hours**

### P0 Exit Gate

The team can execute:

```text
Guest Profiles
      ↓
Group Objective
      ↓
Context
      ↓
Build Plan
      ↓
Check Plan
      ↓
Replan
```

entirely through `parkmind_core`, without LangGraph, MCP or an LLM. This follows the architecture's requirement that the core remain independently reusable from the agent, MCP, simulator and tests.