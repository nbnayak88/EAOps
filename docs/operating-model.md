# EAO operating model

Source: EA Office Mandate Playbook (dated 2026-12-09). Anonymised: functions only, no names. Supersedes the SLA table recorded on 2026-12-13.

## Mandates
| Stream | Mandate areas |
|---|---|
| General Consultancy (GC) | IT GC, OT GC |
| BSD | Data & AI, Application / Integration, OT, Infrastructure assessment |
| DLO | DLO mandate |
| Governance & Oversight | Overall QC, PMO & weekly status, mandate routing & allocation |

- New mandates are routed and allocated by the EAO mandate routing owner.
- Every deliverable passes a 15-minute QC call before it is shared with the Demand team.

## Continuity (SPOC and SME)
Each critical domain SPOC has a named SME who stays in sync on active cases and takes over during leave.

| Mandate | SMEs | My role |
|---|---|---|
| IT General Consultancy | 1 | - |
| Data & AI BSDs | 2 | SME and cross-domain expert |
| Overall QC | 2 | SME |
| PMO & weekly status | 1 | - |
| Mandate routing & allocation | 1 | - |

Cross-domain experts back up Data & AI BSDs and QC, and align Data & AI solutions with the Application domain (application and integration design) and the Infrastructure domain (infrastructure, hosting and platform design). My role: Infrastructure domain expert.

## Mandate standards
1. **GC intake (new)**: every GC is logged in the GC intake register first; BSDs (planned or unplanned) keep coming through Demand. One register reference per GC, used in the Planner task, GC emails and the SharePoint submission.
2. **Routing and allocation**: the routing owner assigns the SPOC and SME and a Planner task with the standard checklist is created.
3. **Delivery and tracking**: standard milestones (N/A is not completed), Planner update standard, internal SLAs, escalation rules.
4. **Evidence-based output (new)**: every recommendation, GC and study names the framework or method used, why it applies and how it drives the result; checked at QC.
5. **QC and closure**: 15-minute QC call before sharing with Demand; final output submitted to the EAO SharePoint.

## Planner checklists
Milestones are checklist items in each Planner task. Mark non-applicable ones **N/A**, never completed. Every route ends with the BSD submission to EAO SharePoint.

| Route | Milestones | Then |
|---|---|---|
| New use case (BSD) | 1 Intake and requirements confirmation, 2 Solution classification and arm allocation, 3 High-level design (HLD), 4 Vendor assessment and recommendation, 5 Budget, compliance and ARB review, 6 Final BSD handover and quality check | 15-min QC |
| Change request (CR) | 1 Intake and requirements confirmation, 2 Solution classification and arm allocation, 3 HLD | 15-min QC |
| General consultancy (GC) | 1 Request intake and clarification, 2 Gap assessment and solution validation (if a solution is involved), 3 Vendor assessment and recommendation (if required), 4 Assessment / GCD preparation, then QC, 5 GCD submission and closure | 15-min QC before step 5 |

## 15-minute QC call
- When: after each use case or GC request is finalised, before anything goes to Demand.
- Flow: output finalised, case owner walks the quality gate, comments addressed and Planner updated, only QC-cleared output shared.
- Checked: completeness against the checklist, alignment with confirmed requirements, consistent terminology and recommendation, dependencies and open points stated, framework reference stated.
- Record: tick the "15 mins QC call" item with the date and note agreed changes in the Planner update.

## SLA and priority (working days, Sunday to Thursday)
BSD is Normal priority by default unless directed otherwise; GC is Critical.

| Request type | Priority | External SLA | Internal (Planner) SLA | Escalation |
|---|---|---|---|---|
| BSD - new use case | Normal | 20 WD | 7 WD | Unless otherwise directed |
| BSD - change request | Normal | 7 WD | 3 WD | Unless otherwise directed |
| GC without solution assessment | Critical | 7 WD | 3 WD | Flag potential delays |
| GC with solution assessment | Critical | 20 WD | 7 WD | Escalate if exceeded |

Assumption: working days are Sunday to Thursday, matching the HLD cadence (the playbook does not say).

## Escalation (internal)
- Trigger: a new use case, or a GC with solution assessment, exceeding 7 WD moves to the Escalation bucket.
- Escalated tasks are updated daily, showing the elapsed day number and date, e.g. "Day 8 | 09 Dec 2026 | ...".
- State the reason, outstanding dependencies, responsible functions and next action. Flag potential breaches early.

## MS Planner task update standard
Format: **Date > Detailed progress update > Pending items / dependencies > Next action**

Every update states:
- What has been completed (activity, deliverable or decision)
- Who is involved (team, stakeholder or vendor, by function in this repo)
- What is outstanding (the exact information, confirmation or action)
- What happens next, and which function owns it
- Deadlines, meetings or expected responses, when applicable

Do not write generic updates: "In progress", "Followed up with the team", "Awaiting feedback", "Vendor assessment ongoing", "Under discussion". Updates are concise but explain actual progress; examples are illustrative and must reflect verified case information.

## Task ownership
Every task has an owner; the right checklist is kept current; status reflects actual progress; blockers and dependencies are documented; milestones are complete only when finalised; decisions, vendor responses, approvals and handovers are reflected in the task; escalated tasks get daily updates. Goal: Planner is the single source of case status.

## Absence handover and BSD email
- Before leave: update all Planner tasks, assign a replacement with a clear brief (progress, pending, dependencies, next actions), highlight deadlines, SLA days elapsed, escalations and meetings, inform stakeholders of the interim contact, share key threads and documents.
- BSD emails (requirements, Demand coordination, HLD reviews, vendor enquiries, arm clarifications, governance): copy the two designated EAO leads. Significant outcomes also go into the Planner task.

## PMO weekly cadence
| When | Step |
|---|---|
| Sun-Wed | Case owners update Planner daily; stand-up confirms priorities |
| Thursday | Cut-off: Planner, GC register and Demand aligned |
| Thu / Fri | PMO owner updates the weekly status register and prepares executive highlights |
| QC | Highlights validated by the QC reviewer before issue |
| Next week | Ready for Department, Sector and BL meetings |

- Register scope: status, milestones and closures of all open mandates; GC register linked; SLA status, escalations, dependencies, decisions; figures from Planner, GC register and Demand only.
- Executive highlights: achievements this week, open requests by type (BSD, CR, GC, DLO), risks and escalations with owner, asks and next-week priorities.

## Gaps to confirm
- No SME is listed for Infrastructure assessment / BSDs, which shows a single owner.
- The continuity table does not list OT GC, Application / Integration BSDs, OT BSDs or DLO.
- The Data & AI SPOC is also the QC SPOC, and both SMEs are the same for the two mandates, so Data & AI BSDs may lack an independent QC reviewer.
- One owner covers routing, PMO and Infrastructure assessment.
- No SLA is shown for DLO, and it is not stated whether the QC call counts inside the SLA.
- The previous operating model showed SLAs of 20/3/3/15 WD; the playbook gives external 20/7/7/20 and internal 7/3/3/7. The playbook is used; confirm.
