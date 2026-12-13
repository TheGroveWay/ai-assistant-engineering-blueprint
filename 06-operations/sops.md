# Standard operating procedures (draft)

## SOP-01 Development setup
Owner: developer. Confirm Python/Node versions and model license. Create isolated environment, pin dependencies, configure loopback addresses and app root, enable mock mode. Start API and UI; verify /health and no external service. Record environment versions. If dependency install fails, stop and document issue rather than use unknown binaries.

## SOP-02 Change control
Owner: technical lead. Link change to requirement, assess scope/security/data impact, update ADR and test mapping, submit reviewed pull request. Merge only after tests pass. Do not claim approval until recorded.

## SOP-03 Document ingestion
Owner: backend. Validate extension, actual file type, size and extracted length; assign generated ID; parse with timeout; chunk/embed; mark ready only after metadata/index commit. On failure mark failed and clean partial vectors. Log counts/status only. Verify retrieved sources map to ready IDs.

## SOP-04 Model evaluation
Owner: QA. Freeze corpus, prompts, fixtures and model version; run mock contract tests then real model; calculate metrics from raw outcomes; record hardware and latency; compare proposed thresholds. Report failed and skipped cases. Never fabricate benchmark results.

## SOP-05 Incident handling
Owner: security role. Disable implicated tool, preserve redacted trace, identify scope, reproduce with synthetic fixture, patch policy, run regression tests, document resolution and residual risk. Do not upload private logs publicly.

## SOP-06 Backup and deletion
Owner: local user/developer. Pause app before backup, copy application directory to chosen local storage, verify restore with synthetic fixture. Deleting source removes searchable vectors and metadata; explain separate backups remain. Do not silently purge backups.

## SOP-07 Release readiness
Owner: lead. Verify all must-have acceptance criteria, dependency licenses, safe defaults, test evidence, README setup, known issues and rollback steps. Release candidate only when gates passed; no production claims without a dedicated security review.
