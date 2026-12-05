# Use cases

This document lists the actors and use cases of GradBridge and specifies the main ones in detail. Everything here is derived from the implemented system: the endpoint rules in [`api/API_CONTRACT.md`](../api/API_CONTRACT.md) and the data model in the backend (`prisma/schema.prisma`).

GradBridge connects graduation projects with industry. Students form teams and build a project under a doctor's supervision; after the defense the team can publish it; verified companies browse published projects, show interest, and post challenges; the admin verifies companies and approves contact.

## 1. Actors

| Actor | Description |
|---|---|
| Visitor | Anyone not logged in. Can browse public projects and open challenges, and can register. |
| Student | A registered student (`@fci.kfs.edu.eg`). Creates or joins a project team and works on tasks. |
| Team Leader | A student who leads a team (the project creator, or a member made leader). Extends Student with team-management and submission rights. |
| Doctor | A supervisor. Accepts supervision, follows team progress, records the defense, and approves publication. |
| Company Representative | A user of a company account. Must be **verified** to show interest, post challenges, or reserve job-fair slots. |
| Admin | College administrator. Verifies companies, approves contact requests, reviews challenges, manages events and users. |

The Team Leader is a *role of a student on one team* (`Membership.isLeader`), not a separate account type. Every Student use case is also available to the Team Leader.

## 2. Use case diagrams

### 2.1 Overview (grouped by module)

![Use case overview](../diagrams/usecase-overview.png)

### 2.2 Per actor

#### Visitor

![Use cases: Visitor](../diagrams/usecase-visitor.png)

#### Student

![Use cases: Student](../diagrams/usecase-student.png)

#### Team Leader

![Use cases: Team Leader](../diagrams/usecase-leader.png)

#### Doctor

![Use cases: Doctor](../diagrams/usecase-doctor.png)

#### Company Representative

![Use cases: Company Representative](../diagrams/usecase-company.png)

#### Admin

![Use cases: Admin](../diagrams/usecase-admin.png)

Vector versions (`.svg`) are in [`diagrams/`](../diagrams/).

## 3. Use case list

### Account and profile

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-01 | Log in with a one-time code (OTP) | Any logged-in user | Request a 6-digit code by e-mail and verify it to open a session. |
| UC-02 | Log out | Any logged-in user | End the current session. |
| UC-03 | Manage profile and preferences | Any logged-in user | View and edit profile details and display preferences. |
| UC-04 | View and manage notifications | Any logged-in user | List notifications, see the unread count, mark one or all as read. |
| UC-05 | Register an account | Visitor | Students register with a @fci.kfs.edu.eg address; companies register and start unverified. |

### Public catalogue

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-06 | Search and browse published projects | Visitor, Student, Doctor, Company Representative | Search the catalogue; the caller only sees projects allowed by the privacy rules. |
| UC-07 | View project details | Visitor, Student, Doctor, Company Representative | Open a project page (problem, solution, results, team names, evidence). Student contact details are never shown. |
| UC-08 | Browse open challenges | Visitor | See published, open company challenges (read-only). |

### Projects and teams

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-09 | Create a project | Student | Create a project and a team; the creator becomes the team leader. |
| UC-10 | Send supervision request | included step | Included step: a pending request is sent to the chosen doctor. |
| UC-11 | Join a team with a code | Student | Enter a team code; a pending membership is created until the leader decides. |
| UC-12 | Leave a team | Student | Leave the team (a leader must hand over leadership first). |
| UC-13 | Manage team members | Team Leader | Accept or reject join requests, remove a member, make another member the leader. |
| UC-14 | Renew or disable the join code | Team Leader | Create a new code (valid 7 days) or switch the code off. |
| UC-15 | Request a supervisor | Team Leader | Ask a doctor to supervise, for example after a decline. |
| UC-16 | Withdraw a project | Team Leader, Admin | Withdraw a project that has reached the defended stage or later. |

