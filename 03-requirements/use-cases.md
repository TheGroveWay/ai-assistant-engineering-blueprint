# Use cases and workflow

```mermaid
flowchart LR
 U([Local user]) --> A[Manage conversation]
 U --> B[Upload document]
 U --> C[Ask question]
 U --> D[Approve or reject export]
 U --> E[Delete document]
 Q([Developer]) --> F[Review evaluation and traces]
 C --> G[Retrieve sources]
 C --> H[Generate answer or abstain]
 D --> I[Execute only approved action]
```

## UC-01 Document question (FR-02–04)
Precondition: conversation exists, ready documents available. User uploads file, system validates then indexes; user asks; system selects sources, generates and validates citations; user receives answer with sources. Alternate: no evidence -> abstain; model unavailable -> structured error. Postcondition: message and trace stored.

## UC-02 Authorized export (FR-07/10)
User requests export; system generates canonical action with destination, scope and expiry; user approves or rejects; backend checks exact action hash and consumes token atomically; writes only permitted workspace path. Alternate: expiry, changed argument, or path outside root -> deny. Postcondition: status recorded, no duplicate execution.

## UC-03 Delete document (FR-09)
User selects document and confirms; mark deleting, filter from retrieval immediately, remove index chunks then file and metadata. If crash, reconcile on next startup. No deleted content should appear in subsequent answers.

## UC-04 Review evaluation (FR-08)
Developer selects frozen fixture set and model configuration; runs evaluation; reviews aggregate scores and individual failures. No private source text in exported logs.
