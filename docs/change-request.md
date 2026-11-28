# Change Request CR-01 – Automatic Email Acknowledgment

| Item | Detail |
|---|---|
| Document | Change request evaluation and decision record (task T10, issue #10) |
| Change request ID | CR-01 |
| Version | 1.2 – 28 Nov 2026: final decision recorded by the Project Manager (Defer) |
| Task owner | Student A – Project Manager |
| Prepared by | Student B (@gagaci), on behalf of the task owner |
| Date raised | Day 6 of the project (introduced by the lecturer as the simulated client) |
| Date evaluated | Wed 25 Nov 2026 |
| Related documents | `docs/project-charter.md` (section 9, change control), `docs/requirements.md`, `docs/schedule.md`, `docs/risk-register.md` |

## 1. Requested change

> The university administration now wants students to receive an automatic email acknowledgment whenever a service request is submitted.

Requested by: University Administration (simulated sponsor), through the lecturer.

## 2. Scope check

**The request is outside the approved scope.**

| Source | What it says |
|---|---|
| Charter, out of scope | "Live SMS or email services" are excluded |
| Charter, constraints | No external service charges; no production server |
| Requirements, section 5 | No requirement is written for notifications to students or staff |
| Requirements, FR-01 | The request form collects Student ID, Full name, Category, Priority and Description. It does not collect an email address |

The need behind the request is already partly met: FR-05 shows an on-screen confirmation with the request ID and a summary immediately after submission.

## 3. Options considered

| Option | Description | Fits the constraints? |
|---|---|---|
| A. Real email | Send an email through a mail service when a request is submitted | No. It needs a server and an email service, both excluded by the charter, and cannot be built in a browser-only prototype |
| B. Simulated acknowledgment | Add an Email field to the form; after submission show "An acknowledgment email would be sent to …" and a preview of the message, labelled as simulated | Yes |
| C. No change | Keep the on-screen confirmation only | Yes |

Option A is not feasible in this project under any schedule. The evaluation below is for option B.

## 4. Effort and cost estimate (option B)

The brief gives a provisional estimate of 3 hours. Breaking the work down gives 3.5 hours, so the provisional figure is revised upward.

| Work item | Affected task | Owner | Effort |
|---|---|---|---|
| Add requirements: email field, email format validation, acknowledgment content; update traceability | T02 | B | 0.5 h |
| Update wireframes S1 and S2 | T05 | B | 0.5 h |
| Update the student prototype: field, validation, simulated acknowledgment preview | T07 | B | 1.0 h |
| Add and execute two test cases (email validation, acknowledgment shown) | T09 | B | 0.5 h |
| Update schedule, budget and Project board; re-review of three Pull Requests | T04 | A | 0.5 h |
| Re-verification and report update | T11, T12 | B | 0.5 h |
| **Total** | | | **3.5 h** |

| | Baseline | With CR-01 | Change |
|---|---|---|---|
| Effort | 45 h | 48.5 h | +3.5 h (+7.8%) |
| Cost at 50,000 UZS per hour | 2,250,000 UZS | 2,425,000 UZS | +175,000 UZS |

The total stays inside the +10% limit of success criterion SC5 (49.5 h), but it uses almost all of that margin, leaving 1 hour for any other overrun.

## 5. Impact analysis

### Affected tasks and milestones

| Item | Impact |
|---|---|
| T02, T05, T07 | Reopened for rework after they were submitted. T02 is already merged, so its requirements baseline changes |
| T09 | Two more test cases; cannot finish until the reworked prototype is merged |
| T11, T12 | Start later, because they follow T09 |
| M1, M2, M3 | Deliverables already submitted for these milestones change again |
| M4 | Closure moves by about half a working day |

### Schedule

All rework sits on the critical path (T02 → T05 → T07 → T09 → T11 → T12). Every milestone is already overdue and the recovery schedule in `docs/schedule.md` has no buffer left. Adding 3.5 hours of critical-path work would move the submission past the extended deadline.

### Risks

| Risk | Effect of approving CR-01 |
|---|---|
| R6 Schedule has no buffer | Increases: more critical-path work in a schedule that is already late |
| R5 Prototype defects found late | Increases: new code after the first test run, with less time to retest |
| R1 Member not contributing | Increases exposure: with two active members, 3 of the 3.5 hours fall on one member |
| New: expectation gap | The sponsor asked for a real email. A simulated message may not be what they expect, so approving option B could still leave the request unsatisfied |

### Benefit

Students would see that an acknowledgment is planned and where it would be sent. The practical benefit over the existing on-screen confirmation (FR-05) is small in a prototype, because no email is sent in either case.

## 6. Recommendation

**Defer.**

- The real feature (option A) is out of scope and cannot be delivered under the charter's constraints, so the request cannot be approved as written.
- The simulated version (option B) is feasible and affordable, but it adds critical-path rework to a project that has missed all four milestones, in return for a small benefit.
- The request is reasonable and should not be lost, so it is not rejected. It is recorded as the first item for a follow-on phase in which a server and an email service are in scope.

Deferring means: no change to the schedule, budget, requirements baseline or issues T01–T12 in this project. The change-request issue stays open with the `change-request` label and is listed as unresolved work in the closure report.

## 7. Decision record

| Field | Entry |
|---|---|
| Recommended decision | Defer |
| Final decision | **Defer** to a follow-on phase, for the reasons in section 6 |
| Decided by | Student A – Project Manager, for the simulated sponsor |
| Decision date | Sat 28 Nov 2026 |
| Baseline revision | None. The schedule, the budget (45 h, 2,250,000 UZS), the requirements baseline and issues T01–T12 stay as they are |
| Communicated to | Team, in the change-request issue; sponsor, through the final report |

CR-01 is not implemented in this project. Issue #18 stays open with the `change-request` label as the first item for a follow-on phase in which a server and an email service are in scope.
