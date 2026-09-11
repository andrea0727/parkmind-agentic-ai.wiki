# ParkMind v3
## Arquitectura propuesta para el Capstone AI Agentic Frameworks

**Caso de uso:** AI Concierge para planificación y replanificación de un día en un parque temático

---

# 1. Executive Summary

ParkMind será un **AI decision-support concierge** capaz de:

1. Entender las preferencias y restricciones de un grupo.
2. Consultar información del parque mediante tools/MCP.
3. Construir un itinerario inicial.
4. Validar que el itinerario sea ejecutable.
5. Explicar por qué se tomó cada decisión.
6. Pedir aprobación al huésped antes de activar el plan.
7. Monitorear cambios durante el día.
8. Detectar eventos relevantes.
9. Replanificar cuando sea necesario.
10. Presentar el nuevo plan y solicitar nuevamente aprobación.

La idea fundamental de la arquitectura es:

> **The agent orchestrates. The planning engine decides.**

El LLM interpreta intención, coordina capacidades, interpreta eventos y explica resultados. La optimización, las restricciones y la replanificación se ejecutan mediante código determinista.

La propuesta contiene decisiones clave de arquitecturea como: núcleo de dominio independiente, constraint gate, human-in-the-loop mediante `interrupt/resume`, provenance, degradación ante fallos y evaluación mediante simulación. Estas decisiones no se vuelven a tratar como alternativas abiertas.

---

# 2. Problema que resolvemos

El visitante tiene acceso a información fragmentada:

- tiempos de espera;
- estado de las atracciones;
- horarios;
- shows;
- clima;
- políticas;
- características de las atracciones.

El problema no es encontrar estos datos individualmente, sino combinarlos en una secuencia ejecutable de decisiones.

Además, un plan creado por la mañana puede quedar obsoleto cuando:

- una atracción cierra;
- aumenta significativamente la espera;
- empieza a llover;
- el grupo se retrasa;
- cambia una restricción;
- el usuario cambia sus prioridades.

La presentación del proyecto identifica precisamente esta necesidad: ParkMind debe generar el plan inicial y mantenerlo vigente durante la experiencia.

---

# 3. Product Goal

> **Help each guest plan their perfect park day and keep that plan up to date in real time, with the guest's approval for every change.**

Esto se traduce en cinco principios de producto:

### Personalización

El plan utiliza las preferencias reales del grupo y no un itinerario genérico.

### Confiabilidad

El plan debe poder ejecutarse de acuerdo con las restricciones conocidas.

### Adaptabilidad

El sistema debe reaccionar ante cambios significativos del entorno.

### Transparencia

El usuario debe poder entender qué datos y criterios llevaron a una recomendación.

### Control humano

Una modificación del plan no se aplica automáticamente.

La presentación del capstone establece estos objetivos de personalización, confiabilidad, aprobación del usuario y actualización dinámica.

---

# 4. Decisión arquitectónica central

> **El LLM maneja lenguaje y razonamiento; las decisiones de planificación pertenecen al código determinista.**

La razón es simple.

Un LLM puede interpretar correctamente:

> "The kids don't like intense rides."

pero no debería decidir por sí mismo:

> "Therefore, schedule Pirates at 11:20."

La segunda decisión depende de múltiples variables:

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

Por eso la arquitectura mantiene esta separación:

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

Se propone así para proporcionar reproducibilidad, testabilidad y control sobre las decisiones.

---

# 5. Arquitectura general

