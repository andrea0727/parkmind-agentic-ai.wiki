# ParkMind — Architecture Proposal v1

> **Status:** Frozen / superseded by [Architecture v2](Architecture-v2).
> **Do not edit this page.** It is preserved as the historical record of the first
> complete architecture proposal, before team review. All subsequent changes live in v2.
>
> Originally circulated internally as *"ParkMind v3 — Propuesta de arquitectura"*.
> The "v3" label referred to the third draft of that single document; in this wiki it is
> the **first** versioned architecture baseline.

**Use case:** AI Concierge for planning and replanning a day at a theme park
**Course:** Capstone — AI Agentic Frameworks

---

# 1. Executive Summary

ParkMind will be an **AI decision-support concierge** capable of:

1. Understanding a group's preferences and constraints.
2. Querying park information through tools/MCP.
3. Building an initial itinerary.
4. Validating that the itinerary is executable.
5. Explaining why each decision was made.
6. Asking the guest for approval before activating the plan.
7. Monitoring changes throughout the day.
8. Detecting relevant events.
9. Replanning when necessary.
10. Presenting the new plan and requesting approval again.

The fundamental idea of the architecture is:

> **The agent orchestrates. The planning engine decides.**

The LLM interprets intent, coordinates capabilities, interprets events and explains results. Optimization, constraints and replanning are executed by deterministic code.

The proposal contains key architectural decisions such as: an independent domain core, a constraint gate, human-in-the-loop via `interrupt/resume`, provenance, graceful degradation on failure, and evaluation through simulation. These decisions are not treated as open alternatives again.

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

The problem is not finding these data points individually, but combining them into an executable sequence of decisions.

Furthermore, a plan created in the morning can become obsolete when:

- an attraction closes;
- a wait time increases significantly;
- it starts raining;
- the group falls behind;
- a constraint changes;
- the user changes their priorities.

The project presentation identifies precisely this need: ParkMind must generate the initial plan and keep it valid throughout the experience.

---

# 3. Product Goal

> **Help each guest plan their perfect park day and keep that plan up to date in real time, with the guest's approval for every change.**

This translates into five product principles:

### Personalization

The plan uses the group's real preferences, not a generic itinerary.

### Reliability

The plan must be executable according to known constraints.

### Adaptability

The system must react to significant changes in the environment.

### Transparency

The user must be able to understand which data and criteria led to a recommendation.

### Human control

A modification of the plan is not applied automatically.

The capstone presentation establishes these goals of personalization, reliability, user approval and dynamic updating.

---

# 4. Central architectural decision

> **The LLM handles language and reasoning; planning decisions belong to deterministic code.**

The reason is simple.

An LLM can correctly interpret:

> "The kids don't like intense rides."

but it should not decide on its own:

> "Therefore, schedule Pirates at 11:20."

That second decision depends on multiple variables:

```text
user preferences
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

This is why the architecture maintains this separation:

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
DETERMINISTIC PLANNING ENGINE
scoring
optimization
constraints
replanning
  │
  ▼
VALIDATED PLAN
```

It is proposed this way to provide reproducibility, testability and control over decisions.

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
│                    DETERMINISTIC CORE                        │
│                      parkmind_core                           │
│                                                              │
│ ParkGraph · PreferenceScorer · ForecastService               │
│ Optimizer · ConstraintChecker · Replanner · PlanDiff         │
└───────────────────────────────┬──────────────────────────────┘
                                │
                ┌───────────────┴────────────────┐
                ▼                                ▼
        ┌───────────────┐                 ┌───────────────┐
        │    Postgres   │                 │    Qdrant     │
        │ state/plans/  │                 │ policies/     │
        │ snapshots     │                 │ knowledge     │
        └───────────────┘                 └───────────────┘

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

---

# 6. Why not six specialized agents?

The initial presentation showed agents specialized in weather, waits, shows, restaurants, group and profile.

We still preserve that **functional specialization**, but there is no need to turn every capability into an independent LLM.

For example:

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

Not every capability needs its own agent.

For a capstone project, having six independent agents would add:

