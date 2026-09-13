# ParkMind — Architecture v2 (Working Baseline)

> **Status:** Active. This is the version the team builds against.
> **Supersedes:** [Architecture v1](Architecture-v1) (frozen, kept for the record).
> **Scope of change:** v2 integrates the review observations that the team accepted in full.
> The deterministic core, the constraint gate, human-in-the-loop approval and provenance
> are unchanged — those decisions stay frozen. What changed is *who the system models*
> and *where machine learning is applied*.

**Use case:** AI Concierge for planning and replanning a day at a theme park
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

**Removed from scope to keep the change budget neutral:** CP-SAT optimizer (P2-05),
LightGBM forecasting chain (P2-01 → P2-04), physically separated MCP containers (P2-07),
Claude Desktop integration (P2-08). See [§49](#49-budget-neutrality).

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
9. Detecting relevant events and replanning when necessary.
10. Learning from acceptance and rejection to improve future recommendations.

The fundamental idea of the architecture is unchanged:

> **The agent orchestrates. The planning engine decides.**

v2 adds a second sentence to it:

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

> **The LLM handles language and reasoning; planning decisions belong to deterministic code.**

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
│  ├── capability orchestration                                │
│  ├── event interpretation                                    │
│  └── explanation                                             │
│                                                              │
│  Replanning workflow                                         │
│  └── event-driven replanning                                 │
└───────────────────────────────┬──────────────────────────────┘
                                │
                              MCP
                                │
             ┌──────────────────┼───────────────────┐
             ▼                  ▼                   ▼
      ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
      │   Data MCP   │  │ Knowledge MCP│  │ Planner MCP  │
      └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
             │                 │                 │
             └─────────────────┼─────────────────┘
                               ▼
┌──────────────────────────────────────────────────────────────┐
│                      GUEST MODEL                             │
│                                                              │
│ GuestProfile · GroupResolver · PreferenceLearner             │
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
             │ significant?   │
             └────────────────┘
```

Two structural differences from v1: the **Guest Model** layer is explicit, and there is a **single datastore** (Postgres with the pgvector extension) instead of Postgres + Qdrant.

---

# 6. Why not six specialized agents?

The initial presentation showed agents specialized in weather, waits, shows, restaurants, group and profile.

We still preserve that **functional specialization**, but there is no need to turn every capability into an independent LLM.

```text
                    Concierge Agent
                           │
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
          Data MCP     Knowledge MCP  Planner MCP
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

It is the main point of interaction with the guest. It does five things:

### 1. Understand

Converts natural language into structured constraints.

### 2. Profile

Populates and updates `GuestProfile` for each member of the party, and separates safety/accessibility statements into `AccessibilityRequirements`.

### 3. Orchestrate

Decides which capabilities it needs to query.

### 4. Interact

Maintains the flow with the user and manages approval, including capturing a **categorized reason** on rejection.

### 5. Explain

Turns the planner's structured output into an understandable explanation.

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
  "lunch_window": { "start": "12:30", "end": "13:30" },
  "guests": [
    { "guest_id": "g1", "role": "adult",  "pace": "balanced" },
    { "guest_id": "g2", "role": "adult",  "pace": "relaxed"  },
    { "guest_id": "g3", "role": "child",  "sensitivities": { "intensity": "low" } },
    { "guest_id": "g4", "role": "child",  "sensitivities": { "intensity": "low" } }
  ]
}
```

```json
{
  "accessibility": [
    {
      "guest_id": "g2",
      "walking_limit_minutes": 90,
      "mobility_requirements": ["limited_walking"],
      "consent": true
    }
  ]
}
```

The intensity statement is a **preference** (soft, learnable). The walking limit is an **accessibility constraint** (hard, never traded).

---

# 8. Agent 2 — Context & Policy Analyst

This responsibility covers the interpretation of external context. It can use:

```text
Data MCP
+
Knowledge MCP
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

### Important decision

This component **does not decide the itinerary**. Its output feeds the planning engine.

---

# 9. Agent 3 — Replanning Agent / Workflow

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
current TRON slot and scheduling TRON later if
it becomes available again.

