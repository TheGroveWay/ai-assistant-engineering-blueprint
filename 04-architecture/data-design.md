# Data model

SQLite is authoritative for metadata and state. Vector index is derived and rebuildable. Files are stored under an application-owned root using generated IDs, not user-supplied paths.

```mermaid
erDiagram
 CONVERSATION ||--o{ MESSAGE : contains
 DOCUMENT ||--o{ CHUNK : owns
 MESSAGE ||--o{ CITATION : cites
 CHUNK ||--o{ CITATION : referenced
 CONVERSATION ||--o{ TRACE : produces
 CONVERSATION ||--o{ APPROVAL : requests
 CONVERSATION {
 string id PK
 string title
 datetime created_at
 }
 MESSAGE {
 string id PK
 string conversation_id FK
 string role
 text content
 datetime created_at
 }
 DOCUMENT {
 string id PK
 string filename
 string status
 string content_hash
 datetime created_at
 }
 CHUNK {
 string id PK
 string document_id FK
 int ordinal
 int page
 text excerpt
 }
 CITATION {
 string message_id FK
 string chunk_id FK
 }
 TRACE {
 string id PK
 string conversation_id FK
 int elapsed_ms
 string outcome
 }
 APPROVAL {
 string id PK
 string conversation_id FK
 string action_hash
 string state
 datetime expires_at
 }
```

## Constraints
UUID primary keys; foreign key enforcement; unique document_id + ordinal; index document status and conversation_id + created_at. Approval state transition pending -> approved/rejected/expired -> consumed; compare-and-set within transaction. Store timestamps UTC. Chroma entries keyed by chunk UUID and embedding model/version; query only ready document IDs. Re-index when embedding version changes.

## Lifecycle
Upload -> validating -> indexing -> ready/failed. Delete -> deleting (excluded immediately) -> remove vectors/file -> cascade metadata. For citations to deleted sources, show source removed rather than stale excerpt. Conversation deletion cascades messages/traces/approvals. Default retention until explicit deletion; document raw content and history stay on device, not in telemetry. Export JSON only after approval. Backups manual and local; deletion cannot erase user-created backups.
