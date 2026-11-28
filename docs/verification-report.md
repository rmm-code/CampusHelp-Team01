# Final Verification Report – CampusHelp

| Item | Detail |
|---|---|
| Document | Final verification and issue review (task T11, issue #11) |
| Version | 1.0 – verification before merge |
| Task owner | Student B (@gagaci); reassigned from the vacant Student C role |
| Verification date | Sat 28 Nov 2026 |
| Related documents | `docs/risk-register.md` (quality plan), `docs/test-cases.md`, `docs/schedule.md` |

## 1. Purpose and method

This report checks, before closure, that every task has a deliverable that meets its acceptance criteria, that the evidence is linked, and that anything unfinished is stated openly.

For each of the twelve issues the deliverable was opened on its branch and compared with the acceptance criteria written in the issue. The repository state (pull requests, reviews, merges, milestones) was read from GitHub on 28 Nov 2026 at about 21:00.

**Limitation.** The team has two active members and the verifier is also the author of eleven of the twelve deliverables. This is self-verification. It can confirm that the content is present and consistent, but it does not replace Student A's review of each pull request.

## 2. Result in brief

| Check | Result |
|---|---|
| Deliverable exists for every task | 11 of 12 submitted; T12 (final report) is prepared after this verification |
| Deliverable content meets the issue's content criteria | 11 of 11 submitted deliverables |
| Reviewed and approved by the other member | **1 of 11** (T01) |
| Merged into `main` | **1 of 11** (T02) |
| Issues closed | 1 of 12 (T02) |
| Milestones complete | 0 of 4 |
| All six system features specified, designed, demonstrated and tested | Yes |
| Test cases | 6 executed, 6 passed, no defects |

**Conclusion.** The content of the project is complete. The process is not: ten pull requests are waiting for review and merge, so ten issues cannot yet be closed with evidence. The project is ready to close only when the actions in section 6 are done.

## 3. Verification by task

"Content" means the criteria in the issue that concern what the deliverable contains. Every issue also has the criterion "reviewed and approved in a Pull Request by another team member", shown in the Review column.

| Task | Deliverable | Pull request | Content | Review | Merged | Issue |
|---|---|---|---|---|---|---|
| T01 Project charter | `docs/project-charter.md` | #13 | Met: all 12 charter components; 6 measurable success criteria | Approved by Student B | No | Open |
| T02 Requirements | `docs/requirements.md` | #15 | Met: 8 stakeholders; 20 functional requirements; 6 of 6 features traced; out-of-scope items excluded | **None recorded** | Yes, 25 Nov | Closed |
| T03 Scope and WBS | `docs/wbs.md` | #19 | Met: WBS as in the brief; 12 work packages with deliverables; totals 45 h, 2,250,000 UZS | Waiting | No | Open |
| T04 Schedule and budget | `docs/schedule.md` | #20 | Met: schedule, dependencies, diagram, critical tasks, budget | Waiting | No | Open |
| T05 Wireframes | `docs/wireframes.md`, four SVG files | #16 | Met: four screens; all 20 functional requirements on at least one wireframe | Waiting | No | Open |
| T06 Risk register and quality plan | `docs/risk-register.md` | #21 | Met: 8 risks with probability, impact, owner, mitigation; most serious risk explained; quality plan | Waiting | No | Open |
| T07 Student request prototype | `prototype/student-request.html` | #17 | Met: required fields, validation, confirmation, tracking; simulation labelled | Waiting | No | Open |
| T08 Administrator dashboard | `prototype/admin-dashboard.html` | #24 | Met: list, assignment, status changes, counts, filters; simulation labelled | Waiting | No | Open |
| T09 Test cases | `docs/test-cases.md` | #23 | Met: 6 test cases with steps, expected and actual results; 6 passed | Waiting | No | Open |
| T10 Change request | `docs/change-request.md`, issue #18 | #22 | Partly met: impact analysed and recommendation made; **final decision not recorded** | Waiting | No | Open |
| T11 Final verification | This document | This pull request | Met when the open actions are listed (section 6) | Waiting | No | Open |
| T12 Final report | `CampusHelp_Team01_FinalReport.pdf` | – | In preparation; depends on this report | – | – | Open |

## 4. Verification against the charter's success criteria

| # | Criterion | Target | Result on 28 Nov | Met? |
|---|---|---|---|---|
| SC1 | Milestones completed on time | 4 of 4 by their due dates; no issue closed without evidence | 0 of 4 complete; all overdue by 4 to 10 days. The one closed issue (T02) has merged evidence | **No** |
| SC2 | Feature coverage | 6 of 6 features in requirements and in a wireframe or prototype screen | 6 of 6 in requirements, wireframes and prototype | Yes |
| SC3 | Prototype quality | At least 6 test cases; every High-priority case passes or has a logged defect | 6 executed, 6 passed, 0 defects. Not independently repeated | Yes, with that limitation |
| SC4 | Team collaboration | Each member: 1 merged pull request, 1 review, 4 tasks, 3 progress updates | Student B: 1 merged pull request, 1 review, 4 own tasks plus 4 reassigned, 3 progress updates. Student A: 1 open pull request, 0 reviews, 0 progress updates | **No** |
| SC5 | Effort and cost control | Actual effort at most 49.5 h | **Cannot be verified.** Actual Hours are not recorded on the Project board | Not verifiable |
| SC6 | Monitoring | 3 status checkpoints with planned vs actual progress | 2 posted (25 and 28 Nov); the third is due at closure on 29 Nov. None was posted on the planned dates | Not yet |

## 5. Verification of the six system features

| Feature | Requirements | Wireframe | Prototype | Test case | Result |
|---|---|---|---|---|---|
| F1 Request submission | FR-01 to FR-05 | S1, S2 | Student screen | TC-01, TC-04 | Pass |
| F2 Categories and priority | FR-06 to FR-08 | S1 | Student screen | TC-02, TC-03 | Pass |
| F3 Tracking by request ID | FR-09 to FR-11 | S2, S3 | Student screen | TC-04, TC-05 | Pass |
| F4 Administrator assignment | FR-12 to FR-14 | S4 | Dashboard | TC-06 | Pass |
| F5 Status updates | FR-15 to FR-17 | S3, S4 | Both | TC-05, TC-06 | Pass |
| F6 Dashboard | FR-18 to FR-20 | S4 | Dashboard | TC-06 | Pass |

Simulated in the prototype, as planned in the charter: storage in the browser only, no login, no server, no email, a fixed sample staff list.

## 6. Open actions before closure

| # | Action | Who | Why |
|---|---|---|---|
| 1 | Review the open pull requests (#16, #17, #19 to #24 and this one) and approve or request changes | Student A | Peer review is an acceptance criterion of every issue and an assignment requirement. An author cannot approve their own pull request |
| 2 | Merge the pull requests in this order: #13, #19, #20, #21, #16, #17, #24, #23, #22, then this one | Student A or Student B, after review | The order follows the task dependencies |
| 3 | Record the final decision on CR-01 in section 7 of `docs/change-request.md` | Student A | T10 is not complete without a decision |
| 4 | Close issue #9 by hand after #23 is merged | Student A or Student B | That pull request references the issue without closing it |
| 5 | Enter Actual Hours for every task on the Project board | Each member for their own work | SC5 cannot be verified without them |
| 6 | Post the third status checkpoint and close the milestones | Student A or Student B | Monitoring and closure |
| 7 | Add a review comment to the merged pull request #15 | Student A | It was merged without a recorded review |

Issue #18 (change request CR-01) stays open if the change is deferred. It is then unresolved work by decision, not an omission.

## 7. Issues found during verification

| # | Finding | Severity | Handling |
|---|---|---|---|
| 1 | Pull request #15 was merged by its author without a review | Medium | Recorded as risk R7; action 7 above |
| 2 | Eleven of twelve deliverables were produced by one member; the Student C role was never filled | High | Recorded as risk R1; stated in the final report |
| 3 | No pull request was reviewed or merged between 25 and 28 Nov, so the first recovery dates were missed | High | Recorded in `docs/schedule.md` section 6 |
| 4 | Actual Hours are empty on the Project board | Medium | Action 5 above |
| 5 | The charter (#13) still describes three members and a 17 to 24 Nov schedule | Low | To be noted in the final report; the charter is the original baseline and is not rewritten |
| 6 | The Roadmap view shows no bars because its date fields are not selected | Low | Board owner to select Start Date and Due Date |

## 8. Statement

Issues are not to be closed in order to raise a milestone percentage. An issue is closed when its pull request has been reviewed and merged and the evidence link is in the issue. At the time of this report that is true for one issue.