Your lunch window remains unchanged, and this keeps
total walking within your father's limit.
```

The user decides. The decision — and, if rejected, the reason — is written to the behavior log.

---

# 10. Guest Model — `GuestProfile`

This is the largest addition in v2.

In v1 the guest existed only as a set of restrictions. `PartyConstraints` described what the plan *must not* violate, never who the plan is *for*. That made personalization unmeasurable: there was nothing in the system to compare a plan against.

`GuestProfile` becomes a first-class domain object, at the same conceptual level as `Plan` and `Event`.

```python
class GuestProfile(BaseModel):
    guest_id: str
    pace: Literal["relaxed", "balanced", "maximizer"]
    queue_tolerance: float           # 0..1, learnable
    walking_tolerance: float         # 0..1, learnable — soft comfort, not a limit
    sensitivities: dict[str, Any]    # intensity, darkness, heights, water...
    thematic_affinity: dict[str, float]
    preferred_categories: list[str]
    avoided_categories: list[str]
    planning_style: Literal["structured", "flexible", "spontaneous"]
    revealed_behavior: BehaviorLog
    confidence: dict[str, float]     # per-dimension confidence, updated over time
```

Two properties matter:

1. **Stated and revealed preferences are both represented.** What the guest declared and what the guest actually accepted are tracked separately, so drift between them is measurable rather than invisible.
2. **Every dimension carries a confidence.** A preference elicited once in conversation and a preference confirmed across ten accepted proposals are not the same evidence, and the scorer should not treat them as such.

> `walking_tolerance` in the profile is a *comfort* signal and may be traded against utility.
> A walking **limit** for a guest with reduced mobility is not part of this object — see [§12](#12-accessibility--safety-constraints).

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
Resolved objective weights
        ↓
Deterministic Optimizer
        ↓
Personalized Plan
```

The resolver is deterministic code in `parkmind_core`, not an LLM call. Its contract:

```python
def resolve_group(
    profiles: list[GuestProfile],
    accessibility: list[AccessibilityRequirements],
) -> GroupObjective
```

Working policy for the MVP:

- **Hard constraints are the union**, never the average. If one guest cannot ride, nobody schedules that guest onto it.
- **Soft preferences are aggregated with a fairness penalty**, so that the optimizer is discouraged from satisfying three guests completely while ignoring the fourth.
- **Minimum satisfaction floor**: every guest should reach at least one high-affinity attraction before any guest reaches their third.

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
    walking_limit_minutes: int | None
    rest_frequency_minutes: int | None
    mobility_requirements: list[str]
    heat_sensitivity: bool
    ride_restrictions: list[str]      # derived flags only
    consent: bool
    retention_policy: Literal["session_only", "persisted"]
```

Wired to the Knowledge MCP for validation against each attraction's published requirements:

```text
Guest declaration
      ↓
Accessibility constraints
      ↓
Knowledge MCP
      ↓
Attraction requirements
      ↓
Constraint validation (hard)
```

### What this is not

This does not turn ParkMind into a medical system. It performs **matching against the safety notices the park already publishes** (for example, "not recommended for guests with heart conditions"). It does not diagnose, infer or interpret medical conditions.

### Privacy handling

Because this is sensitive information:

- store the **derived flag**, not the underlying statement — `avoid_high_g_force: true`, never a health description;
- require **explicit consent** before persisting anything;
- default to **session-only retention**;
- never send this data to the LLM prompt unless it is needed to phrase an explanation, and then only as the derived flag.

This point generalizes something v1 already contained: `height_constraints` existed in `PartyConstraints` and accessibility was already listed in the Knowledge MCP corpus. v2 makes it a first-class, enforced constraint instead of a scattered one.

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

**Decision:** drop the wait-time ML chain. Use Walt Disney World as our reference client, so the existing public data is usable as historical fallback; forecast through the API with a historical-profile fallback, as v1's MVP path already did.

The four options were considered explicitly and closed: use a pre-existing model (does not apply — none is public); train on TouringPlans (possible, but single-park); use synthetic simulator data; or drop it and redirect the ML effort. We took the last one.

## 14.2 Where ML actually earns its place

The natural ML problem for this product is **predicting guest preference**, because there no tool and no dataset exists.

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

```text
Guest accepts:
- family rides
- dark rides
- low wait times

Guest rejects:
- thrill rides
- long queues

        ↓

Model learns preference weights

        ↓

Future recommendations become more personalized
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

**The demo metric is not "the model is right".** It is that prediction error decreases as the guest interacts more with the system. That is something we can show with real numbers, without promising an outcome we will not have time to reach.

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

