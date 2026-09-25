## Revision note — September 25, 2026

This page replaces the original eight-week plan (Sep 14 – Nov 8, weekly sprints organised by feature area). The original plan was written before the backlog was estimated. Once all 63 items carried hour estimates, two problems became visible:

1. **The sprint boundaries did not match the dependency graph.** The original Sprint 3 ("Specialist Agents & Tools") assumed agents could be built before the deterministic planning core existed. They cannot: the agent orchestrates a planner that did not yet exist.
2. **Evaluation was scheduled as a feature sprint.** Evaluation measures real plans against baselines, so it can only run once the system produces plans. It is not parallelisable with construction.

The plan is now organised into **four sprints of unequal length**, sized by the work each contains rather than by the calendar. The delivery date moves forward from November 8 to **October 29**. Total scope is unchanged in intent; P0 implementation scope was reduced from 200 h to 143 h through explicit, documented simplifications (see *Scope reduction* below).

---

## Overview

ParkMind is developed across **four sprints, from September 1 to October 29, 2026**, following an iterative and incremental delivery approach.

Each sprint has a single exit condition. A sprint is not closed until that condition is demonstrably met.

| Sprint | Dates | Focus | Load | Status |
|---|---|---|---|---|
| **Sprint 1** | Sep 1 – Sep 27 | Set-up and foundation | 59 h | Completed |
| **Sprint 2** | Sep 28 – Oct 15 | Working end-to-end system | 143 h | In progress |
| **Sprint 3** | Oct 16 – Oct 22 | Evaluation | 45 h | Planned |
| **Sprint 4** | Oct 23 – Oct 29 | Hardening and delivery | 30 h | Planned |

Dates after September 27 are estimates. The hard constraint is that **the end-to-end system must be working by October 15 at the latest**, because Sprints 3 and 4 both depend on a complete system.

## Capacity

Sprint 2 carries 143 h across three engineers. Measured against two weeks of capacity that is **24 h per person per week** of active engineering time. It is defensible but leaves no margin: any item that slips has to be absorbed by cutting scope, not by extending the sprint.

## Weekly meetings

The team holds **two meetings per week** throughout the project, to:

- Track progress against the sprint exit condition.
- Identify blockers as early as possible.
- Discuss technical decisions and dependencies.
- Validate that the implementation is aligned with the frozen architecture.
- Redistribute work or adjust priorities when necessary.

> **Principle:** if a blocker appears, it is raised at the next available meeting rather than held until sprint review.

---

## Sprint 1 — Set-up and foundation

**September 1 – September 27 · 59 h · Completed**

### Objective

Establish the technical foundation: a repository, a frozen architecture, a CI pipeline, typed domain contracts, working data adapters and a persistence layer.

### Delivered

| Item | Estimate |
|---|---|
| P0-01 Freeze implementation charter and ADRs | 4 h |
| P0-02 Repository and Python environment | 5 h |
| P0-03 Docker Compose development environment | 4 h |
| P0-04 CI pipeline | 5 h |
| P0-05 Core domain models | 14 h |
| P0-06 Constraint taxonomy and typed rule identifiers | 5 h |
| P0-07 ThemeParks adapter | 9 h |
| P0-08 Open-Meteo adapter | 4 h |
| P0-12 PostgreSQL schema and repositories | 9 h |

Also delivered outside the numbered backlog: wiki structure, prioritised backlog, branching guidelines, Kanban board, and Spike 1 on LangGraph `interrupt()` / resume.

### Exit condition — met

Typed contracts validate, both data adapters return normalised domain objects, migrations run, and every pull request passes ruff, mypy, pytest and the import-boundary check.

---

## Sprint 2 — Working end-to-end system

**September 28 – October 15 · 143 h · In progress**

### Objective

A guest describes their party, receives a feasible itinerary, approves it, and receives an explained replan when conditions change — end to end, through the graph, on real data.

### Planned work

**Data layer completion — 11 h**

| Item | Estimate | Note |
|---|---|---|
| P0-09 Walking estimates | 2 h | Reduced: static distance matrix, no routing adapter |
| P0-10 Normalization and stable internal IDs | 6 h | |
| P0-11 Snapshot collector | 3 h | Reduced: on-demand fetch with cache |

**Deterministic core — 68 h**

| Item | Estimate | Note |
|---|---|---|
| P0-13 ParkGraph | 9 h | |
| P0-14 GuestProfile service | 6 h | |
| P0-15 Accessibility requirements as hard constraints | 6 h | |
| P0-16 GroupPreferenceResolver | 4 h | Reduced: weighted average with a floor |
| P0-17 PreferenceScorer | 4 h | Reduced: linear scoring function |
| P0-18 ForecastService MVP | 3 h | Reduced: naive persistence forecast |
| P0-19 GreedyInsertionOptimizer | 11 h | |
| P0-20 ConstraintChecker | 12 h | |
| P0-21 Planner re-solve loop | 3 h | Reduced: single retry, not a loop |
| P0-22 PlanDiff | 4 h | |
| P0-23 Replanner | 6 h | Reduced: reuses the optimizer over a frozen plan prefix |

**Capability boundary — 14 h**

| Item | Estimate | Note |
|---|---|---|
| P0-24 Single MCP server foundation | 5 h | |
| P0-25 + P0-27 Data and planner MCP tools | 9 h | Reduced: only the tools the graph actually calls |

**Agent and graphs — 43 h**

