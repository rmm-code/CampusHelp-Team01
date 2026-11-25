# Prototype Test Cases and Results – CampusHelp

| Item | Detail |
|---|---|
| Document | Test cases and execution results (task T09, issue #9) |
| Version | 1.0 – first execution; one test case blocked |
| Task owner | Student C – Quality & Risk Coordinator |
| Prepared and executed by | Student B (@gagaci), on behalf of the task owner |
| Execution date | Wed 25 Nov 2026 |
| Related documents | `docs/requirements.md` (T02), `docs/wireframes.md` (T05), `docs/risk-register.md` (quality plan) |

## 1. What was tested

| Item | Detail |
|---|---|
| Test object | `prototype/student-request.html` from branch `student-b-prototype` (Pull Request #17) |
| Not available | `prototype/admin-dashboard.html` (T08) does not exist yet, so TC-06 could not be executed |
| Environment | Chromium 158, desktop window 1280 × 900; file opened locally; browser storage empty at the start of each test |
| Method | The steps below were run with a browser automation script (Playwright) and the results read from the page and from browser storage |

**Simulated functionality.** The prototype has no server, no login and sends no email. Requests are stored in the browser's local storage under the key `campushelp.requests`. A status change by an administrator cannot be made through a screen until T08 is delivered; in TC-05 it was simulated by editing the stored request directly.

**Independence.** The tests were run by the author of the prototype. The quality plan assigns testing to Student C, who should repeat the run before final verification (T11).

## 2. Summary

| Result | Count | Test cases |
|---|---|---|
| Pass | 5 | TC-01, TC-02, TC-03, TC-04, TC-05 |
| Fail | 0 | – |
| Blocked | 1 | TC-06 |
| **Total** | **6** | |

No defects were found in the student screens. Success criterion SC3 (every High-priority test case passes or has a logged defect) is not yet met, because TC-06 is High priority and blocked.

## 3. Test cases

### TC-01 – Required fields in the request form

| | |
|---|---|
| Priority | High |
| Requirements | FR-01, FR-02, FR-03 |
| Precondition | Request form open; all fields empty |

| Step | Action | Expected result | Actual result |
|---|---|---|---|
| 1 | Click **Submit request** with every field empty | Five messages appear, one under each field; no confirmation; nothing is saved | Five messages shown: "Please enter your student ID.", "Please enter your full name.", "Please select a request category.", "Please select a priority.", "Please describe your request." Confirmation not shown; 0 requests stored |
| 2 | Fill Student ID, Full name, Category and Priority; leave Description empty; submit | Only the Description message remains; nothing is saved | Only "Please describe your request." shown; 0 requests stored |
| 3 | Type only spaces in Description; submit | Treated as empty; nothing is saved | 0 requests stored |

**Status: Pass**

### TC-02 – Request category selection

| | |
|---|---|
| Priority | High |
| Requirements | FR-06, FR-08 |
| Precondition | Request form open |

| Step | Action | Expected result | Actual result |
|---|---|---|---|
| 1 | Open the Request category list | Exactly four categories: IT Support, Classroom Maintenance, Library Assistance, Administrative Services; none preselected | Placeholder "Select a category" with an empty value, followed by the four categories |
| 2 | Select **Library Assistance**, complete the other fields and submit | The confirmation and the stored request show Library Assistance | Confirmation shows "Category: Library Assistance"; stored request has `category: "Library Assistance"` |

**Status: Pass**

### TC-03 – Request priority selection

| | |
|---|---|
| Priority | High |
| Requirements | FR-07, FR-08 |
| Precondition | Request form open |

| Step | Action | Expected result | Actual result |
|---|---|---|---|
| 1 | Look at the Priority options | Exactly three: High, Medium, Low; none preselected | Three options; none selected (confirmed by the "Please select a priority." message in TC-01) |
| 2 | Select **Low**, then select **Medium** | Only one priority is selected at a time | After Low: only Low selected. After Medium: only Medium selected |
| 3 | Submit the completed form | The confirmation and the stored request show Medium | Confirmation shows "Priority: Medium"; stored request has `priority: "Medium"` |

**Status: Pass**

### TC-04 – Confirmation after submission

| | |
|---|---|
| Priority | High |
| Requirements | FR-04, FR-05, FR-09, FR-15 |
| Precondition | Empty browser storage |

| Step | Action | Expected result | Actual result |
|---|---|---|---|
| 1 | Submit a valid request (U2110046, Test Student, Library Assistance, Medium, "Cannot find a reserved book") | Confirmation screen with a request ID in the format CH-0000 | "Request submitted" shown with ID **CH-0001** |
| 2 | Read the summary | Shows all submitted values, the submission date and time, and status Open | Student ID U2110046; Full name Test Student; Category Library Assistance; Priority Medium; Description as entered; Submitted 25 Nov 2026, 16:48; Status Open |
| 3 | Click **Submit another request** and submit a second valid request | A different, next ID | **CH-0002** |

**Status: Pass**

### TC-05 – Request status visibility

| | |
|---|---|
| Priority | High |
| Requirements | FR-10, FR-11, FR-17 |
| Precondition | Requests CH-0001 and CH-0002 exist (from TC-04) |

| Step | Action | Expected result | Actual result |
|---|---|---|---|
| 1 | Open **Track my request**, enter CH-0001, click **Track** | Category, priority, submission date, assignee and status are shown | CH-0001; Status: Open; Library Assistance; Medium; 25 Nov 2026, 16:48; Assigned to: Not assigned yet |
| 2 | Enter the ID in lower case (ch-0002) | The request is still found | CH-0002 shown |
| 3 | Enter CH-0099 | A not-found message | "No request found with ID CH-0099. Check the ID and try again." |
| 4 | Click **Track** with the field empty | A prompt to enter an ID | "Please enter a request ID, for example CH-0001." |
| 5 | *Simulated:* change CH-0001 in browser storage to status Completed, assignee N. Saidova; track CH-0001 again | The new status and assignee are shown | Status: Completed; Assigned to: N. Saidova; all three progress steps marked done |
| 6 | Reload the page and track CH-0002 | The request is still there | CH-0002 shown with status Open |

**Status: Pass.** Step 5 used a simulated status change. It must be repeated through the administrator dashboard when T08 is delivered.

### TC-06 – Administrator dashboard information

| | |
|---|---|
| Priority | High |
| Requirements | FR-12, FR-13, FR-16, FR-18, FR-19 |
| Precondition | `prototype/admin-dashboard.html` available; at least three requests submitted from the student screen |

| Step | Action | Expected result | Actual result |
|---|---|---|---|
| 1 | Open the dashboard | A list of all requests with ID, student, category, priority, status and assignee; counts of Open, In Progress and Completed that match the list | Not executed |
| 2 | Assign an Open request to a staff member | The assignee is shown in the list | Not executed |
| 3 | Move the request to In Progress, then to Completed | The status changes and the three counts update each time | Not executed |
| 4 | Track the same request on the student screen | The student sees the new status and assignee | Not executed |

**Status: Blocked.** The administrator dashboard prototype (T08, issue #8) has not been delivered.

## 4. Requirement coverage

| Requirement | Test case | Result |
|---|---|---|
| FR-01, FR-02, FR-03 | TC-01 | Pass |
| FR-04, FR-05, FR-09 | TC-04 | Pass |
| FR-06, FR-07, FR-08 | TC-02, TC-03 | Pass |
| FR-10, FR-11 | TC-05 | Pass |
| FR-15 | TC-04 | Pass |
| FR-17 | TC-05 | Pass with a simulated status change |
| FR-12, FR-13, FR-16, FR-18, FR-19 | TC-06 | Blocked |
| FR-14, FR-20 (could have) | None | Not tested |

## 5. Defects

None logged.

## 6. Open actions

1. Execute TC-06 and repeat TC-05 step 5 when T08 is merged.
2. Student C to repeat the full run independently before T11.