The hexagonal architecture is kept because it allows the same domain to be reused regardless of transport or framework.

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
```

`GroupResolver` is new in v2. The preference *learner* lives in the Guest Model layer, not in the core — the core consumes weights, it does not train.

---

# 16. ParkGraph

`ParkGraph` represents the planning space.

It maintains:

```text
attractions
shows
coordinates
opening hours
walking edges
accessibility metadata
```

It enables operations such as:

```python
walk_minutes(a, b)
open_at(a, t)
showtimes(show)
accessible_for(a, requirements)
```

### Example

```text
Space Mountain
      │
      │ 4 min
      ▼
Tomorrowland
      │
      │ 7 min
      ▼
Pirates
```

The planner uses this graph to avoid creating an itinerary that is mathematically correct but physically impossible.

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

CP-SAT is **removed from scope** in v2. Greedy insertion was already the mandatory MVP path in v1, and the freed hours fund the guest model. If a second strategy is ever needed, the `Optimizer` port already allows it to be added without touching the rest of the core.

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

The checker validates ten hard rules — the eight from v1 plus two accessibility rules:

```text
 1. Park opening hours
 2. Height constraints
 3. Show schedule windows
 4. Must-do attractions
 5. Avoid attractions
 6. Walking limit (party-level)
 7. Lunch window
 8. Departure time
 9. Per-guest accessibility limits      (new)
10. Ride safety restrictions per guest  (new)
```

Rules 9 and 10 are **not weighted**. They cannot be satisfied partially and cannot be traded against utility. Rules may still be added or removed by team decision — except 9 and 10, which are safety-bearing.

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
Re-solve with violation encoded
    ↓
New Candidate
    ↓
ConstraintChecker
```

This avoids using the LLM as a validation mechanism.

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

---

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

---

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
WAIT_SPIKE
RAIN_INCOMING
BEHIND_SCHEDULE
```

The monitor **does not wake the LLM for every snapshot**. It applies rules first.

---

# 25. Event Severity and Actionability

Not every change deserves a replan. Each event carries:

```text
type
severity
confidence
requires_replan
```

```json
{
  "type": "WAIT_SPIKE",
  "attraction_id": "space_mountain",
  "delta_minutes": 35,
  "severity": "MEDIUM",
  "confidence": 0.92,
  "requires_replan": true
}
```

```json
{
  "type": "WAIT_SPIKE",
  "delta_minutes": 5,
  "severity": "LOW",
  "requires_replan": false
}
```

In v2 the threshold is **profile-aware**: the same 35-minute spike is significant for a guest with low `queue_tolerance` and may be ignorable for a maximizer. Severity stays rule-based; the threshold is a parameter read from the resolved group objective.

---

# 26. Event-driven Agentic Loop

```text
                 ┌─────────────┐
                 │   PERCEIVE  │
                 │ data/events │
                 └──────┬──────┘
                        │
                        ▼
                 ┌─────────────┐
                 │    REASON   │
                 │    Agent    │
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

---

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

Returns attraction metadata.

---

# 30. Knowledge MCP

Backed by **pgvector** in v2.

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
  "conflicting_requirement": "not_recommended_high_g_force",
  "provenance": { "source": "park_safety_notice", "version": "2026-01" }
}
```

This is the tool that makes rule 10 of the constraint gate enforceable against real published data rather than hardcoded assumptions.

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
rules (10)
      ↓
CheckResult
```

## `replan`

```text
current plan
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

without depending on the LLM's memory. For preference-derived numbers, provenance additionally records whether the weight was **stated** or **learned**.

---

# 33. Domain Contracts

Contracts are a **foundational priority decision** and must be frozen before developing the agents.

## GuestProfile *(new)*

```python
class GuestProfile(BaseModel):
    guest_id: str
    pace: Literal["relaxed", "balanced", "maximizer"]
    queue_tolerance: float
    walking_tolerance: float
    sensitivities: dict[str, Any]
    thematic_affinity: dict[str, float]
    preferred_categories: list[str]
    avoided_categories: list[str]
    planning_style: Literal["structured", "flexible", "spontaneous"]
    revealed_behavior: BehaviorLog
    confidence: dict[str, float]
```

## AccessibilityRequirements *(new)*

```python
class AccessibilityRequirements(BaseModel):
    guest_id: str
    walking_limit_minutes: int | None
    rest_frequency_minutes: int | None
    mobility_requirements: list[str]
    heat_sensitivity: bool
    ride_restrictions: list[str]
    consent: bool
    retention_policy: Literal["session_only", "persisted"]