```text
┌──────────────────────────────────────────────────────────────┐
│                        EXPERIENCE                            │
│                 Streamlit / Web Mobile                      │
│                                                              │
│  Chat · Timeline · Proposal Card · Approval · Why this?     │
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
│  └── explanation                                              │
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
             │                  │                 │
             └──────────────────┼─────────────────┘
                                ▼
┌──────────────────────────────────────────────────────────────┐
│                    DETERMINISTIC CORE                        │
│                      parkmind_core                            │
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

# 6. ¿Por qué no seis agentes especializados?

La presentación inicial mostraba agentes especializados en clima, waits, shows, restaurantes, grupo y perfil.

Se sigue conservando esa **especialización funcional**, pero no se necesita convertir cada capacidad en un LLM independiente.

Por ejemplo:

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

Hay una diferencia importante entre:

> **specialized capability**

y:

> **specialized LLM agent**

No toda capacidad necesita su propio agente.

Para un capstone project, tener seis agentes independientes añadiría:

- más prompts;
- más estados;
- más llamadas;
- más latencia;
- más puntos de fallo;
- más dificultad de evaluación.

La arquitectura busca demostrar **agentic orchestration**, no maximizar artificialmente el número de agentes.

---

# 7. Agent 1 — Concierge Agent

## Responsabilidad

Es el punto principal de interacción con el huésped.

Hace cuatro cosas:

### 1. Understand

Convierte lenguaje natural en restricciones estructuradas.

### 2. Orchestrate

Decide qué capacidades necesita consultar.

### 3. Interact

Mantiene el flujo con el usuario y gestiona aprobación.

### 4. Explain

Convierte el resultado estructurado del planner en una explicación comprensible.

---

## Ejemplo

### User

```text
We are four people, two adults and two kids.
We definitely want TRON and Space Mountain.
The kids don't like very intense rides.
We want lunch around 1 PM.
```

### Agent

No responde directamente con una atracción.

Produce:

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

Después solicita contexto.

---

# 8. Agent 2 — Context & Policy Analyst

Esta responsabilidad cubre la interpretación del contexto externo.

Puede utilizar:

```text
Data MCP
+
Knowledge MCP
```

La función principal es **convertir información dispersa en contexto útil para el planner**.

Por ejemplo:

```text
get_live_waits(TRON)
get_attraction_info(TRON)
search_policies("TRON height restrictions")
get_weather(...)
```

Puede producir:

```json
{
  "attraction": "TRON",
  "wait_minutes": 50,
  "status": "OPERATING",
  "eligible_for_group": true,
  "policy_restriction": null
}
```

### Decisión importante

Este componente **no decide el itinerario**.

Su salida alimenta al planning engine.

---

# 9. Agent 3 — Replanning Agent / Workflow

El sistema entra en este flujo cuando existe un evento significativo.

Ejemplo:

```text
TRON DOWN
```

El replanning workflow recibe:

```text
approved_plan
+
event
+
remaining_constraints
+
current_context
```

y solicita una nueva solución al planner.

La secuencia es:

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

### Ejemplo

Plan actual:

```text
10:05 Space Mountain
11:05 Pirates
12:10 TRON
13:00 Lunch
14:30 Haunted Mansion
```

Evento:

```text
TRON → DOWN
```

Propuesta:

```text
TRON is temporarily unavailable.

I recommend moving Haunted Mansion into the
current TRON slot and scheduling TRON later if
it becomes available again.

Your lunch window remains unchanged.
```

El usuario decide.

---

# 10. Deterministic Planning Engine

`parkmind_core` permanece aislado de:

```text
LangGraph
MCP
FastAPI
Qdrant
LLM
```

Esto permite ejecutar exactamente la misma lógica desde:

```text
Agent
MCP
Simulator
Unit tests
```

Se propone esta arquitectura hexagonal porque permite reutilizar el mismo dominio independientemente del transporte o framework.

El núcleo contiene:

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

`ParkGraph` representa el espacio de planificación.

Mantiene:

```text
attractions
shows
coordinates
opening hours
walking edges
```

Permite operaciones como:

```python
walk_minutes(a, b)
open_at(a, t)
showtimes(show)
```

### Ejemplo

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

El planner utiliza este grafo para evitar crear un itinerario que sea matemáticamente correcto pero físicamente imposible.

---

# 12. Preference Scorer

Convierte preferencias humanas en utilidad.

Ejemplo:

```text
TRON            +10
Space Mountain   +9
Pirates          +8
Haunted Mansion  +6
Character Meet   +2
```

Y aplica penalizaciones:

```text
Very intense ride     -5
Long wait             -4
Long walking          -3
High uncertainty      -2
```

Conceptualmente:

```text
utility =
preference
- queue_penalty
- walking_penalty
- risk_penalty
- change_penalty
```

El LLM puede identificar:

> "The kids don't like intense rides."

pero el `PreferenceScorer` transforma esa preferencia en una función cuantificable.

---

# 13. Forecast Service

El forecasting se mantiene como una **capa intercambiable**.

El objetivo es no acoplar el planner a una única estrategia.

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

El proyecto no debe depender del ML forecasting para demostrar el producto.

---

# 14. Optimizer

El optimizer responde una pregunta puramente computacional:

> Given the constraints and current context, what itinerary maximizes the objective?

MVP:

```text
GreedyInsertionOptimizer
```

Stretch:

```text
CP-SAT
```

El objetivo puede expresarse como:

```text
maximize:

