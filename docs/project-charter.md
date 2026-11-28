# Project Charter – CampusHelp

| Item | Detail |
|---|---|
| Document | Project charter (task T01, issue #1) |
| Version | 1.0 – baseline for review |
| Prepared by | Student A – Project Manager (@rmm-code) |
| Date | Tue 24 Nov 2026 |
| Status | Submitted for team review |

## 1. Project summary

| Charter component | Information |
|---|---|
| **Project title** | CampusHelp – University Student Service Request Portal |
| **Business problem** | Students send requests for IT support, classroom maintenance, library assistance and administrative services by email and on paper forms. There is no single record of a request, so students cannot see its progress, staff duplicate or lose requests, and administrators cannot see the workload. |
| **Project objective** | Plan and demonstrate a centralized request management portal through project documentation, interface wireframes, a clickable prototype and evidence of collaborative work, within 6 working days. |
| **Project sponsor** | University Administration (simulated) |
| **Project manager** | Student A (@rmm-code) |
| **Stakeholders** | Students, IT support staff, maintenance staff, library staff, administrative office staff, university administrators, course lecturer (assessor) |
| **Project duration** | 6 working days: Tue 17 Nov 2026 – Tue 24 Nov 2026 (weekends excluded) |
| **Project budget** | 45 planned person-hours × 50,000 UZS = **2,250,000 UZS** (simulated planning cost, not an actual payment) |
| **In scope** | Request submission, request categories and priority levels, tracking by unique request ID, administrator assignment, status updates and dashboard: as requirements, wireframes/mockups and a clickable prototype |
| **Out of scope** | Real authentication and user accounts, production server and database, live SMS or email services, integration with existing university systems, production deployment |
| **Success criteria** | All four milestones completed and the prototype verified (measurable criteria in section 4) |
| **Constraints** | Three team members, 6 working days, no external service charges, GitHub Free as the only collaboration platform |

## 2. Proposed system features

The project will specify, design and demonstrate these six features:

1. **Request submission:** a student submits a service request through a web form.
2. **Categories and priority levels:** each request has a category (IT Support, Classroom Maintenance, Library Assistance, Administrative Services) and a priority (High, Medium, Low).
3. **Tracking by unique request ID:** each request receives an ID (for example `CH-0007`) that the student uses to check progress.
4. **Administrator assignment:** an administrator assigns each request to a responsible staff member.
5. **Status updates:** a request moves through Open → In Progress → Completed.
6. **Dashboard:** a simple dashboard shows the number of open, ongoing and completed requests.

## 3. Objectives

| # | Objective | Measure |
|---|---|---|
| O1 | Define the requirements for all six features | 6 of 6 features traced to at least one numbered requirement in `docs/requirements.md` |
| O2 | Plan the project with a WBS, schedule, budget, risks and quality plan | All M2 documents merged by Fri 20 Nov 2026 |
| O3 | Demonstrate the solution with a clickable prototype | Student request screen and admin dashboard merged by Mon 23 Nov 2026 |
| O4 | Verify the prototype against the requirements | At least 6 test cases executed and recorded |
| O5 | Manage the project transparently on GitHub | 12 mandatory issues tracked on the Project board from Todo to Done |

## 4. Measurable success criteria

The project is successful when all of the following are true at closure on Tue 24 Nov 2026:

| # | Criterion | Target | Verified by |
|---|---|---|---|
| SC1 | Milestones completed on time | 4 of 4 milestones reach 100% by their due dates, and no issue is closed without evidence | GitHub milestones page, verification report (T11) |
| SC2 | Feature coverage | 6 of 6 proposed features appear in the requirements **and** in at least one wireframe or prototype screen | Traceability table in `docs/requirements.md` |
| SC3 | Prototype quality | At least 6 test cases executed; every High-priority test case passes, or its defect is logged and explained | `docs/test-cases.md` (T09) |
| SC4 | Team collaboration | Each member authors at least 1 merged Pull Request, reviews at least 1 Pull Request from another member, owns at least 4 tasks and posts at least 3 progress updates | Pull request history, issue comments |
| SC5 | Effort and cost control | Actual effort stays within +10% of the 45-hour baseline (at most 49.5 h, at most 2,475,000 UZS), excluding approved change requests | Actual Hours field on the Project board |
| SC6 | Monitoring | 3 status checkpoints (Wed 18, Fri 20 and Mon 23 Nov) recorded with planned vs. actual progress | Status checkpoint posts on GitHub |

## 5. Milestones

| Milestone | Due date | Deliverables |
|---|---|---|
| M1 – Project Initiation | Wed 18 Nov 2026 (Day 2) | Project charter, requirements, stakeholders, initial WBS |
| M2 – Project Planning | Fri 20 Nov 2026 (Day 4) | Schedule, resource estimates, risk register, mockups, quality plan |
| M3 – Project Execution | Mon 23 Nov 2026 (Day 5) | Student request screen, admin dashboard, prototype demonstration, test cases |
| M4 – Monitoring and Closure | Tue 24 Nov 2026 (Day 6) | Change request, verification report, final progress status, consolidated submission |

## 6. Team, roles and effort

| Member | Role | Tasks | Planned effort | Planned cost (UZS) |
|---|---|---|---|---|
| Student A (@rmm-code) | Project Manager | T01, T04, T08, T10 | 15 h | 750,000 |
| Student B | Business Analyst & Designer | T02, T05, T07, T12 | 15 h | 750,000 |
| Student C | Quality & Risk Coordinator | T03, T06, T09, T11 | 15 h | 750,000 |
| **Total** | | 12 tasks | **45 h** | **2,250,000** |

## 7. Assumptions

- All three members can work about 2.5 hours per working day on average (45 h ÷ 3 members ÷ 6 days), with more on the execution day (Mon 23 Nov).
- Every member has a GitHub account and can access the private repository from Day 1.
- The sponsor role is simulated; the lecturer acts as the client for change requests.
- A clickable prototype with simulated data is enough to demonstrate the features; no real back end is needed.

## 8. High-level risks

| Risk | Initial response |
|---|---|
| A team member is absent or unavailable | Reassign critical tasks; the PM keeps the board current so work can be handed over |
| Design work is delayed and blocks the prototype | Prioritize the core screens (request form and dashboard) |
| GitHub access problems for collaborators | Invite and verify access on Day 1 |
| Requirements change during the project | Apply formal change control (section 9) |
| Prototype defects found late | Test before the M3 deadline, leaving buffer before closure |

The full risk register is maintained by Student C in `docs/risk-register.md` (T06).

## 9. Change control

Any request that changes scope, schedule or cost is handled formally:

1. The request is recorded as a GitHub issue with the `change-request` label.
2. The project manager analyses its impact on scope, effort, cost, schedule and risks.
3. The team recommends **Approve**, **Reject** or **Defer**, with a justification.
4. The decision is recorded in a change request document. If the request is approved, the schedule, budget and affected issues are updated.

No change is implemented before a decision is recorded.

## 10. Approval

| Role | Name | Decision | Date |
|---|---|---|---|
| Project Manager | Student A | Prepared | 24 Nov 2026 |
| Team review | Student B / Student C | _Approval recorded in the Pull Request review_ | |
| Sponsor (simulated) | University Administration | _Simulated_ | |
