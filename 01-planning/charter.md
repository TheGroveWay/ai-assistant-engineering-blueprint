# Project charter & business case

Version 0.1 | Proposed | Sponsor: simulated product sponsor | Lead: Christann Groves (portfolio scenario)

## Problem and opportunity
Users need a single place to query private documents and manage information without sending sensitive content to a paid external model. Existing manual searching consumes time; generalized chat responses may lack evidence. The concept is a local desktop web assistant that grounds answers in uploaded files.

## Objectives
- Deliver a future local-first MVP with cited document answers, persistent conversations and explicit tool permissions.
- Make model and retrieval components independently replaceable.
- Demonstrate measurable behavior using reproducible synthetic evaluation cases.
- Avoid paid inference, managed databases and paid hosting; electricity, device ownership and internet downloads are outside the software cost estimate.

## Scope
In: single-user localhost app; TXT/Markdown/PDF extraction; conversation history; retrieval; calculator and read-only document lookup; per-action approval for file export; evaluation dashboard; delete/export data.
Out: cloud deployment, mobile app, multi-user authentication, autonomous web browsing, email sending, payments, fine-tuning, production security certification.

## Success criteria (future acceptance targets)
FR-01–FR-10 implemented; >=90% valid citations on answerable evaluation items; >=90% abstention on unsupported items; zero unapproved writes in safety suite; accessibility keyboard checks pass. Performance target p95 <= 20 s for a 256-token local generation on a declared reference device, subject to feasibility testing.

## Governance
Design baseline is proposed, not approved by an actual sponsor. Changes to scope require impact assessment and a recorded ADR or backlog update. Release requires evidence from test plan and explicit simulated sign-off. No implementation or results are claimed.

## Constraints and assumptions
One developer for estimates; no paid tooling; Windows/macOS/Linux support targeted; hardware capability unknown. Start with mock adapter and benchmark lightweight models before committing to an inference engine.