```

## BehaviorLog *(new)*

```python
class BehaviorEntry(BaseModel):
    proposal_id: str
    decision: Literal["ACCEPTED", "REJECTED", "EDITED"]
    rejection_reason: RejectionReason | None
    attraction_ids: list[str]
    timestamp: datetime


class BehaviorLog(BaseModel):
    guest_id: str
    entries: list[BehaviorEntry]
```

## PartyConstraints *(revised)*

```python
class PartyConstraints(BaseModel):
    party_size: int
    guests: list[GuestProfile]
    accessibility: list[AccessibilityRequirements]
    must_do: list[str]
    avoid: list[str]
    height_constraints: dict[str, float]
    lunch_window: TimeWindow | None
    departure_time: datetime
```

The free-form `preferences: dict[str, Any]` from v1 is gone. Preferences now live in typed per-guest profiles.

## Stop

```python
class Stop(BaseModel):
    attraction_id: str
    arrival_time: datetime
    departure_time: datetime
    expected_wait_minutes: float
    walking_minutes: float
    utility: float
    served_guests: list[str]
```

## Plan

```python
class Plan(BaseModel):
    plan_id: str
    version: int
    stops: list[Stop]
    total_wait_minutes: float
    total_walking_minutes: float
    objective_value: float
    per_guest_satisfaction: dict[str, float]
    provenance: Provenance
```

## Event

```python
class Event(BaseModel):
    type: Literal[
        "ATTRACTION_DOWN",
        "WAIT_SPIKE",
        "RAIN_INCOMING",
        "BEHIND_SCHEDULE"
    ]
    attraction_id: str | None
    severity: Literal["LOW", "MEDIUM", "HIGH"]
    confidence: float
    timestamp: datetime
    requires_replan: bool
```

## Proposal

```python
class Proposal(BaseModel):
    proposal_id: str
    base_plan_id: str
    candidate_plan_id: str
    reason: str
    diff: PlanDiff
    explanation: str
    approval_status: Literal["PENDING", "APPROVED", "REJECTED", "EDITED"]
    rejection_reason: RejectionReason | None
    provenance: Provenance
```

---

# 34. LangGraph State

```python
class ParkMindState(TypedDict):
    thread_id: str
    messages: list

    constraints: PartyConstraints | None
    constraints_valid: bool

    guest_profiles: list[GuestProfile]
    accessibility: list[AccessibilityRequirements]
    group_objective: GroupObjective | None

    live_context: LiveContext | None

    current_plan: Plan | None
    candidate_plan: Plan | None

    event: Event | None

    check_result: CheckResult | None
    diff: PlanDiff | None

    proposal: Proposal | None

    approval: Literal["pending", "approved", "rejected", "edited"] | None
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
VALIDATE CONSTRAINTS
  │
  ├── invalid → ELICIT
  │
  ▼
RESOLVE GROUP OBJECTIVE
  │
  ▼
LOAD CONTEXT
  │
  ▼
BUILD PLAN
  │
  ▼
CHECK PLAN  (10 rules)
  │
  ├── fail → RE-SOLVE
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
EVENT
  │
  ▼
EVENT POLICY  (profile-aware thresholds)
  │
  ├── insignificant → IGNORE
  │
  ▼
LOAD CONTEXT
  │
  ▼
REPLAN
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
90 minutes for your father. I'll use current waits, operating hours,
show schedules, weather and walking time to build the itinerary.
```

### Structured state

```json
{
  "party_size": 4,
  "must_do": ["tron", "space_mountain", "pirates"],
  "lunch_window": { "start": "12:30", "end": "13:30" },
  "departure_time": "19:00",
  "guests": [
    { "guest_id": "g1", "pace": "maximizer", "queue_tolerance": 0.7 },
    { "guest_id": "g2", "pace": "relaxed",   "queue_tolerance": 0.4 },
    { "guest_id": "g3", "sensitivities": { "intensity": "low" } },
    { "guest_id": "g4", "sensitivities": { "intensity": "low" } }
  ],
  "accessibility": [
    { "guest_id": "g2", "walking_limit_minutes": 90, "consent": true }
  ]
}
```

### Group resolution

```text
Conflict: g1 maximizer vs g2 relaxed
Resolution: front-load one high-intensity must-do for g1,
            cap consecutive stops, insert rest window at 15:30
