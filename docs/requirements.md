# Requirements Specification – CampusHelp

| Item | Detail |
|---|---|
| Document | Stakeholder analysis and requirements (task T02, issue #2) |
| Version | 1.0 – submitted for review |
| Prepared by | Student B – Business Analyst & Designer (@gagaci) |
| Date | Wed 25 Nov 2026 |
| Status | Submitted for team review |
| Related documents | `docs/project-charter.md` (T01) |

## 1. Purpose and scope

This document records who has a stake in CampusHelp and what the portal must do for them. It is the input for the wireframes (T05), the student request prototype (T07), the administrator dashboard prototype (T08) and the test cases (T09).

The requirements cover the six features named in the project charter:

| ID | Feature |
|---|---|
| F1 | Student request submission |
| F2 | Request categories and priority levels |
| F3 | Request tracking using a unique request ID |
| F4 | Administrator request assignment |
| F5 | Request status updates |
| F6 | Dashboard showing open, ongoing and completed requests |

**How the requirements were gathered.** The sponsor and the end users are simulated in this academic project, so no interviews or surveys were held. The requirements are derived from the assignment scenario, the project charter and the team's own experience as students who send such requests by email and paper form today. This is recorded as assumption A1 in section 6.

## 2. Stakeholder register

Influence and interest are rated High (H), Medium (M) or Low (L).

| ID | Stakeholder | Role in the project | Interest | Influence | What they need from CampusHelp | Engagement approach |
|---|---|---|---|---|---|---|
| SH1 | Students | Primary users; submit and track requests | H | M | A short form, a reference number they can keep, and a way to see progress without sending follow-up emails | Keep informed; needs represented by the team |
| SH2 | IT support staff | Resolve IT requests assigned to them | H | M | Clear description, category and priority of each request; no duplicate or lost requests | Consult through the admin dashboard design |
| SH3 | Maintenance staff | Resolve classroom maintenance requests | H | M | Location and problem description; visibility of what is assigned to them | Consult through the admin dashboard design |
| SH4 | Library staff | Resolve library assistance requests | M | L | Requests routed to the library rather than to a general inbox | Keep informed |
| SH5 | Administrative office staff | Resolve administrative service requests | M | L | Requests routed to the correct office with the student's details | Keep informed |
| SH6 | University administrators | Assign requests, change status, monitor workload | H | H | One list of all requests, the ability to assign and update them, and counts by status | Manage closely; main users of the dashboard |
| SH7 | University Administration (sponsor, simulated) | Approves scope and change requests | M | H | Evidence that the portal solves the tracking problem within the agreed scope and budget | Manage closely through the charter and change control |
| SH8 | Course lecturer (assessor) | Acts as client; assesses the project | M | H | Complete, verifiable evidence on GitHub | Keep satisfied; follow the assignment brief |

**Key stakeholders.** SH6 and SH7 have high influence and are managed closely. SH1 has the highest interest, because students carry the cost of the current untracked process.

## 3. Functional requirements

Priority uses MoSCoW: **M** = must have, **S** = should have, **C** = could have.

### F1 – Student request submission

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-01 | The system shall provide a request form with the fields Student ID, Full name, Request category, Priority and Description, and a Submit button. | M | SH1 |
| FR-02 | The system shall treat all five fields as required and shall not accept a request while any of them is empty. | M | SH1, SH6 |
| FR-03 | The system shall show a message next to each field that fails validation, stating what is missing. | M | SH1 |
| FR-04 | The system shall record the date and time of submission with each request. | S | SH6 |
| FR-05 | After a successful submission the system shall show a confirmation that includes the request ID and a summary of the submitted details. | M | SH1 |

### F2 – Request categories and priority levels

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-06 | The system shall offer exactly four categories to choose from: IT Support, Classroom Maintenance, Library Assistance and Administrative Services. | M | SH2–SH5 |
| FR-07 | The system shall offer exactly three priority levels to choose from: High, Medium and Low. | M | SH6 |
| FR-08 | The system shall require the student to select one category and one priority; neither shall be preselected. | S | SH6 |

### F3 – Request tracking using a unique request ID

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-09 | The system shall assign each submitted request a unique ID in the format `CH-` followed by a four-digit sequence number (for example `CH-0007`). | M | SH1, SH6 |
| FR-10 | The system shall let a student enter a request ID and see that request's category, priority, submission date, current status and assigned staff member. | M | SH1 |
| FR-11 | The system shall show a "request not found" message when the entered ID does not match any request. | S | SH1 |

### F4 – Administrator request assignment

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-12 | The system shall show administrators a list of all requests with ID, student, category, priority, status and assignee. | M | SH6 |
| FR-13 | The system shall let an administrator assign a request to a staff member chosen from a list. | M | SH6, SH2–SH5 |
| FR-14 | The system shall let an administrator change the assignee of a request that is not yet Completed. | C | SH6 |

### F5 – Request status updates

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-15 | The system shall give every new request the status Open. | M | SH6 |
| FR-16 | The system shall let an administrator move a request from Open to In Progress and from In Progress to Completed. | M | SH6 |
| FR-17 | The system shall show the current status to the student in the tracking view (FR-10) as soon as it changes. | M | SH1 |

### F6 – Dashboard

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-18 | The dashboard shall show the number of Open, In Progress and Completed requests. | M | SH6, SH7 |
| FR-19 | The dashboard counts shall change when a request is submitted or its status is updated. | M | SH6 |
| FR-20 | The dashboard shall let an administrator filter the request list by status and by category. | C | SH6 |

**Totals:** 20 functional requirements – 15 must have, 3 should have, 2 could have.

## 4. Non-functional requirements

| ID | Requirement | Measure |
|---|---|---|
| NFR-01 | Usability: a student can submit a request without instructions. | A first-time user completes the form in under 2 minutes during prototype testing (T09). |
| NFR-02 | Clarity: every field has a visible label, and required fields are marked. | Checked on the wireframes and the prototype. |
| NFR-03 | Compatibility: the prototype runs in a current desktop browser with no installation. | Opens from the downloaded repository in Chrome or Edge. |
| NFR-04 | Responsiveness: the student screens are usable on a phone-sized display. | No horizontal scrolling at 375 px width. |
| NFR-05 | Transparency: simulated behaviour is labelled on screen. | Each prototype screen states that data is kept in the browser and no email is sent. |
| NFR-06 | Privacy: the prototype holds sample data only. | No real student records are stored in the repository. |

## 5. Out of scope

The charter excludes the items below, so no requirement is written for them. A request to add any of them goes through change control (charter section 9).

- Real authentication and user accounts. The prototype has no login; the student and administrator screens are opened directly.
- A production server and database. Data is kept in the browser's local storage.
- Live SMS or email services, including notifications to students or staff.
- Integration with existing university systems.
- Production deployment.

## 6. Assumptions and constraints

| ID | Assumption or constraint |
|---|---|
| A1 | Stakeholders are simulated; requirements come from the assignment scenario, the charter and the team's experience, not from interviews. |
| A2 | A student identifies themselves by typing their Student ID; it is not checked against a university record. |
| A3 | The list of staff members available for assignment is fixed sample data. |
| A4 | The three statuses Open, In Progress and Completed are enough; there is no Rejected or Reopened status. |
| C1 | The prototype must be built with plain HTML, CSS and JavaScript so that it runs without installation or paid services. |
| C2 | Requirements are baselined when this document is merged. Later changes need a change request. |

## 7. Traceability: feature → requirement → screen

Screens are the four planned in T05: **S1** student request form, **S2** submission confirmation, **S3** track request by ID, **S4** administrator dashboard.

| Feature | Requirements | Screens | Built in | Tested in |
|---|---|---|---|---|
| F1 Request submission | FR-01, FR-02, FR-03, FR-04, FR-05 | S1, S2 | T07 | T09 |
| F2 Categories and priority | FR-06, FR-07, FR-08 | S1 | T07 | T09 |
| F3 Tracking by request ID | FR-09, FR-10, FR-11 | S2, S3 | T07 | T09 |
| F4 Administrator assignment | FR-12, FR-13, FR-14 | S4 | T08 | T09 |
| F5 Status updates | FR-15, FR-16, FR-17 | S3, S4 | T07, T08 | T09 |
| F6 Dashboard | FR-18, FR-19, FR-20 | S4 | T08 | T09 |

All six features trace to at least one numbered requirement and at least one screen, which meets charter objective O1 and the requirements half of success criterion SC2.

## 8. Acceptance of this document

| Check (from issue #2) | Where it is met |
|---|---|
| Stakeholder register covers students, IT support, administrators, maintenance staff and the sponsor | Section 2: SH1, SH2, SH6, SH3, SH7 |
| All six features are traced to at least one numbered requirement | Section 7 |
| Out-of-scope items are not specified as requirements | Section 5; none of FR-01 to FR-20 covers them |
| Reviewed and approved in a Pull Request by another team member | Recorded in the Pull Request for T02 |