### Team workspace

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-17 | View and update my tasks | Student | See tasks and update the status of tasks assigned to me (a note is required to mark done). |
| UC-18 | Create, assign and delete tasks | Team Leader | Manage the task plan while the project is in progress. |
| UC-19 | Chat with the team | Student | Read and send team chat messages. |
| UC-20 | Ask the supervisor a question | Student | Post a question to the team Q&A board. |
| UC-21 | View team progress and participation | Student, Doctor | Progress, health, overdue tasks and each member's participation percentage. |
| UC-22 | Send a weekly report | Team Leader | Send the weekly report (completed items, next plan, blockers). |
| UC-23 | Read weekly reports | Doctor | Read reports of supervised teams; reading marks them as read. |
| UC-24 | Answer team questions | Doctor | Answer a question; a doctor's answer marks the question answered. |

### Supervision and defense

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-25 | Accept or decline a supervision request | Doctor | Accept, or decline with a reason. |
| UC-26 | Schedule a team meeting | Doctor | Set day, time, location, weekly repeat and reminder for a supervised team. |
| UC-27 | Submit the final project submission | Team Leader | Move the project from in progress to submitted (needs at least one task). |
| UC-28 | Record the defense result | Doctor, Admin | Record passed, passed with notes or failed; submitted becomes defended. |
| UC-29 | View the defense result | Student | See the recorded defense result of my project. |

### Publication and review

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-30 | Publish a project (wizard and consent) | Team Leader | Fill the 4-step publishing wizard and give consent; the project goes to pending approval. |
| UC-31 | Set privacy and evidence visibility | Team Leader | Choose who may see the project and which evidence links are shown. |
| UC-32 | Review and approve or reject publication | Doctor | Approve (publish) or reject with a reason of at least 10 characters. |

### Company engagement

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-33 | Submit company verification | Company Representative | Send company details for verification by the admin. |
| UC-34 | Save or unsave a project | Company Representative | Keep a personal shortlist of projects. |
| UC-35 | Show interest in a project | Company Representative | Send a contact request (message optional); verified companies only. |
| UC-36 | Respond to a company's interest | Team Leader | Accept or decline a company contact request for my project. |
| UC-37 | Approve or decline a contact request | Admin | Final approval after the student accepted; the college relays contact. |
| UC-38 | Verify or reject a company | Admin | Verify, or reject with a reason. |

### Challenges and proposals

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-39 | Post a challenge | Company Representative | Create a challenge; it starts as pending review. |
| UC-40 | Review a challenge | Admin | Approve (publish) or reject with a reason. |
| UC-41 | Submit a proposal to a challenge | Team Leader | One proposal per team and challenge, only while the challenge is open. |
| UC-42 | View proposals for my challenge | Company Representative | See team proposals submitted to my own challenges. |

### Events and job fairs

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-43 | Manage events and job fairs | Admin | Create or update events and add projects (a QR token is generated). |
| UC-44 | Mark project attendance at an event | Doctor | Supervisor marks whether the team attended. |
| UC-45 | Reserve or release a job-fair slot | Company Representative | Verified companies reserve a time slot. |
| UC-46 | Open a project QR preview | Company Representative | Scan a QR code to see limited, contact-free project information. |

### Administration

| ID | Use case | Actor | Description |
|---|---|---|---|
| UC-47 | Manage users and invite doctors | Admin | Suspend or reactivate accounts, invite doctors with a college e-mail. |
| UC-48 | View the audit log | Admin | See who did what and when. |
| UC-49 | View platform statistics | Admin, Doctor | Summary figures for admin and doctors. |

## 4. Detailed specifications

The rules below are enforced by the backend (not only hidden in the UI). Error codes are those of the API contract.

### UC-01 Log in with a one-time code (OTP)

| | |
|---|---|
| **Actor** | Student, Doctor, Company Representative, Admin |
| **Preconditions** | The e-mail belongs to an existing, non-suspended account. |

**Main flow**

1. The user enters their e-mail and asks for a code (`POST /auth/otp/request`).
2. The system sends a 6-digit code and returns when it expires and when it can be resent.
3. The user enters the code (`POST /auth/otp/verify`).
4. The system opens a session, returns a bearer token and the user (the role comes from the account), and the app opens the role's home page.

**Alternative and error flows**

- Unknown e-mail: `404 NOT_FOUND`. Suspended account: `403`.
- Wrong code: `401 OTP_INVALID` with the attempts left. Too many failures: `429 OTP_LOCKED` for a while.
- Expired session or missing token on a later request: `401`, and the app logs the user out (there is no refresh token).

