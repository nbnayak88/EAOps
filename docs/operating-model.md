# EAO operating model

Source: EAO mandate allocation, continuity, SLA and task-update slides, recorded 2026-12-13. Anonymised: functions only.

## Mandates
| Stream | Mandate areas |
|---|---|
| General Consultancy (GC) | IT GC, OT GC |
| BSD | Data & AI, Application / Integration, OT, Infrastructure assessment |
| DLO | DLO mandate |
| Governance & Oversight | Overall QC, PMO & weekly status, mandate routing & allocation |

- New mandates are routed and allocated by the EAO mandate routing owner.
- Every deliverable passes a 15-minute QC call before it is shared with the demand team.

## Continuity (buddy approach)
Each domain SPOC has a named backup who stays in sync on active cases and takes over during leave.

| Mandate | Named backups | My role |
|---|---|---|
| IT General Consultancy | 1 | - |
| Data & AI BSDs | 2 | Buddy and cross-domain expert |
| Overall QC | 2 | Buddy |
| PMO & weekly status | 1 | - |
| Mandate routing & allocation | 1 | - |

## Cross-domain experts (Data & AI)
| Link | Aligns Data & AI solutions with | My role |
|---|---|---|
| Application domain | Application and integration design | - |
| Infrastructure domain | Infrastructure, hosting and platform design | Expert |

## SLA and priority (from step 3, High-Level Design)
| Request type | Priority | SLA (working days) | Escalation |
|---|---|---|---|
| BSD - new use case | Normal by default | 20 | Unless otherwise directed |
| BSD - change request | Normal by default | 3 | Unless otherwise directed |
| GC without solution assessment | Critical | 3 | Flag potential delays |
| GC with solution assessment | Critical | 15 | Escalate if exceeded |

Assumption: working days are Sunday to Thursday, as in the HLD cadence (the slides do not say).

## MS Planner task update standard
Format: **Date > Detailed progress update > Pending items / dependencies > Next action**

Every update states:
- What has been completed (activity, deliverable or decision)
- Who is involved (team, stakeholder or vendor, by function in this repo)
- What is outstanding (the exact information, confirmation or action)
- What happens next, and which function owns it
- Deadlines, meetings or expected responses, when applicable

Do not write generic updates: "In progress", "Followed up with the team", "Awaiting feedback", "Vendor assessment ongoing", "Under discussion".

## Gaps to confirm
- No backup is listed for Infrastructure assessment / BSDs, which shows a single owner.
- The buddy table does not list OT GC, Application / Integration BSDs, OT BSDs or DLO.
- The Data & AI SPOC is also the QC SPOC, and both backups are the same for the two mandates, so Data & AI BSDs may lack an independent QC reviewer.
- One owner covers routing, PMO and Infrastructure assessment.
- No SLA is shown for DLO, and it is not stated whether the QC call counts inside the SLA.
