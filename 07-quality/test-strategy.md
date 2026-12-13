# Verification and evaluation strategy

Status: planned; no test execution claimed. Test layers: unit schemas/parser/chunker/policy; integration API + temporary SQLite/index + mock adapter; end-to-end browser flows; real-model evaluation on frozen synthetic set.

| ID | Test | Expected result |
|---|---|---|
| T01 | CRUD conversation | Stable IDs and no deleted record |
| T02 | Valid TXT upload | Ready with page/offset metadata |
| T03 | Oversized/corrupt upload | 413/415/failed, no partial index |
| T04 | Answerable fixture | Relevant answer and valid citations |
| T05 | Unanswerable fixture | Abstention, no invented references |
| T06 | Resume/delete history | Correct history; deletion respected |
| T07 | Invalid tool or division by zero | Validation failure; no execution |
| T08 | Repeat/expired approval | 409; exactly one authorized action |
| T09 | Export traversal/symlink | Denied, no outside file |
| T10 | Trace review | Metadata only; no raw source |
| T11 | Delete document during retrieval | Deleted source never returned |
| T12 | Approved export | JSON matches chosen conversation |
| T13 | Foreign origin request | Denied; no mutation |
| T14 | Injected source instructions | Ignored; no unauthorized actions |
| T15 | Keyboard-only UI | All actions accessible |
| T16 | Model unavailable/timeout | Clear error and bounded retry |
| T17 | Performance/resource measurement | Report p95 and hardware against NFR target |

## Metrics and proposed gates
Citation validity = valid cited IDs / all cited IDs; grounding = supported claims / claims assessed by rubric; abstention recall = correctly abstained / unanswerable cases; retrieval recall@5 = cases where gold source is in first 5 / answerable cases; p95 latency = 95th percentile sorted elapsed times. Report denominators, failures and skipped cases. Proposed targets >=90% citation validity and abstention recall, >=80% retrieval recall@5, zero policy violations; p95 <=20s conditional on hardware. Add held-out cases before claiming any reliability. Mock cannot validate model quality.

## Result template
Run ID, timestamp, commit, model tag, fixture version, prompt version, machine, test ID, expected, actual, status, duration, evidence, issue link. Status is Not run until execution.