**Postconditions:** A session exists and the user is logged in.

**Business rules**

- Codes expire after 5 minutes.
- For local demos only, `DEV_FIXED_OTP=true` makes the code always `123456`. It must be off in any real deployment.

### UC-05 Register an account

| | |
|---|---|
| **Actor** | Visitor |
| **Preconditions** | The e-mail is not registered yet. |

**Main flow**

1. The visitor chooses an account type and fills the form (`POST /auth/register`).
2. The system validates the data and creates the account.
3. The visitor logs in with a one-time code (see UC-01).

**Alternative and error flows**

- E-mail already registered: `409 CONFLICT`.
- Invalid data (for example a student e-mail outside `@fci.kfs.edu.eg`): `422 VALIDATION` with the failing field.

**Postconditions:** An account exists. A company account starts as *unverified*.

**Business rules**

- Students need a `@fci.kfs.edu.eg` address.
- Doctors are invited by an admin with a college e-mail (see UC-47).

### UC-09 Create a project

| | |
|---|---|
| **Actor** | Student |
| **Preconditions** | The student is not already in a project team. |

**Main flow**

1. The student fills in the project details and chooses a supervisor from the available doctors (`GET /supervisors`, then `POST /projects`).
2. The system creates the project (status `in_progress`) and a team, and makes the student the team leader.
3. The system creates a join code for the team and sends a pending supervision request to the chosen doctor (UC-10).

**Alternative and error flows**

- Already in a project: `409 ALREADY_IN_PROJECT`.

**Postconditions:** Project, team and leader membership exist; the doctor sees a pending supervision request.

**Business rules**

- A team has at most 5 members.
- The join code expires after 7 days and can be renewed or disabled by the leader.

### UC-11 Join a team with a code

| | |
|---|---|
| **Actor** | Student |
| **Preconditions** | The student is not already in a project team. |

**Main flow**

1. The student enters the team code (`POST /teams/join`).
2. The system creates a *pending* membership and tells the student the team name.
3. The team leader accepts or rejects the request (`POST /memberships/:id/decision`, UC-13).
4. On acceptance the member becomes active and can see the team workspace.

**Alternative and error flows**

- Unknown code: `404 CODE_NOT_FOUND`.
- `409` for an expired or disabled code, a full team, a student already in a project, or a request already sent.

**Postconditions:** A pending or active membership exists.

**Business rules**

- Only the leader can accept, reject, remove members, or hand over leadership.
- A removed member's open tasks become unassigned.

### UC-22 Send a weekly report

| | |
|---|---|
| **Actor** | Team Leader |
| **Preconditions** | The user is the leader of a team. |

**Main flow**

1. The leader opens the weekly report form.
2. The leader lists completed items, the plan for next week, and blockers.
3. The system stores the report (`POST /teams/:teamId/weekly-reports`).

**Alternative and error flows**

- Fewer than one completed item or no plan: `422 VALIDATION`.
- A non-leader tries to send: `403`.

**Postconditions:** The report is saved as unread; it counts in the supervisor's unread reports.

**Business rules**

- The doctor reading the report marks it as read.

### UC-27 Submit the final project submission

| | |
|---|---|
| **Actor** | Team Leader |
| **Preconditions** | The project is `in_progress` and the team has at least one task. |

**Main flow**

1. The leader opens the final submission form and enters the summary.
2. The system moves the project to `submitted` (`POST /projects/:id/final-submission`).

**Alternative and error flows**

- No tasks: `409 INVALID_STATE`.
- Wrong status: `409 INVALID_STATE`.
- Not the leader: `403`.

**Postconditions:** The project is `submitted` and ready for the defense.

**Business rules**

- Lifecycle: `in_progress` → `submitted` → `defended` → `pending_approval` → `published` or `rejected`. `withdrawn` is allowed from `defended` onward. Any other transition returns `409 INVALID_STATE`.

### UC-28 Record the defense result

| | |
|---|---|
| **Actor** | Doctor (supervisor) or Admin |
| **Preconditions** | The project is `submitted`. |

**Main flow**