Σ utility
− λq · queue
− λw · walking
− λr · risk
− λc · plan_changes
```

El último término solamente se activa en replanning.

---

# 15. Constraint Gate

Este es el **control de seguridad funcional del sistema**.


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

El checker valida las ocho reglas:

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
NOTA: **SE PUEDEN QUITAR O AÑADIR MÁS REGLAN SI ASÍ LO DESEAN**

---

# 16. ¿Qué sucede cuando el checker falla?

Supongamos:

```text
Candidate Plan
```

contiene:

```text
12:55 Lunch
13:00 Show
```

pero la regla exige llegar cinco minutos antes.

El checker devuelve:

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

El agente no decide cómo corregirlo.

El planner vuelve a resolver:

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

Esto evita usar al LLM como mecanismo de validación.

---

# 17. Proposal Layer

Una vez que existe un plan válido, construimos una propuesta:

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

Ejemplo:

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

Esto está directamente alineado con el product goal.

LangGraph utiliza:

```text
interrupt()
```

para pausar el workflow.

Estado:

```text
candidate_plan
proposal
approval = pending
```

El usuario selecciona:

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

No existe una ruta:

```text
LLM
 ↓
change production plan directly
```

---

# 19. Event Monitor

El monitor funciona independientemente del agente.

Cada cierto intervalo:

```text
snapshots
   ↓
Event Detector
```

Busca eventos como:

```text
ATTRACTION_DOWN
WAIT_SPIKE
RAIN_INCOMING
BEHIND_SCHEDULE
```

El monitor **no despierta al LLM por cada snapshot**.

Primero aplica reglas.

---

# 20. Event Severity and Actionability

No todo cambio merece una replanificación.

Cada evento puede tener:

```text
type
severity
confidence
requires_replan
```

Ejemplo:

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

Otro ejemplo:

```json
{
  "type": "WAIT_SPIKE",
  "delta_minutes": 5,
  "severity": "LOW",
  "requires_replan": false
}
```

Así el sistema evita generar una nueva propuesta cada pocos minutos.

---

# 21. Event-driven Agentic Loop

La arquitectura completa queda:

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
                 ┌─────────────┐
                 │     PLAN    │
                 │ deterministic│
                 └──────┬──────┘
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

Este loop es el verdadero comportamiento agentic que queremos demostrar.

---

# 22. MCP Architecture

MCP representa la frontera de capacidades reutilizables.

La decisión es:

> utilizar MCP para capacidades de dominio con dependencias propias o que queremos poder demostrar/reutilizar independientemente del agente.

Por el contrario, las operaciones que solamente manipulan el estado del grafo permanecen como tools in-process.

La decisión original establece precisamente esta distinción.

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

Para reducir complejidad, la implementación inicial puede tener:

```text
parkmind-mcp
```

con namespaces:

```text
data.*
knowledge.*
planner.*
```

Si queremos separación física, estos namespaces pueden evolucionar posteriormente hacia:

```text
mcp-data
mcp-knowledge
mcp-planner
```

Esta decisión es principalmente operacional; no cambia el contrato conceptual.

---

# 24. Data MCP Tools

### `get_live_waits`

Entrada:

```json
{
  "attraction_ids": [
    "space_mountain",
    "tron"
  ]
}
```

Salida:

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

Devuelve:

```text
OPERATING
DOWN
CLOSED
REFURBISHMENT
```

---

### `get_schedule`

Devuelve horarios de operación.

---

### `get_showtimes`

Devuelve funciones reales.

---

### `get_weather`

Devuelve información meteorológica relevante al intervalo de planificación.

---

### `get_walking_time`

Devuelve tiempo estimado entre dos nodos.

---

### `get_attraction_info`

Devuelve metadata de la atracción.

---

# 25. Knowledge MCP

### `search_policies`

Útil para preguntas como:

```text
"Can this child ride Space Mountain?"
```

---

### `find_similar_attractions`

Útil cuando el usuario hace solicitudes semánticas:

```text
"I want something similar to Pirates but less intense."
```

---

### `recall_feedback`

Puede existir para análisis o future learning, pero no debe modificar automáticamente el comportamiento del sistema en el MVP.

---

# 26. Planner MCP

## `build_plan`

Responsabilidad:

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

Responsabilidad:

```text
candidate
+
rules
      ↓