- more prompts;
- more state;
- more calls;
- more latency;
- more points of failure;
- more difficulty in evaluation.

The architecture aims to demonstrate **agentic orchestration**, not to artificially maximize the number of agents.

---

# 7. Agent 1 — Concierge Agent

## Responsibility

It is the main point of interaction with the guest.

It does four things:

### 1. Understand

Converts natural language into structured constraints.

### 2. Orchestrate

Decides which capabilities it needs to query.

### 3. Interact

Maintains the flow with the user and manages approval.

### 4. Explain

Turns the planner's structured output into an understandable explanation.

---

## Example

### User

```text
We are four people, two adults and two kids.
We definitely want TRON and Space Mountain.
The kids don't like very intense rides.
We want lunch around 1 PM.
```

### Agent

It does not answer directly with an attraction.

It produces:

```json
{
  "party_size": 4,
  "must_do": [
    "TRON",
    "Space Mountain"
  ],
  "preferences": {
    "intensity": "low_to_medium"
  },
  "lunch_window": {
    "start": "12:30",
    "end": "13:30"
  }
}
```

It then requests context.

---

# 8. Agent 2 — Context & Policy Analyst

This responsibility covers the interpretation of external context.

It can use:

```text
Data MCP
+
Knowledge MCP
```

Its main function is to **turn scattered information into context that is useful to the planner**.

For example:

```text
get_live_waits(TRON)
get_attraction_info(TRON)
search_policies("TRON height restrictions")
get_weather(...)
```

It can produce:

```json
{
  "attraction": "TRON",
  "wait_minutes": 50,
  "status": "OPERATING",
  "eligible_for_group": true,
  "policy_restriction": null
}
```

### Important decision

This component **does not decide the itinerary**.

Its output feeds the planning engine.

---

# 9. Agent 3 — Replanning Agent / Workflow

The system enters this flow when a significant event exists.

Example:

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
current_context
```

and requests a new solution from the planner.

The sequence is:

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

Your lunch window remains unchanged.
```

The user decides.

---

# 10. Deterministic Planning Engine

`parkmind_core` remains isolated from:

```text
LangGraph
MCP
FastAPI
Qdrant
LLM
```

This allows exactly the same logic to be executed from:

```text
Agent
MCP
Simulator
Unit tests
```

This hexagonal architecture is proposed because it allows the same domain to be reused regardless of transport or framework.

The core contains:

```text
ParkGraph
PreferenceScorer
ForecastService
Optimizer
ConstraintChecker
Replanner
PlanDiff
```

---

# 11. ParkGraph

`ParkGraph` represents the planning space.

It maintains:

```text
attractions
shows
coordinates
opening hours
walking edges
```

It enables operations such as:

```python
walk_minutes(a, b)
open_at(a, t)
showtimes(show)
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

# 12. Preference Scorer

Converts human preferences into utility.

Example:

```text
TRON            +10
Space Mountain   +9
Pirates          +8
Haunted Mansion  +6
Character Meet   +2
```

And applies penalties:

```text
Very intense ride     -5
Long wait             -4
Long walking          -3
High uncertainty      -2
```

Conceptually:

```text
utility =
preference
- queue_penalty
- walking_penalty
- risk_penalty
- change_penalty
```

The LLM can identify:

> "The kids don't like intense rides."

but the `PreferenceScorer` transforms that preference into a quantifiable function.

---

# 13. Forecast Service

Forecasting is kept as an **interchangeable layer**.

The goal is not to couple the planner to a single strategy.

```text
ForecastService
      │
      ▼
CompositeForecastStrategy
      │
      ├── API Forecast
      │
      ├── Historical Profile
      │
      └── Residual ML
```

### MVP

```text
API Forecast
    ↓
Historical fallback
```

### Stretch

```text
Residual ML Model
```

The project must not depend on ML forecasting to demonstrate the product.

---

# 14. Optimizer

The optimizer answers a purely computational question:

> Given the constraints and current context, what itinerary maximizes the objective?

MVP:

```text
GreedyInsertionOptimizer
```

Stretch:

```text
CP-SAT
```

The objective can be expressed as:

```text
maximize:

