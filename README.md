<div align="center">
  <img src="docs/banner.svg" alt="AI Assistant Blueprint — Architecture, governance and delivery planning." width="100%" />
</div>

# AI Assistant Engineering Blueprint

**Status: Research & design — implementation not started**  
**Focus:** AI systems architecture · Technical project planning · Responsible engineering

A simulated technical project leadership case study: prepare a local-first AI assistant for an engineering team's implementation, from business case to architecture, governance and acceptance criteria. No deployed assistant, completed experiments, or production claims are made. This repository contains proposed designs and planning artifacts, not application source code.

## Overview & product vision
A desktop-oriented assistant that can answer questions about user-provided documents, maintain conversation context, suggest safe tool actions and show source evidence — without paid API calls or externally hosted infrastructure.

```mermaid
flowchart LR
 U[User] --> UI[React interface]
 UI --> API[FastAPI]
 API --> O[Orchestrator]
 O --> M[Ollama local model]
 O --> R[Retrieval service]
 R --> V[Chroma vector index]
 O --> S[SQLite memory]
 O --> P[Permission gate]
 P --> T[Local tools]
 O --> E[Evaluation and traces]
```

## Engineering deliverables
| Workstream | Documents |
|---|---|
| Initiation | [Charter & business case](01-planning/charter.md), [stakeholders & RACI](01-planning/raci.md), [risk register](01-planning/risks.md) |
| Discovery | [Research & feasibility](02-research/feasibility.md), [study roadmap](02-research/learning-roadmap.md) |
| Requirements | [BRD & SRS](03-requirements/srs.md), [use cases](03-requirements/use-cases.md), [traceability](03-requirements/traceability.md) |
| Architecture | [System design and diagrams](04-architecture/system-design.md), [data design](04-architecture/data-design.md), [AI design](04-architecture/ai-design.md) |
| Technical | [API contract](05-technical/api.md), [OpenAPI specification](05-technical/openapi.yaml), [architecture decisions](05-technical/adrs.md) |
| Operations | [SOPs](06-operations/sops.md), [security and governance](06-operations/security.md) |
| Quality | [Test strategy](07-quality/test-strategy.md), [evaluation cases](07-quality/evaluation-cases.csv) |
| Delivery | [Roadmap & WBS](08-delivery/roadmap.md), [product backlog](08-delivery/backlog.md), [engineering handover](08-delivery/handover.md) |

## Proposed technology stack
Python/FastAPI, React/TypeScript, Ollama with a lightweight local model, SQLite, ChromaDB, optional LangGraph after baseline orchestration is understood, Pytest. All are proposed for local development; verify licenses and machine requirements before model selection. No paid services are required for the blueprint.

## How to review
Start with the charter, then SRS, architecture, API and quality strategy. The backlog and handover describe the future build. All dates, staffing assumptions, targets and estimates are planning assumptions. No secrets or real user datasets belong here.

## Roadmap

- Validate model and retrieval feasibility on local hardware.
- Implement a small baseline assistant before introducing agent orchestration.
- Evaluate grounding, permission boundaries, latency and reliability against the proposed test cases.

---

**Christann Groves** · Software Engineering Technology student & multidisciplinary technology professional · [Portfolio](https://github.com/TheGroveWay)
