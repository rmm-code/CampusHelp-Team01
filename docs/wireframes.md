# Initial Wireframes – CampusHelp

| Item | Detail |
|---|---|
| Document | Low-fidelity wireframes (task T05, issue #5) |
| Version | 1.0 – submitted for review |
| Prepared by | Student B – Business Analyst & Designer (@gagaci) |
| Date | Wed 25 Nov 2026 |
| Related documents | `docs/requirements.md` (T02) |

## 1. Purpose

These wireframes fix the layout and flow of the four key screens before prototype work starts in T07 (student screens) and T08 (administrator dashboard). They are low-fidelity on purpose: grey boxes and sample text, no colours or branding. Each wireframe carries yellow tags with the requirement IDs it satisfies.

## 2. Screen flow

```
S1 Student request form ──Submit──▶ S2 Submission confirmation ──Track this request──▶ S3 Track request by ID
        ▲                                   │                                                  │
        └──────── Submit another request ───┘◀──────────── Submit a new request ───────────────┘

S4 Administrator dashboard is opened separately by administrators. A status change made on S4 is what the student sees on S3.
```

## 3. Wireframes

### S1 – Student request form

![S1 Student request form](wireframes/s1-request-form.svg)

- Five required fields and a Submit button. Category and priority start with nothing selected.
- A message appears under each field that fails validation. The wireframe shows the Description message as an example.
- Requirements: FR-01, FR-02, FR-03, FR-06, FR-07, FR-08.

### S2 – Submission confirmation

![S2 Submission confirmation](wireframes/s2-confirmation.svg)

- Shown after a valid submission. The request ID is the most prominent element because the student needs it for tracking.
- The summary repeats what was submitted, with the submission time and the initial status Open.
- Requirements: FR-04, FR-05, FR-09, FR-15.

### S3 – Track request by ID

![S3 Track request by ID](wireframes/s3-track-request.svg)

- The student enters a request ID and sees the category, priority, submission date, assignee and current status.
- The three-step line shows where the request is in Open → In Progress → Completed.
- An unknown ID shows a "not found" message in place of the result card.
- Requirements: FR-10, FR-11, FR-17.

### S4 – Administrator dashboard

![S4 Administrator dashboard](wireframes/s4-admin-dashboard.svg)

- Three tiles count the Open, In Progress and Completed requests.
- The table lists every request. The administrator picks an assignee from a list and moves the status forward with one button per row.
- Filters narrow the list by status and by category.
- Requirements: FR-12, FR-13, FR-14, FR-15, FR-16, FR-18, FR-19, FR-20.

## 4. Requirement coverage

| Requirement | S1 | S2 | S3 | S4 |
|---|:-:|:-:|:-:|:-:|
| FR-01 Request form fields | ✔ | | | |
| FR-02 Required fields | ✔ | | | |
| FR-03 Validation messages | ✔ | | | |
| FR-04 Submission date and time | | ✔ | | |
| FR-05 Confirmation with summary | | ✔ | | |
| FR-06 Four categories | ✔ | | | |
| FR-07 Three priorities | ✔ | | | |
| FR-08 Nothing preselected | ✔ | | | |
| FR-09 Unique request ID | | ✔ | | |
| FR-10 Track by ID | | | ✔ | |
| FR-11 Not-found message | | | ✔ | |
| FR-12 List of all requests | | | | ✔ |
| FR-13 Assign to staff | | | | ✔ |
| FR-14 Reassign | | | | ✔ |
| FR-15 New request is Open | | ✔ | | ✔ |
| FR-16 Status transitions | | | | ✔ |
| FR-17 Status visible to student | | | ✔ | |
| FR-18 Dashboard counts | | | | ✔ |
| FR-19 Counts update | | | | ✔ |
| FR-20 Filters | | | | ✔ |

All 20 functional requirements from `docs/requirements.md` appear on at least one wireframe.

## 5. Design decisions

| Decision | Reason |
|---|---|
| One page for the form, with no steps | Five fields fit on one screen; fewer clicks supports NFR-01. |
| Priority as radio buttons, category as a dropdown | Three priorities are quick to scan side by side; four longer category names fit a list better. |
| Request ID shown large on S2 with a Copy button | The ID is the only way to find the request later, because there is no login. |
| Status shown as three steps on S3 | The student sees what has happened and what is left without reading a log. |
| One action button per row on S4 | Status only moves forward (assumption A4), so one button is enough. |
| Prototype note in every footer | NFR-05 requires simulated behaviour to be labelled on screen. |

## 6. Handover to prototype tasks

| Screen | Built in | Owner |
|---|---|---|
| S1, S2, S3 | T07 – `prototype/student-request.html` | Student B |
| S4 | T08 – `prototype/admin-dashboard.html` | Student A |

Both prototype pages must read and write the same browser storage, so that a request submitted on S1 appears on S4 and a status change on S4 appears on S3.
