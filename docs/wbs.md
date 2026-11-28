# Scope and Work Breakdown Structure – CampusHelp

| Item | Detail |
|---|---|
| Document | Scope statement and WBS (task T03, issue #3) |
| Version | 1.1 – updated 28 Nov 2026 for the two-member team |
| Task owner | Student B (@gagaci); reassigned from the vacant Student C role |
| Date | Wed 25 Nov 2026 |
| Related documents | `docs/project-charter.md` (T01), `docs/requirements.md` (T02) |

## Team change

The team has two active members: Student A (@rmm-code) and Student B (@gagaci). The Student C role (Quality & Risk Coordinator) is vacant, so its four tasks (T03, T06, T09, T11) are reassigned to Student B. Planned effort is therefore 15 h for Student A and 30 h for Student B; the total of 45 h and 2,250,000 UZS does not change.

## 1. Scope statement

**In scope.** Planning and demonstrating the CampusHelp portal: requirements, wireframes and a clickable prototype for request submission, categories and priority levels, tracking by request ID, administrator assignment, status updates and a dashboard; plus the project management documents and GitHub evidence listed in the WBS below.

**Out of scope.** Real authentication and user accounts, a production server and database, live SMS or email services, integration with existing university systems, and production deployment.

**Acceptance.** A work package is complete when its deliverable is merged into `main` through a reviewed Pull Request and its GitHub issue is closed with a link to the evidence.

## 2. WBS diagram

The structure follows the WBS given in the assignment brief.

```mermaid
graph TD
  P["1.0 CampusHelp Project"]
  P --> I["1.1 Initiation"]
  P --> PL["1.2 Planning"]
  P --> E["1.3 Execution"]
  P --> C["1.4 Closure"]
  I --> I1["1.1.1 Project charter"]
  I --> I2["1.1.2 Requirements"]
  I --> I3["1.1.3 WBS"]
  PL --> P1["1.2.1 Schedule"]
  PL --> P2["1.2.2 Wireframes"]
  PL --> P3["1.2.3 Risk and quality plan"]
  E --> E1["1.3.1 Student interface"]
  E --> E2["1.3.2 Admin interface"]
  E --> E3["1.3.3 Testing"]
  C --> C1["1.4.1 Change control"]
  C --> C2["1.4.2 Final verification"]
  C --> C3["1.4.3 Project closure"]
```

Outline form:

```
1.0 CampusHelp Project
├── 1.1 Initiation
│   ├── 1.1.1 Project charter
│   ├── 1.1.2 Requirements
│   └── 1.1.3 WBS
├── 1.2 Planning
│   ├── 1.2.1 Schedule
│   ├── 1.2.2 Wireframes
│   └── 1.2.3 Risk and quality plan
├── 1.3 Execution
│   ├── 1.3.1 Student interface
│   ├── 1.3.2 Admin interface
│   └── 1.3.3 Testing
└── 1.4 Closure
    ├── 1.4.1 Change control
    ├── 1.4.2 Final verification
    └── 1.4.3 Project closure
```

## 3. WBS dictionary

Each work package maps to exactly one of the twelve mandatory tasks, so effort and cost roll up without gaps or overlaps. Cost uses 50,000 UZS per person-hour.

| WBS | Work package | Task / issue | Owner | Deliverable | Effort | Cost (UZS) |
|---|---|---|---|---|---|---|
| 1.1.1 | Project charter | T01 / #1 | A | `docs/project-charter.md`: problem, objective, scope, constraints, success criteria | 4 h | 200,000 |
| 1.1.2 | Requirements | T02 / #2 | B | `docs/requirements.md`: stakeholder register, functional and non-functional requirements, traceability | 4 h | 200,000 |
| 1.1.3 | WBS | T03 / #3 | B (was C) | `docs/wbs.md`: scope statement, WBS diagram and this dictionary | 4 h | 200,000 |
| 1.2.1 | Schedule | T04 / #4 | A | `docs/schedule.md`: task schedule, dependencies, critical tasks, budget | 4 h | 200,000 |
| 1.2.2 | Wireframes | T05 / #5 | B | `docs/wireframes.md` and four SVG wireframes | 4 h | 200,000 |
| 1.2.3 | Risk and quality plan | T06 / #6 | B (was C) | `docs/risk-register.md`: risk register and quality plan | 4 h | 200,000 |
| 1.3.1 | Student interface | T07 / #7 | B | `prototype/student-request.html`: request form, confirmation, tracking | 4 h | 200,000 |
| 1.3.2 | Admin interface | T08 / #8 | A | `prototype/admin-dashboard.html`: request list, assignment, status changes, counts | 4 h | 200,000 |
| 1.3.3 | Testing | T09 / #9 | B (was C) | `docs/test-cases.md`: at least six test cases with results | 4 h | 200,000 |
| 1.4.1 | Change control | T10 / #10 | A | `docs/change-request.md` and a change-request issue with the decision | 3 h | 150,000 |
| 1.4.2 | Final verification | T11 / #11 | B (was C) | `docs/verification-report.md`: every issue checked for evidence, merged work, reviewed milestones | 3 h | 150,000 |
| 1.4.3 | Project closure | T12 / #12 | B | `docs/final-report.md` and `CampusHelp_Team01_FinalReport.pdf` | 3 h | 150,000 |

## 4. Roll-up by phase

| WBS | Phase | Milestone | Work packages | Effort | Cost (UZS) |
|---|---|---|---|---|---|
| 1.1 | Initiation | M1 | 3 | 12 h | 600,000 |
| 1.2 | Planning | M2 | 3 | 12 h | 600,000 |
| 1.3 | Execution | M3 | 3 | 12 h | 600,000 |
| 1.4 | Closure | M4 | 3 | 9 h | 450,000 |
| **1.0** | **CampusHelp Project** | | **12** | **45 h** | **2,250,000** |

## 5. Work not in the WBS

Project monitoring (the status checkpoints in issue #14), peer reviews and progress updates are ongoing management activities. They are carried out inside the effort of the work packages above and are not separate work packages.