CheckResult
```

---

## `replan`

Responsabilidad:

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

Permite inspeccionar cómo fueron traducidas las preferencias.

---

## `forecast_waits`

Expone la estrategia seleccionada de forecasting.

---

# 27. Common MCP Contract

Todas las tools devolverán datos estructurados y provenance.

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

Esto permite responder:

> "Where did this number come from?"

sin depender de la memoria del LLM.

---

# 28. Domain Contracts

Los contratos son una **decisión prioritaria de fundación** y deben congelarse antes de desarrollar los agentes.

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

Se mantiene la decisión de separar:

```text
current_plan
candidate_plan
proposal
approval
```

para evitar que un plan todavía no aprobado sea considerado activo.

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

La explicación se genera solamente después del plan.

El LLM recibe:

```text
validated plan
+
plan diff
+
source data
+
provenance
```

No recibe libertad para inventar cifras.

Por ejemplo:

```text
Why Space Mountain?

Must-do: yes
Current wait: 25 minutes
Walking time: 4 minutes
Next event: 90 minutes
Plan impact: lunch window preserved
```

Cada número debe existir en la fuente correspondiente.

Este enfoque materializa el principio de explicabilidad planteado en la presentación como elemento diferenciador del producto.

---

# 35. Memory Architecture

Debemos diferenciar:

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

No se debe utilizar vector search como reemplazo del estado transaccional del huésped.

---

# 36. Observability

Langfuse debe registrar:

```text
graph run
  ├── node
  ├── LLM
  ├── MCP
  ├── planner
  ├── checker
  └── proposal
