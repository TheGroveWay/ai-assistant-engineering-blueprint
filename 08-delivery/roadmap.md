# Delivery roadmap & WBS

Hypothetical one-developer estimate, 6 two-week increments; not a committed timeline. No real team, budget or delivery date is represented.

```mermaid
gantt
 title Proposed implementation increments (illustrative)
 dateFormat YYYY-MM-DD
 axisFormat %b %d
 section Foundation
 Contracts and mock adapter :a1, 2027-01-04, 14d
 section Knowledge
 Ingestion and retrieval :a2, after a1, 14d
 section Assistant
 Conversation and orchestration :a3, after a2, 14d
 section Safety
 Tool policy and approval :a4, after a3, 14d
 section UI
 Frontend and accessibility :a5, after a4, 14d
 section Validation
 Model evaluation and handover :a6, after a5, 14d
```

| WBS | Deliverable | Dependencies | Exit gate |
|---|---|---|---|
| 1 | Repo, pinned environment, schemas, mock API | Approved design | G2 contract review |
| 2 | Ingest, chunk, index, retrieve | 1 | T02–05 |
| 3 | Persistent chat and orchestrator | 1,2 | T01,T06 |
| 4 | Tool validation and approval | 3 | T07–09,T12–14 |
| 5 | Browser UI and traces | 3,4 | T10,T15 |
| 6 | Local model evaluation, release package | 2–5 | T16–17 and all must-haves |

Budget estimate: $0 software/API fees assuming existing computer and internet. Model download size, device performance and applicable licenses must be checked during feasibility. Track planned vs actual effort only after work begins. Prioritize safety and correctness over date.
