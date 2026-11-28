# Risk Register and Quality Plan – CampusHelp

| Item | Detail |
|---|---|
| Document | Risk register and quality plan (task T06, issue #6) |
| Version | 1.1 – updated 28 Nov 2026 for the two-member team |
| Task owner | Student B (@gagaci); reassigned from the vacant Student C role |
| Date | Wed 25 Nov 2026 |
| Related documents | `docs/project-charter.md` (T01), `docs/schedule.md` (T04) |

## Team change

The team has two active members: Student A (@rmm-code) and Student B (@gagaci). The Student C role (Quality & Risk Coordinator) is vacant, so its four tasks (T03, T06, T09, T11) are reassigned to Student B. Planned effort is therefore 15 h for Student A and 30 h for Student B; the total of 45 h and 2,250,000 UZS does not change.

## Part 1 – Risk register

### 1.1 Scoring

Probability and impact are rated Low (1), Medium (2) or High (3). Score = probability × impact.

| Score | Level | Response |
|---|---|---|
| 6–9 | High | Mitigate now; review at every status checkpoint |
| 3–4 | Medium | Mitigation planned; owner monitors |
| 1–2 | Low | Accept and watch |

### 1.2 Register

| ID | Risk | Cause | Effect on the project | Prob. | Impact | Score | Owner | Mitigation | Contingency if it happens | Status on 28 Nov |
|---|---|---|---|---|---|---|---|---|---|---|
| R1 | A member is absent or does not contribute | Illness, other coursework, low engagement | That member's four tasks stall; dependent tasks are blocked | High (3) | High (3) | 9 | A | Board kept current so work can be handed over; progress updates in issues; PM checks activity at each checkpoint | Reassign the critical-path tasks first (T08, T09, T11); record the reassignment in the issue | **Occurred.** The Student C role stayed vacant and its four tasks were reassigned to Student B. Student A's tasks T04, T08 and T10 had no activity by the planned end date and were prepared by Student B on Student A's behalf |
| R2 | Design work is delayed | Wireframes depend on requirements; one member owns both | Both prototypes start late; testing and closure slip | High (3) | Medium (2) | 6 | B | Prioritise the core screens (request form, dashboard); start wireframes as soon as requirements are drafted | Build the prototype from the requirements and reconcile with wireframes in review | **Occurred**, then recovered: T05 and T07 were submitted on 25 Nov |
| R3 | GitHub access problems | Invitation not accepted; private board not shared | A member cannot commit, review or see the board | Medium (2) | Medium (2) | 4 | A | Invite all members and verify access on Day 1, including the Project board | PM adds the member again; work is shared as files until access is fixed | **Occurred** for the Project board on 25 Nov; resolved the same day |
| R4 | Requirements change during the project | Client request (for example the email acknowledgment on Day 6) | Extra effort and cost; rework of wireframes, prototype and tests | Medium (2) | High (3) | 6 | A | Formal change control (charter section 9); requirements are baselined when merged | Evaluate impact; approve, reject or defer; update schedule and issues only if approved | Open: CR-01 evaluated in T10 with a recommendation to defer; decision not yet recorded |
| R5 | Prototype defects are found late | Testing planned on the same day as the prototypes | Failed test cases with no time to fix before closure | Medium (2) | High (3) | 6 | B | Test each prototype as soon as its Pull Request is open, before M3; author self-checks before review | Log the defect as an issue; fix High-priority defects; document the rest as unresolved work | Closed 28 Nov: both prototypes tested, 6 of 6 test cases passed, no defects |
| R6 | Schedule has no buffer | Six working days for 45 h; closure tasks all on the last day | Any slip on the critical path misses the deadline | High (3) | High (3) | 9 | A | Run T06 and T10 in parallel; checkpoint after each milestone; ask for an extension early if a milestone is missed | Re-baseline with the lecturer's agreement; cut scope to the mandatory deliverables | **Occurred.** All four milestones were missed, and the first recovery dates (26 to 28 Nov) were missed as well; see `docs/schedule.md` |
| R7 | Work is merged without peer review | Time pressure; members can merge their own Pull Requests | Assignment requirement not met; errors go unnoticed | Medium (2) | Medium (2) | 4 | A, B | Quality plan rule: no merge without an approving review from the other member | Add a post-merge review and record it in the Pull Request; note it in lessons learned | **Occurred** once (PR #15) |
| R8 | The two prototype pages do not work together | Different authors; shared browser storage format | A request submitted by a student does not appear on the dashboard; test cases fail | Medium (2) | High (3) | 6 | A, B | Storage key and data format documented in PR #17 and in the file header | Fix in T08 before testing; add an integration test case | Closed 28 Nov: verified by test case TC-06 |

### 1.3 Risk matrix

| | Impact Low | Impact Medium | Impact High |
|---|---|---|---|
| **Probability High** | | R2 | R1, R6 |
| **Probability Medium** | | R3, R7 | R4, R5, R8 |
| **Probability Low** | | | |

### 1.4 Most serious risk

**R1, a member is absent or does not contribute, is the most serious risk.**

- It has the highest score (9) together with R6, and it is a main cause of R6: the schedule had no buffer, so missing contributions turned directly into missed milestones.
- The plan assumed three members, each owning four of the twelve tasks. One role stayed vacant, which removed a third of the planned capacity, and two of its tasks (T09, T11) are on the critical path, as is Student A's T08.
- It also affects marks that cannot be recovered by others: the assignment requires each member to own tasks, author a Pull Request, review another member's work and post progress updates. Work done by someone else keeps the project moving but does not meet those individual requirements.
- It has already occurred, which makes it an issue to manage and no longer only a risk.

It has a second effect in a two-member team: peer review depends on a single person. If the other member is not available, work cannot be reviewed at all, which is how R7 occurred.

Response: reassignments are recorded openly in the issues and in the documents, the other member is asked to review that work, and remaining tasks on the critical path are checked at every status checkpoint.

## Part 2 – Quality plan

### 2.1 Quality objectives

| # | Objective | Measure | Checked by |
|---|---|---|---|
| Q1 | Every deliverable meets its issue's acceptance criteria | All checkboxes in the issue are ticked before it is closed | Reviewer of the Pull Request |
| Q2 | All six features are specified, designed and demonstrated | Traceability table in `docs/requirements.md`; coverage table in `docs/wireframes.md` | Student B in T11 |
| Q3 | The prototype behaves as specified | At least six test cases executed; every High-priority case passes or has a logged defect | Student B in T09; Student A repeats the run |
| Q4 | Evidence is verifiable | Every closed issue links to a merged Pull Request or document | Project Manager at closure |
| Q5 | Simulated behaviour is not presented as real | Each prototype screen labels what is simulated | Reviewer of T07 and T08 |

### 2.2 Quality standards

- **Documents:** Markdown in `docs/`, with a header table (document, version, owner, date), numbered sections, and IDs for requirements (FR-xx), risks (Rx), test cases (TC-xx) and change requests (CR-xx).
- **Issues:** the mandatory format from the brief: objective, description, deliverable, acceptance criteria, dependency, estimated effort, completion evidence.
- **Prototype:** plain HTML, CSS and JavaScript in `prototype/`; runs in a current browser with no installation; visible labels on every field; usable at 375 px width.
- **Commits and Pull Requests:** a meaningful commit message naming the task; the Pull Request describes what changed and references its issue.

### 2.3 Quality assurance activities

| Activity | When | Who | Record |
|---|---|---|---|
| Author self-check against the issue's acceptance criteria | Before opening a Pull Request | Author | Checklist in the Pull Request description |
| Peer review | Every Pull Request, before merge | The other member | Approving review on GitHub |
| Prototype testing | When each prototype Pull Request is open | Student B; repeated by Student A | `docs/test-cases.md` |
| Status checkpoint | Three times during the project | Project Manager | Comment in issue #14 |
| Final verification | Before closure | Student B | `docs/verification-report.md` (T11) |

### 2.4 Quality control rules

1. No Pull Request is merged without an approving review from the other member.
2. An issue is closed only when its deliverable is merged and the evidence link is added. Issues are not closed to raise a milestone percentage.
3. A failed test case creates a GitHub issue with the `testing` label, linked to the task that produced the defect.
4. A change to merged requirements goes through change control and is not edited in place.
5. Work that is incomplete at closure is listed as unresolved work in the closure report.

### 2.5 Defect handling

| Severity | Definition | Action |
|---|---|---|
| High | A required feature does not work or a High-priority test case fails | Fix before closure; retest |
| Medium | The feature works but differs from the requirement or wireframe | Fix if time allows; otherwise document as unresolved |
| Low | Cosmetic or wording issue | Document; no fix required |
