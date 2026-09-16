# ParkMind — Architecture v2.2 (Working Baseline)

> **Status:** Active. This is the version the team builds against.
> **Supersedes:** Architecture v2 / v2.1 (frozen, kept for the record).
> **Scope of change:** v2.2 applies the pre-implementation review. The deterministic core, the
> constraint gate, human-in-the-loop approval and provenance remain frozen. v2.2 (a) fixes
> contradictions between the architecture, the backlog and the folder structure, (b) defines the
> contracts the v2 design assumed but never wrote down, and (c) adds two bounded LLM capabilities —
> user-reported events and agentic context loading — that live in the orchestration layer only.
>
> **How changes are flagged.** Every v2.2 change carries an inline marker `**[v2.2 · Cxx]**` and is
> listed in the traceability table in [§49](#49-mandatory-corrections--traceability). Unmarked text is
> unchanged from v2. Section numbering is preserved; the only structural fix is that the duplicated
> "§49" of v2 is now §49 (traceability) and §50 (final principle).
>
> **Review pass (2026-09-15).** The team-approved baseline was re-read for internal discrepancies; the
> corrections are recorded as **C23** in §49 and marked `**[v2.2 · C23]**` inline. No frozen decision changed.

**Use case:** AI Concierge for planning and replanning a day at a theme park (reference park: Magic Kingdom, Walt Disney World)
**Course:** Capstone — AI Agentic Frameworks

---

# 0. What changed from v1

| # | Change | v1 | v2 | Why |
|---|---|---|---|---|
| 1 | Guest model | Guest existed only as `PartyConstraints` (a constraint bag) | `GuestProfile` is a first-class domain object, at the same level as `Plan` and `Event` | v1 modelled the *trip*, not the *guest*. Without a user model there is no personalization to measure |
| 2 | Group preferences | Collapsed into one shared preference dictionary | Per-guest profiles + explicit **Group Preference Resolution** | A party of four does not have one preference. Resolving that conflict is the genuinely agentic problem |
| 3 | Accessibility | `height_constraints` only, accessibility listed as knowledge corpus | `AccessibilityRequirements` as a **separate hard constraint** inside the ConstraintChecker | As a soft preference, the optimizer could trade a safety limit against enough "liking". That is a safety bug, not a personalization choice |
| 4 | Metrics | Wait minutes, walking minutes, must-do completion, latency, cost | **Personalization metrics are primary**; operational metrics demoted to diagnostics | Minimizing wait time is what Disney Genie already does. It is not our differentiator |
| 5 | Machine learning | LightGBM residual model for wait-time forecasting (P2) | **Removed.** ML effort redirected to a **guest preference model** | Open historical wait datasets already exist (TouringPlans). The professor's criterion is to train a model only where tools/data do not exist. Preference prediction is that case |
| 6 | Cold start | Not addressed | Bootstrap via **synthetic personas** from the existing simulator; the demo metric is a learning curve, not accuracy | We have no real users. A model trained on three demo sessions learns nothing, and we should say so before we are asked |
| 7 | Vector DB | Qdrant (separate container) | **pgvector** on the Postgres instance we already run | Policies and attraction profiles are not a large corpus. This removes one container from Docker Compose with no loss of capability, and pgvector is on the professor's list of valid options |
| 8 | Baselines | Popular-first, Static planner | Popular-first, Static planner, **LLM-only (ChatGPT/Gemini-style)** | "Why not just use ChatGPT?" is the central defence question. We answer it with a measured comparison, not a claim |
| 9 | Behavior data | Recorded for analytics / future learning | Feeds a closed loop that updates the preference model | Behavior should improve the guest's experience, not become marketing analytics with AI on top |

## 0.1 What changed from v2 to v2.2 **[v2.2]**

| # | Change | v2 | v2.2 | Ref |
|---|---|---|---|---|
| 10 | User-reported events | Events came only from the snapshot monitor | The Concierge Agent **interprets** free-text mid-day reports ("grandpa's tired", "we're stuck near Frontierland") into typed `Event`s. Severity and `requires_replan` are still set by the deterministic policy | C10 |
| 11 | Context loading | `LOAD CONTEXT` was an unspecified step | An **agentic context loader**: the LLM chooses which read-only tools to call and with which queries, bounded by an allowlist, an iteration cap and a deterministic coverage check; a deterministic loader is the fallback | C11 |
| 12 | Stated vs learned | `GuestProfile` held a single "learnable" float per dimension | Each dimension is a `PreferenceValue {value, source, confidence, updated_at}`; `BehaviorLog` is its own aggregate | C12 |
| 13 | Stops and execution | `Stop` was attraction-only; nothing tracked where the party is | `Stop.kind` (attraction/show/meal/rest) and `PlanExecutionState` | C13 |
| 14 | Data freshness | Not a rule | Rule 11 `DATA_FRESHNESS` in the constraint gate | C14 |
| 15 | Typed taxonomies | `ride_restrictions: list[str]`, `sensitivities: dict[str, Any]`, height on the party | Closed enums; `Guest` identity object owns height/role | C15 |
| 16 | Personalization Lift | Two components, no combination rule; example arithmetically impossible | Combination rule and minimum common-stop threshold | C16 |
| 17 | Evaluation independence | Gate metrics computed with the same checker that produced the plan | Hand-authored scenario expectations independent of the checker | C17 |
| 18 | Edge behaviors | Undefined | Concurrent events supersede a pending proposal; an unavailable must-do yields a plan with `unmet_must_do` | C18 |
| 19 | Retention | `session_only` promised, checkpointer persisted state anyway | Accessibility flags referenced by id in state; raw user turns masked in traces | C19 |
| 20 | Fairness & learning curve | Unnormalized satisfaction; "prediction error" for a deterministic updater | Satisfaction normalized by eligible set; learning curve = weight distance to persona ground truth | C20 |
| 21 | Document hygiene | Duplicate §49, dangling links, v1 item numbers, Rise of the Resistance at Magic Kingdom | Fixed | C21 |
| 22 | MCP and the critical path | Graph nodes reached the planner through MCP | Graph nodes call application use-cases in-process; MCP is the published capability boundary and the demo/baseline tool transport | C22 |
| 23 | Review corrections | Resolver ran before context; rule 4 contradicted `unmet_must_do`; state held one event; no availability event; heat sensitivity unenforced; example/enum/casing mismatches | Fixed throughout, see §49 C23 | C23 |

**Removed from scope to keep the change budget neutral (v2):** CP-SAT optimizer, LightGBM wait-time forecasting chain, physically separated MCP containers, Claude Desktop integration. **[v2.2 · C21]** In backlog v2.3 these survive only as *conditional* P2 items (P2-03 advanced optimizer, P2-04 advanced wait forecasting, P2-05 advanced routing), each gated on a measured limitation. Budget neutrality is recorded in [§49.1](#491-scope-and-budget-neutrality).

---

# 1. Executive Summary

ParkMind is an **AI decision-support concierge** capable of:

1. Building and maintaining a structured model of each guest in the party.
2. Resolving conflicting preferences within a group.
3. Querying park information through tools/MCP.
4. Building a personalized initial itinerary.
5. Validating that the itinerary is executable **and safe for every guest**.
6. Explaining why each decision was made.
7. Asking the guest for approval before activating the plan.
8. Monitoring changes throughout the day.
9. Detecting relevant events — from the park **or reported by the guest [v2.2 · C10]** — and replanning when necessary.
10. Learning from acceptance and rejection to improve future recommendations.

The fundamental idea of the architecture is unchanged:

> **The agent orchestrates. The planning engine decides.**

v2 added a second sentence:

> **The guest model supplies the objective. The planning engine still owns the decision.**

The LLM interprets intent, coordinates capabilities, interprets events and explains results. A learned preference model shapes the *objective function*. Optimization, constraints and replanning are executed by deterministic code, exactly as in v1.

The following decisions remain frozen and are not reopened: independent domain core, constraint gate, human-in-the-loop via `interrupt/resume`, provenance, graceful degradation on failure, and evaluation through simulation.

---

# 2. The problem we are solving

The visitor has access to fragmented information:

- wait times;
- attraction status;
- operating hours;
- shows;
- weather;
- policies;
- attraction characteristics.

The problem is not finding these data points individually, but combining them into an executable sequence of decisions **that matches the people actually taking the trip**.

Furthermore, a plan created in the morning can become obsolete when:

- an attraction closes;
- a wait time increases significantly;
- it starts raining;
- the group falls behind;
- a constraint changes;
- the user changes their priorities.

And a plan can be *valid but wrong for the party*: a physically feasible, wait-optimal itinerary that ignores a grandparent's walking limit or a child's intensity tolerance has solved the scheduling problem and failed the product problem.

---

# 3. Product Goal

> **Help each guest plan their perfect park day and keep that plan up to date in real time, with the guest's approval for every change.**

This translates into six product principles:

### Personalization
The plan uses the real preferences of every member of the party, not a generic itinerary and not a single averaged preference.

### Reliability
The plan must be executable according to known constraints.

### Safety
Accessibility and safety limits declared by the guest are hard constraints, never traded against utility.

### Adaptability
The system must react to significant changes in the environment.

### Transparency
The user must be able to understand which data and criteria led to a recommendation.

### Human control
A modification of the plan is not applied automatically.

---

# 4. Central architectural decision

> **The LLM handles language understanding, interpretation, orchestration and explanation; planning decisions belong to deterministic code.**

An LLM can correctly interpret:

> "The kids don't like intense rides."

but it should not decide on its own:

> "Therefore, schedule Pirates at 11:20."

That second decision depends on multiple variables:

```text
guest profiles
+
accessibility constraints
+
opening hours
+
wait forecast
+
walking time
+
show windows
+
meal window
+
remaining time
+
other constraints
```

The architecture maintains this separation:

```text
USER
  │
  ▼
LLM / AGENT
interpretation
coordination
explanation
  │
  ▼
GUEST MODEL
preference inference
behavior update
  │
  ▼
DETERMINISTIC PLANNING ENGINE
scoring
optimization
constraints
replanning
  │
  ▼
VALIDATED PLAN
```

The guest model sits *between* the agent and the engine. It produces inputs. It never produces schedules.

> **[v2.2 · C10, C11] What the LLM may and may not decide — stated exactly.**
> The LLM decides *which data to gather* (tool selection and queries, inside an allowlist) and *how to type a user report* (which `Event` a free-text message becomes, with a confidence). It never sets `requires_replan`, never edits `PartyConstraints` or `AccessibilityRequirements` without a confirmation interrupt, never selects or orders stops, and never activates a plan.

---

# 5. Overall architecture

```text
┌──────────────────────────────────────────────────────────────┐
│                        EXPERIENCE                            │
│                 Streamlit / Web Mobile                       │
│                                                              │
│  Chat · Timeline · Proposal Card · Approval · Why this?      │
└───────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────┐
│                     AGENTIC LAYER                            │
│                         LangGraph                            │
│                                                              │
│  Concierge Agent                                             │
│  ├── preference elicitation                                  │
│  ├── agentic context loading        [v2.2 · C11]             │
│  ├── event interpretation (user)    [v2.2 · C10]             │
│  └── explanation                                             │
│                                                              │
│  Replanning workflow                                         │
│  └── event-driven replanning (monitor + user events)         │
└───────────────────────────────┬──────────────────────────────┘
                                │
                     application use-cases (in-process)  [v2.2 · C22]
                                │
             ┌──────────────────┼───────────────────┐
             ▼                  ▼                   ▼
      ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
      │   Data       │  │  Knowledge   │  │   Planner    │
      │ capability   │  │  capability  │  │  capability  │
      └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
             │   (also exposed through parkmind-mcp)     │
             └─────────────────┼─────────────────┘
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                      GUEST MODEL                             │
│                                                              │
│ Guest · GuestProfile · GroupResolver · PreferenceUpdater     │
│ BehaviorLog · AccessibilityRequirements                      │
└───────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
┌──────────────────────────────────────────────────────────────┐
│                    DETERMINISTIC CORE                        │
│                      parkmind_core                           │
│                                                              │
│ ParkGraph · PreferenceScorer · ForecastService               │
│ Optimizer · ConstraintChecker · Replanner · PlanDiff         │
│ EventPolicy                                                  │
└───────────────────────────────┬──────────────────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Postgres + pgvector │
                    │                       │
                    │ state / plans /       │
                    │ snapshots / profiles  │
                    │ + policy embeddings   │
                    └───────────────────────┘

                     ▲
                     │
             ┌───────┴────────┐
             │ EVENT MONITOR  │
             │                │
             │ snapshots      │
             │      ↓         │
             │ event detector │
             │      ↓         │
             │ EventPolicy    │
             └────────────────┘
```

Two structural differences from v1: the **Guest Model** layer is explicit, and there is a **single datastore** (Postgres with the pgvector extension) instead of Postgres + Qdrant. **[v2.2 · C22]** One difference from v2: the agentic layer reaches the capabilities through in-process application use-cases; the MCP server is the published capability boundary over the same use-cases and the transport the demo loader and the LLM-only baseline use, but not the path the graph's correctness depends on (see [§27](#27-mcp-architecture)).

---

# 6. Why not six specialized agents?

The initial presentation showed agents specialized in weather, waits, shows, restaurants, group and profile.

We still preserve that **functional specialization**, but there is no need to turn every capability into an independent LLM.

```text
                    Concierge Agent
                           │
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
          Data          Knowledge     Planner
             │             │             │
          waits         policies        optimize
          weather       attractions     validate
          shows         accessibility   replan
```

There is an important difference between:

> **specialized capability**

and:

> **specialized LLM agent**

Not every capability needs its own agent. Six independent agents would add more prompts, more state, more calls, more latency, more points of failure and more difficulty in evaluation. The architecture aims to demonstrate **agentic orchestration**, not to artificially maximize the number of agents.

---

# 7. Agent 1 — Concierge Agent

## Responsibility

It is the main point of interaction with the guest. It does six things **[v2.2 · C10]**:

### 1. Understand
Converts natural language into structured constraints.

### 2. Profile
Populates and updates `GuestProfile` for each member of the party, and separates safety/accessibility statements into `AccessibilityRequirements`. **[v2.2 · C15]** A statement that produces a *hard* constraint (an accessibility limit, an avoid rule, a departure time) is echoed back for confirmation before it enters the checker — the LLM is the classifier of soft vs hard, and a misclassification there would be a safety bug made by the LLM.

### 3. Orchestrate
Decides which capabilities it needs to query (see [§8](#8-context--policy-analysis-capability)).

### 4. Interact
Maintains the flow with the user and manages approval, including capturing a **categorized reason** on rejection.

### 5. Explain
Turns the planner's structured output into an understandable explanation.

### 6. Interpret **[v2.2 · C10]**
Converts free-text mid-day reports into typed `Event`s. A report that is actually a constraint change ("we want to leave at five now") is routed to elicitation, not to the event path — the event path must not become a back door for editing hard constraints.

---

## Example

### User

```text
We are four people, two adults and two kids.
We definitely want TRON and Space Mountain.
The kids don't like very intense rides.
My father can't walk long distances.
We want lunch around 1 PM.
```

### Agent

It does not answer directly with an attraction. It produces two separate structures:

```json
{
  "party_size": 4,
  "must_do": ["TRON", "Space Mountain"],
  "lunch_window": { "start": "2026-09-14T12:30:00-04:00", "end": "2026-09-14T13:30:00-04:00" },
  "guests": [
    { "guest_id": "g1", "role": "adult",  "pace": "balanced" },
    { "guest_id": "g2", "role": "adult",  "pace": "relaxed"  },
    { "guest_id": "g3", "role": "child",  "sensitivities": { "INTENSITY": "LOW" } },
    { "guest_id": "g4", "role": "child",  "sensitivities": { "INTENSITY": "LOW" } }
  ]
}
```

```json
{
  "accessibility": [
    {
      "guest_id": "g2",
      "daily_walking_limit_minutes": 90,
      "mobility_requirements": ["LIMITED_WALKING"],
      "consent": true
    }
  ]
}
```

The intensity statement is a **preference** (soft, learnable). The walking limit is an **accessibility constraint** (hard, never traded). **[v2.2 · C15]** Before the second structure is used, the agent confirms: *"I'll treat your father's 90-minute walking limit as a hard limit the plan must never exceed — correct?"*

---

# 8. Context & Policy Analysis Capability

This responsibility covers the interpretation of external context. It can use:

```text
Data capability
+
Knowledge capability
```

Its main function is to **turn scattered information into context that is useful to the planner**.

```text
get_live_waits(TRON)
get_attraction_info(TRON)
search_policies("TRON height restrictions")
check_accessibility(TRON, guest_requirements)
get_weather(...)
```

It can produce:

```json
{
  "attraction": "TRON",
  "wait_minutes": 50,
  "status": "OPERATING",
  "eligible_for_group": true,
  "policy_restriction": null,
  "accessibility_conflicts": []
}
```

## 8.1 Agentic context loading **[v2.2 · C11]**

`LOAD CONTEXT` is an LLM tool-calling node with four bounds:

1. **Allowlist.** Only read-only tools (`data.*`, `knowledge.*`). Planner tools are not callable from this node.
2. **Iteration cap.** A fixed maximum number of tool rounds per load.
3. **Coverage rule.** A deterministic check verifies that every candidate attraction has status, wait and (for guests with `ride_restrictions`) an accessibility result; every relevant show has showtimes; weather covers the horizon.
4. **Deterministic twin.** If the LLM loader fails, exceeds the cap, or coverage is incomplete, the deterministic loader (`use_cases/load_context`) fills the gaps by calling the same tools directly.

The output is always a typed `LiveContext` with a `coverage` record and the tool-selection trace in provenance. Reproducibility of planning is stated **given `LiveContext`**: the plan is a deterministic function of the context, and the context is snapshotted, so any run can be replayed.

### Important decision

This capability **does not decide the itinerary**. Its output feeds the planning engine. It is not an independent LLM agent.

---

# 9. Replanning Workflow

The system enters this flow when a significant event exists.

```text
TRON DOWN
```

The replanning workflow receives:

```text
approved_plan
+
event
+
execution_state              [v2.2 · C13]
+
remaining_constraints
+
accessibility_requirements
+
resolved_group_preferences
+
current_context
```

and requests a new solution from the planner.

```text
Event
  ↓
Context gathering
  ↓
Replanner
  ↓
Constraint Checker
  ↓
PlanDiff
  ↓
Explanation
  ↓
Human Approval
  ↓
Behavior capture
```

### Example

Current plan:

```text
10:05 Space Mountain
11:05 Pirates
12:10 TRON
13:00 Lunch
14:30 Haunted Mansion
```

Event:

```text
TRON → DOWN
```

Proposal:

```text
TRON is temporarily unavailable.

I recommend moving Haunted Mansion into the
current TRON slot. TRON will be reconsidered only if
a new availability event is observed.

Your lunch window remains unchanged, and this keeps
total walking within your father's limit.
```

The user decides. The decision — and, if rejected, the reason — is written to the behavior log.

**[v2.2 · C18] Concurrency.** If a new significant event arrives while a proposal is pending, the pending proposal is **superseded**: it is marked `SUPERSEDED`, a behavior event is *not* recorded for it, and the replanning workflow restarts from the active plan with the newest context. Events are never queued behind a pending approval.

---

# 10. Guest Model — `GuestProfile`

This is the largest addition in v2.

In v1 the guest existed only as a set of restrictions. `PartyConstraints` described what the plan *must not* violate, never who the plan is *for*. That made personalization unmeasurable: there was nothing in the system to compare a plan against.

`GuestProfile` becomes a first-class domain object, at the same conceptual level as `Plan` and `Event`.

**[v2.2 · C12]** v2 represented each dimension as a single "learnable" float, which meant learning necessarily overwrote the stated value — contradicting the requirement that observed behavior never silently overwrite explicit statements. v2.2 wraps each dimension:

```python
class PreferenceValue(BaseModel):
    value: float                                   # 0..1 for tolerances; -1..1 for affinities
    source: Literal["stated", "learned", "default"]
    confidence: float                              # 0..1
    updated_at: datetime
    stated_value: float | None                     # retained verbatim once stated; never overwritten


class GuestProfile(BaseModel):
    guest_id: str
    pace: Literal["relaxed", "balanced", "maximizer"]
    queue_tolerance: PreferenceValue
    walking_tolerance: PreferenceValue             # soft comfort, not a limit
    sensitivities: dict[SensitivityKind, SensitivityLevel]     # [v2.2 · C15] typed
    thematic_affinity: dict[str, PreferenceValue]
    preferred_categories: list[AttractionCategory]
    avoided_categories: list[AttractionCategory]
    planning_style: Literal["structured", "flexible", "spontaneous"]
    profile_version: int
```

Two properties matter:

1. **Stated and revealed preferences are both represented.** What the guest declared (`stated_value`) and what the system currently believes (`value`, with `source`) are tracked separately, so drift between them is measurable rather than invisible.
2. **Every dimension carries a confidence.** A preference elicited once in conversation and a preference confirmed across ten accepted proposals are not the same evidence, and the scorer should not treat them as such.

**[v2.2 · C12]** `revealed_behavior` no longer lives inside the profile. `BehaviorLog` is an append-only aggregate keyed by `guest_id` ([§33](#33-domain-contracts)); a state object should not embed an unbounded event stream.

> `walking_tolerance` in the profile is a *comfort* signal and may be traded against utility.
> A walking **limit** is a hard, per-guest daily constraint and belongs in `AccessibilityRequirements`, not in `GuestProfile` — see [§12](#12-accessibility--safety-constraints).

**[v2.2 · C15]** Identity facts that are neither preferences nor accessibility (role, height) live in a separate `Guest` object, so height — a safety input to rule 2 — is per guest and not a dictionary on the party.

---

# 11. Group Preference Resolution

A party of four does not have one preference. A realistic case:

```text
Child      → wants family attractions
Father     → wants thrill rides
Mother     → has low queue tolerance
Grandfather→ needs to minimize walking
```

v1 collapsed all of this into a single `preferences` dictionary, which structurally erases the conflict instead of solving it.

v2 resolves it explicitly:

```text
Guest 1 → profile
Guest 2 → profile
Guest 3 → profile
Guest 4 → profile
        ↓
Group Preference Resolution
        ↓
GroupObjective
        ↓
Deterministic Optimizer
        ↓
Personalized Plan
```

The resolver is deterministic code in `parkmind_core`, not an LLM call. Its contract:

```python
def resolve_group(
    guests: list[Guest],
    profiles: list[GuestProfile],
    accessibility: list[AccessibilityRequirements],
    live_context: LiveContext,                    # [v2.2 · C23] eligibility needs accessibility results
    fairness: FairnessConfig,
) -> GroupObjective
```

**[v2.2 · C23] Ordering.** Per-guest eligible sets depend on `check_accessibility` results, which exist only after `LOAD CONTEXT`. The resolver therefore runs **after** context loading in both graphs ([§35](#35-initial-planning-state-machine), [§36](#36-replanning-state-machine)); in replanning it is re-run so eligible sets reflect the fresh snapshot.

**[v2.2 · C12]** `GroupObjective` was undefined in v2 although it is the interface between resolver, scorer, optimizer *and* event policy. Its contract is in [§33](#33-domain-contracts).

Working policy for the MVP:

- **Hard constraints are the union**, never the average. If one guest cannot ride, that guest is never scheduled onto it (the stop may still exist with `served_guests` excluding them; see [§17](#17-preference-scorer)).
- **Soft preferences are aggregated with a fairness penalty**, so that the optimizer is discouraged from satisfying three guests completely while ignoring the fourth.
- **Minimum satisfaction floor**: a configurable optimization parameter (`FairnessConfig`), not a fixed rule. The exact threshold is selected and evaluated experimentally.
- **[v2.2 · C10] Event thresholds** (queue spike, walking overrun) are derived from the **most sensitive guest**, not the group average, and stored on the `GroupObjective` so the event policy reads one place.

Resolving that conflict without sacrificing anyone is a more interesting and more genuinely agentic problem than minimizing wait time, and it is directly measurable — see *Group Conflict Resolution Rate* in [§45](#45-metrics).

---

# 12. Accessibility & Safety Constraints

Beyond tastes and style, the system must handle reduced mobility, walking limitations, the need for rest breaks, heat sensitivity, and intensity restrictions for certain attractions.

**These must not live inside `GuestProfile`.**

If an accessibility limit is stored as a preference, the optimizer treats it as a utility penalty — something that can be compensated by enough "liking". A guest who loves a ride would then be scheduled onto it despite a stated limit. That is a safety defect, not a personalization trade-off.

So accessibility is a separate object and a **hard rule inside the ConstraintChecker**:

```python
class AccessibilityRequirements(BaseModel):
    guest_id: str
    daily_walking_limit_minutes: int | None
    rest_frequency_minutes: int | None
    mobility_requirements: list[MobilityRequirement]   # [v2.2 · C15] closed enum
    heat_sensitivity: bool
    ride_restrictions: list[RideRestriction]           # [v2.2 · C15] closed enum, derived flags only
    consent: bool
    retention_policy: Literal["session_only", "persisted"]
```

**[v2.2 · C23]** `heat_sensitivity` is enforced by rule 9: a heat-sensitive guest is excluded from `served_guests` of any `outdoor` stop whose hour exceeds the configured temperature threshold in `LiveContext.weather`; if that leaves no served guest, the stop is not scheduled. It is never a utility penalty.

**[v2.2 · C15]** `RideRestriction` is a closed enum aligned one-to-one with the park's published safety-notice taxonomy (for example `NOT_RECOMMENDED_HIGH_G_FORCE`, `NOT_RECOMMENDED_MOTION_SENSITIVITY`, `REQUIRES_TRANSFER_FROM_WHEELCHAIR`). With free strings, `check_accessibility` cannot match, matching fails closed, and every attraction is excluded.

Wired to the Knowledge capability for validation against each attraction's published requirements:

```text
Guest declaration
      ↓
Accessibility constraints
      ↓
Knowledge capability
      ↓
Attraction requirements
      ↓
Constraint validation (hard)
```

### What this is not

This does not turn ParkMind into a medical system. It performs **matching against the safety notices the park already publishes** (for example, "not recommended for guests with heart conditions"). It does not diagnose, infer or interpret medical conditions. **[v2.2 · C10]** The same boundary applies to user-reported events: "grandpa's tired" becomes `GUEST_FATIGUE(guest_id=g2)` and nothing more.

### Privacy handling

Because this is sensitive information:

- store the **derived flag**, not the underlying statement — `NOT_RECOMMENDED_HIGH_G_FORCE`, never a health description;
- require **explicit consent** before persisting anything;
- default to **session-only retention**;
- never send this data to the LLM prompt unless it is needed to phrase an explanation, and then only as the derived flag.

**[v2.2 · C19] Retention versus checkpointing.** v2 promised `session_only` while `AccessibilityRequirements` sat inside `ParkMindState`, which the LangGraph checkpointer persists to Postgres regardless. v2.2 resolves this: the graph state carries `accessibility_ref` (ids) and the requirements are loaded per run from a session store that honors `retention_policy`; checkpoints therefore never contain the flags. Raw user turns — where the original statement necessarily passes through the `elicit` and `interpret` prompts — are **masked in observability traces** ([§42](#42-observability)).

This point generalizes something v1 already contained: `height_constraints` existed in `PartyConstraints` and accessibility was already listed in the Knowledge corpus. v2 makes it a first-class, enforced constraint instead of a scattered one.

---

# 13. Two kinds of intelligence — as a hierarchy, not a rivalry

A clarification, because this is the point most likely to be misread as reopening the frozen decision on the deterministic engine.

It is not a parallel system. It is a hierarchy:

```text
LEARNED INTELLIGENCE              DETERMINISTIC CORE
  User preference prediction        Business rules
  Preference inference              Constraints
  Behavior patterns         →       Scheduling
  (produces the inputs)             Optimization
                                    Validation
                                    Replanning
                                    (produces the decision)
        └────────────┬────────────────────┘
                     ▼
              Personalized Plan
```

- The **LLM** never decides the schedule.
- The **ML model** never decides the itinerary — it only tunes the objective function that the optimizer already maximizes.
- The **deterministic block still governs.** ML only gives it better input numbers.
- For the MVP, preference adaptation is deterministic (`PreferenceUpdater`); an ML preference model is a later optional extension.
- **[v2.2 · C10, C11]** The LLM's two new capabilities — choosing what to look up and typing what the guest reports — produce *inputs* (a `LiveContext`, an `Event`) that the deterministic block consumes. Neither produces a decision.

Every plan, regardless of how it was scored, still passes the constraint gate and still requires human approval.

---

# 14. Guest Preference Model (ML)

## 14.1 Why the wait-time model was removed

v1 proposed a LightGBM residual model for wait-time forecasting as a stretch item. Two questions were raised in review: does that model already exist, and where does the dataset come from?

Both were resolved:

- The model does not exist — v1's P2-02 proposed that we train it ourselves.
- The data **does** exist. TouringPlans.com publishes open historical Walt Disney World wait-time datasets going back to 2012, in CSV, with a data dictionary and full metadata (park hours, Extra Magic Hours, season, proximity to holidays), including both *posted* and *actual* wait — precisely the inputs a residual model needs.
  <https://touringplans.com/walt-disney-world/crowd-calendar#DataSets>

This is a problem for the proposal, not a solution. The professor's criterion is to train ML **only where the necessary tools or data do not already exist**. Wait-time forecasting is exactly the case where both exist, which makes it the weakest possible candidate for a custom model — even though the dataset is limited to Walt Disney World.

**Decision:** drop the wait-time ML chain. Use Walt Disney World (Magic Kingdom) as our reference client, so the existing public data is usable as historical fallback; forecast through the API with a historical-profile fallback, as v1's MVP path already did.

The four options were considered explicitly and closed: use a pre-existing model (does not apply — none is public); train on TouringPlans (possible, but single-park); use synthetic simulator data; or drop it and redirect the ML effort. We took the last one.

## 14.2 Where ML actually earns its place

The natural ML problem for this product is **predicting guest preference**, because no external tool provides the guest-specific preference model we need. For the MVP, however, the adaptation loop is deterministic; the ML model is a later optional extension.

### MVP — deterministic preference update

```text
BehaviorEvent
      ↓
PreferenceUpdater
      ↓
Updated PreferenceValue (value, source=learned, confidence)
```

### P2 — ML preference model

```text
Historical interactions
        ↓
Features
        ↓
ML model
        ↓
Probability the guest likes
attraction / category
```

Something simple is sufficient: a logistic regression over proposal accept/reject, or a bandit over attraction categories. The output is a set of weights consumed by `PreferenceScorer` — never a schedule.

## 14.3 The cold-start problem

We must answer this before it is asked.

We have no real users, only a one-day demo. A model trained on three test sessions learns nothing. The answer is to use the simulator we are already building to generate **synthetic personas** and demonstrate a *learning curve*, not perfect prediction:

```text
Synthetic personas (simulator)
        ↓
N simulated sessions with accept/reject
        ↓
Bootstrap of utility weights
        ↓
Demonstrable learning curve
```

**[v2.2 · C20] What the curve measures.** A deterministic updater has no "prediction error". The MVP learning curve is the **distance between the effective preference weights and the persona's ground-truth weights** (L1 over the shared dimension space) as a function of the number of simulated sessions. Persona ground truth lives in the same weight space the updater adjusts, so convergence demonstrates that the feedback plumbing works — it does not demonstrate generalization, and we say so in the defence.

**The demo metric is not "the model is right".** It is that the distance decreases as the guest interacts more with the system. That is something we can show with real numbers, without promising an outcome we will not have time to reach.

---

# 15. Deterministic Planning Engine

`parkmind_core` remains isolated from:

```text
LangGraph
MCP
FastAPI
pgvector
LLM
```

This allows exactly the same logic to be executed from:

```text
Agent
MCP
Simulator
Unit tests
```

The hexagonal architecture is kept because it allows the same domain to be reused regardless of transport or framework. **[v2.2 · C22]** Isolation is enforced in CI by an import-boundary check, not by discipline alone (backlog P0-04).

The core contains:

```text
ParkGraph
GroupResolver
PreferenceScorer
ForecastService
Optimizer
ConstraintChecker
Replanner
PlanDiff
EventPolicy            [v2.2 · C10]
```

`GroupResolver` is new in v2. **[v2.2 · C10]** `EventPolicy` (severity, `requires_replan`, profile-aware thresholds) is named explicitly as core so that both event sources are judged by the same deterministic code. The preference *learner* lives in the Guest Model layer, not in the core — the core consumes weights, it does not train.

---

# 16. ParkGraph

`ParkGraph` represents the planning space.

It maintains:

```text
attractions
shows
meal and rest nodes          [v2.2 · C13]
location / land nodes        [v2.2 · C10]
coordinates
opening hours
walking edges
accessibility metadata
outdoor / weather-exposed flag   [v2.2 · C15]
```

It enables operations such as:

```python
walk_minutes(a, b)
open_at(a, t)
showtimes(show)
eligible_by_height(a, guest)                          # static catalog metadata
resolve_location(alias) -> node_id     # [v2.2 · C10] "near Frontierland" → frontierland
```

**[v2.2 · C23]** ParkGraph holds only *static* eligibility metadata (height minimums, `outdoor`). Safety-notice matching is the Knowledge capability's job; the results arrive in `LiveContext.accessibility_results` and the graph never stores notices, so the fail-closed rule in [§43](#43-failure-handling) has one owner.

### Example

```text
Space Mountain
      │
      │ 4 min
      ▼
Tomorrowland (land node)
      │
      │ 7 min
      ▼
Pirates
```

The planner uses this graph to avoid creating an itinerary that is mathematically correct but physically impossible. **[v2.2 · C10]** Land nodes exist so that a user-reported location resolves to a graph node the `interpret` prompt selects from an enum, never from free text.

---

# 17. Preference Scorer

Converts human preferences into utility. In v2 its input is the **resolved group objective** plus learned weights, not a flat preference dictionary.

```text
GuestProfile(s)
      ↓
GroupResolver
      ↓
learned weights (optional)
      ↓
PreferenceScorer
      ↓
utility per candidate stop
```

Example:

```text
TRON            +10
Space Mountain   +9
Pirates          +8
Haunted Mansion  +6
Character Meet   +2
```

And penalties:

```text
Very intense ride     -5
Long wait             -4
Long walking          -3
High uncertainty      -2
Guest left unserved   -6   (fairness penalty, new in v2)
```

Conceptually:

```text
utility =
preference
- queue_penalty
- walking_penalty
- risk_penalty
- change_penalty
- fairness_penalty
```

The LLM can identify:

> "The kids don't like intense rides."

The `PreferenceScorer` transforms that into a quantifiable function. The learned model adjusts the coefficients of that function over time. Neither of them writes a timetable.

**[v2.2 · C20] Per-guest satisfaction is normalized by the guest's eligible set.** A height-restricted child has structurally fewer eligible attractions; unnormalized satisfaction would make every plan for that party look unfair. Satisfaction for guest *g* is computed over the attractions *g* is eligible for, and the MVP assumption is stated explicitly: **the party moves together**; a stop with `served_guests ⊂ party` means the other guests wait nearby, so per-guest walking equals party walking.

---

# 18. Forecast Service

Forecasting stays an **interchangeable layer**, but the residual ML branch is removed (see [§14.1](#141-why-the-wait-time-model-was-removed)).

```text
ForecastService
      │
      ▼
CompositeForecastStrategy
      │
      ├── API Forecast
      │
      └── Historical Profile
```

### MVP and final scope

```text
API Forecast
    ↓
Historical fallback
```

Historical profiles are built from our own Postgres snapshots, with the public TouringPlans dataset available as a reference for the Walt Disney World case.

---

# 19. Optimizer

The optimizer answers a purely computational question:

> Given the constraints and current context, what itinerary maximizes the objective?

```text
GreedyInsertionOptimizer
```

CP-SAT is **removed from scope** in v2 (conditional P2 only). Greedy insertion was already the mandatory MVP path in v1, and the freed hours fund the guest model. If a second strategy is ever needed, the `Optimizer` port already allows it to be added without touching the rest of the core.

The objective:

```text
maximize:

Σ utility
− λq · queue
− λw · walking
− λr · risk
− λc · plan_changes
− λf · fairness_gap
```

`λc` is only active during replanning. `λf` is new in v2 and penalizes plans where one guest's satisfaction is far below the group's.

**[v2.2 · C18] An honest note on greedy.** Greedy insertion is myopic. With fixed windows, must-dos, a walking budget and a fairness term it will sometimes fail where a small search would succeed. The re-solve loop in [§21](#21-what-happens-when-the-checker-fails) therefore uses a bounded set of *named repair moves* rather than an unspecified "encode the violation". The defence rests on gate metrics, reproducibility and personalization lift — not on schedule quality, where an LLM-only plan may occasionally read better.

---

# 20. Constraint Gate

This is the **functional safety control of the system**.

```text
Candidate Plan
      │
      ▼
ConstraintChecker
      │
 ┌────┴─────┐
PASS       FAIL
 │           │
 ▼           ▼
Proposal   Re-solve
```

The checker validates **eleven** hard rules — the eight from v1, two accessibility rules from v2, and one data-quality rule **[v2.2 · C14]**:

```text
 1. Park opening hours
 2. Height constraints (per guest)
 3. Show schedule windows
 4. Must-do attractions
 5. Avoid attractions
 6. Party-level walking budget (if configured)
 7. Lunch window
 8. Departure time
 9. Per-guest accessibility limits and rest requirements
10. Ride safety restrictions per guest
11. Data freshness                                   (new in v2.2)
```

**[v2.2 · C23] Canonical rule ids** (the values `CheckResult.violations[].rule` carries):

```text
 1  OPENING_HOURS        stop outside attraction/park operating window, or status ≠ OPERATING
 2  HEIGHT               a served guest is below the attraction's height minimum
 3  SHOW_ARRIVAL         arrival later than show start − buffer
 4  MUST_DO              see semantics below
 5  AVOID                an avoided attraction is scheduled
 6  WALKING_BUDGET       party walking exceeds party_walking_budget_minutes
 7  LUNCH_WINDOW         no MEAL stop inside the lunch window
 8  DEPARTURE            last stop ends after departure_time
 9  ACCESSIBILITY        per-guest daily walking limit, remaining cap, rest frequency, heat exposure
10  RIDE_RESTRICTION     a served guest has a RideRestriction the attraction's notice conflicts with,
                         or no notice is on file (fail closed)
11  DATA_FRESHNESS       LiveContext older than the freshness window, or age unknown
```

**[v2.2 · C23] Rule 4 semantics.** Rule 4 passes when every must-do is either scheduled or listed in `Plan.unmet_must_do` with an unavailability reason traceable to `LiveContext.statuses` (`DOWN`, `CLOSED` or `REFURBISHMENT` for the whole remaining horizon). A must-do that is missing for any other reason, or listed as unmet while `OPERATING`, is a violation. This is what makes [§21](#21-what-happens-when-the-checker-fails) consistent with the checker.

Rules 9 and 10 are **not weighted**. They cannot be satisfied partially and cannot be traded against utility. Rules may still be added or removed by team decision — except 9, 10 and 11, which are safety- and integrity-bearing.

**[v2.2 · C14] Rule 11 — `DATA_FRESHNESS`.** A plan is only as valid as the snapshot it was checked against. Rule 11 fails a candidate whose `LiveContext` is older than the configured freshness window for status data, and fails closed when the snapshot age is unknown. Without it, "0% closed-attraction rate" would be measured against stale data and mean nothing.

---

# 21. What happens when the checker fails?

Suppose the candidate plan contains:

```text
12:55 Lunch
13:00 Show
```

but the rule requires arriving five minutes early.

The checker returns:

```json
{
  "valid": false,
  "violations": [
    {
      "rule": "SHOW_ARRIVAL",
      "message": "Arrival must be <= show start - 5 min",
      "stop": "show_001"
    }
  ]
}
```

The agent does not decide how to correct it. The planner solves again:

```text
Candidate
    ↓
Constraint failure
    ↓
Re-solve with a repair move
    ↓
New Candidate
    ↓
ConstraintChecker
```

This avoids using the LLM as a validation mechanism.

**[v2.2 · C18] Repair moves are named and bounded.** For a greedy optimizer, "encode the violation" means one of a fixed set of deterministic moves, selected by rule id:

| Rule id | Repair move |
|---|---|
| `SHOW_ARRIVAL`, `LUNCH_WINDOW`, `DEPARTURE` | Pin the fixed-window stop and re-insert the neighbours |
| `MUST_DO` | Force-insert the must-do at its best feasible slot before optional stops; if unavailable for the whole horizon, move it to `unmet_must_do` |
| `OPENING_HOURS`, `AVOID` | Forbid the node and re-solve |
| `HEIGHT`, `RIDE_RESTRICTION` | Remove the guest from `served_guests`; if none remain, forbid the node and re-solve |
| `WALKING_BUDGET`, `ACCESSIBILITY` | Drop the lowest-utility optional stop, or insert a REST stop, whichever the violation names |
| `DATA_FRESHNESS` | **Not a planner move.** The graph reloads `LiveContext` and re-checks once; if still stale, the run fails closed with an explicit stale-data result **[v2.2 · C23]** |

The loop is capped. **A must-do that is unavailable for the whole horizon is not an infeasible plan**: the planner returns a valid plan with the attraction listed in `Plan.unmet_must_do` and the explanation says so. "No valid plan" is reserved for genuinely infeasible constraint sets.

---

# 22. Proposal Layer

```text
Validated Plan
+
Provenance
+
PlanDiff
+
Explanation
       ↓
Proposal
```

Example:

```text
Your next stop:

10:05 — Space Mountain
Expected wait: 25 min
Walking time: 4 min

Why this choice?

It is one of your must-do attractions, currently has
a 25-minute wait, fits before your next fixed event, and
keeps the party's total walking within the declared limit.
```

---

# 23. Human-in-the-loop

LangGraph uses:

```text
interrupt()
```

to pause the workflow.

State:

```text
candidate_plan
proposal
approval = pending
```

The user selects:

```text
APPROVE
EDIT
REJECT
```

---

## Approve

```text
candidate plan
      ↓
active plan
      ↓
behavior log: ACCEPTED
```

## Edit

```text
user edit
      ↓
apply_edits
      ↓
ConstraintChecker
      ↓
Proposal
      ↓
behavior log: EDITED (+ what changed)
```

## Reject

```text
categorized reason
  ↓
behavior log: REJECTED (+ reason category)
  ↓
replanning / preference update
```

New in v2: rejection captures a **reason category**, not just a count. Counting rejections tells us the system is wrong; categorizing them tells us *how*.

```python
RejectionReason = Literal[
    "TOO_MUCH_WALKING",
    "TOO_MUCH_WAITING",
    "WRONG_ATTRACTION_TYPE",
    "BAD_TIMING",
    "GUEST_LEFT_OUT",
    "OTHER",
]
```

**[v2.2 · C15]** Two further interrupts exist beside approval: **hard-constraint confirmation** during elicitation ([§7](#7-agent-1--concierge-agent)) and **event confirmation** for low-confidence or hard-constraint-adjacent user reports ([§36](#36-replanning-state-machine)). All three use the same `interrupt()` mechanism.

There is still no path such as:

```text
LLM
 ↓
change production plan directly
```

---

# 24. Event Monitor

The monitor runs independently of the agent.

```text
snapshots
   ↓
Event Detector
```

It looks for events such as:

```text
ATTRACTION_DOWN
ATTRACTION_AVAILABLE      [v2.2 · C23] status returns to OPERATING
WAIT_SPIKE
RAIN_INCOMING
BEHIND_SCHEDULE
```

The monitor **does not wake the LLM for every snapshot**. It applies rules first.

**[v2.2 · C10] Two sources, one policy.**

| Source | Producer | Typing | Confidence |
|---|---|---|---|
| `monitor` | Snapshot-to-event detector (rule-based) | Deterministic | From detector rules |
| `user` | `interpret` prompt over a free-text report | LLM, schema-validated, enum-only | From extraction |

Both feed the same deterministic `EventPolicy`, which alone assigns severity and `requires_replan`. The monitor and a user report of the same closure produce **one** event: idempotency keys cover both sources.

---

# 25. Event Severity and Actionability

Not every change deserves a replan. Each event carries:

```text
type
source            [v2.2 · C10]
severity
confidence
requires_replan
```

```json
{
  "type": "WAIT_SPIKE",
  "source": "monitor",
  "attraction_id": "space_mountain",
  "delta_minutes": 35,
  "severity": "MEDIUM",
  "confidence": 0.92,
  "requires_replan": true
}
```

```json
{
  "type": "GUEST_FATIGUE",
  "source": "user",
  "guest_id": "g2",
  "severity": "MEDIUM",
  "confidence": 0.88,
  "requires_replan": true
}
```

In v2 the threshold is **profile-aware**: the same 35-minute spike is significant for a guest with low `queue_tolerance` and may be ignorable for a maximizer. Severity stays rule-based; the threshold is read from the `GroupObjective`, where it is derived from the most sensitive guest ([§11](#11-group-preference-resolution)).

**[v2.2 · C10]** For `source = user`, a confidence below the configured threshold, or an event type that would adjust a hard constraint (`GUEST_FATIGUE` for a guest with an accessibility limit), triggers a confirmation interrupt before the policy runs. The LLM's confidence is an input to that gate; it never sets `requires_replan`.

**[v2.2 · C23] Deterministic effects per type.** `EventPolicy` maps each type to a bounded effect on typed state, never to free-form edits:

| Type | Effect | Default severity |
|---|---|---|
| `ATTRACTION_DOWN` | Forbid node for the horizon | HIGH if in plan or must-do, else LOW |
| `ATTRACTION_AVAILABLE` | Lift the forbid | MEDIUM if in `unmet_must_do`, else LOW (no replan) |
| `WAIT_SPIKE` | Re-forecast the node | MEDIUM if `delta_minutes ≥ event_thresholds.queue_spike` |
| `RAIN_INCOMING` | Penalize `outdoor` stops in the affected hours | MEDIUM if an outdoor stop falls in the window |
| `BEHIND_SCHEDULE` | Replan from `execution_state.as_of` | MEDIUM if `minutes_behind ≥ threshold` |
| `GUEST_FATIGUE` | Set `execution_state.remaining_walking_cap_minutes[guest_id]` (confirmed via interrupt) and force a REST stop next | MEDIUM |
| `PARTY_RELOCATED` | Applied to `execution_state.current_location_node_id` **before** policy; not a trigger by itself | LOW |

---

# 26. Event-driven Agentic Loop

```text
                 ┌─────────────┐
                 │   PERCEIVE  │
                 │ data/events │  ← monitor snapshots + user reports [v2.2]
                 └──────┬──────┘
                        │
                        ▼
                 ┌─────────────┐
                 │    REASON   │
                 │    Agent    │  ← interpret, choose what to look up
                 └──────┬──────┘
                        │
                        ▼
                 ┌─────────────┐
                 │     USE     │
                 │    TOOLS    │
                 └──────┬──────┘
                        │
                        ▼
                 ┌──────────────┐
                 │ GUEST MODEL  │
                 │  objective   │
                 └──────┬───────┘
                        │
                        ▼
                 ┌──────────────┐
                 │     PLAN     │
                 │ deterministic│
                 └──────┬───────┘
                        │
                        ▼
                 ┌─────────────┐
                 │   VALIDATE  │
                 │ constraints │
                 └──────┬──────┘
                        │
                        ▼
                 ┌─────────────┐
                 │    EXPLAIN  │
                 └──────┬──────┘
                        │
                        ▼
                 ┌─────────────┐
                 │    HUMAN    │
                 │   APPROVAL  │
                 └──────┬──────┘
                        │
                        ▼
                 ┌──────────────┐
                 │  OBSERVED    │
                 │  BEHAVIOR    │
                 └──────┬───────┘
                        │
                        ▼
                 ┌──────────────┐
                 │  PREFERENCE  │
                 │    UPDATE    │
                 └──────┬───────┘
                        │
                        ▼
                   ACTIVE PLAN
                        │
                        ▼
                    MONITOR
                        │
                        └──────► PERCEIVE
```

v1's loop ended at approval and monitoring. v2 closes it: what the guest accepts or rejects feeds back into the model that produced the recommendation. That closed loop is what makes "the system adapts to the user over time" a demonstrable claim rather than a slide.

**[v2.2] What "agentic" means here, stated for the defence.** Both graphs are fixed state machines; the LLM does not choose the path. The autonomy lives in the loop — the system perceives, acts through tools, validates, asks, learns and reacts to change without being re-prompted — and in two bounded LLM decisions: what to look up, and how to type what the guest reports. ParkMind is an autonomous planning loop with bounded LLM discretion and mandatory human approval; it is not an LLM that acts freely.

---

# 27. MCP Architecture

MCP represents the boundary of reusable capabilities.

> Use MCP for domain capabilities that have their own dependencies or that we want to be able to demonstrate/reuse independently of the agent.

Operations that only manipulate graph state remain in-process tools.

## MCP

```text
Data
Knowledge
Planner
```

## In-process

```text
validate_constraints
apply_edits
diff_plans
format_proposal
summarize_context
resolve_group_preferences
update_guest_profile
```

**[v2.2 · C22] MCP is a transport, not the critical path.** The LangGraph nodes call the application use-cases in-process (`services/use_cases/*`). `parkmind-mcp` exposes the *same* use-cases as `data.*`, `knowledge.*` and `planner.*` tools for reuse and demonstration, and the agentic context loader ([§8.1](#81-agentic-context-loading-v22--c11)) calls the read-only tools through the same registry the MCP server publishes. Nothing in the graph's correctness depends on the MCP transport being up, and no business logic exists only behind MCP. This keeps baseline #7 intact and removes ~26 h from the path to the end-to-end gate.

**[v2.2 · C23] What MCP is responsible for.** MCP is the **published capability boundary** of the system: the one place ParkMind's capabilities exist as typed, discoverable, provenance-carrying tools independent of the concierge graph. In the demo configuration the context loader consumes `data.*` and `knowledge.*` **through the MCP client** (the in-process loader is the fallback, selected by configuration through the same port), and the LLM-only baseline ([§44](#44-evaluation)) consumes all three namespaces through `parkmind-mcp`, so "same tool access" is a property of the transport rather than a claim. The graph calls the planner in-process; `planner.*` exists for external clients. No MCP tool can activate or mutate the active plan — activation exists only on the approval path.

---

# 28. MCP Deployment Strategy

A single server:

```text
parkmind-mcp
```

with namespaces:

```text
data.*
knowledge.*
planner.*
```

v1 kept physical separation into `mcp-data` / `mcp-knowledge` / `mcp-planner` as a stretch item. v2 **removes it from scope**. It is a purely operational change that does not alter the conceptual contract and does not demonstrate anything the single server does not already demonstrate.

---

# 29. Data MCP Tools

### `get_live_waits`

Input:

```json
{ "attraction_ids": ["space_mountain", "tron"] }
```

Output:

```json
{
  "waits": [
    { "attraction_id": "space_mountain", "wait_minutes": 25, "status": "OPERATING" },
    { "attraction_id": "tron", "wait_minutes": 50, "status": "OPERATING" }
  ],
  "provenance": {
    "source": "ThemeParks.wiki",
    "snapshot_id": "snap_123"
  }
}
```

**[v2.2]** MVP scope is **standby** queues only; Lightning Lane and virtual-queue data are recorded raw in snapshots but not planned against.

### `get_attraction_status`

```text
OPERATING
DOWN
CLOSED
REFURBISHMENT
```

### `get_schedule`
Returns operating hours.

### `get_showtimes`
Returns actual showtimes.

### `get_weather`
Returns weather information relevant to the planning interval.

### `get_walking_time`
Returns the estimated time between two nodes.

### `get_attraction_info`
Returns attraction metadata, including `outdoor` **[v2.2 · C15]**.

---

# 30. Knowledge MCP

Backed by **pgvector** in v2. **[v2.2 · C21]** The knowledge store sits behind a `KnowledgeStore` port with two adapters: pgvector (baseline) and in-memory (fixtures and tests). Which adapter the demo runs is an ADR decision recorded in backlog P0-01; the contract does not change either way.

### `search_policies`
Useful for questions such as:

```text
"Can this child ride Space Mountain?"
```

### `find_similar_attractions`
Useful for semantic requests:

```text
"I want something similar to Pirates but less intense."
```

### `check_accessibility` *(new in v2)*

Input: an attraction plus a guest's derived accessibility flags.
Output: a pass/fail with the specific published requirement that conflicts.

```json
{
  "attraction_id": "space_mountain",
  "guest_id": "g2",
  "eligible": false,
  "conflicting_requirement": "NOT_RECOMMENDED_HIGH_G_FORCE",
  "provenance": { "source": "park_safety_notice", "version": "2026-01" }
}
```

This is the tool that makes rule 10 of the constraint gate enforceable against real published data rather than hardcoded assumptions. **[v2.2 · C14]** Because the check fails closed, **coverage of the seed notice corpus is a product-quality issue**: an attraction with no notice on file is excluded for any guest with restrictions. The corpus is therefore a versioned, reviewed artifact, and its coverage is reported ([§45](#45-metrics)).

### `recall_feedback`
Exists for analysis. It does not automatically modify system behavior — preference updates go through the Guest Model, which is explicit and inspectable, not through retrieval.

---

# 31. Planner MCP

## `build_plan`

```text
resolved group objective
+
accessibility requirements
+
context
+
forecast
      ↓
candidate plan
```

## `check_plan`

```text
candidate
+
rules (11)
      ↓
CheckResult
```

## `replan`

```text
current plan
+
execution state          [v2.2 · C13]
+
event
+
remaining constraints
+
current context
      ↓
new candidate
+
diff
```

## `score_preferences`
Allows inspection of how preferences were translated — including which weights came from the guest's statements and which from learned behavior.

## `forecast_waits`
Exposes the selected forecasting strategy.

---

# 32. Common MCP Contract

All tools return structured data and provenance.

```json
{
  "data": {},
  "provenance": {
    "source": "ThemeParks.wiki",
    "snapshot_id": "snap_123",
    "retrieved_at": "2026-09-11T10:15:00-04:00",
    "strategy": "api_forecast",
    "version": "v1"
  }
}
```

This makes it possible to answer:

> "Where did this number come from?"

without depending on the LLM's memory. For preference-derived numbers, provenance additionally records whether the weight was **stated** or **learned**. **[v2.2 · C12]** The full `Provenance` schema is in [§33](#33-domain-contracts).

---

# 33. Domain Contracts

Contracts are a **foundational priority decision** and must be frozen before developing the agents. **[v2.2 · C12, C13, C15]** v2.2 adds the contracts the v2 design assumed but did not write: `Guest`, `PreferenceValue`, `GroupObjective`, `LiveContext`, `PlanExecutionState`, `Provenance`, and the closed enums. All timestamps are timezone-aware, park-local (`America/New_York` for the reference park).

## Enums *(new in v2.2)* **[C15]**

```python
AttractionStatus   = Literal["OPERATING", "DOWN", "CLOSED", "REFURBISHMENT"]
StopKind           = Literal["ATTRACTION", "SHOW", "MEAL", "REST"]
SensitivityKind    = Literal["INTENSITY", "DARKNESS", "HEIGHTS", "WATER", "LOUD_NOISE", "SPINNING"]
SensitivityLevel   = Literal["LOW", "MEDIUM", "HIGH"]
AttractionCategory = Literal["THRILL", "FAMILY", "DARK_RIDE", "SHOW", "WATER", "CHARACTER", "TRANSPORT"]
MobilityRequirement = Literal["LIMITED_WALKING", "WHEELCHAIR", "ECV", "STROLLER_AS_WHEELCHAIR"]
RideRestriction    = Literal[                      # one-to-one with published safety-notice taxonomy
    "NOT_RECOMMENDED_HIGH_G_FORCE",
    "NOT_RECOMMENDED_MOTION_SENSITIVITY",
    "NOT_RECOMMENDED_HEART_CONDITION",
    "NOT_RECOMMENDED_BACK_NECK",
    "NOT_RECOMMENDED_EXPECTANT",
    "REQUIRES_TRANSFER_FROM_WHEELCHAIR",
    "USES_SERVICE_ANIMAL",        # guest side; the attraction side lives in the notice corpus
]
EventSource        = Literal["monitor", "user"]
```

## Guest *(new in v2.2)* **[C15]**

```python
class Guest(BaseModel):
    guest_id: str
    role: Literal["adult", "child"]
    height_cm: float | None
```

Identity facts only. Height is a safety input to rule 2 and is per guest, not a dictionary on the party.

## PreferenceValue *(new in v2.2)* **[C12]**

```python
class PreferenceValue(BaseModel):
    value: float
    source: Literal["stated", "learned", "default"]
    confidence: float
    updated_at: datetime
    stated_value: float | None      # verbatim, never overwritten by learning
```

## GuestProfile *(revised in v2.2)* **[C12, C15]**

```python
class GuestProfile(BaseModel):
    guest_id: str
    pace: Literal["relaxed", "balanced", "maximizer"]
    queue_tolerance: PreferenceValue
    walking_tolerance: PreferenceValue
    sensitivities: dict[SensitivityKind, SensitivityLevel]
    thematic_affinity: dict[str, PreferenceValue]
    preferred_categories: list[AttractionCategory]
    avoided_categories: list[AttractionCategory]
    planning_style: Literal["structured", "flexible", "spontaneous"]
    profile_version: int
```

## AccessibilityRequirements *(revised in v2.2)* **[C15, C19]**

```python
class AccessibilityRequirements(BaseModel):
    guest_id: str
    daily_walking_limit_minutes: int | None
    rest_frequency_minutes: int | None
    mobility_requirements: list[MobilityRequirement]
    heat_sensitivity: bool
    ride_restrictions: list[RideRestriction]
    consent: bool
    retention_policy: Literal["session_only", "persisted"]
```

Held in a session store; referenced from graph state by `guest_id` only ([§12](#12-accessibility--safety-constraints)).

## BehaviorLog *(separate aggregate in v2.2)* **[C12]**

```python
BehaviorEventType = Literal[
    "PROPOSAL_ACCEPTED",
    "PROPOSAL_REJECTED",
    "PROPOSAL_EDITED",
    "ATTRACTION_COMPLETED",
    "ATTRACTION_SKIPPED",
    "ALTERNATIVE_REQUESTED",
]

class BehaviorEntry(BaseModel):
    entry_id: str                   # idempotency key
    event_type: BehaviorEventType
    proposal_id: str | None
    plan_id: str | None
    decision: Literal["ACCEPTED", "REJECTED", "EDITED"] | None
    rejection_reason: RejectionReason | None
    attraction_ids: list[str]
    timestamp: datetime


class BehaviorLog(BaseModel):
    guest_id: str
    entries: list[BehaviorEntry]
```

## GroupObjective *(new in v2.2)* **[C12]**

```python
class FairnessConfig(BaseModel):
    lambda_fairness: float
    min_satisfaction_floor: float       # configurable, evaluated experimentally (C04)


class GroupObjective(BaseModel):
    objective_version: str
    weights: dict[str, float]                       # scorer coefficients (λq, λw, λr, λc, λf, affinity weights)
    per_guest_eligible: dict[str, list[str]]        # guest_id → attraction ids allowed by rules 2 and 10 (from LiveContext)
    hard_constraints: HardConstraintSet             # union over guests
    fairness: FairnessConfig
    event_thresholds: EventThresholds               # queue spike / walking overrun; most-sensitive guest
    weight_provenance: dict[str, Literal["stated", "learned", "default"]]
```

## PartyConstraints *(revised in v2.2)* **[C15]**

```python
class PartyConstraints(BaseModel):
    party_size: int
    guests: list[Guest]
    must_do: list[str]
    avoid: list[str]
    lunch_window: TimeWindow | None                 # TimeWindow carries aware datetimes, not clock times
    departure_time: datetime
    party_walking_budget_minutes: int | None        # optional global constraint (rule 6), separate from per-guest limits
    constraints_version: int
```

Profiles and accessibility are no longer embedded here; they are separate aggregates keyed by `guest_id`. The free-form `preferences: dict[str, Any]` from v1 is gone.

## LiveContext *(new in v2.2)* **[C11]**

```python
class LiveContext(BaseModel):
    snapshot_id: str
    retrieved_at: datetime
    waits: dict[str, WaitEstimate]
    statuses: dict[str, AttractionStatus]
    showtimes: dict[str, list[datetime]]
    weather: list[WeatherHour]
    accessibility_results: list[AccessibilityCheck]  # each carries attraction_id, guest_id, eligible, conflicting_requirement  [C23: tuple keys do not serialize]
    coverage: CoverageReport                        # which required lookups are present; drives fallback
    tool_trace: list[ToolCall]                      # which tools the loader chose, and why
```

## Stop *(revised in v2.2)* **[C13]**

```python
class Stop(BaseModel):
    node_id: str                                    # attraction, show, meal or rest node
    kind: StopKind
    arrival_time: datetime
    departure_time: datetime
    expected_wait_minutes: float
    walking_minutes: float
    utility: float
    served_guests: list[str]
```

## Plan *(revised in v2.2)* **[C18]**

```python
class Plan(BaseModel):
    plan_id: str
    version: int
    stops: list[Stop]
    total_wait_minutes: float
    total_walking_minutes: float
    objective_value: float
    per_guest_satisfaction: dict[str, float]        # normalized by eligible set (C20)
    unmet_must_do: list[str]                        # must-dos unavailable for the whole horizon
    provenance: Provenance
```

## PlanExecutionState *(new in v2.2)* **[C13]**

```python
class PlanExecutionState(BaseModel):
    plan_id: str
    completed_stop_ids: list[str]
    skipped_stop_ids: list[str]
    current_location_node_id: str | None
    as_of: datetime
    walking_minutes_consumed: dict[str, float]      # per guest
    remaining_walking_cap_minutes: dict[str, float] # [v2.2 · C23] per guest; set by EventPolicy on confirmed
                                                    # GUEST_FATIGUE; never exceeds daily limit − consumed
```

Feeds `BEHIND_SCHEDULE` detection, replanner stop-preservation and the simulator.

## Event *(revised in v2.2)* **[C10]**

```python
class Event(BaseModel):
    event_id: str                                   # idempotency key across sources
    type: Literal[
        "ATTRACTION_DOWN",
        "ATTRACTION_AVAILABLE",     # [v2.2 · C23] status back to OPERATING
        "WAIT_SPIKE",
        "RAIN_INCOMING",
        "BEHIND_SCHEDULE",
        "GUEST_FATIGUE",            # new: user-reported
        "PARTY_RELOCATED",          # new: user-reported
    ]
    source: EventSource
    attraction_id: str | None
    guest_id: str | None
    location_node_id: str | None
    delta_minutes: float | None                     # [v2.2 · C23] WAIT_SPIKE
    minutes_behind: float | None                    # [v2.2 · C23] BEHIND_SCHEDULE
    affected_hours: list[datetime] | None           # [v2.2 · C23] RAIN_INCOMING
    severity: Literal["LOW", "MEDIUM", "HIGH"]      # set by EventPolicy only
    confidence: float
    timestamp: datetime
    requires_replan: bool                           # set by EventPolicy only
```

Type-specific fields are typed optionals rather than a free `dict`, so the policy and the metrics engine read them without parsing.

## Proposal *(revised in v2.2)* **[C18]**

```python
class Proposal(BaseModel):
    proposal_id: str
    base_plan_id: str
    candidate_plan_id: str
    reason: str
    triggering_event_id: str | None
    diff: PlanDiff
    explanation: str
    approval_status: Literal["PENDING", "APPROVED", "REJECTED", "EDITED", "SUPERSEDED"]
    rejection_reason: RejectionReason | None
    provenance: Provenance
```

## Provenance *(new as a contract in v2.2)* **[C12]**

```python
class Provenance(BaseModel):
    snapshot_id: str
    retrieved_at: datetime
    data_sources: list[Literal["themeparks_wiki", "queue_times", "open_meteo", "cache", "historical"]]
    forecast_strategy: str
    optimizer_strategy: str
    constraints_version: int
    objective_version: str
    preference_model_version: str
    prompt_versions: dict[str, str]                 # elicit / explain / interpret
    knowledge_corpus_version: str | None
    weight_provenance: dict[str, Literal["stated", "learned", "default"]]
```

This is the decision-provenance subset of the trace metadata in [§42](#42-observability), made into a contract so a plan can answer "where did this number come from?" without the LLM's memory. **[v2.2 · C23]** Run identifiers (`thread_id`, `plan_id`, `event_id`) are trace metadata, not provenance; they live on the run, not on the plan.

---

# 34. LangGraph State

```python
class ParkMindState(TypedDict):
    thread_id: str
    messages: list

    constraints: PartyConstraints | None
    constraints_valid: bool
    pending_hard_constraint_confirmation: list[str] | None   # [v2.2 · C15]

    guest_profiles: list[GuestProfile]
    accessibility_ref: list[str]                     # [v2.2 · C19] guest ids; flags loaded per run, never checkpointed
    group_objective: GroupObjective | None

    live_context: LiveContext | None
    execution_state: PlanExecutionState | None       # [v2.2 · C13]

    current_plan: Plan | None
    candidate_plan: Plan | None

    events: list[Event]                              # [v2.2 · C23] a report can yield several typed events
    event_confirmation: Literal["PENDING", "CONFIRMED", "DISMISSED"] | None   # [v2.2 · C10]

    check_result: CheckResult | None
    diff: PlanDiff | None

    proposal: Proposal | None

    approval: Literal["PENDING", "APPROVED", "REJECTED", "EDITED"] | None   # [v2.2 · C23] same casing as Proposal
    rejection_reason: RejectionReason | None

    provenance: list[Provenance]
    preference_model_version: str | None
    iteration: int
```

The separation of `current_plan` / `candidate_plan` / `proposal` / `approval` is preserved, so that an unapproved plan is never treated as active.

---

# 35. Initial Planning State Machine

```text
START
  │
  ▼
ELICIT
  │
  ▼
BUILD GUEST PROFILES
  │
  ▼
CONFIRM HARD CONSTRAINTS  (interrupt if any new hard constraint)   [v2.2 · C15]
  │
  ▼
VALIDATE CONSTRAINTS
  │
  ├── invalid → ELICIT
  │
  ▼
LOAD CONTEXT  (agentic loader → coverage check → deterministic fallback)   [v2.2 · C11]
  │
  ▼
RESOLVE GROUP OBJECTIVE  (needs LiveContext.accessibility_results)          [v2.2 · C23]
  │
  ▼
BUILD PLAN
  │
  ▼
CHECK PLAN  (11 rules)
  │
  ├── fail → RE-SOLVE (bounded repair moves)
  │
  ▼
EXPLAIN
  │
  ▼
PROPOSE
  │
  ▼
INTERRUPT
  │
  ▼
HUMAN DECISION
  │
  ├── APPROVE → LOG BEHAVIOR → PERSIST → END
  │
  ├── EDIT → LOG BEHAVIOR → APPLY EDIT → CHECK → PROPOSE
  │
  └── REJECT → LOG REASON → UPDATE PREFERENCES → ELICIT / REPLAN
```

---

# 36. Replanning State Machine

```text
MONITOR EVENT ────────────────────────────┐
                                          │
USER REPORT                               │
  │                                       │
  ▼                                       │
INTERPRET (LLM → typed Event)             │      [v2.2 · C10]
  │                                       │
  ├── constraint change → ELICIT          │
  │                                       │
  ▼                                       │
SCHEMA VALIDATE                           │
  │                                       │
  ▼                                       │
CONFIRM  (interrupt if low confidence or hard-constraint-adjacent)
  │                                       │
  ├── dismissed → END                     │
  │                                       │
  ▼                                       ▼
APPLY EXECUTION UPDATES  (PARTY_RELOCATED → execution_state; dedupe by event_id)   [v2.2 · C23]
  │
  ▼
EVENT POLICY  (per event; profile-aware thresholds; sets severity + requires_replan)
  │
  ├── no event requires replan → IGNORE
  │
  ├── proposal pending → SUPERSEDE pending proposal         [v2.2 · C18]
  │
  ▼
LOAD CONTEXT
  │
  ▼
RESOLVE GROUP OBJECTIVE  (re-run: eligible sets from the fresh context)   [v2.2 · C23]
  │
  ▼
REPLAN  (from current plan + execution state)
  │
  ▼
CHECK PLAN
  │
  ├── fail → RE-SOLVE
  │
  ▼
PLAN DIFF
  │
  ▼
EXPLAIN
  │
  ▼
PROPOSE
  │
  ▼
INTERRUPT
  │
  ├── APPROVE → LOG BEHAVIOR → PERSIST
  │
  ├── EDIT → LOG BEHAVIOR → RECHECK
  │
  └── REJECT → LOG REASON → UPDATE PREFERENCES → KEEP CURRENT PLAN
```

The replanning graph runs on the party's thread; a run in progress when a new event arrives is superseded, never queued. **[v2.2 · C23]** The `constraint change → ELICIT` branch ends the replanning run and starts the initial-planning graph on the same thread from `ELICIT` with the current plan as `current_plan`; a plan produced that way still requires approval.

---

# 37. Example — Initial Planning

### User

```text
We are 4 people.
Two adults and two kids.

Must do:
TRON
Space Mountain
Pirates

The kids don't like very intense rides.
My father can't walk more than about 90 minutes total.

Lunch around 1 PM.
Leave around 7 PM.
```

### Agent

```text
Understood. I'll build a plan around TRON, Space Mountain and Pirates,
keep the intensity low for the kids, and hold total walking under
90 minutes for your father.

One check before I plan: I'll treat the 90-minute limit as a hard limit
the plan must never exceed, not a preference. Is that right?
```

*(user confirms)* **[v2.2 · C15]**

### Structured state

```json
{
  "party_size": 4,
  "must_do": ["tron", "space_mountain", "pirates"],
  "lunch_window": { "start": "2026-09-14T12:30:00-04:00", "end": "2026-09-14T13:30:00-04:00" },
  "departure_time": "2026-09-14T19:00:00-04:00",
  "guests": [
    { "guest_id": "g1", "role": "adult", "height_cm": 178 },
    { "guest_id": "g2", "role": "adult", "height_cm": 172 },
    { "guest_id": "g3", "role": "child", "height_cm": 118 },
    { "guest_id": "g4", "role": "child", "height_cm": 110 }
  ]
}
```

```json
{
  "profiles": [
    { "guest_id": "g1", "pace": "maximizer", "queue_tolerance": { "value": 0.7, "source": "stated", "confidence": 0.6 } },
    { "guest_id": "g2", "pace": "relaxed",   "queue_tolerance": { "value": 0.4, "source": "stated", "confidence": 0.6 } },
    { "guest_id": "g3", "sensitivities": { "INTENSITY": "LOW" } },
    { "guest_id": "g4", "sensitivities": { "INTENSITY": "LOW" } }
  ],
  "accessibility": [
    { "guest_id": "g2", "daily_walking_limit_minutes": 90, "consent": true, "retention_policy": "session_only" }
  ]
}
```

### Group resolution

```text
Conflict: g1 maximizer vs g2 relaxed
Resolution: front-load one high-intensity must-do for g1,
            cap consecutive stops, insert REST stop at 15:30
Eligible sets: g4 excluded from TRON and Space Mountain (height)
Fairness gap (normalized): 0.12  (target < 0.25)
Event thresholds: wait spike ≥ 20 min (from g2, most sensitive)
```

### Checker

```text
✓ opening hours
✓ must-do
✓ height constraints (g4 not in served_guests for TRON, Space Mountain)
✓ lunch
✓ departure
✓ walking (party)
✓ show windows
✓ avoid rules
✓ per-guest accessibility   (g2: 74 / 90 min)
✓ ride safety restrictions
✓ data freshness            (snapshot 3 min old)
```

### Explanation

```text
I recommend Space Mountain first because it is one of your
must-do attractions and currently has a 25-minute wait.

It fits comfortably before your next fixed event, requires only
about four minutes of walking, and leaves enough walking budget
to reach Pirates and TRON without exceeding your father's limit.
Your younger child is under the height requirement, so the plan
schedules the adults and older child to ride while you wait nearby.
```

### Proposal

```text
10:05 Space Mountain
11:05 Pirates
12:10 TRON
13:00 Lunch
...

[Approve]
[Edit]
[Reject]
```

---

# 38. Example — Personalization Lift

Same park, same day, same weather, same hard constraints. Only the profiles differ.

### Profile A — family, low intensity tolerance

```text
10:10 Small World
11:00 Jungle Cruise
12:00 Haunted Mansion
13:00 Lunch
14:20 Character Meet
```

### Profile B — adult maximizer

```text
09:05 TRON
10:15 Space Mountain
11:20 Big Thunder
12:30 Seven Dwarfs Mine Train        [v2.2 · C21: was Rise of the Resistance, not at Magic Kingdom]
13:40 Lunch (short)
```

```text
Stop sets (ATTRACTION + SHOW only; MEAL/REST excluded per §45):
  A = {Small World, Jungle Cruise, Haunted Mansion, Character Meet}
  B = {TRON, Space Mountain, Big Thunder, Seven Dwarfs Mine Train}
Jaccard distance over stop sets: 1.00   (0 common stops)
Order distance over common stops: N/A   (0 common stops < minimum of 3)
Personalization Lift:            1.00   (combination rule in §45)
```

**[v2.2 · C16, C23]** v2's example reported an order correlation of 0.11 over a single common stop, which is undefined, and counted "Lunch" as a common stop although MEAL stops are excluded from the metric. The example now follows the definition exactly.

If Profile A and Profile B produced nearly the same plan, this number would show it immediately — there would be no real personalization, regardless of what the presentation claims. This is the single most important measurement in the project and it is why [§45](#45-metrics) defines it operationally rather than leaving it as an open question.

---

# 39. Example — Attraction Closure

Current plan:

```text
10:05 Space Mountain
11:05 Pirates
12:10 TRON
13:00 Lunch
14:30 Haunted Mansion
```

Event:

```text
TRON → DOWN
```

System:

```text
Monitor
   ↓
Event Detector
   ↓
EventPolicy: HIGH severity, requires_replan
   ↓
Wake LangGraph
```

Replanning:

```text
current plan
+
execution state (Space Mountain completed, party at Adventureland)
+
TRON down
+
remaining constraints
+
accessibility budget remaining
+
live context
   ↓
Replanner
```

Candidate result:

```text
11:55 Haunted Mansion
13:00 Lunch
14:40 Alternative attraction
```

Checker:

```text
PASS
```

If TRON later reopens, the monitor emits `ATTRACTION_AVAILABLE` **[v2.2 · C23]**; because TRON is a must-do it is MEDIUM and may trigger another replan. A currently unavailable attraction is never treated as an active stop in a validated plan.

Proposal:

```text
TRON is currently unavailable.

I moved Haunted Mansion into the available slot and preserved
your lunch window. Total walking stays at 78 of your 90 minutes.
TRON will be reconsidered only after a new availability event is observed.

Would you like to apply this change?

[Approve]
[Keep current plan]
```

## 39.1 Example — User-reported event **[v2.2 · C10]**

### User

```text
Grandpa's pretty tired and we're stuck near Frontierland.
```

### Interpret

```json
[
  { "type": "GUEST_FATIGUE",    "source": "user", "guest_id": "g2", "confidence": 0.88 },
  { "type": "PARTY_RELOCATED",  "source": "user", "location_node_id": "frontierland", "confidence": 0.95 }
]
```

`g2` has an accessibility limit, so `GUEST_FATIGUE` is hard-constraint-adjacent → **confirmation interrupt**:

```text
I'll add a rest stop now and reduce the remaining walking for your father.
I won't change his 90-minute limit. OK?
```

### Policy

```text
PARTY_RELOCATED → applied first: execution_state.current_location_node_id = frontierland (LOW, no trigger)
GUEST_FATIGUE   → MEDIUM, requires_replan; execution_state.remaining_walking_cap_minutes[g2] = 40
                  (confirmed; daily limit 90 untouched); force REST stop next
BEHIND_SCHEDULE → derived deterministically from execution state vs plan (+18 min) → MEDIUM
```

### Result

A replan from Frontierland with a rest stop first; the raw sentence is never stored — only the two typed events.

---

# 40. Explainability and Provenance

The explanation is generated only after the plan.

The LLM receives:

```text
validated plan
+
plan diff
+
source data
+
provenance
+
which preferences drove the choice
```

It is not given freedom to invent figures.

```text
Why Space Mountain?

Must-do: yes
Current wait: 25 minutes
Walking time: 4 minutes
Next event: 90 minutes
Preference match: g1 thrill affinity 0.8 (stated)
Plan impact: lunch window preserved, walking budget 74/90
```

Every number must exist in the corresponding source. Preference-derived numbers are labelled **stated** or **learned**, so the guest can see not only what the system decided but what it believes about them — and correct it.

**[v2.2 · C17] Groundedness is checked deterministically.** After generation, every numeral in the explanation is extracted and asserted to be a subset of the numerals in the supplied payload (plan, diff, provenance, preference signals). A failure retries once with the violating numbers listed, then falls back to a template rendering. No LLM judge sits on the safety path.

---

# 41. Memory Architecture

Two kinds of memory, now on one datastore:

| Guest data / memory → PostgreSQL | Knowledge → pgvector (same instance) |
|---|---|
| Guests | Park policies |
| Preferences | Attraction descriptions |
| Feedback | Accessibility information |
| Behavior | FAQs |
| Plans | Semantic domain knowledge |

Rationale for pgvector over Qdrant: we already run Postgres for transactional guest state. Policies and attraction profiles are not a large corpus. pgvector covers the retrieval need, removes an entire container from Docker Compose, and is listed as a valid option in the suggested stack. If the corpus ever outgrows it, the Knowledge contract is unchanged and the backend can be swapped.

Vector search must not be used as a replacement for the guest's transactional state.

**[v2.2 · C21]** Snapshots store the **raw provider payload** (jsonb) beside the normalized rows, so an ID-mapping bug can be re-normalized instead of re-collected.

---

# 42. Observability

Langfuse records:

```text
graph run
  ├── node
  ├── LLM
  ├── tool selection (context loader)     [v2.2 · C11]
  ├── MCP
  ├── guest model
  ├── planner
  ├── checker
  └── proposal
```

Metadata (a superset of the `Provenance` contract of [§33](#33-domain-contracts): run identifiers are added at trace time **[v2.2 · C23]**):

```text
thread_id
plan_id
snapshot_id
forecast_version
optimizer_strategy
constraints_version
objective_version
prompt_version (elicit / explain / interpret)
preference_model_version
knowledge_corpus_version
event_id
```

Scores:

```text
constraint_violations
accessibility_violations
data_freshness
groundedness
preference_alignment
fairness_gap
plan_diff_size
tool_call_coverage / precision        [v2.2 · C11]
event_interpretation_accuracy         [v2.2 · C10]
data_quality
latency
cost
```

**[v2.2 · C19]** Raw user turns are masked in traces. The `elicit` and `interpret` prompts necessarily see accessibility- and fatigue-adjacent statements; only the typed outputs are traced verbatim.

---

# 43. Failure Handling

```text
Degrade, don't fail.
```

### API unavailable
```text
live data → recent cached snapshot → historical profile
```
Rule 11 still applies: a cached snapshot older than the freshness window fails the gate for status-dependent stops.

### Forecast unavailable
```text
API forecast → historical profile
```

### pgvector retrieval unavailable
```text
retrieval → static rules / known metadata
```

For accessibility checks this degradation is **not** permitted: if the attraction's safety requirements cannot be retrieved, the attraction is excluded from the candidate set rather than scheduled without validation.

### Preference model unavailable or low confidence
```text
learned weights → stated preferences only
```

The system always has a working objective function. The model is an improvement, never a dependency.

### Invalid LLM JSON
```text
schema validation → retry → safe recovery
```

### Agentic context loader fails / exceeds cap / incomplete coverage **[v2.2 · C11]**
```text
LLM loader → deterministic loader fills the gaps
```

### Event interpretation invalid or low confidence **[v2.2 · C10]**
```text
ask the guest → never guess; dismissed report → no event
```

### Concurrent event while a proposal is pending **[v2.2 · C18]**
```text
supersede pending proposal → restart replanning from the active plan
```

### Must-do unavailable for the whole horizon **[v2.2 · C18]**
```text
valid plan + unmet_must_do → explanation states it
```

### Duplicate event
```text
idempotency key (both sources)
```

---

# 44. Evaluation

Three baselines:

### Baseline 1 — Popular-first
Schedule the highest-rated attractions in popularity order.

### Baseline 2 — Static optimized plan
Full optimization once, no replanning.

### Baseline 3 — LLM-only *(new in v2)*

A single hosted LLM with the same tool access and the same prompt, asked to produce the itinerary directly. No guest model, no deterministic optimizer, no constraint gate.

This baseline exists to answer the central defence question — *why not just use ChatGPT or Gemini?* — with measurements rather than assertions. Expected failure modes we intend to quantify: hard-constraint violations, accessibility violations, non-reproducibility across identical runs, and near-identical plans for opposing profiles (low personalization lift).

**Fairness protocol:** the baseline receives the same guest information, park state, weather/context, available data tools, time horizon and output requirements as ParkMind. It does not receive the deterministic optimizer, Guest Preference Model, or constraint gate during generation. Its generated itinerary is then evaluated **post hoc with the same constraint checker and evaluation metrics** used for ParkMind. **[v2.2 · C10, C17]** The baseline also receives the same read-only tools the agentic loader may call (including `check_accessibility`, which is a data tool), the same event descriptions as text — including user reports — and a replanning turn per event. Temperature and model version are pinned. **[v2.2 · C23]** Tool access is provided through `parkmind-mcp`, so the baseline and ParkMind call byte-identical tools.

### ParkMind

```text
Guest model
+
Agentic planning
+
constraints
+
dynamic replanning
+
human approval
```

**[v2.2 · C17] Evaluation independence.** ParkMind's violation rate against its own checker is 0% by construction; only a checker bug could change it, and the same bug would hide baseline violations. Therefore every scenario carries **hand-authored expected outcomes** (expected violations for the baselines, expected eligible sets, expected unmet must-dos) written independently of the checker code. Gate metrics for ParkMind are reported against those expectations *and* the checker; disagreement between the two is a checker defect and blocks release.

---

# 45. Metrics

v1's headline metrics measured itinerary optimization. Minimizing wait time is what Disney Genie already does; it is not our differentiator. In v2 the personalization metrics are **primary**, the correctness metrics remain a **gate**, and the operational metrics are demoted to **diagnostics**.

## Primary — personalization (what we are claiming)

### Preference Alignment Score
How well does the generated plan reflect the guest's declared preferences? Computed as the weighted overlap between plan stops and per-guest affinity, normalized to 0–1, over the guest's eligible set **[v2.2 · C20]**.

### Proposal Acceptance Rate
What share of recommendations does the guest accept?

### Rejection Reason Distribution
*Why* are recommendations rejected? Categorized by `RejectionReason`, not merely counted. A system rejected 40% of the time for `TOO_MUCH_WALKING` and one rejected 40% of the time for `WRONG_ATTRACTION_TYPE` have entirely different defects.

### Stated vs. Revealed Preference Drift
Does actual behavior match what the guest declared? Measured as `|value − stated_value|` per dimension, which `PreferenceValue` makes directly computable **[v2.2 · C12]**.

### Personalization Lift — *the decisive metric*

> How different are the itineraries generated for two opposing profiles, given the same park, the same day, the same weather and the same hard constraints?

Two components **[v2.2 · C16]**:

- `J` = Jaccard distance over the stop sets (`ATTRACTION` and `SHOW` stops; `MEAL`/`REST` excluded) **[C23: SHOW stated explicitly]**.
- `O` = normalized Kendall-tau distance over the order of common stops, computed only when the number of common stops ≥ 3; otherwise `O = N/A`.

Combination: `Lift = J` when `O` is N/A; otherwise `Lift = 0.7·J + 0.3·O`. Reported per profile pair, always with both components shown. **Reported for two pair classes**: *opposing* profiles (expected high — a sanity check) and *similar* profiles (the credible number; a system that only differentiates caricatures has not personalized).

### Group Conflict Resolution Rate
How often does the system resolve conflicting in-group preferences while holding all hard constraints? Reported together with the **fairness gap** — the spread between the best- and worst-served guest, over each guest's eligible set.

## Gate — correctness (non-negotiable)

```text
Hard constraint violation rate        target: 0%
Accessibility violation rate          target: 0%
Closed-attraction recommendation rate
Stale-data recommendation rate         [v2.2 · C14]
Must-do completion rate (excluding unmet_must_do, reported separately)
Invalid schedule rate
Checker/expectation agreement          [v2.2 · C17]
Notice-corpus coverage of candidate set [v2.2 · C14]
```

Any accessibility violation is a release blocker, not a score.

## Diagnostic — operational (reported, not claimed)

```text
Total wait minutes
Total walking minutes
Number of plan changes
Plan diff size
```

## Agent and system quality

```text
Preference extraction accuracy
Hard/soft classification accuracy            [v2.2 · C15]
Event interpretation accuracy                [v2.2 · C10]
Tool-call correctness                        [v2.2 · C11]
Groundedness (deterministic numeral check)
p95 latency
Cost per initial plan
Cost per replan
Failure recovery rate
```

**[v2.2 · C10, C11] Definitions.**
- *Event interpretation accuracy*: over a frozen, labeled set of user messages, the share whose typed `Event` list matches the expected list (type, guest, location); confidence calibration reported alongside.
- *Tool-call correctness*: `coverage` = required lookups present after the LLM loader (before fallback); `precision` = 1 − share of calls outside the required set; iterations per load. The deterministic loader scores 1.0 / 1.0 by construction and is the reference.

## Metrics we deliberately exclude

```text
revenue generated
upsell probability
restaurant conversion
commercial intent
```

The questions the system should be able to answer about a guest are:

```text
What does the guest like?
What do they avoid?
How much walking can they tolerate?
How long are they willing to wait?
Which experiences do they prefer?
Do they accept recommendations?
Do their preferences change?
Does ParkMind get better at planning for them?
```

This builds a user-centered system, not marketing analytics with AI on top.

---

# 46. Simulator

The simulator serves two purposes in v2.

## 1. Reproduce a historical day

```text
Historical snapshots
       ↓
Execute plan (PlanExecutionState)
       ↓
Simulate events (monitor + injected user reports)   [v2.2 · C10, C13]
       ↓
Trigger replan
       ↓
Measure outcome
```

## 2. Generate synthetic personas *(new in v2)*

```text
Persona definitions (pace, tolerances, affinities)
       ↓
N simulated sessions with accept/reject
       ↓
Bootstrap of utility weights
       ↓
Learning curve (weight distance to persona ground truth)
```

It must use `parkmind_core` directly and must not depend on the LLM to compute metrics, so results stay deterministic, fast and reproducible. Scenarios pin a `LiveContext` snapshot, so the agentic loader is bypassed in evaluation and exercised only in its own metric.

---

# 47. MVP Definition

The MVP is complete when this flow works end to end:

```text
User
 ↓
Guest profiles + accessibility requirements (hard constraints confirmed)
 ↓
Group preference resolution
 ↓
Data tools
 ↓
Initial plan
 ↓
Constraint check (11 rules)
 ↓
Explanation
 ↓
Human approval
 ↓
Active plan
 ↓
Simulated event
 ↓
Event detection
 ↓
Replanning
 ↓
Constraint check
 ↓
Plan diff
 ↓
Explanation
 ↓
Human approval
 ↓
Behavior logged → preference updated
 ↓
Updated plan
```

Plus one measurement: **personalization lift between two opposing profiles is non-trivial.** A working pipeline that produces the same plan for everyone has not met the MVP bar. **[v2.2]** User-reported events and the agentic loader are *not* part of the MVP gate; they are P1 and are pulled into the demo only once the gate holds.

---

# 48. Open questions for review

Points where we would value the professor's opinion before Sprint 2:

1. **Personalization lift as the headline metric.** We combine Jaccard over the stop set with an order distance over common stops (≥ 3), and report opposing *and* similar profile pairs. Is that the right operationalization?
2. **Cold start honesty.** Our claim is a *learning curve on synthetic personas* (weight distance to ground truth), not predictive accuracy. Is that an acceptable demonstration of ML value for a capstone, given we have no real users?
3. **Single-park data dependency.** Using Magic Kingdom as the reference client makes the public dataset usable but ties part of the evaluation to one park. Is that an acceptable trade?
4. **Accessibility scope.** We deliberately limit ourselves to matching against published park safety notices, with derived flags only and explicit consent. Is that the right boundary to avoid drifting into health data?
5. **LLM-only baseline fairness.** The baseline now receives the same read-only tools, the same events as text and a replanning turn. Is that honest, or still a straw man?
6. **[v2.2] Bounded LLM discretion.** The LLM chooses what to look up and how to type user reports, inside allowlists and confirmation interrupts, and nothing else. Does the course rubric reward this bounded form of agency, or free-form tool loops?

---

# 49. Mandatory Corrections & Traceability

This section records only the corrections considered necessary before implementation. The purpose is to preserve architectural history rather than silently rewriting previous decisions. The changes below do **not** reopen the central architecture; they remove ambiguities and contradictions identified during review.

| # | Before | Change | Why |
|---|---|---|---|
| C01 | The LLM was described as handling "language and reasoning". | Changed to "language understanding, interpretation, orchestration and explanation". | Keeps the LLM boundary consistent with the deterministic ownership of planning decisions. |
| C02 | Sections 8 and 9 were named **Agent 2** and **Agent 3** after the document rejected multiple specialized LLM agents. | Renamed **Context & Policy Analysis Capability** and **Replanning Workflow**. | Removes an internal contradiction about the number of agents. |
| C03 | Accessibility used `walking_limit_minutes`, while the constraint list also referred to a party-level walking limit. | Standardized the hard accessibility field as `daily_walking_limit_minutes` per guest; party-level budget is a separate optional global constraint. | Distinguishes comfort preference from a hard daily accessibility limit. |
| C04 | The group-resolution policy fixed a rule of "one high-affinity attraction before any guest reaches their third". | Replaced it with a configurable minimum satisfaction floor evaluated experimentally. | The numeric rule was arbitrary. |
| C05 | The replanning example allowed `TRON` to remain in a validated plan as "TRON if reopened" while the event was `TRON → DOWN`. | The active candidate uses an available alternative; TRON returns only after a new availability event. | A currently unavailable attraction cannot be an active stop in a plan that passed the gate. |
| C06 | Behavior contracts only modeled proposal decisions. | Added a typed `BehaviorEventType`. | Aligns the contract with the behaviors the feedback loop learns from. |
| C07 | Personalization Lift was operationalized primarily as Jaccard distance. | Kept Jaccard and added a ranking/order distance for common stops. | Jaccard misses schedule differences when the same attractions are selected in a different order. |
| C08 | The LLM-only baseline said "same tool access" without a protocol. | Added a fairness protocol; post-hoc evaluation with the same checker/metrics. | Reproducible, non-straw-man comparison. |
| C09 | The document moved toward a learned `PreferenceLearner` while relying on a deterministic updater. | Explicitly separated **MVP `PreferenceUpdater`** from the optional **P2 ML Preference Model**. | Keeps ML out of the MVP critical path. |
| **C10** | Events came only from the snapshot monitor; "event interpretation" was listed as an LLM responsibility with no design behind it. | Added user-reported events: `interpret` prompt → typed `Event` (`GUEST_FATIGUE`, `PARTY_RELOCATED`), `Event.source`, confirmation interrupt, single deterministic `EventPolicy` for both sources, land nodes in ParkGraph, constraint changes routed to elicitation. | Makes the thesis's "interpretation" claim true without giving the LLM any decision. |
| **C11** | `LOAD CONTEXT` was unspecified. | Agentic context loader: allowlist, iteration cap, deterministic coverage check, deterministic fallback loader, `LiveContext` contract with `coverage` and `tool_trace`; reproducibility stated *given `LiveContext`*. | Visible, bounded LLM orchestration; planning stays a deterministic function of a snapshotted context. |
| **C12** | `GuestProfile` held one "learnable" float per dimension; `BehaviorLog` was embedded in the profile; `GroupObjective` and `Provenance` were undefined. | `PreferenceValue {value, source, confidence, stated_value}`; `BehaviorLog` as its own aggregate; `GroupObjective` and `Provenance` contracts written. | Baseline #4 (stated vs learned) was unimplementable; three central contracts were missing. |
| **C13** | `Stop` was attraction-only; no execution state existed. | `Stop.kind` (ATTRACTION/SHOW/MEAL/REST); `PlanExecutionState`. | Rules 3/7/9, rest insertion, `BEHIND_SCHEDULE`, replanner stop-preservation and the simulator all need them. |
| **C14** | Data freshness was not a rule. | Rule 11 `DATA_FRESHNESS`, fail-closed on unknown age; notice-corpus coverage reported. | A closed-attraction check against a stale snapshot passes; "0% closed-attraction rate" meant nothing. |
| **C15** | `ride_restrictions: list[str]`, `sensitivities: dict[str, Any]`, height on the party; no confirmation of LLM-classified hard constraints. | Closed enums aligned to the notice taxonomy; `Guest` identity object; hard-constraint confirmation interrupt. | Free strings fail closed on everything; the LLM classifies soft vs hard and must not do so unchecked. |
| **C16** | Lift example reported order correlation over one common stop. | Minimum common-stop threshold, combination rule, opposing *and* similar pairs. | The decisive metric must be reproducible from its own definition. |
| **C17** | Gate metrics reused the checker that produced the plan; groundedness had no test design. | Hand-authored scenario expectations; checker/expectation agreement as a gate; deterministic numeral check for groundedness. | Tautological 0% is not evidence. |
| **C18** | Concurrency and unavailable must-dos were undefined; re-solve loop said "encode the violation". | Pending proposals are superseded; `Plan.unmet_must_do`; named bounded repair moves. | Otherwise decided ad hoc in code. |
| **C19** | `session_only` promised while the checkpointer persisted `accessibility` in state. | `accessibility_ref` in state, flags loaded per run from a session store; user turns masked in traces. | The privacy promise was false in practice. |
| **C20** | Unnormalized per-guest satisfaction; "prediction error" for a deterministic updater. | Satisfaction over each guest's eligible set; learning curve = weight distance to persona ground truth; party-moves-together assumption stated. | Structural ineligibility is not unfairness; the curve must measure something that exists. |
| **C21** | Duplicate §49; dangling "§49 budget neutrality" link; v1 P2 item numbers; Rise of the Resistance at Magic Kingdom; pgvector vs in-memory knowledge undecided; snapshots without raw payload. | Renumbered; §49.1 written; v2.3 item numbers; Seven Dwarfs Mine Train; `KnowledgeStore` port with two adapters (ADR decides); raw jsonb payload in snapshots. | Source-of-truth hygiene. |
| **C22** | Graph nodes reached the planner through MCP. | Graph nodes call use-cases in-process; MCP is the published capability boundary and the demo/baseline tool transport; import-boundary check in CI. | Removes ~26 h from the critical path and makes baseline #6 enforceable without making MCP optional. |
| **C23** | Review of the approved v2.2: resolver ran before context; rule 4 contradicted `unmet_must_do`; state held one `Event`; no availability event; event payload fields missing; `GUEST_FATIGUE` effect undefined; repair table incomplete; `heat_sensitivity` unenforced; §38 counted an excluded MEAL stop; `NO_SERVICE_ANIMALS` on the wrong side; tuple keys; casing; pre-C15 examples; §42 vs `Provenance`; ParkGraph implied it held notices; MCP wording. | `LOAD CONTEXT → RESOLVE GROUP`; rule-4 semantics; canonical rule ids and a full repair table; `events: list[Event]`; `ATTRACTION_AVAILABLE`; typed event fields; `remaining_walking_cap_minutes`; heat under rule 9; §38 recomputed (Lift 1.00); `USES_SERVICE_ANIMAL`; serializable `accessibility_results`; upper-case statuses; examples aligned; provenance vs trace metadata; ParkGraph static-only; MCP responsibility stated. | Each would have produced wrong or ambiguous code if implemented as written. |

## 49.1 Scope and budget neutrality **[v2.2 · C21]**

v2 removed CP-SAT, the LightGBM wait-time chain, separated MCP containers and Claude Desktop integration; the freed effort funded the Guest Model. v2.2 adds ~13 h to P0 (contracts, enums, rule 11, repair moves, confirmation interrupt, import check) and ~16 h to P1 (agentic loader, user-reported events, labeled evaluation sets). This is paid for by keeping the P2 items strictly conditional and by the ~26 h removed from the critical path in C22. Backlog v2.3 carries the reconciled totals.

**Traceability principle:** when one of these decisions changes again, the new decision should be recorded as an ADR or an additional traceability entry rather than silently changing the baseline.

---

# 50. Final Architecture Principle

> **ParkMind is not an LLM that creates an itinerary.**
>
> **ParkMind is an agentic decision-support system that builds a structured model of each guest, resolves conflicts within the group, chooses what to look up, orchestrates tools, invokes deterministic optimization against that model, validates every result — including safety constraints and data freshness — explains the recommendation, waits for human approval, learns from the answer, and continuously reacts to meaningful changes in the environment, whether observed by the monitor or reported by the guest.**

The agentic value lies in the loop:

```text
PERCEIVE
   ↓
INTERPRET / ORCHESTRATE
   ↓
USE TOOLS
   ↓
MODEL THE GUEST
   ↓
PLAN
   ↓
VALIDATE
   ↓
EXPLAIN
   ↓
ASK HUMAN
   ↓
LEARN
   ↓
ACTIVATE
   ↓
MONITOR
   ↓
REPLAN
```

And reliability lies in the fact that:

```text
LLM ≠ final decision maker
ML  ≠ final decision maker
```

but rather:

```text
LLM
  ↓
orchestration (bounded: what to look up, how to type a report)
  ↓
guest model
  ↓
deterministic domain engine
  ↓
constraint gate
  ↓
human approval
```

---