```

Metadatos:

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

El sistema mantiene la filosofía ya establecida de:

> **Degrade, don't fail.**

Ejemplos:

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

### LLM JSON invalid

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

El sistema será evaluado contra:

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

El simulador reproduce un día histórico:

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

Debe utilizar:

```text
parkmind_core
```

directamente.

No debe depender del LLM para calcular métricas.

Así obtenemos resultados:

- deterministas;
- rápidos;
- reproducibles.

---

# 41. MVP Definition

El MVP estará completo cuando el siguiente flujo funcione de extremo a extremo:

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

Todo lo demás es secundario.

---

# 42. Backlog Prioritized

Estimaciones iniciales expresadas en **horas de desarrollo**, asumiendo familiaridad razonable con Python/LangGraph/MCP. Son estimaciones de planificación, no compromisos rígidos.

## P0 — Critical / Required

| ID | Item | Descripción | Est. | Dependencias |
|---|---|---|---:|---|
| P0-01 | Domain contracts | Definir y congelar `PartyConstraints`, `Plan`, `Stop`, `Event`, `Proposal`, `CheckResult`, `Provenance`. | 4 h | — |
| P0-02 | LangGraph state | Implementar estado, checkpointing y estructura inicial del grafo. | 5 h | P0-01 |
| P0-03 | Mock Data MCP | Crear tools simuladas para waits, status, schedules y weather. | 5 h | P0-01 |
| P0-04 | ParkGraph | Modelo del parque, nodos, horarios y walking times. | 6 h | P0-01 |
| P0-05 | PreferenceScorer | Convertir preferencias estructuradas en scores de utilidad. | 5 h | P0-01 |
| P0-06 | Greedy Optimizer | Implementar planner inicial determinista. | 8 h | P0-04, P0-05 |
| P0-07 | ConstraintChecker | Implementar las ocho reglas duras con tests. | 8 h | P0-01 |
| P0-08 | Planner MCP | Exponer build/check/replan mediante MCP. | 5 h | P0-06, P0-07 |
| P0-09 | Concierge Agent | Preference elicitation + coordinación básica de tools. | 8 h | P0-02, P0-03 |
| P0-10 | Initial planning graph | Conectar conversación → tools → planner → checker → proposal. | 6 h | P0-08, P0-09 |
| P0-11 | Human approval | Implementar interrupt/resume y approve/reject/edit. | 6 h | P0-10 |
| P0-12 | PlanDiff | Detectar stops agregados, eliminados y movidos. | 4 h | P0-01 |
| P0-13 | Event model | Definir eventos, severity y actionability. | 3 h | P0-01 |
| P0-14 | Event detector | Detectar closures, wait spikes y otros eventos desde snapshots. | 6 h | P0-13 |
| P0-15 | Replanner | Recalcular plan minimizando modificaciones. | 7 h | P0-06, P0-07, P0-12 |
| P0-16 | Replanning graph | Evento → context → replan → check → proposal. | 6 h | P0-11, P0-14, P0-15 |
| P0-17 | Basic UI | Chat, timeline, proposal y approval. | 8 h | P0-11 |
| P0-18 | Vertical demo | Escenario reproducible initial planning + closure + replanning. | 5 h | P0-16, P0-17 |
| P0-19 | Baseline simulator | Simular baseline popular-first y static planner. | 8 h | P0-06 |
| P0-20 | Core evaluation | Métricas básicas y comparación de resultados. | 5 h | P0-19 |

**Estimación P0 total: ~115 h de trabajo agregado.**

Con tres integrantes, parte de estas tareas puede ejecutarse en paralelo.

---

# 43. P1 — Important

| ID | Item | Descripción | Est. | Dependencias |
|---|---|---|---:|---|
| P1-01 | ThemeParks adapter | Integrar datos reales de atracciones, horarios y waits. | 6 h | P0-03 |
| P1-02 | Queue-Times adapter | Integrar waits live y attribution. | 5 h | P0-03 |
| P1-03 | Open-Meteo adapter | Integrar weather real. | 3 h | P0-03 |
| P1-04 | Postgres snapshots | Persistir snapshots, plans y eventos. | 8 h | P1-01 |
| P1-05 | Knowledge MCP | Implementar tools de políticas y attraction knowledge. | 6 h | P0-01 |
| P1-06 | Qdrant corpus | Cargar políticas y attraction profiles. | 6 h | P1-05 |
| P1-07 | Provenance panel | UI para mostrar fuentes y rationale. | 5 h | P0-17 |
| P1-08 | Langfuse instrumentation | Instrumentar grafo, MCP y planner. | 5 h | P0-10 |
| P1-09 | Groundedness evaluation | Evaluar que las explicaciones estén respaldadas. | 5 h | P1-08 |
| P1-10 | Historical profiles | Perfil de espera por atracción/bloque temporal. | 8 h | P1-04 |
| P1-11 | Historical simulator | Simular múltiples días con snapshots reales. | 8 h | P1-04 |
| P1-12 | Data quality | Missing/stale/flapping detection. | 5 h | P1-04 |

**Estimación P1 total: ~70 h.**

---

# 44. P2 — Stretch

| ID | Item | Descripción | Est. | Dependencias |
|---|---|---|---:|---|
| P2-01 | Feature engineering | Features para forecast a 30–120 min. | 6 h | P1-10 |
| P2-02 | LightGBM forecast | Modelo residual de predicción de waits. | 8 h | P2-01 |
| P2-03 | Forecast backtesting | MAE y p90 coverage por estrategia/horizonte. | 6 h | P2-02 |
| P2-04 | Forecast gating | Activar ML únicamente si mejora el benchmark. | 3 h | P2-03 |
| P2-05 | CP-SAT optimizer | Implementar estrategia alternativa. | 10 h | P0-06 |
| P2-06 | Feedback intelligence | Retrieval de propuestas previas para análisis. | 6 h | P1-06 |
| P2-07 | Multiple MCP containers | Separar físicamente data/knowledge/planner. | 5 h | P0-08 |
| P2-08 | Claude Desktop | Integración de MCP como demostración adicional. | 5 h | P2-07 |
| P2-09 | Advanced UI | Mejoras visuales y experiencia de usuario. | 8 h | P0-17 |

**Estimación P2 total: ~57 h.**

---

# 45. Priorización práctica para el equipo

La regla de trabajo será:

```text
P0 = must work
P1 = should work
P2 = nice to have
```

Nunca se debe retrasar un P0 para completar un P2.

Particularmente:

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

Objetivo:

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

> Un usuario puede solicitar un itinerario y aprobarlo completamente usando datos simulados.

---

# 47. Sprint 2 — Real Data

Objetivo:

```text
ThemeParks
Queue-Times
Open-Meteo
       ↓