Fairness gap: 0.12  (target < 0.25)
```

### Checker

```text
✓ opening hours
✓ must-do
✓ height constraints
✓ lunch
✓ departure
✓ walking (party)
✓ show windows
✓ avoid rules
✓ per-guest accessibility   (g2: 74 / 90 min)
✓ ride safety restrictions
```

### Explanation

```text
I recommend Space Mountain first because it is one of your
must-do attractions and currently has a 25-minute wait.

It fits comfortably before your next fixed event, requires only
about four minutes of walking, and leaves enough walking budget
to reach Pirates and TRON without exceeding your father's limit.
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
12:30 Rise of the Resistance
13:40 Lunch (short)
```

```text
Jaccard distance over stop sets: 0.90
Order correlation:              0.11
```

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
HIGH severity
   ↓
Wake LangGraph
```

Replanning:

```text
current plan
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
14:40 TRON if reopened
```

Checker:

```text
PASS
```

Proposal:

```text
TRON is currently unavailable.

I moved Haunted Mansion into the available slot and preserved
your lunch window. Total walking stays at 78 of your 90 minutes.
TRON will remain scheduled later only if it becomes available.

Would you like to apply this change?

[Approve]
[Keep current plan]
```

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

Rationale for pgvector over Qdrant: we already run Postgres for transactional guest state. Policies and attraction profiles are not a large corpus. pgvector covers the retrieval need, removes an entire container from Docker Compose, and is listed as a valid option in the suggested stack. If the corpus ever outgrows it, the Knowledge MCP contract is unchanged and the backend can be swapped.

Vector search must not be used as a replacement for the guest's transactional state.

---

# 42. Observability

Langfuse records:

```text
graph run
  ├── node
  ├── LLM
  ├── MCP
  ├── guest model
  ├── planner
  ├── checker
  └── proposal
```

Metadata:

```text
thread_id
plan_id
snapshot_id
forecast_version
optimizer_strategy
constraints_version
prompt_version
preference_model_version
event_id
```

Scores:

```text
constraint_violations
accessibility_violations
groundedness
preference_alignment
fairness_gap
plan_diff_size
data_quality
latency
cost
```

---

# 43. Failure Handling

```text
Degrade, don't fail.
```

### API unavailable

```text
live data → recent cached snapshot → historical profile
```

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

### Duplicate event

```text
idempotency key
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

---

# 45. Metrics

v1's headline metrics measured itinerary optimization. Minimizing wait time is what Disney Genie already does; it is not our differentiator. In v2 the personalization metrics are **primary**, the correctness metrics remain a **gate**, and the operational metrics are demoted to **diagnostics**.

## Primary — personalization (what we are claiming)

### Preference Alignment Score

How well does the generated plan reflect the guest's declared preferences? Computed as the weighted overlap between plan stops and per-guest affinity, normalized to 0–1.

### Proposal Acceptance Rate

What share of recommendations does the guest accept?

### Rejection Reason Distribution

*Why* are recommendations rejected? Categorized by `RejectionReason`, not merely counted. A system rejected 40% of the time for `TOO_MUCH_WALKING` and one rejected 40% of the time for `WRONG_ATTRACTION_TYPE` have entirely different defects.

### Stated vs. Revealed Preference Drift

Does actual behavior match what the guest declared?

```text
Guest says "I don't like intense rides"
        ↓
Later accepts several intense rides
        ↓
System updates preference confidence
```

### Personalization Lift — *the decisive metric*

> How different are the itineraries generated for two opposing profiles (for example, a family with children and low intensity tolerance vs. an adult maximizer), given the same park, the same day, the same weather and the same hard constraints?

Computed as **Jaccard distance over the stop set**, plus the difference in itinerary ordering. Reported per profile pair.

```text
lift = 1 − |A ∩ B| / |A ∪ B|
```

If two opposing profiles produce essentially the same plan, this number states it directly. There is no way to argue around it in a presentation.

### Group Conflict Resolution Rate

How often does the system resolve conflicting in-group preferences while holding all hard constraints? Reported together with the **fairness gap** — the spread between the best- and worst-served guest.

## Gate — correctness (non-negotiable)

```text
Hard constraint violation rate        target: 0%
Accessibility violation rate          target: 0%
Closed-attraction recommendation rate
Must-do completion rate
Invalid schedule rate
```

Any accessibility violation is a release blocker, not a score.

## Diagnostic — operational (reported, not claimed)

```text
Total wait minutes
Total walking minutes
Number of plan changes
Plan diff size
```

These are kept because they are useful for debugging the optimizer and for the baseline comparison. They are not the product claim.

## Agent and system quality

```text
Preference extraction accuracy
Event interpretation accuracy
Tool-call correctness
Groundedness
p95 latency
Cost per initial plan
Cost per replan
Failure recovery rate
```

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
Execute plan
       ↓
Simulate events
       ↓
Trigger replan
       ↓
Measure outcome
```