Σ utility
− λq · queue
− λw · walking
− λr · risk
− λc · plan_changes
```

The last term is only activated during replanning.

---

# 15. Constraint Gate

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

The checker validates the eight rules:

```text
1. Park opening hours
2. Height constraints
3. Show schedule windows
4. Must-do attractions
5. Avoid attractions
6. Walking limit
7. Lunch window
8. Departure time
```

NOTE: **RULES MAY BE REMOVED OR ADDED IF THE TEAM SO DECIDES**

---

# 16. What happens when the checker fails?

Suppose:

```text
Candidate Plan
```

contains:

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

The agent does not decide how to correct it.

The planner solves again:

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

# 17. Proposal Layer

Once a valid plan exists, we build a proposal:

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
a 25-minute wait, and fits before your next fixed event.
```

---

# 18. Human-in-the-loop

This is directly aligned with the product goal.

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
```

---

## Reject

```text
reason
  ↓
replanning / preference update
```

There is no path such as:

```text
LLM
 ↓
change production plan directly
```

---

# 19. Event Monitor

The monitor runs independently of the agent.

At a given interval:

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

The monitor **does not wake the LLM for every snapshot**.

It applies rules first.

---

# 20. Event Severity and Actionability

Not every change deserves a replan.

Each event can carry:

```text
type
severity
confidence
requires_replan
```

Example:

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

Another example:

```json
{
  "type": "WAIT_SPIKE",
  "delta_minutes": 5,
  "severity": "LOW",
  "requires_replan": false
}
```

This way the system avoids generating a new proposal every few minutes.

---

# 21. Event-driven Agentic Loop

The complete architecture becomes:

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
                   ACTIVE PLAN
                        │
                        ▼
                    MONITOR
                        │
                        └──────► PERCEIVE
```

This loop is the real agentic behavior we want to demonstrate.

---

# 22. MCP Architecture

MCP represents the boundary of reusable capabilities.

The decision is:

> use MCP for domain capabilities that have their own dependencies or that we want to be able to demonstrate/reuse independently of the agent.

Conversely, operations that only manipulate graph state remain as in-process tools.

The original decision establishes precisely this distinction.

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
```

---

# 23. MCP Deployment Strategy

To reduce complexity, the initial implementation can have:

```text
parkmind-mcp
```

with namespaces:

```text
data.*
knowledge.*
planner.*
```

If we want physical separation, these namespaces can later evolve into:

```text
mcp-data
mcp-knowledge
mcp-planner
```

This decision is mainly operational; it does not change the conceptual contract.

---

# 24. Data MCP Tools

### `get_live_waits`

Input:

```json
{
  "attraction_ids": [
    "space_mountain",
    "tron"
  ]
}
```

Output:

```json
{
  "waits": [
    {
      "attraction_id": "space_mountain",
      "wait_minutes": 25,
      "status": "OPERATING"
    },
    {
      "attraction_id": "tron",
      "wait_minutes": 50,
      "status": "OPERATING"
    }
  ],
  "provenance": {
    "source": "ThemeParks.wiki",
    "snapshot_id": "snap_123"
  }
}
```

---

### `get_attraction_status`

Returns:

```text
OPERATING
DOWN
CLOSED
REFURBISHMENT
```

---

### `get_schedule`

Returns operating hours.

---

### `get_showtimes`

Returns actual showtimes.

---

### `get_weather`

Returns weather information relevant to the planning interval.

---

### `get_walking_time`

Returns the estimated time between two nodes.

---

### `get_attraction_info`

Returns attraction metadata.

---

# 25. Knowledge MCP

### `search_policies`

Useful for questions such as:

```text
"Can this child ride Space Mountain?"
```

---

### `find_similar_attractions`

Useful when the user makes semantic requests:

```text
"I want something similar to Pirates but less intense."
```

---

### `recall_feedback`

May exist for analysis or future learning, but it must not automatically modify system behavior in the MVP.

---

# 26. Planner MCP

## `build_plan`

Responsibility:

```text
constraints
+
context
+
forecast
+
optimization strategy
      ↓
