# System architecture

Proposed local-only modular monolith. Browser talks to a loopback API; only backend talks to model, storage and tools. No arbitrary shell execution.

## Context and containers
```mermaid
flowchart TB
 subgraph Device["User device / trust boundary"]
 U[User] --> B[Browser UI]
 B --> A[Loopback API]
 A --> O[Orchestrator]
 O --> L[Model adapter]
 L --> M[Ollama]
 O --> R[Retrieval]
 R --> V[(Vector index)]
 O --> C[Conversation service]
 C --> S[(SQLite)]
 A --> I[Ingestion service]
 I --> V
 I --> S
 O --> G[Policy gate]
 G --> T[Tool registry]
 T --> F[Scoped export folder]
 O --> X[Redacted trace]
 X --> S
 end
```

## Sequence — document question
```mermaid
sequenceDiagram
 actor User
 participant UI
 participant API
 participant Retriever
 participant Model
 participant Validator
 User->>UI: Ask question
 UI->>API: POST message
 API->>Retriever: Search ready chunks
 Retriever-->>API: Ranked evidence
 alt Sufficient evidence
 API->>Model: Prompt with bounded context
 Model-->>API: Answer candidate and IDs
 API->>Validator: Validate source IDs and policy
 Validator-->>API: Valid answer or abstention
 else No evidence
 API->>API: Construct abstention
 end
 API-->>UI: Answer, citations, trace ID
 UI-->>User: Show result and sources
```

## State machine
```mermaid
stateDiagram-v2
 [*] --> Validate
 Validate --> Retrieve: valid
 Validate --> Error: invalid
 Retrieve --> Generate: sufficient
 Retrieve --> Abstain: weak evidence
 Generate --> Verify
 Verify --> Complete: valid
 Verify --> Abstain: invalid evidence
 Verify --> PendingApproval: allowed mutation proposal
 PendingApproval --> Execute: valid approval
 PendingApproval --> Denied: rejected/expired
 Execute --> Complete
 Execute --> Error
 Complete --> [*]
 Error --> [*]
 Abstain --> [*]
 Denied --> [*]
```

## Component responsibilities
API validates payloads, origin and session. Orchestrator manages max 4 transitions involving model calls, with no unbounded retries. Model adapter abstracts mock and Ollama. Retrieval only indexes ready files and respects active document set. Policy checks tool schema, path, permissions and action hash independently of model outputs. Audit stores metadata, not raw prompts. UI renders sanitized text, explicit sources and approval details.

## Failure handling
Model timeout -> 503/504; index unavailable -> 503 with no invented answer; invalid citations -> abstention; duplicate approval -> 409; interrupted indexing -> reconcile pending records on startup. Use correlation IDs for diagnosis. No background autonomous jobs besides explicitly requested indexing.
