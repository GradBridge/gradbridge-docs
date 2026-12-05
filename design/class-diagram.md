# Class diagram

The class diagrams model the domain of GradBridge. They are derived from the data model in the backend (`prisma/schema.prisma`) and the operations of the API (see [`api/API_CONTRACT.md`](../api/API_CONTRACT.md)).

## How to read it

- **Attributes** come from the database models. Enumerations are stored as strings in the database (for example `status`, `privacy`, `role`).
- **Operations** are the actions each class performs through the API (for example `Doctor.recordDefense`). They show responsibilities; they are not literal methods in the code.
- **Inheritance:** the code stores all users in one `User` table with a `role` field (`student`, `doctor`, `company`, `admin`). The diagram shows this as a generalization (`User` and its four subclasses) because each role has different operations.
- **Team Leader** is a role of a student on one team (`Membership.isLeader`), shown as a subclass of `Student`.
- **Composition (filled diamond):** the part cannot exist without the whole (for example a `Task` belongs to one `Team`).
- Multiplicities are read at the end of each line (`0..*` means zero or more).

## 1. Overview

Main classes and their relationships. Attributes and operations are in the module diagrams below.

![Class diagram overview](../diagrams/class-overview.png)

## 2. Accounts, roles and platform

Users and their role-specific operations, the company a representative belongs to, sessions, one-time codes, notifications and the audit log.

![Accounts and roles](../diagrams/class-accounts.png)

## 3. Projects, teams and supervision

The project lifecycle, the team and its members, supervision requests, meetings and the defense result.

![Projects, teams and supervision](../diagrams/class-projects-teams.png)

## 4. Team workspace

Tasks, weekly reports, team chat, and the question and answer board. `ParticipationRow` is computed by the system (it is not a stored table).

![Team workspace](../diagrams/class-workspace.png)

## 5. Companies, challenges and events

Company interest in projects, saved projects, challenges and proposals, events and job-fair slots.

![Companies, challenges and events](../diagrams/class-companies-events.png)

## 6. Project lifecycle

A project moves through these statuses. Any other transition is rejected with `409 INVALID_STATE`.

```mermaid
stateDiagram-v2
    [*] --> in_progress : create project
    in_progress --> submitted : final submission (leader)
    submitted --> defended : record defense (doctor or admin)
    defended --> pending_approval : publish request (leader)
    pending_approval --> published : approve (doctor)
    pending_approval --> rejected : reject with reason (doctor)
    rejected --> pending_approval : resubmit via wizard (leader)
    defended --> withdrawn : withdraw
    pending_approval --> withdrawn : withdraw
    published --> withdrawn : withdraw
    rejected --> withdrawn : withdraw
```

## 7. Class dictionary

| Class | Responsibility | Stored in (Prisma model) |
|---|---|---|
| User (abstract) | Account, login with a one-time code, profile and preferences, notifications | `User` (`role` field) |
| Student | Creates or joins a project, works on tasks, chats, asks questions | `User` with `role = student` |
| TeamLeader | Manages the team, submits reports, final submission and publication, answers company interest | `Membership.isLeader` |
| Doctor | Supervises teams, schedules meetings, records the defense, reviews publication | `User` with `role = doctor` |
| CompanyRepresentative | Verification, saves projects, shows interest, posts challenges, reserves job-fair slots | `User` with `role = company` |
| Admin | Verifies companies, approves contact requests, reviews challenges, manages users and events | `User` with `role = admin` |
| Company | A company organization and its verification status | `Company` |
| Project | A graduation project and its lifecycle, privacy and published content | `Project` |
| Team | A group of at most 5 students with a join code, working on one project | `Team` |
| Membership | A student's membership of a team (pending, active, rejected, removed) and leader flag | `Membership` |
| SupervisionRequest | A request to a doctor to supervise a project | `SupervisionRequest` |
| Meeting | The weekly supervision meeting of a team | `Meeting` |
| WizardDraft | Saved progress of the publishing wizard | `WizardDraft` |
| DefenseResult | Outcome of the project defense | `DefenseResult` |
| Task | A unit of work with phase, dates, status and assignee | `Task` |
| WeeklyReport | A weekly progress report sent by the leader | `WeeklyReport` |
| ChatMessage | A message in the team chat | `ChatMessage` |
| Question / Answer | The team's question board and the answers | `Question`, `Answer` |
| ParticipationRow | Computed contribution of each member (percentages sum to 100) | computed, not stored |
| ContactRequest | A company's request to contact a project team | `ContactRequest` |
| SavedProject | A company's saved project | `SavedProject` |
| Challenge | A problem posted by a company | `Challenge` |
| Proposal | A team's proposal to a challenge | `Proposal` |
| AppEvent | A defense day or job fair | `AppEvent` |
| JobFairSlot | A time slot a company can reserve | `JobFairSlot` |
| EventProject | A project presented at an event, with its QR token | `EventProject` |
| Notification | A message to a user | `Notification` |
| AuditEntry | A record of an admin action | `AuditEntry` |
| Session / OtpChallenge | Login session and one-time code state | `Session`, `OtpChallenge` |

## Source files

The diagrams are generated from Mermaid text files in [`diagrams/src/`](../diagrams/src/). Edit those files and re-render to update the images. GitHub also renders Mermaid code directly, so the `.mmd` content can be pasted into a Markdown file inside a `mermaid` code block.