candidate plan
```

---

## `check_plan`

Responsibility:

```text
candidate
+
rules
      ↓
CheckResult
```

---

## `replan`

Responsibility:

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

---

## `score_preferences`

Allows inspection of how preferences were translated.

---

## `forecast_waits`

Exposes the selected forecasting strategy.

---

# 27. Common MCP Contract

All tools will return structured data and provenance.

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

without depending on the LLM's memory.

---

# 28. Domain Contracts

Contracts are a **foundational priority decision** and must be frozen before developing the agents.

## PartyConstraints

```python
class PartyConstraints(BaseModel):
    party_size: int
    must_do: list[str]
    avoid: list[str]
    preferences: dict[str, Any]
    height_constraints: dict[str, float]
    lunch_window: TimeWindow | None
    departure_time: datetime
```

## Stop

```python
class Stop(BaseModel):
    attraction_id: str
    arrival_time: datetime
    departure_time: datetime
    expected_wait_minutes: float
    walking_minutes: float
    utility: float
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
    approval_status: Literal[
        "PENDING",
        "APPROVED",
        "REJECTED",
        "EDITED"
    ]
    provenance: Provenance
```

---

# 29. LangGraph State

We keep the decision to separate:

```text
current_plan
candidate_plan
proposal
approval
```

to prevent a plan that has not yet been approved from being considered active.

```python
class ParkMindState(TypedDict):
    thread_id: str
    messages: list

    constraints: PartyConstraints | None
    constraints_valid: bool

    live_context: LiveContext | None

    current_plan: Plan | None
    candidate_plan: Plan | None

    event: Event | None

    check_result: CheckResult | None
    diff: PlanDiff | None

    proposal: Proposal | None

    approval: Literal[
        "pending",
        "approved",
        "rejected",
        "edited"
    ] | None

    provenance: list[Provenance]
    iteration: int
```

---

# 30. Initial Planning State Machine

```text
START
  │
  ▼
ELICIT
  │
  ▼
VALIDATE CONSTRAINTS
  │
  ├── invalid → ELICIT
  │
  ▼
LOAD CONTEXT
  │
  ▼
BUILD PLAN
  │
  ▼
CHECK PLAN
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
  ├── APPROVE → PERSIST → END
  │
  ├── EDIT → APPLY EDIT → CHECK → PROPOSE
  │
  └── REJECT → ELICIT / REPLAN
```

---

# 31. Replanning State Machine

```text
EVENT
  │
  ▼
EVENT POLICY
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
  ├── APPROVE → PERSIST
  │
  ├── EDIT → RECHECK
  │
  └── REJECT → KEEP CURRENT PLAN
```

---

# 32. Example — Initial Planning

### User

```text
We are 4 people.
Two adults and two kids.

Must do:
TRON
Space Mountain
Pirates

The kids don't like very intense rides.

Lunch around 1 PM.
Leave around 7 PM.
```

### Agent

```text
Understood. I'll prioritize TRON, Space Mountain and Pirates,
while avoiding highly intense experiences where possible.
I'll use current waits, operating hours, show schedules,
weather and walking time to build the itinerary.
```

### Structured state

```json
{
  "party_size": 4,
  "must_do": [
    "tron",
    "space_mountain",
    "pirates"
  ],
  "preferences": {
    "intensity": "low_to_medium"
  },
  "lunch_window": {
    "start": "12:30",
    "end": "13:30"
  },
  "departure_time": "19:00"
}
```

### Planner

```text
Candidate plan generated.
```

### Checker

```text
✓ opening hours
✓ must-do
✓ height constraints
✓ lunch
✓ departure
✓ walking
✓ show windows
✓ avoid rules
```

### Explanation

```text
I recommend Space Mountain first because it is one of your
must-do attractions and currently has a 25-minute wait.

It also fits comfortably before your next fixed event and
requires only about four minutes of walking from your current area.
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

# 33. Example — Attraction Closure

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

I moved Haunted Mansion into the available slot and
preserved your lunch window. TRON will remain scheduled
later only if it becomes available.

