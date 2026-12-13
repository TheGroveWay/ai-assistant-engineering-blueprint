# Product backlog
All items Proposed / Not started. Priorities Must/Should. Points are illustrative complexity estimates, not hours.

| ID | Epic | User story | Acceptance | Priority | Points | Dependency |
|---|---|---|---|---|---:|---|
| US-01 | Conversations | As user I can manage chats | T01 | Must | 3 | Foundation |
| US-02 | Knowledge | I can upload supported docs | T02,T03 | Must | 5 | Foundation |
| US-03 | Knowledge | I can receive cited answers | T04 | Must | 8 | US-02 |
| US-04 | Reliability | I receive abstention when unsupported | T05 | Must | 3 | US-03 |
| US-05 | Memory | I can resume/delete history | T06 | Must | 5 | US-01 |
| US-06 | Tools | I can request safe calculation | T07 | Must | 3 | Foundation |
| US-07 | Governance | I approve exact export action | T08,T09 | Must | 8 | US-06 |
| US-08 | Evaluation | I inspect redacted traces | T10 | Should | 5 | US-03 |
| US-09 | Privacy | I delete source documents | T11 | Must | 5 | US-02 |
| US-10 | Export | I export selected chat | T12 | Must | 3 | US-07 |
| US-11 | Security | I am protected from cross-origin and injection | T13,T14 | Must | 8 | US-03,07 |
| US-12 | UX | I can use controls by keyboard | T15 | Must | 5 | US-01,02 |
| US-13 | Reliability | I receive clear dependency errors and measurable performance | T16,T17 | Must | 5 | US-03 |

Definition of ready: story has acceptance, dependency, design reference and privacy impact. Definition of done: implemented, reviewed, tests executed with evidence, docs updated, no open critical defects, no secrets. No items have met done.
