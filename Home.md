# ParkMind

**An agentic AI concierge that builds a personalized day plan for a theme park visit, keeps it valid in real time, and asks the guest before changing anything.**

Capstone project — AI Agentic Frameworks.

---

## What this wiki is

Living documentation for the project. Architecture decisions are versioned rather than overwritten: each version is frozen when it is superseded, so the reasoning behind a change stays readable next to the change itself.

**Rule:** never edit a superseded version. Create the next one and record what changed and why.

---

## Architecture versions

| Version | Status | Summary |
|---|---|---|
| **[Architecture v1](Architecture-v1)** | 🔒 Frozen | First complete architecture proposal. Deterministic planning core, constraint gate, human-in-the-loop approval, MCP capability boundary, event-driven replanning. Circulated internally as the *"v3 proposal"* draft. |
| **[Architecture v2](Architecture-v2)** | ✅ Active | Current working baseline. Adds a first-class guest model, group preference resolution, accessibility as a hard constraint, user-centered metrics, a redirected ML scope, and an LLM-only comparison baseline. |

---

## The one-paragraph version

Most of the pieces in a park day already exist as data: wait times, hours, showtimes, weather, safety policies. The hard part is combining them into a sequence a specific group can actually execute, and keeping that sequence valid when an attraction goes down at 11:40. ParkMind separates the two halves of that problem. The LLM interprets what the guests want and explains what the system decided; a deterministic engine does the scheduling, validates every plan against hard constraints, and never applies a change without the guest approving it.

## What makes it not a chatbot with tools

This is the question the architecture is designed to answer, and v2 answers it in three ways:

1. **A structured model of the guest.** `GuestProfile` is a domain object, not a prompt. Preferences, tolerances, and observed behavior are typed, per-person, and carry confidence — so personalization is measurable instead of asserted.
2. **Conflict resolution inside a group.** Four people do not share one preference. The system resolves that explicitly, with a fairness penalty, rather than averaging everyone into a compromise nobody asked for.
3. **A measured comparison.** v2 includes an LLM-only baseline with identical tool access. If ParkMind cannot beat it on constraint violations and personalization lift, the architecture has not earned its complexity.

## Core decisions that do not change

```text
LLM                → language, orchestration, explanation
Preference model   → the objective function's inputs
Deterministic core → the decision
Constraint gate    → every plan, no exceptions
Human approval     → every change, no exceptions
```

---

## Stack

| Layer | Choice |
|---|---|
| Agentic framework | LangGraph (`interrupt`/`resume` for approval) |
| Capability boundary | MCP — data, knowledge, planner |
| Domain core | `parkmind_core` (hexagonal, framework-independent) |
| State + vectors | PostgreSQL with pgvector |
| Observability | Langfuse |
| Data sources | ThemeParks.wiki, Queue-Times, Open-Meteo |
| UI | Streamlit (Next.js under consideration) |
| Deployment | Docker Compose |

---

## Team

| Member | Focus |
|---|---|
| Johanna Andrea | - |
| Sebastián Toro | — |
| Santiago Isaza | — |

---

## Open questions

v2 closes with five points we would like feedback on before Sprint 2 — metric choice, cold-start honesty, single-park data dependency, accessibility scope, and baseline fairness. See [Architecture v2 §54](Architecture-v2#54-open-questions-for-review).
