# Engineering handover

## Status
Planning baseline v0.1. Application implementation, model setup, validation runs, and formal approval are not yet performed. This is a self-directed simulation, not an actual team assignment.

## Build order and first sprint
1. Review charter/SRS and ADRs; agree on local-only threat model.
2. Verify machine resources and licenses; pin versions; create backend/frontend folders.
3. Implement model interface and deterministic mock; define API errors and temporary SQLite migrations.
4. Write T01/T03/T07 before connecting real model; validate contracts.
5. Implement synthetic ingestion and retrieval; add evaluation evidence.
6. Add approval gate before export; then UI and real model benchmarking.

## Proposed implementation layout
backend/app/{api,services,models,policy,adapters}; frontend/src/{components,features,api}; tests/{unit,integration,evaluation}; fixtures/synthetic; docs. No code folder is created yet to avoid implying implementation.

## Configuration contract
APP_HOST=127.0.0.1; APP_PORT=8000; APP_DATA_DIR=local data path; MODEL_PROVIDER=mock; OLLAMA_BASE_URL=http://127.0.0.1:11434; MODEL_TAG=chosen after benchmark; EMBEDDING_MODEL=chosen after benchmark; MAX_FILE_BYTES=10485760. Values are proposed, not current runtime config. Never store real secrets in Git.

## Acceptance gates
Scope and architecture review; mock integration checks; model evaluation report; safe tool policy tests; deletion/recovery check; keyboard UI; documented startup, rollback and limitations. Record reviewer, date, outcome and evidence for each.

## Open decisions
Hardware reference, actual model/embedding selection, parser dependency, final document threshold, UI wireframes, model licenses, exact implementation timeline and resource allocation. Resolve with evidence during implementation.

## Portfolio disclosure
Planning documents were prepared with AI-assisted drafting, for study and future implementation. The project does not represent completed engineering delivery or independent benchmark results.