## 2. Generate synthetic personas *(new)*

```text
Persona definitions (pace, tolerances, affinities)
       ↓
N simulated sessions with accept/reject
       ↓
Bootstrap of utility weights
       ↓
Learning curve
```

It must use `parkmind_core` directly and must not depend on the LLM to compute metrics, so results stay deterministic, fast and reproducible.

---

# 47. MVP Definition

The MVP is complete when this flow works end to end:

```text
User
 ↓
Guest profiles + accessibility requirements
 ↓
Group preference resolution
 ↓
Data tools
 ↓
Initial plan
 ↓
Constraint check (10 rules)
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

Plus one measurement: **personalization lift between two opposing profiles is non-trivial.** A working pipeline that produces the same plan for everyone has not met the MVP bar.

---

# 48. Prioritized Backlog

Estimates in **development hours**, assuming reasonable familiarity with Python/LangGraph/MCP. Planning estimates, not commitments. Changes from v1 are marked.

## P0 — Critical / Required

| ID | Item | Description | Est. | Dependencies |
|---|---|---|---:|---|
| P0-01 | Domain contracts | Freeze `PartyConstraints`, `GuestProfile`, `AccessibilityRequirements`, `BehaviorLog`, `Plan`, `Stop`, `Event`, `Proposal`, `CheckResult`, `Provenance`. *(expanded)* | 5 h | — |
| P0-02 | LangGraph state | State, checkpointing and initial graph structure. | 5 h | P0-01 |
| P0-03 | Mock Data MCP | Mocked tools for waits, status, schedules and weather. | 5 h | P0-01 |
| P0-04 | ParkGraph | Park model, nodes, hours, walking times, accessibility metadata. | 6 h | P0-01 |
| P0-05 | PreferenceScorer | Structured preferences → utility scores, incl. fairness penalty. | 6 h | P0-01 |
| P0-06 | **GroupResolver** | Resolve conflicting per-guest preferences into a group objective. *(new)* | 6 h | P0-05 |
| P0-07 | Greedy Optimizer | Deterministic initial planner. | 8 h | P0-04, P0-06 |
| P0-08 | ConstraintChecker | Ten hard rules incl. accessibility, with tests. *(expanded)* | 9 h | P0-01 |
| P0-09 | Planner MCP | Expose build/check/replan through MCP. | 5 h | P0-07, P0-08 |
| P0-10 | Concierge Agent | Elicitation, profile construction, basic tool coordination. *(expanded)* | 9 h | P0-02, P0-03 |
| P0-11 | Initial planning graph | conversation → profiles → resolver → tools → planner → checker → proposal. | 6 h | P0-09, P0-10 |
| P0-12 | Human approval | interrupt/resume, approve/reject/edit. | 6 h | P0-11 |
| P0-13 | **Behavior logging** | Capture decision + categorized rejection reason. *(new)* | 3 h | P0-12 |
| P0-14 | PlanDiff | Detect added, removed and moved stops. | 4 h | P0-01 |
| P0-15 | Event model | Events, severity, profile-aware actionability. | 3 h | P0-01 |
| P0-16 | Event detector | Detect closures, wait spikes and other events from snapshots. | 6 h | P0-15 |
| P0-17 | Replanner | Recompute the plan while minimizing modifications. | 7 h | P0-07, P0-08, P0-14 |
| P0-18 | Replanning graph | Event → context → replan → check → proposal. | 6 h | P0-12, P0-16, P0-17 |
| P0-19 | Basic UI | Chat, timeline, proposal, approval, rejection reason capture. | 8 h | P0-12 |
| P0-20 | Vertical demo | Reproducible scenario: initial planning + closure + replanning. | 5 h | P0-18, P0-19 |
| P0-21 | Baseline simulator | Popular-first and static planner baselines. | 8 h | P0-07 |
| P0-22 | **LLM-only baseline** | Same tools, no guest model, no optimizer, no gate. *(new)* | 4 h | P0-03 |
| P0-23 | **Personalization metrics** | Preference Alignment, Personalization Lift (Jaccard), fairness gap. *(new)* | 5 h | P0-21, P0-22 |

**Total P0: ~145 h.** With three team members, much of this parallelizes.

## P1 — Important

| ID | Item | Description | Est. | Dependencies |
|---|---|---|---:|---|
| P1-01 | ThemeParks adapter | Real attraction, schedule and wait data. | 6 h | P0-03 |
| P1-02 | Queue-Times adapter | Live waits and attribution. | 5 h | P0-03 |
| P1-03 | Open-Meteo adapter | Real weather. | 3 h | P0-03 |
| P1-04 | Postgres persistence | Snapshots, plans, events, guest profiles. | 8 h | P1-01 |
| P1-05 | Knowledge MCP | Policy and attraction knowledge tools. | 6 h | P0-01 |
| P1-06 | **pgvector corpus** | Load policies and attraction profiles into pgvector. *(replaces Qdrant)* | 5 h | P1-05 |
| P1-07 | **`check_accessibility` tool** | Match derived flags against published requirements. *(new)* | 4 h | P1-06 |
| P1-08 | **Preference learner** | Logistic regression / bandit over accept-reject. *(new)* | 8 h | P0-13, P1-04 |
| P1-09 | **Synthetic personas + learning curve** | Cold-start bootstrap and error-vs-interactions curve. *(new)* | 8 h | P1-08 |
| P1-10 | Provenance panel | UI for sources and rationale, stated vs. learned. | 5 h | P0-19 |
| P1-11 | Langfuse instrumentation | Graph, MCP, guest model, planner. | 5 h | P0-11 |
| P1-12 | Groundedness evaluation | Verify explanations are supported by data. | 5 h | P1-11 |
| P1-13 | Historical profiles | Wait profile per attraction/time block. | 8 h | P1-04 |
| P1-14 | Historical simulator | Simulate multiple days with real snapshots. | 8 h | P1-04 |
| P1-15 | Data quality | Missing/stale/flapping detection. | 5 h | P1-04 |

**Total P1: ~89 h.**

## P2 — Stretch

| ID | Item | Description | Est. | Dependencies |
|---|---|---|---:|---|
| P2-01 | Feedback intelligence | Retrieval of previous proposals for analysis. | 6 h | P1-06 |
| P2-02 | Advanced UI | Visual and experience improvements. | 8 h | P0-19 |
| P2-03 | Preference explanation UI | Let the guest see and correct what the system believes about them. | 6 h | P1-08, P1-10 |

**Total P2: ~20 h.**

---

# 49. Budget neutrality

The additions in v2 are funded by removals, not by extending the project.

| Removed from v1 | Hours |
|---|---:|
| P2-01 Feature engineering | 6 |
| P2-02 LightGBM forecast | 8 |
| P2-03 Forecast backtesting | 6 |
| P2-04 Forecast gating | 3 |
| P2-05 CP-SAT optimizer | 10 |
| P2-07 Multiple MCP containers | 5 |
| P2-08 Claude Desktop integration | 5 |
| **Freed** | **43** |

| Added in v2 | Hours |
|---|---:|
| GroupResolver | 6 |
| Behavior logging | 3 |
| LLM-only baseline | 4 |
| Personalization metrics | 5 |
| `check_accessibility` tool | 4 |
| Preference learner | 8 |
| Synthetic personas + learning curve | 8 |
| Contract / checker / agent expansion | 5 |
| **Added** | **43** |

The net change to total effort is approximately zero. What changed is *what the effort buys*: a differentiated, measurable product instead of two optional optimizations nobody would have had time to finish.

---

# 50. Practical prioritization

```text
P0 = must work
P1 = should work
P2 = nice to have
```

A P0 must never be delayed to complete a P2.

```text
Guest model + group resolution
>
optimizer sophistication
```

```text
API/historical fallback
>
ML forecasting          (removed entirely in v2)
```

```text
Single MCP deployment
>
multiple MCP containers (removed entirely in v2)
```

```text
Working approval/replanning
>
advanced UI
```

```text
Measured personalization lift
>
any additional feature
```

---

# 51. Sprint Plan

## Sprint 1 — Vertical Slice

```text
User → LangGraph → profiles → resolver → mock tools
     → planner → checker → proposal → approval