| Item | Estimate | Note |
|---|---|---|
| P0-28 LangGraph state | 7 h | |
| P0-29 `elicit` prompt and structured extraction | 7 h | |
| P0-30 Initial planning graph | 9 h | |
| P0-31 `explain` prompt with provenance grounding | 3 h | Reduced: provenance in prose, no dedicated panel |
| P0-32 Human approval: approve / edit / reject | 7 h | |
| P0-33 Event detection and monitor | 4 h | Reduced: one real detector (weather) plus manual trigger |
| P0-34 Replanning LangGraph workflow | 6 h | Reduced: shares nodes with the initial graph |

**Interface — 7 h**

| Item | Estimate | Note |
|---|---|---|
| P0-36 Streamlit MVP | 7 h | Reduced: three screens, no polish |

### Critical path

These eight items are strictly sequential and account for 66 h. Everything else in the sprint can run in parallel around them.

`P0-10` → `P0-13` → `P0-19` → `P0-20` → `P0-30` → `P0-32` → `P0-33` → `P0-34`

### Exit condition

A demo scenario runs start to finish: constraints are extracted from natural language, a plan is produced by the deterministic optimizer, the plan passes the constraint gate, the guest approves it through the interrupt, a weather event triggers a replan, and the guest approves the diff. Accessibility requirements are satisfied in both plans.

---

## Sprint 3 — Evaluation

**October 16 – October 22 · 45 h · Planned**

### Objective

Answer the question the architecture exists to answer: does ParkMind outperform a general-purpose LLM with the same tools?

### Planned work

| Item | Estimate |
|---|---|
| P1-12 Formalize evaluation dataset and scenarios | 7 h |
| P1-13 Popular-first baseline | 4 h |
| P1-14 Static optimized baseline | 4 h |
| P1-15 LLM-only baseline protocol | 6 h |
| P1-16 Evaluation metrics engine | 10 h |
| P1-17 Evaluation report and comparison runner | 8 h |
| P1-18 Langfuse observability | 6 h |

### Exit condition

A reproducible evaluation run produces Preference Alignment Score and Personalization Lift for ParkMind and all three baselines, together with hard-constraint violation counts. Traces are visible in Langfuse.

> **Priority note:** the evaluation layer is promoted to P0 priority while remaining scheduled after construction. Priority and sequence are different things — it is required for delivery, but it cannot be built earlier.

---

## Sprint 4 — Hardening and delivery

**October 23 – October 29 · 30 h · Planned**

### Objective

Make the system stable enough to demonstrate live and document it well enough to defend.

### Planned work

| Work | Estimate |
|---|---|
| Integration tests across the full graph | 8 h |
| Docker Compose end-to-end verification | 4 h |
| Documentation and wiki review against the implementation | 6 h |
| Demo scenarios and rehearsal | 4 h |
| Defense preparation and final delivery | 8 h |

### Exit condition

The full stack starts from a clean checkout with `docker compose up`, the demo scenarios run reliably, the wiki matches the implementation, and the presentation is rehearsed.

---

## Scope reduction

P0 implementation scope was reduced from 200 h to 143 h to fit Sprint 2. Every reduction below is a deliberate simplification, not a deferral of a requirement, unless marked as deferred.

| Item | Original | Revised | Change |
|---|---|---|---|
| P0-09 Routing adapter | 6 h | 2 h | Static distance matrix replaces the routing adapter |
| P0-11 Snapshot collector | 8 h | 3 h | On-demand fetch with cache replaces scheduled collection |
| P0-16 GroupPreferenceResolver | 8 h | 4 h | Weighted average with a minimum-satisfaction floor |
| P0-17 PreferenceScorer | 7 h | 4 h | Linear scoring function |
| P0-18 ForecastService | 7 h | 3 h | Naive persistence forecast |
| P0-21 Re-solve loop | 6 h | 3 h | Single retry rather than a bounded loop |
| P0-23 Replanner | 9 h | 6 h | Reuses the optimizer over a frozen plan prefix |
| P0-25 + P0-27 MCP tools | 14 h | 9 h | Only the tools the graph calls |
| P0-26 Knowledge MCP MVP | 7 h | — | **Deferred to P1** |
| P0-31 `explain` provenance | 5 h | 3 h | Provenance in prose, no dedicated panel |
| P0-33 Event detection | 8 h | 4 h | One real detector plus a manual trigger for the demo |
| P0-34 Replanning graph | 9 h | 6 h | Shares nodes with the initial graph |
| P0-35 FastAPI application layer | 6 h | — | **Deferred**: Streamlit calls the graph directly |
| P0-36 Streamlit MVP | 11 h | 7 h | Three screens, no polish |

None of these reductions touches an architectural invariant. In particular, the constraint gate (P0-20) and accessibility as a hard constraint (P0-15) are **not** reduced: both keep their full estimate.

## Risks to this plan

| Risk | Impact | Response |
|---|---|---|
| The 66 h critical path is sequential | A two-day slip on any link delays the whole sprint | Daily status on critical-path items only; parallel items are reassigned, never the critical path |
| 24 h per person per week leaves no margin | Any unplanned work pushes past October 15 | Scope is the release valve, not the date; the reduction table above shows what else can be cut |
| C18 supersede semantics is unresolved | Affects P0-33 and P0-34 | Time-boxed spike before P0-33 starts |
| Evaluation depends entirely on Sprint 2 closing on time | Sprints 3 and 4 have no slack | If Sprint 2 slips past October 15, Sprint 4 scope is cut before Sprint 3 scope |
