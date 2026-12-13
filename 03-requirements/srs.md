# Business and software requirements specification

Version 0.1 | Proposed

## Actors
Primary: local user researching their own files. Secondary: developer reviewing system health and evaluations. No external administrator or real multi-tenant access in MVP.

## Business requirements
BR-01 Reduce manual document search; BR-02 protect local data and avoid paid services; BR-03 provide explainable answers and safe actions; BR-04 enable measurable future improvements.

## Functional requirements
| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-01 | Create, list, rename and delete conversations | IDs stable; deleted history is not returned |
| FR-02 | Upload permitted files and index text | Valid file reaches ready; invalid type/size rejected; failed status explicit |
| FR-03 | Ask questions with retrieved sources | Response includes existing document/chunk IDs; no unsupported claims presented as facts |
| FR-04 | Abstain when evidence insufficient | Explicit insufficient-evidence response; no invented citation |
| FR-05 | Persist and select contextual memory | Prior session context reusable; deletion removes it |
| FR-06 | Propose and validate calculator/read-only lookup | Invalid tool names or arguments rejected; calculator never executes arbitrary code |
| FR-07 | Require approval for file export | One-use approval binds canonical action; expired/rejected approval cannot execute |
| FR-08 | Inspect trace and evaluation summary | Trace contains stages, durations, counts; no document text or secrets by default |
| FR-09 | Delete documents and associated chunks | Removed sources no longer retrieved; crash recovery reconciles index |
| FR-10 | Export own conversations as local JSON | User confirms destination/action; valid export or clear failure |

## Nonfunctional targets
NFR-01 localhost only by default, no external network calls at runtime. NFR-02 keyboard access, visible focus, labeled controls and readable contrast. NFR-03 p95 generation <=20 s on declared reference hardware (validate during feasibility). NFR-04 input cap 10 MB/file, 20 files, 128K extracted chars/file; request timeouts and bounded retries. NFR-05 zero unapproved writes and zero out-of-scope retrieval in tests. NFR-06 structured errors without stack traces in responses. NFR-07 reproducibility: version prompt, model, corpus and evaluation set.

## Constraints
No real PII or secrets in public repo. Local browser origin checks and CSRF defense for mutations; loopback is not a substitute for production authentication. All thresholds are proposed until validated.