Would you like to apply this change?

[Approve]
[Keep current plan]
```

---

# 34. Explainability and Provenance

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
```

It is not given freedom to invent figures.

For example:

```text
Why Space Mountain?

Must-do: yes
Current wait: 25 minutes
Walking time: 4 minutes
Next event: 90 minutes
Plan impact: lunch window preserved
```

Every number must exist in the corresponding source.

This approach materializes the explainability principle stated in the presentation as a differentiating element of the product.

---

# 35. Memory Architecture

We must distinguish:

## Session state

Postgres + LangGraph checkpoint:

```text
conversation
constraints
approved plan
candidate plan
events
approval history
```

## Knowledge

Qdrant:

```text
policies
attraction profiles
accessibility
semantic descriptions
```

Vector search must not be used as a replacement for the guest's transactional state.

---

# 36. Observability

Langfuse must record:

```text
graph run
  ├── node
  ├── LLM
  ├── MCP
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
event_id
```

Scores:

```text
constraint_violations
groundedness
plan_diff_size
data_quality
latency
cost
```

---

# 37. Failure Handling

The system maintains the already established philosophy of:

> **Degrade, don't fail.**

Examples:

### API unavailable

```text
live data
 ↓
recent cached snapshot
 ↓
historical profile
```

### Forecast unavailable

```text
API forecast
 ↓
historical
```

### Optimizer timeout

```text
CP-SAT
 ↓
Greedy
```

### Qdrant unavailable

```text
retrieval
 ↓
static rules / known metadata
```

### Invalid LLM JSON

```text
schema validation
 ↓
retry
 ↓
safe recovery
```

### Duplicate event

```text
idempotency key
```

---

# 38. Evaluation

The system will be evaluated against:

### Baseline 1

```text
Popular-first
```

### Baseline 2

```text
Static optimized plan
No replanning
```

### ParkMind

```text
Agentic planning
+
constraints
+
dynamic replanning
+
human approval
```

---

# 39. Metrics

## Correctness

```text
Hard constraint violation rate
Closed-attraction recommendation rate
Must-do completion rate
Invalid schedule rate
```

Target:

```text
0% hard constraint violations
```

## User value

```text
Total wait minutes
Total walking minutes
Must-do completion
Number of plan changes
```

## Agent quality

```text
Preference extraction accuracy
Event interpretation accuracy
Tool-call correctness
Groundedness
```

## System quality

```text
p95 latency
Cost per initial plan
Cost per replan
Failure recovery rate
```

---

# 40. Simulator

The simulator reproduces a historical day:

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

It must use:

```text
parkmind_core
```

directly.

It must not depend on the LLM to compute metrics.

This gives us results that are:

- deterministic;
- fast;
- reproducible.

---

# 41. MVP Definition

The MVP will be complete when the following flow works end to end:

```text
User
 ↓
Preference extraction
 ↓
Data tools
 ↓
Initial plan
 ↓
Constraint check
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
Updated plan
```

Everything else is secondary.

---

# 42. Prioritized Backlog

Initial estimates expressed in **development hours**, assuming reasonable familiarity with Python/LangGraph/MCP. These are planning estimates, not rigid commitments.

## P0 — Critical / Required

