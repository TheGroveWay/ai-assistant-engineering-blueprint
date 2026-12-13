# API interface contract

Base URL: http://127.0.0.1:8000/v1 (proposed), JSON unless upload multipart. Browser session token + same-origin validation for mutating requests; exact allowed origin. All responses include request_id; errors use {"error":{"code":"VALIDATION_ERROR","message":"..."},"request_id":"..."}.

| Method/path | Purpose | Success |
|---|---|---|
| GET /health | Readiness without private metadata | 200 |
| GET /conversations | List | 200 |
| POST /conversations | Create title | 201 |
| PATCH /conversations/{id} | Rename | 200 |
| DELETE /conversations/{id} | Remove | 204 |
| GET /conversations/{id}/messages | History | 200 |
| POST /conversations/{id}/messages | Submit query | 200 |
| POST /documents | Multipart file upload | 202 |
| GET /documents | List status | 200 |
| DELETE /documents/{id} | Begin deletion | 202 |
| POST /conversations/{id}/exports | Propose export | 202 |
| POST /approvals/{id} | Approve/reject | 200 |
| GET /traces/{id} | Redacted metadata | 200 |
| GET /evaluations | Saved benchmark summaries | 200 |

## Example question
Request: {"text":"What is the refund policy?","document_ids":["doc-1"]}

Response: {"message_id":"msg-1","answer":"Refund requests are accepted within 14 days.","citations":[{"document_id":"doc-1","chunk_id":"chunk-2","page":1}],"outcome":"answered","trace_id":"trace-1","request_id":"req-1"}

No evidence: outcome abstained, citations [], answer explains missing evidence. Unknown IDs 404; invalid payload 422; unauthorized origin 403; unsupported media 415; size 413; duplicate action 409; unavailable dependency 503; timeout 504. No stack traces. Idempotency key for mutations with side effects; replay returns prior result. See companion OpenAPI draft for core paths.