MCP
       ↓
ParkMind
```

Añadir:

```text
Postgres
snapshots
provenance
```

Definition of Done:

> El plan se genera utilizando contexto real y puede rastrearse hasta las fuentes.

---

# 48. Sprint 3 — Knowledge + Observability

Objetivo:

```text
Qdrant
Langfuse
Policy retrieval
Provenance
Grounded explanation
```

Definition of Done:

> El usuario puede preguntar por qué se tomó una decisión y la respuesta está respaldada por datos.

---

# 49. Sprint 4 — Replanning

Objetivo:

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

> Una atracción caída genera una propuesta válida de modificación sin aplicar automáticamente el cambio.

---

# 50. Sprint 5 — Evaluation + Demo

Objetivo:

Comparar:

```text
Popular-first
Static planner
ParkMind
```

Medir:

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

> Existe una comparación reproducible y una demo completamente ensayada.

---

# 51. Decisions Already Frozen 

Estas decisiones se consideran **establecidas**, no abiertas:

### 1. Deterministic planning

El LLM no genera directamente el itinerario.

### 2. Constraint gate

Todo plan debe pasar por el validator.

### 3. Hexagonal core

`parkmind_core` permanece independiente de infraestructura.

### 4. Human approval

Todo cambio significativo requiere aprobación.

### 5. Provenance

Las decisiones relevantes deben poder rastrearse.

### 6. Degradation

Los fallos de dependencias externas no deben producir errores crudos al usuario.

### 7. Event-driven replanning

El agente se despierta por eventos significativos, no por cada snapshot.


---

# 52. Decisions Still Open

Solamente deberían quedar como decisiones abiertas de implementación:

### UI

```text
Streamlit
```

como default por velocidad o Next.js para hacerla más robusto y vistosa.

### LLM

Modelo hospedado para los prompts principales y modelo local para embeddings.

Se recomienda esto por equilibrio entre calidad, latencia y complejidad.

### Forecast

Determinar mediante backtest si el modelo residual agrega valor.

### Optimizer

Greedy obligatorio para MVP; CP-SAT opcional.

---

# 53. Final Architecture Principle


> **ParkMind is not an LLM that creates an itinerary.**
>
> **ParkMind is an agentic decision-support system that interprets user intent, orchestrates tools, invokes deterministic optimization, validates the result, explains the recommendation, waits for human approval and continuously reacts to meaningful changes in the environment.**

El valor agentic está en el ciclo:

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

Y la confiabilidad está en que:

```text
LLM ≠ final decision maker
```

sino:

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
