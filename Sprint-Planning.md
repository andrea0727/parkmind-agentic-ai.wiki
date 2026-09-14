# Sprint Planning

## Overview

The ParkMind project will be developed across **8 weeks**, from **September 14, 2026, to November 8, 2026**, following an iterative and incremental delivery approach.

The work will be organized into weekly sprints, with clear objectives, deliverables, and validation points. The goal is to continuously integrate, validate, and improve the multi-agent system rather than waiting until the end of the project to identify issues.

## Weekly Meetings

The team will hold **two meetings per week** throughout the project.

The purpose of having two checkpoints per week is to:

- Track progress against the sprint objectives.
- Identify blockers as early as possible.
- Discuss technical decisions and dependencies.
- Validate that the implementation is aligned with the proposed architecture.
- Avoid waiting until the end of the sprint to raise problems.
- Quickly redistribute work or adjust priorities when necessary.
- Maintain continuous alignment across the team.

> **Principle:** If a blocker appears, it should be raised during the next available meeting rather than waiting until the sprint review.

---

# 8-Week Sprint Plan

| Sprint | Dates | Main Focus | Key Deliverables |
|---|---|---|---|
| **Sprint 1** | Sep 14 – Sep 20 | Project Foundation & Architecture | Repository structure, architecture definition, technical decisions, initial LangGraph setup |
| **Sprint 2** | Sep 21 – Sep 27 | Core LangGraph Orchestration | Initial workflow, state management, agent routing, basic multi-agent flow |
| **Sprint 3** | Sep 28 – Oct 4 | Specialist Agents & Tools | Specialist agents, tool/API integration, structured outputs |
| **Sprint 4** | Oct 5 – Oct 11 | Personalized Recommendation Engine | Guest preferences, recommendation logic, initial plan synthesis |
| **Sprint 5** | Oct 12 – Oct 18 | Real-Time Replanning & Human-in-the-Loop | `interrupt()` / resume workflow, guest approval, dynamic replanning |
| **Sprint 6** | Oct 19 – Oct 25 | LLM & Recommendation Validation | Recommendation validation, hallucination prevention, business-rule validation, evaluation |
| **Sprint 7** | Oct 26 – Nov 1 | Integration & Demo Preparation | End-to-end integration, Docker Compose, evaluation results, demo scenarios |
| **Sprint 8** | Nov 2 – Nov 8 | Final Demo & Delivery | Final fixes, documentation, presentation, final demo and project delivery |

---

## Sprint 1 — Project Foundation & Architecture

**September 14 – September 20**

### Objectives

- Establish the technical foundation of ParkMind.
- Define the target architecture and agent responsibilities.
- Set up the development workflow.
- Validate the initial LangGraph environment.

### Planned Work

- Repository and project structure.
- LangGraph project setup.
- Architecture documentation.
- Agent responsibilities and boundaries.
- Environment configuration.
- Initial technical decisions.
- Initial investigation of Human-in-the-Loop using LangGraph `interrupt()` / resume.

### Expected Outcome

A working project skeleton with a clearly documented architecture and a validated technical foundation.

---

## Sprint 2 — Core LangGraph Orchestration

**September 21 – September 27**

### Objectives

Build the core orchestration workflow that coordinates ParkMind's agents.

### Planned Work

- Define shared state.
- Implement the main orchestrator.
- Implement initial agent routing.
- Define agent-to-agent communication.
- Establish session boundaries and state management.
- Create a basic end-to-end workflow.

### Expected Outcome

A functional multi-agent workflow capable of receiving a guest request and routing it through the appropriate agents.

---

## Sprint 3 — Specialist Agents & Tools

**September 28 – October 4**

### Objectives

Implement the specialist agents and the tools/data sources required by ParkMind.

### Planned Work

- Ride/attraction agent.
- Shows/events agent.
- Food/restaurant agent.
- Weather/context agent.
- Location or park-status information.
- Tool/API integration.
- Structured tool outputs.
- Error and unavailable-data handling.

### Expected Outcome

Specialist agents can independently retrieve and process the information required to build a park plan.

---

## Sprint 4 — Personalized Recommendation Engine

**October 5 – October 11**

### Objectives

Make ParkMind capable of generating recommendations based on the guest's preferences and context.

### Planned Work

- Define guest preference model.
- Incorporate preferences into agent decisions.
- Implement recommendation generation.
- Define recommendation constraints.
- Create the initial plan synthesis workflow.
- Ensure recommendations are traceable to available data.

### Expected Outcome

ParkMind can generate a personalized park itinerary based on guest preferences and current park information.

---

## Sprint 5 — Real-Time Replanning & Human-in-the-Loop

**October 12 – October 18**

### Objectives

Implement ParkMind's core differentiator: **real-time replanning with guest approval**.

### Planned Work

- Implement LangGraph `interrupt()` / resume.
- Detect situations requiring plan changes.
- Generate an alternative plan.
- Present the proposed change to the guest.
- Wait for guest approval.
- Resume the workflow after approval.
- Validate that the updated plan remains consistent.

### Expected Outcome

ParkMind can dynamically adapt the guest's plan while keeping the guest in control of every significant change.

---

## Sprint 6 — LLM & Recommendation Validation

**October 19 – October 25**

### Objectives

Validate the quality, reliability, and correctness of the LLM-generated recommendations.

### Planned Work

- Hallucination detection and prevention.
- Business-rule validation.
- Closed attraction validation.
- Past-event validation.
- Schedule and time consistency.
- Preference alignment.
- Recommendation quality evaluation.
- Define and execute evaluation scenarios.

### Expected Outcome

A measurable validation process demonstrating that ParkMind's recommendations are grounded, feasible, and aligned with guest preferences.

---

## Sprint 7 — Integration & Demo Preparation

**October 26 – November 1**

### Objectives

Bring the complete system together and prepare the final demonstration.

### Planned Work

- End-to-end integration.
- Integration testing.
- Docker Compose setup.
- Final LangSmith/evaluation instrumentation.
- Performance and reliability checks.
- Demo scenarios.
- Identify and resolve remaining blockers.
- Final architecture documentation.

### Expected Outcome

A stable end-to-end ParkMind prototype ready for final demonstration.

---

## Sprint 8 — Final Demo & Delivery

**November 2 – November 8**

### Objectives

Finalize the project and deliver the capstone presentation.

### Planned Work

- Final bug fixes.
- Final validation.
- Documentation review.
- Architecture review.
- Evaluation results consolidation.
- Final demo preparation.
- Presentation preparation.
- Final project delivery.

### Expected Outcome

A complete, documented, evaluated, and demonstrable ParkMind prototype.
