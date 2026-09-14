# Build Scope

Full architecture: GitHub Wiki → "Architecture v2 Consolidated".


| Component | Full design |  Build |
|---|---|---|
| MCP deployment | 3 separate servers | 1 in-process module, namespaced |
| Knowledge store | pgvector | In-memory dict/JSON |
| GroupPreferenceResolver | Fair-division w/ satisfaction floors | Weighted average + floor check (~30 lines) |
| ConstraintChecker | 12 rules | 10 rules (8 base + 2 accessibility) |
| Baselines | 3, all automated | Popular-first + static automated; LLM-only run manually for the demo narrative |
| Personalization metrics | 6 metrics | 2 built for real (Preference Alignment, Personalization Lift); rest documented only |
| Guest preference model (ML) | Bandit/logistic + learning curve | Not built. Documented stub only (`core/personalization/preference_learner.py`) |
| Observability | Full Langfuse instrumentation | Simple structured logging |
| Real APIs (ThemeParks, Open-Meteo) | — | Built for real — cheap, high demo impact |