| ID | Item | Description | Est. | Dependencies |
|---|---|---|---:|---|
| P0-01 | Domain contracts | Define and freeze `PartyConstraints`, `Plan`, `Stop`, `Event`, `Proposal`, `CheckResult`, `Provenance`. | 4 h | — |
| P0-02 | LangGraph state | Implement state, checkpointing and initial graph structure. | 5 h | P0-01 |
| P0-03 | Mock Data MCP | Create mocked tools for waits, status, schedules and weather. | 5 h | P0-01 |
| P0-04 | ParkGraph | Park model, nodes, operating hours and walking times. | 6 h | P0-01 |
| P0-05 | PreferenceScorer | Convert structured preferences into utility scores. | 5 h | P0-01 |
| P0-06 | Greedy Optimizer | Implement the initial deterministic planner. | 8 h | P0-04, P0-05 |
| P0-07 | ConstraintChecker | Implement the eight hard rules with tests. | 8 h | P0-01 |
| P0-08 | Planner MCP | Expose build/check/replan through MCP. | 5 h | P0-06, P0-07 |
| P0-09 | Concierge Agent | Preference elicitation + basic tool coordination. | 8 h | P0-02, P0-03 |
| P0-10 | Initial planning graph | Connect conversation → tools → planner → checker → proposal. | 6 h | P0-08, P0-09 |
| P0-11 | Human approval | Implement interrupt/resume and approve/reject/edit. | 6 h | P0-10 |
| P0-12 | PlanDiff | Detect added, removed and moved stops. | 4 h | P0-01 |
| P0-13 | Event model | Define events, severity and actionability. | 3 h | P0-01 |
| P0-14 | Event detector | Detect closures, wait spikes and other events from snapshots. | 6 h | P0-13 |
| P0-15 | Replanner | Recompute the plan while minimizing modifications. | 7 h | P0-06, P0-07, P0-12 |
| P0-16 | Replanning graph | Event → context → replan → check → proposal. | 6 h | P0-11, P0-14, P0-15 |
| P0-17 | Basic UI | Chat, timeline, proposal and approval. | 8 h | P0-11 |
| P0-18 | Vertical demo | Reproducible scenario: initial planning + closure + replanning. | 5 h | P0-16, P0-17 |
| P0-19 | Baseline simulator | Simulate popular-first baseline and static planner. | 8 h | P0-06 |
| P0-20 | Core evaluation | Basic metrics and comparison of results. | 5 h | P0-19 |

**Total P0 estimate: ~115 h of aggregate work.**

With three team members, part of these tasks can be executed in parallel.

---

# 43. P1 — Important

| ID | Item | Description | Est. | Dependencies |
|---|---|---|---:|---|
| P1-01 | ThemeParks adapter | Integrate real attraction, schedule and wait data. | 6 h | P0-03 |
| P1-02 | Queue-Times adapter | Integrate live waits and attribution. | 5 h | P0-03 |
| P1-03 | Open-Meteo adapter | Integrate real weather. | 3 h | P0-03 |
| P1-04 | Postgres snapshots | Persist snapshots, plans and events. | 8 h | P1-01 |
| P1-05 | Knowledge MCP | Implement policy and attraction knowledge tools. | 6 h | P0-01 |
| P1-06 | Qdrant corpus | Load policies and attraction profiles. | 6 h | P1-05 |
| P1-07 | Provenance panel | UI to display sources and rationale. | 5 h | P0-17 |
| P1-08 | Langfuse instrumentation | Instrument the graph, MCP and planner. | 5 h | P0-10 |
| P1-09 | Groundedness evaluation | Evaluate that explanations are supported by data. | 5 h | P1-08 |
| P1-10 | Historical profiles | Wait profile per attraction/time block. | 8 h | P1-04 |
| P1-11 | Historical simulator | Simulate multiple days with real snapshots. | 8 h | P1-04 |
| P1-12 | Data quality | Missing/stale/flapping detection. | 5 h | P1-04 |

**Total P1 estimate: ~70 h.**

---

# 44. P2 — Stretch

| ID | Item | Description | Est. | Dependencies |
|---|---|---|---:|---|
| P2-01 | Feature engineering | Features for 30–120 min forecasting. | 6 h | P1-10 |
| P2-02 | LightGBM forecast | Residual model for wait prediction. | 8 h | P2-01 |
| P2-03 | Forecast backtesting | MAE and p90 coverage per strategy/horizon. | 6 h | P2-02 |
| P2-04 | Forecast gating | Enable ML only if it improves the benchmark. | 3 h | P2-03 |
| P2-05 | CP-SAT optimizer | Implement an alternative strategy. | 10 h | P0-06 |
| P2-06 | Feedback intelligence | Retrieval of previous proposals for analysis. | 6 h | P1-06 |
| P2-07 | Multiple MCP containers | Physically separate data/knowledge/planner. | 5 h | P0-08 |
| P2-08 | Claude Desktop | MCP integration as an additional demonstration. | 5 h | P2-07 |
| P2-09 | Advanced UI | Visual and user experience improvements. | 8 h | P0-17 |

