# Team Development Workflow & Branching Guidelines

## Purpose

This document defines the team's development workflow, branch naming conventions, commit guidelines, and Pull Request process for the ParkMind project.

The goal is to keep the repository organized, make changes easy to identify, and maintain a consistent development process across the team.

---

## Development Workflow

All development work should follow this general workflow:

```text
Create Branch
     ↓
Develop / Implement
     ↓
Run Local Validation
     ↓
Commit Changes
     ↓
Push Branch
     ↓
Open Pull Request
     ↓
Code Review
     ↓
Address Feedback
     ↓
Merge to Main
```

### Main Branch

The `main` branch represents the stable and integrated version of the project.

Direct commits to `main` should be avoided.

All changes should be introduced through a Pull Request.

---

# Branch Naming Convention

Branches should follow this structure:

```text
<type>/<short-descriptive-name>
```

Use **lowercase** and **kebab-case** for the descriptive part.

### Branch Types

| Type | Purpose |
|---|---|
| `feature/` | New functionality or capability |
| `fix/` | Bug fixes or corrections |
| `test/` | Tests, evaluation scenarios, or validation work |
| `docs/` | Documentation changes |
| `chore/` | Configuration, dependencies, tooling, or maintenance |
| `refactor/` | Code restructuring without changing behavior |

---

## Branch Naming Examples

The branch name should describe **what is being worked on**, not who is working on it.

### Features

```text
feature/langgraph-orchestrator
feature/guest-preferences
feature/recommendation-engine
feature/hitl-approval-flow
feature/park-data-tools
```

### Fixes

```text
fix/invalid-ride-schedule
fix/state-management-error
fix/recommendation-validation
```

### Testing & Evaluation

```text
test/recommendation-evaluation
test/llm-hallucination-cases
test/hitl-workflow
test/agent-routing
```

### Documentation

```text
docs/architecture
docs/branching-guidelines
docs/evaluation-strategy
docs/langgraph-workflow
```

### Configuration & Maintenance

```text
chore/docker-compose
chore/update-dependencies
chore/project-configuration
```

### Refactoring

```text
refactor/agent-state-management
refactor/tool-interface
refactor/agent-routing
```

---

# Branch Naming Guidelines

### Keep names descriptive

Prefer:

```text
feature/langgraph-metrics
```

Instead of:

```text
feature/metrics
```

The first option provides more context about what the feature relates to.

### Keep names concise

Avoid extremely long branch names.

Prefer:

```text
feature/guest-preferences
```

Instead of:

```text
feature/implement-the-complete-guest-preference-management-system
```

### Use kebab-case

Use:

```text
feature/guest-preferences
```

Not:

```text
feature/guest_preferences
feature/GuestPreferences
feature/guestPreferences
```

### Do not include personal names

Avoid:

```text
feature/andrea-agent
feature/johanna-metrics
```

The branch should describe the work, not the contributor.

---

# Commit Guidelines

Commits should be small, focused, and descriptive.

Use a clear action-oriented message.

### Recommended format

```text
<type>: <short description>
```

Examples:

```text
feat: add guest preference state
fix: validate closed attractions
test: add recommendation evaluation cases
docs: update architecture diagram
chore: configure docker compose
refactor: simplify agent routing
```

Avoid vague messages such as:

```text
update
changes
fix stuff
work
final changes
```

---

# Pull Request Guidelines

Every Pull Request should provide enough context for another team member to understand the change.

### PR should include

- **What was changed?**
- **Why was it changed?**
- **How was it validated?**
- Any relevant screenshots, logs, or evaluation results.
- Any known limitations or follow-up work.

### PR Title

PR titles should follow a similar convention to branch names.

Examples:

```text
feat: add LangGraph orchestrator
feat: implement guest preferences
test: add recommendation evaluation
fix: handle unavailable attractions
docs: update architecture documentation
```

---

# Code Review

Before merging a Pull Request:

- At least one team member should review the changes.
- The implementation should align with the approved architecture.
- Tests or validation should be executed when applicable.
- Review comments should be addressed before merging.
- The branch should be up to date with `main` when necessary.
- No known blocking issues should remain.

The purpose of code review is not only to identify defects, but also to maintain consistency and share knowledge across the team.

---

# Keeping Branches Up to Date

Because multiple team members will work in parallel, branches may become outdated.

Before opening or merging a Pull Request, make sure the branch is synchronized with the latest `main` when required.

Example:

```bash
git checkout main
git pull origin main

git checkout feature/guest-preferences
git merge main
```

The team should resolve conflicts locally before requesting the final review.

---

# General Rules

1. **Do not commit directly to `main`.**
2. **Create a dedicated branch for each task.**
3. **Keep branches focused on a single purpose.**
4. **Use descriptive branch names.**
5. **Use lowercase and kebab-case.**
6. **Keep commits small and meaningful.**
7. **Open a Pull Request when the work is ready for review.**
8. **Request review from another team member before merging.**
9. **Keep `main` stable and runnable.**
10. **Raise blockers early instead of waiting until the end of the sprint.**

---

## Quick Reference

```text
feature/<feature-name>
fix/<issue-name>
test/<test-or-evaluation-name>
docs/<documentation-name>
chore/<maintenance-name>
refactor/<refactor-name>
```

### Example

For a task related to adding LangGraph metrics:

```text
feature/langgraph-metrics
```

For validating those metrics:

```text
test/langgraph-metrics
```

For documenting the implementation:

```text
docs/langgraph-metrics
```

This convention keeps the repository easy to navigate and makes it immediately clear **what type of work each branch contains**.