1. The doctor opens the defense results page for the project.
2. The doctor enters the date, the result (passed, passed with notes, or failed) and notes (`POST /projects/:id/defense`).
3. The system stores the result and moves the project to `defended`.

**Alternative and error flows**

- Project not `submitted`: `409 INVALID_STATE`.
- The user is not the supervisor or an admin: `403`.

**Postconditions:** A defense result is stored; the team can now start publishing.

### UC-30 Publish a project (wizard and consent)

| | |
|---|---|
| **Actor** | Team Leader |
| **Preconditions** | The project is `defended` (or `rejected`, to resubmit). |

**Main flow**

1. The leader walks through the 4-step wizard: information, files, privacy, review and consent. Progress is saved as a draft (`PUT /projects/:id/wizard-draft`).
2. The leader gives consent and submits (`POST /projects/:id/publish-request`).
3. The system moves the project to `pending_approval` and the supervisor is asked to review.

**Alternative and error flows**

- Consent missing: `422 VALIDATION`.
- Wrong status: `409 INVALID_STATE`.
- Not the leader: `403`.

**Postconditions:** The project waits for the doctor's review.

**Business rules**

- Privacy levels: `public`, `college_only`, `companies_after_approval`, `private`. The leader can change it at any time and it applies immediately.
- Student e-mail and phone never appear in public, company or QR responses; team names only.

### UC-32 Review and approve or reject publication

| | |
|---|---|
| **Actor** | Doctor (supervisor) |
| **Preconditions** | The project is `pending_approval`. |

**Main flow**

1. The doctor opens the project review list and the project.
2. The doctor approves or rejects (`POST /projects/:id/review`).
3. On approval the project becomes `published` and appears in the catalogue according to its privacy level.

**Alternative and error flows**

- Rejection without a reason of at least 10 characters: `422 VALIDATION`.
- Not the supervisor: `403`.
- A rejected project can be edited and resubmitted by the leader.

**Postconditions:** The project is `published` or `rejected`.

### UC-35 Show interest in a project (company contact flow)

| | |
|---|---|
| **Actor** | Company Representative, Team Leader, Admin |
| **Preconditions** | The company is **verified**; the project is published and visible to the company. |

**Main flow**

1. The company opens a project and sends a request with an optional message (`POST /contact-requests`).
2. The team leader accepts or declines (`POST /contact-requests/:id/student-response`, UC-36).
3. If accepted, the admin approves or declines (`POST /contact-requests/:id/decision`, UC-37).
4. The company sees the status as *Approved* (or *Declined*).

**Alternative and error flows**

- Unverified company: `403`.
- A request is already open for the project: `409 ALREADY_REQUESTED`.
- Student declines: status `student_declined`, the admin is not asked.

**Postconditions:** The request has a final status. The college relays contact; the company never sees student contact details.

**Business rules**

- Statuses: `pending` → `student_accepted` or `student_declined` → `approved` or `declined`.

### UC-38 Verify or reject a company

| | |
|---|---|
| **Actor** | Admin |
| **Preconditions** | A company has submitted its verification details (UC-33). |

**Main flow**

1. The admin opens the company list, filtered by status (`GET /admin/companies`).
2. The admin reviews name, domain, work e-mail, registration number and website.
3. The admin verifies or rejects (`POST /admin/companies/:id/decision`).

**Alternative and error flows**

- Rejection without a reason: `422 VALIDATION`.

**Postconditions:** The company is `verified` or `rejected`.

**Business rules**

- Only verified companies can show interest, post challenges or reserve job-fair slots.

### UC-39 Post a challenge

| | |
|---|---|
| **Actor** | Company Representative, Admin |
| **Preconditions** | The company is verified. |

**Main flow**

1. The company fills in the title, description and deadline (`POST /challenges`).
2. The system stores it as `pending_review`.
3. The admin approves or rejects it (UC-40).
4. An approved challenge is `published` and visible to everyone; teams can send proposals (UC-41).

**Alternative and error flows**

- Unverified company: `403`.
- Rejected: a reason is stored with the challenge.

**Postconditions:** The challenge is published, rejected or later closed.

**Business rules**

- Only the team leader can send a proposal, one per team and challenge, only while the challenge is open (`409` otherwise).
