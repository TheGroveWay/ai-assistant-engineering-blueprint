# Security, privacy and governance

## Threat model
Assets: source docs, conversation history, local files, approval tokens and evaluation logs. Trust boundaries: browser/API, uploaded text/model, model/tool policy, file system. Model output and document text are untrusted. No external service by default.

| Threat | Control | Verification |
|---|---|---|
| Prompt injection | Separate text from instructions; policy checks outside model | T14 |
| Path traversal | Resolve canonical path within app export root; reject symlink escape | T09 |
| Cross-origin localhost requests | Exact Origin allowlist, CSRF token, no wildcard CORS | T13 |
| Replayed or altered approval | Hash canonical args plus session, expiry, atomic consume | T08 |
| Malformed tool request | Strict schemas, allowlist, finite numbers, bounded execution | T07 |
| Sensitive trace leakage | Redact input by default, retain metadata only | T10 |
| Deleted text retrieval | Ready-ID filtering, reconcile index | T11 |
| Parser overload | Limit file size/extraction and parsing timeout | T03 |

## Governance
Mark generated answers as AI-assisted; show source excerpts and abstention. User controls approval and deletion. Do not process medical, financial or other high-stakes advice as authoritative. No third-party telemetry, secrets in repo, arbitrary command execution, remote access or autonomous communications. Proposed local session protection is not production authentication. Threat review required before exposing beyond loopback.

## Approval lifecycle
Canonical JSON of tool, args, session, destination and expiry generates hash. Show exact action to user. Reject altered or expired details. Consume approval atomically and record attempted/completed/failed status with idempotency key. Do not retry irreversible operations automatically.