**Total P2 estimate: ~57 h.**

---

# 45. Practical prioritization for the team

The working rule will be:

```text
P0 = must work
P1 = should work
P2 = nice to have
```

A P0 must never be delayed in order to complete a P2.

In particular:

```text
Greedy optimizer
>
CP-SAT
```

```text
API/historical fallback
>
ML forecasting
```

```text
Single MCP deployment
>
multiple MCP containers
```

```text
Working approval/replanning
>
advanced UI
```

---

# 46. Sprint Plan

## Sprint 1 — Vertical Slice

Objective:

```text
User
 ↓
LangGraph
 ↓
mock tools
 ↓
planner
 ↓
checker
 ↓
proposal
 ↓
approval
```

Definition of Done:

> A user can request an itinerary and fully approve it using simulated data.

---

# 47. Sprint 2 — Real Data

Objective:

```text
ThemeParks
Queue-Times
Open-Meteo
       ↓
MCP
       ↓
ParkMind
```

Add:

```text
Postgres
snapshots
provenance
```

Definition of Done:

> The plan is generated using real context and can be traced back to its sources.

---

# 48. Sprint 3 — Knowledge + Observability

Objective:

```text
Qdrant
Langfuse
Policy retrieval
Provenance
Grounded explanation
```

Definition of Done:

> The user can ask why a decision was made and the answer is supported by data.

---

# 49. Sprint 4 — Replanning

Objective:

```text
Approved plan
     ↓
Attraction closes
     ↓
Event detector
     ↓
Agent
     ↓
Replanner
     ↓
Checker
     ↓
PlanDiff
     ↓
Proposal
     ↓
Approval
```

Definition of Done:

> A downed attraction generates a valid modification proposal without automatically applying the change.

---

# 50. Sprint 5 — Evaluation + Demo

Objective:

Compare:

```text
Popular-first
Static planner
ParkMind
```

Measure:

```text
wait
walking
must-do
violations
replans
diff size
latency
cost
```

Definition of Done:

> A reproducible comparison exists and the demo is fully rehearsed.

---

# 51. Decisions Already Frozen

These decisions are considered **settled**, not open:

### 1. Deterministic planning

The LLM does not generate the itinerary directly.

### 2. Constraint gate

Every plan must pass through the validator.

### 3. Hexagonal core

`parkmind_core` remains independent of infrastructure.

### 4. Human approval

Every significant change requires approval.

### 5. Provenance

Relevant decisions must be traceable.

### 6. Degradation

Failures of external dependencies must not produce raw errors for the user.

### 7. Event-driven replanning

The agent is woken by significant events, not by every snapshot.

---

# 52. Decisions Still Open

Only implementation decisions should remain open:

### UI

```text
Streamlit
```

as the default for speed, or Next.js to make it more robust and visually appealing.

### LLM

A hosted model for the main prompts and a local model for embeddings.

This is recommended for the balance between quality, latency and complexity.

### Forecast

Determine through backtesting whether the residual model adds value.

### Optimizer

Greedy is mandatory for the MVP; CP-SAT is optional.

---

# 53. Final Architecture Principle

> **ParkMind is not an LLM that creates an itinerary.**
>
> **ParkMind is an agentic decision-support system that interprets user intent, orchestrates tools, invokes deterministic optimization, validates the result, explains the recommendation, waits for human approval and continuously reacts to meaningful changes in the environment.**

The agentic value lies in the loop:

```text
PERCEIVE
   ↓
REASON
   ↓
USE TOOLS
   ↓
PLAN
   ↓
VALIDATE
   ↓
EXPLAIN
   ↓
ASK HUMAN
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
```

but rather:

```text
LLM
  ↓
orchestration
  ↓
deterministic domain engine
  ↓
constraint gate
  ↓
human approval
```

---

*End of v1. Continue with [Architecture v2](Architecture-v2), which supersedes this document.*
