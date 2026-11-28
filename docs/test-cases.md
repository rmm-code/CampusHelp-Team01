# Prototype Test Cases and Results – CampusHelp

| Item | Detail |
|---|---|
| Document | Test cases and execution results (task T09, issue #9) |
| Version | 1.1 – all six test cases executed |
| Task owner | Student B (@gagaci); reassigned from the vacant Student C role |
| Prepared and executed by | Student B (@gagaci) |
| Execution dates | TC-01 to TC-05: Wed 25 Nov 2026. TC-06: Sat 28 Nov 2026 |
| Related documents | `docs/requirements.md` (T02), `docs/wireframes.md` (T05), `docs/risk-register.md` (quality plan) |

## 1. What was tested

| Item | Detail |
|---|---|
| Test objects | `prototype/student-request.html` (Pull Request #17) and `prototype/admin-dashboard.html` (T08) |
| Environment | Chromium 158, desktop window 1280 × 900; files opened locally from one folder; browser storage empty at the start of each test |
| Method | The steps below were run with a browser automation script (Playwright) and the results read from the page and from browser storage |

**Simulated functionality.** The prototype has no server, no login and sends no email. Requests are stored in the browser's local storage under the key `campushelp.requests`. The staff list on the dashboard is fixed sample data. In TC-05 step 5, run before the dashboard existed, the status change was simulated by editing the stored request directly; TC-06 step 5 repeats that check through the dashboard.

**Independence.** The tests were run by the author of both prototype pages, because the tester role (Student C) is vacant. This is a limitation: Student A should repeat the run when reviewing this document.

## 2. Summary

| Result | Count | Test cases |
|---|---|---|
| Pass | 6 | TC-01, TC-02, TC-03, TC-04, TC-05, TC-06 |
| Fail | 0 | – |
| Blocked | 0 | – |
| **Total** | **6** | |

No defects were found. Success criterion SC3 (at least six test cases executed; every High-priority test case passes or has a logged defect) is met, subject to the independence limitation in section 1.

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

**Status: Pass.** Step 5 used a simulated status change; the same check was repeated through the dashboard in TC-06 step 5.

### TC-06 – Administrator dashboard information

| | |
|---|---|
| Priority | High |
| Requirements | FR-12, FR-13, FR-14, FR-16, FR-17, FR-18, FR-19, FR-20 |
| Precondition | Empty browser storage. Three requests submitted on the student screen: CH-0001 (IT Support, High), CH-0002 (Library Assistance, Low), CH-0003 (Classroom Maintenance, Medium). Dashboard opened in a second tab of the same browser |

| Step | Action | Expected result | Actual result |
|---|---|---|---|
| 1 | Open the dashboard | All three requests listed with ID, student, category, priority, status and assignee; counts match the list | Three rows with ID, student name and ID, category, priority, description, submission time, status Open and no assignee. Counts: Open 3, In Progress 0, Completed 0 |
| 2 | Try to start CH-0001 before assigning it | Not possible | Start button disabled |
| 3 | Assign CH-0001 to Bobur Aliyev | Assignee shown; staff offered belong to the request's category | List offered Bobur Aliyev and Dilnoza Yusupova (IT Support); Bobur Aliyev shown as assignee; Start enabled |
| 4 | Click **Start** on CH-0001; then change the assignee to Dilnoza Yusupova | Status In Progress; counts update; reassignment allowed | Status In Progress. Counts: 2 / 1 / 0. Assignee changed to Dilnoza Yusupova |
| 5 | On the student screen, track CH-0001 | Student sees the new status and assignee | Status: In Progress; Assigned to: Dilnoza Yusupova |
| 6 | Click **Complete** on CH-0001 | Status Completed; counts update; no further action or reassignment | Status Completed. Counts: 2 / 0 / 1. Assignee shown as text, no list; Action shows "–". The student tracking view changed to Completed without a reload |
| 7 | Submit a fourth request on the student screen | It appears on the dashboard and the Open count rises | Four rows; counts 3 / 0 / 1, without reloading the dashboard |
| 8 | Filter by status Open; then also by category Library Assistance; then status Completed with Library Assistance | List narrows; counts stay for all requests; a message when nothing matches | "Showing 3 of 4 requests" (CH-0004, CH-0003, CH-0002); then "Showing 1 of 4 requests" (CH-0002); then "No requests match the selected filters." Counts unchanged at 3 / 0 / 1 |

**Status: Pass**

Observation, not a defect: the dashboard requires an assignee before a request can be started. The requirements do not state this rule; it follows the wireframe note for S4 and is recorded here so it can be added to the requirements if the project continues.

## 4. Requirement coverage

| Requirement | Test case | Result |
|---|---|---|
| FR-01, FR-02, FR-03 | TC-01 | Pass |
| FR-04, FR-05, FR-09 | TC-04 | Pass |
| FR-06, FR-07, FR-08 | TC-02, TC-03 | Pass |
| FR-10, FR-11 | TC-05 | Pass |
| FR-15 | TC-04 | Pass |
| FR-17 | TC-05, TC-06 | Pass |
| FR-12, FR-13, FR-14, FR-16, FR-18, FR-19, FR-20 | TC-06 | Pass |

## 5. Defects

None logged.

## 6. Open actions

1. Student A to repeat the run independently when reviewing this document.
