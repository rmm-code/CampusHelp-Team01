# Schedule, Dependencies and Budget – CampusHelp

| Item | Detail |
|---|---|
| Document | Schedule, dependencies and budget (task T04, issue #4) |
| Version | 1.1 – updated 28 Nov 2026 for the two-member team and current status |
| Task owner | Student A – Project Manager |
| Prepared by | Student B (@gagaci), on behalf of the task owner |
| Date | Wed 25 Nov 2026 |
| Related documents | `docs/project-charter.md` (T01), `docs/wbs.md` (T03) |

## 1. Baseline schedule

The baseline below is the original three-member plan. The team now has two active members; the Student C role is vacant and its tasks (T03, T06, T09, T11) are reassigned to Student B. See section 4 for the effect on the budget split.

The baseline is the plan recorded in the GitHub milestones, issues and Project board: 6 working days, Tue 17 Nov to Tue 24 Nov 2026, weekends excluded. Start dates are the Start Date values on the Project board; finish dates are the milestone due dates.

| ID | Task | Owner | Effort | Planned start | Planned finish | Milestone |
|---|---|---|---|---|---|---|
| T01 | Develop project charter | A | 4 h | Tue 17 Nov | Wed 18 Nov | M1 |
| T02 | Gather stakeholder requirements | B | 4 h | Tue 17 Nov | Wed 18 Nov | M1 |
| T03 | Prepare scope and WBS | C | 4 h | Wed 18 Nov | Wed 18 Nov | M1 |
| T04 | Prepare schedule, dependencies and budget | A | 4 h | Thu 19 Nov | Fri 20 Nov | M2 |
| T05 | Design initial wireframes | B | 4 h | Thu 19 Nov | Fri 20 Nov | M2 |
| T06 | Develop risk register and quality plan | C | 4 h | Thu 19 Nov | Fri 20 Nov | M2 |
| T07 | Create student request interface prototype | B | 4 h | Mon 23 Nov | Mon 23 Nov | M3 |
| T08 | Create administrator dashboard prototype | A | 4 h | Mon 23 Nov | Mon 23 Nov | M3 |
| T09 | Prepare and execute prototype test cases | C | 4 h | Mon 23 Nov | Mon 23 Nov | M3 |
| T10 | Evaluate and document change request | A | 3 h | Fri 20 Nov | Tue 24 Nov | M4 |
| T11 | Perform final verification and issue review | C | 3 h | Tue 24 Nov | Tue 24 Nov | M4 |
| T12 | Consolidate final report and closure documents | B | 3 h | Tue 24 Nov | Tue 24 Nov | M4 |
| | **Total** | | **45 h** | | | |

| Milestone | Due | Tasks | Effort |
|---|---|---|---|
| M1 – Project Initiation | Wed 18 Nov 2026 | T01, T02, T03 | 12 h |
| M2 – Project Planning | Fri 20 Nov 2026 | T04, T05, T06 | 12 h |
| M3 – Project Execution | Mon 23 Nov 2026 | T07, T08, T09 | 12 h |
| M4 – Monitoring and Closure | Tue 24 Nov 2026 | T10, T11, T12 | 9 h |

## 2. Task dependencies

| Task | Predecessor | Dependency type |
|---|---|---|
| T02 Requirements | None | – |
| T03 WBS | T01 | Finish-to-Start |
| T04 Schedule | T03 | Finish-to-Start |
| T05 Wireframes | T02 | Finish-to-Start |
| T07 Student interface | T05 | Finish-to-Start |
| T08 Admin interface | T05 | Finish-to-Start |
| T09 Testing | T07 and T08 | Finish-to-Start |
| T11 Final verification | T09 and T10 | Finish-to-Start |
| T12 Final report | T11 | Finish-to-Start |

T01, T06 and T10 have no predecessor in the brief. T06 and T10 can therefore run in parallel with other work.

### Dependency diagram

```mermaid
graph LR
  T01["T01 Charter (A)"] --> T03["T03 WBS (C)"]
  T03 --> T04["T04 Schedule (A)"]
  T02["T02 Requirements (B)"] --> T05["T05 Wireframes (B)"]
  T05 --> T07["T07 Student UI (B)"]
  T05 --> T08["T08 Admin UI (A)"]
  T07 --> T09["T09 Testing (C)"]
  T08 --> T09
  T09 --> T11["T11 Verification (C)"]
  T10["T10 Change request (A)"] --> T11
  T11 --> T12["T12 Final report (B)"]
  T06["T06 Risk and quality (C)"]
```

## 3. Critical path and tasks that could delay the project

The longest chain of dependent tasks is:

**T02 → T05 → T07 / T08 → T09 → T11 → T12** (six steps, 22 h along either branch)

Every task on this chain has zero float in the baseline: a day lost on any of them moves the final report by a day. The chain T01 → T03 → T04 is shorter (12 h) and ends at M2, so it has float against the final deadline.

| Task | Why it could delay the whole project |
|---|---|
| **T05 Wireframes** | Both prototypes (T07 and T08) wait for it. A delay here blocks two members at once and everything after them. |
| **T08 Admin interface** | T09 testing needs both prototypes. The dashboard is owned by a different member than the student screens, so if it is late the dashboard test case cannot be executed and T09, T11 and T12 all slip. |
| **T09 Testing** | It is the only merge point of the two prototype branches and the direct input to final verification. Defects found here also create rework in T07 or T08. |
| **T11 Final verification** | It needs T09 and T10 finished and is planned on the same day as T12, so there is no buffer between verification and the final report. |
| T02 Requirements | It is the first task on the critical path; all design work traces back to it. |

## 4. Budget

Rate: 50,000 UZS per person-hour (simulated planning cost, not an actual payment).

**Total planned budget = 45 h × 50,000 UZS = 2,250,000 UZS**

### By member

| Member | Tasks | Effort | Cost (UZS) |
|---|---|---|---|
| Student A | T01 (4 h), T04 (4 h), T08 (4 h), T10 (3 h) | 15 h | 750,000 |
| Student B | T02 (4 h), T05 (4 h), T07 (4 h), T12 (3 h) | 15 h | 750,000 |
| Student C (vacant) | T03 (4 h), T06 (4 h), T09 (4 h), T11 (3 h) | 15 h | 750,000 |
| **Total** | 12 tasks | **45 h** | **2,250,000** |

After the reassignment of Student C's tasks, the planned split is Student A 15 h (750,000 UZS) and Student B 30 h (1,500,000 UZS). The total is unchanged.

### By milestone (cumulative planned value)

| Milestone | Effort | Cost (UZS) | Cumulative effort | Cumulative cost (UZS) |
|---|---|---|---|---|
| M1 | 12 h | 600,000 | 12 h | 600,000 |
| M2 | 12 h | 600,000 | 24 h | 1,200,000 |
| M3 | 12 h | 600,000 | 36 h | 1,800,000 |
| M4 | 9 h | 450,000 | 45 h | 2,250,000 |

### Cost control limit

Success criterion SC5 in the charter allows actual effort up to +10% of the baseline: 49.5 h, or 2,475,000 UZS, excluding approved change requests. Actual hours are recorded in the Actual Hours field on the Project board.

## 5. Schedule status on Sat 28 Nov 2026

The baseline was not met. Four days after the planned end date, 1 of 12 issues is closed and all four milestones are overdue. Every task now has a deliverable; eleven are waiting for review and merge.

| Task | Baseline finish | State on 28 Nov | Variance (working days) |
|---|---|---|---|
| T01 | 18 Nov | In review (PR #13, approved) | 7 late |
| T02 | 18 Nov | Closed 25 Nov (PR #15) | 5 late |
| T03 | 18 Nov | In review (PR #19) | 7 late |
| T04 | 20 Nov | In review (PR #20) | 5 late |
| T05 | 20 Nov | In review (PR #16) | 5 late |
| T06 | 20 Nov | In review (PR #21) | 5 late |
| T07 | 23 Nov | In review (PR #17) | 4 late |
| T08 | 23 Nov | Submitted 28 Nov, in review | 4 late |
| T09 | 23 Nov | 6 of 6 test cases executed 28 Nov, in review (PR #23) | 4 late |
| T10 | 24 Nov | In review (PR #22); decision not recorded | 3 late |
| T11 | 24 Nov | Verification report submitted 28 Nov, in review | 3 late |
| T12 | 24 Nov | Final report in preparation | 3 late |

Working days are counted Monday to Friday; work done on Sat 28 Nov is counted against Fri 27 Nov.

## 6. Recovery schedule

The first recovery proposal (version 1.0 of this document, 25 Nov) set M1 and M2 for 26 Nov, M3 for 27 Nov and M4 for 28 Nov. It was not approved and those dates were also missed, because no pull request was reviewed or merged between 25 and 28 Nov.

Revised proposal, assuming the submission deadline is Sun 29 Nov 2026 as announced by the lecturer:

| Step | When | Who |
|---|---|---|
| Review and merge the open pull requests for T01, T03 to T11 | Sat 28 Nov to Sun 29 Nov | Student A reviews Student B's work; Student B reviewed T01 |
| Record the decision on change request CR-01 | Sun 29 Nov | Student A |
| Close the issues whose work is merged; close milestones M1 to M4 | Sun 29 Nov | Student A or Student B |
| Final status checkpoint; final report and PDF (T12) | Sun 29 Nov | Student B |

There is no buffer left. The step most likely to fail is the review: Student B cannot approve their own pull requests, so the peer-review requirement depends on Student A.

Status checkpoints: Wed 25 Nov, Sat 28 Nov and Sun 29 Nov, posted in issue #14.
