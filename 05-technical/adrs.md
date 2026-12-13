# Architecture decision records
All decisions proposed; review and approve before implementation.

| ADR | Decision | Alternatives | Rationale / trade-off | Revisit trigger |
|---|---|---|---|---|
| 001 | Local model via adapter | Hosted API | Avoid fees and external data; hardware limitations | Local benchmark fails |
| 002 | Modular monolith | Microservices | Simple local setup, fewer dependencies; less independent scaling | Multi-user demand |
| 003 | SQLite + derived vector index | PostgreSQL, document DB | Embedded persistence; index reconciliation needed | Concurrency increases |
| 004 | Explicit state machine first | LangGraph immediately | Understand orchestration and make behavior predictable | Complex branching |
| 005 | Read-only tools + approved export | Autonomous actions | Smaller attack surface; less automation | Formal policy confidence |
| 006 | Mock adapter before real model | Model-only testing | Deterministic tests; mock cannot measure actual quality | Real model stage |
| 007 | Source validation + abstention | Unrestricted generation | Evidence visibility; can abstain too often | Evaluation shows low recall |
| 008 | Localhost-only | Public deployment | No hosting cost; no remote availability | New security and funding plan |

ADR template: context, decision, alternatives, consequences, evidence, status, date, reviewer.
