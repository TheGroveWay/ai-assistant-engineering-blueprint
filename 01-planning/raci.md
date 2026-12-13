# Stakeholders and RACI

All roles below are hypothetical; they describe an engineering handover rather than an actual team.

| Activity | Product sponsor | Technical lead | Backend | Frontend | QA/security |
|---|---|---|---|---|---|
| Scope & acceptance | A | R | C | C | C |
| Architecture | C | A/R | C | C | C |
| API and persistence | I | A | R | C | C |
| UX and accessibility | C | A | C | R | C |
| Test and threat model | I | A | C | C | R |
| Release decision | A | R | C | C | C |

R = Responsible, A = Accountable, C = Consulted, I = Informed.

## Communication plan
Weekly review: backlog, blockers, decisions, risks and measurable evidence. Daily async update during future sprints. Escalate safety boundary violations or scope changes immediately. Keep decision log in ADRs; never record real secrets in meeting notes.

## Review gates
G1 scope baseline; G2 interface and threat-model review; G3 mock MVP; G4 local model evaluation; G5 release candidate. Every gate requires reviewer, date, evidence link and outcome. All are currently pending.