```

**Done when:** a user can request an itinerary and fully approve it using simulated data, with per-guest profiles already driving the score.

## Sprint 2 — Real Data

```text
ThemeParks · Queue-Times · Open-Meteo
       ↓
MCP → ParkMind → Postgres snapshots + provenance
```

**Done when:** the plan is generated from real context and can be traced back to its sources.

## Sprint 3 — Knowledge, Accessibility + Observability

```text
pgvector · Langfuse · policy retrieval
accessibility validation · grounded explanation
```

**Done when:** the user can ask why a decision was made, the answer is supported by data, and no plan can be produced that violates a declared accessibility limit.

## Sprint 4 — Replanning + Learning Loop

```text
Approved plan → attraction closes → event detector → agent
→ replanner → checker → PlanDiff → proposal → approval
→ behavior log → preference update
```

**Done when:** a downed attraction generates a valid modification proposal without automatically applying the change, and the decision updates the guest model.

## Sprint 5 — Evaluation + Demo

Compare:

```text
Popular-first
Static planner
LLM-only
ParkMind
```

Measure:

```text
preference alignment · personalization lift · acceptance rate
rejection reasons · group conflict resolution · fairness gap
hard violations · accessibility violations
wait · walking · diff size · latency · cost
```

**Done when:** a reproducible four-way comparison exists, the learning curve is plotted, and the demo is fully rehearsed.

---

# 52. Decisions Already Frozen

Settled, not open:

1. **Deterministic planning** — the LLM does not generate the itinerary directly.
2. **Constraint gate** — every plan passes the validator.
3. **Hexagonal core** — `parkmind_core` stays independent of infrastructure.
4. **Human approval** — every significant change requires approval.
5. **Provenance** — relevant decisions must be traceable.
6. **Degradation** — external failures must not surface as raw errors.
7. **Event-driven replanning** — the agent wakes on significant events, not every snapshot.
8. **Guest model is first-class** *(new)* — `GuestProfile` sits alongside `Plan` and `Event`.
9. **Accessibility is a hard constraint** *(new)* — never a weighted preference.
10. **ML applies to preferences, not wait times** *(new)*.
11. **pgvector, single datastore** *(new)*.

## 52.1 What ML and the LLM may never do

| | LLM | Preference model | Deterministic core |
|---|---|---|---|
| Interpret language | ✅ | ❌ | ❌ |
| Infer preference weights | ❌ | ✅ | ❌ |
| Choose attractions and times | ❌ | ❌ | ✅ |
| Validate constraints | ❌ | ❌ | ✅ |
| Override a safety constraint | ❌ | ❌ | ❌ |
| Apply a change without approval | ❌ | ❌ | ❌ |

---

# 53. Decisions Still Open

### UI

Streamlit as the default for speed, or Next.js for robustness and polish.

### LLM

A hosted model for the main prompts and a local model for embeddings — balancing quality, latency and complexity.

### Preference model form

Logistic regression vs. contextual bandit. To be decided by whichever produces a cleaner learning curve on synthetic personas; the `PreferenceScorer` contract is identical either way.

### Group fairness policy

The minimum-satisfaction floor and the value of `λf` need tuning against simulated parties. The *mechanism* is frozen; the *parameters* are not.

### Reference park

Walt Disney World is the working assumption, since the public historical data supports it. The architecture is park-agnostic.

---

# 54. Open questions for review

Points where we would value the professor's opinion before Sprint 2:

1. **Personalization lift as the headline metric.** We chose Jaccard distance over the stop set between two opposing profiles. Is that the right operationalization, or would a ranking-based measure be more defensible?
2. **Cold start honesty.** Our claim is a *learning curve on synthetic personas*, not predictive accuracy. Is that an acceptable demonstration of ML value for a capstone, given we have no real users?
3. **Single-park data dependency.** Using Walt Disney World as the reference client makes the public dataset usable but ties part of the evaluation to one park. Is that an acceptable trade?
4. **Accessibility scope.** We deliberately limit ourselves to matching against published park safety notices, with derived flags only and explicit consent. Is that the right boundary to avoid drifting into health data?
5. **LLM-only baseline fairness.** How much tool access should the baseline get for the comparison to be considered honest rather than a straw man?

---

# 55. Final Architecture Principle

> **ParkMind is not an LLM that creates an itinerary.**
>
> **ParkMind is an agentic decision-support system that builds a structured model of each guest, resolves conflicts within the group, orchestrates tools, invokes deterministic optimization against that model, validates every result — including safety constraints — explains the recommendation, waits for human approval, learns from the answer, and continuously reacts to meaningful changes in the environment.**

The agentic value lies in the loop:

```text
PERCEIVE
   ↓
REASON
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
orchestration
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

*Previous version: [Architecture v1](Architecture-v1) — frozen, unmodified.*
