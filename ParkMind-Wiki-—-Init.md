# ParkMind

**An agentic AI concierge that builds a personalized day plan for a theme park visit, keeps it valid in real time, and asks the guest before changing anything.**

Capstone project — AI Agentic Frameworks.

---

<html><head></head><body><h1>ParkMind — Wiki</h1>
<p>ParkMind is a multi-agent AI system that plans a guest's day at a theme park, keeps that plan valid as conditions change (wait times, ride status, weather), and proposes explainable replans always with the guest's approval before anything changes.</p>
<p>This wiki holds the deeper technical and process documentation. For a quick overview, see the <a href="https://github.com/andrea0727/parkmind-agentic-ai/blob/main/README.md">repo README</a>.</p>
<h2>Where to look</h2>
<ul>
<li>[[Architecture]] — system diagram, agent roles, why LangGraph</li>
<li>[[Data Sources &amp; APIs]] — Open-Meteo, ThemeParks.wiki, MediaWiki Action API</li>
<li>[[Quality &amp; Testing]] — the four QA checks (Hallucination Detection, Business Rule Validation, Memory & Session Isolation and Guest Alignment) and their realistic scope</li>
<li>[[Team &amp; Workflow]] — roles, agile process, how we work as a team</li>
</ul>
<h2>Quick facts</h2>

| | |
|---|---|
| **Scope (v1)** | Single park · one-day plan · real-time replanning · human-in-the-loop approval |
| **Out of scope (for now)** | Multiple parks · lodging · dining reservations · paid skip-the-line |
| **Framework** | LangGraph |
| **Course** | Agentic AI Engineering (MED-42) |
| **Team** | Johanna Andrea · Sebastián Toro · Santiago Isaza |

---

## Architecture versions

| Version | Status | Summary |
|---|---|---|
| **[Architecture v1](Architecture-v1)** | 🔒 Frozen | First complete architecture proposal. Deterministic planning core, constraint gate, human-in-the-loop approval, MCP capability boundary, event-driven replanning. |
| **[Architecture v2](Architecture-v2)** | ✅ Active | Current working baseline. Adds a first-class guest model, group preference resolution, accessibility as a hard constraint, user-centered metrics, a redirected ML scope, and an LLM-only comparison baseline. |
| **[Architecture v2.2](Architecture-v2.2)** | PENDING FOR APPROVAL| Enhace capabilities for the LLM. |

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
| Domain core | `src/parkmind/core` (hexagonal, framework-independent) |
| State + vectors | PostgreSQL with pgvector |
| Observability | Langfuse |
| Data sources | ThemeParks.wiki, Queue-Times, Open-Meteo |
| UI | Streamlit (Next.js under consideration) |
| Deployment | Docker Compose |

---

<h2>Status</h2>
<p>🚧 In development...</p></body></html>