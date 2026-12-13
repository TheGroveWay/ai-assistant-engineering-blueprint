# Risk register
Scoring: likelihood and impact 1–5, score = product. All entries estimated, not observed.

| ID | Risk | L | I | Score | Owner role | Mitigation / contingency |
|---|---|---:|---:|---:|---|---|
| R01 | Model too slow or memory heavy | 4 | 4 | 16 | Backend | Benchmark 1–4B quantized models; mock adapter fallback |
| R02 | Hallucinated citations | 4 | 4 | 16 | QA | Validate citation IDs; abstain on weak evidence |
| R03 | Prompt injection in documents | 4 | 5 | 20 | Security | Treat text as data; enforce independent tool policy |
| R04 | Private files exposed | 3 | 5 | 15 | Security | Loopback binding, scoped retrieval, deletion and logs redaction |
| R05 | Index and DB drift | 3 | 4 | 12 | Backend | Track document status and rebuild index deterministically |
| R06 | Scope creep | 4 | 3 | 12 | Lead | Strict MVP, change control |
| R07 | License incompatibility | 3 | 4 | 12 | Lead | Review model and dependency licenses before use |
| R08 | Parser resource exhaustion | 3 | 4 | 12 | Backend | Size limits, parse timeout, allowlist types |
| R09 | Tool action without approval | 3 | 5 | 15 | Security | One-use action-bound approvals and audit |
| R10 | Poor evaluation representativeness | 3 | 3 | 9 | QA | Add held-out examples; document limitations |

Review weekly; score >=15 requires mitigation before release. Residual scores are not yet assessed.
