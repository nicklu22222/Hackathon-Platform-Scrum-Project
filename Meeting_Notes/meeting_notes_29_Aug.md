# Project Coordination Meeting Minutes

## Meeting Attendance

| Team Member | Role | Stand-Up Attendance | Notes / Reason for Absence |
| --- | --- | --- | --- |
| Xiangpeng Lai | Scrum Master | Present | --- |
| AKHMAD JAMALUDDIN AL HUSAINI | Product Owner | Present | --- |
| Nick Lu | Developer | Present | --- |
| Vicky Lin | Developer | Present | --- |
| Yonghao Xu | Testing Leader / Developer | Present | --- |

## Meeting Details

- **Meeting type:** Stand-up Meeting
- **Date:** 29 August 2026
- **Host of meeting:** Paul (Scrum Master)
- **Attendees:** Vicky, Nick, Yonghao (Testing Leader), Akhmad (Product Owner)

## Meeting Purpose

The meeting focused on the project documents due on 30 August 2026, the difference between the Sprint Planning and Sprint Backlog documents, the scope of Sprint 1, and the first split of front-end, back-end, and database work. The team also agreed how meeting notes would be stored, and set the Sprint Planning meeting for 1 September 2026 at 8:00 pm.

## Key Discussion Points

### 1. Documents Due on 30 August

The team reviewed the documents that had to be ready for submission, and agreed to finish the simpler files first:

- Project Assumptions and Constraints
- Roles and Responsibilities
- Communication and Escalation Strategy
- Risk Management
- Product Backlog
- Sprint Planning
- Sprint Backlog
- Meeting records

Paul noted that more project detail would be shared the following week, so these files were to be prepared as working drafts. The team also agreed that Sprint 1 draft preparation had to be finished before coding started. Documents would be updated after meetings, rather than every day. Drafts would stay in Google Drive until they were ready, and the final versions would then be shared through GitHub. Day-to-day coordination would continue in the team WeChat group, so no extra meeting was scheduled for this documentation work.

### 2. Project Assumptions and Constraints

Nick had already written three assumptions in a shared Google Doc. The team agreed that three was not enough, because the assumptions file needs at least five clearly defined assumptions. At least two more were required before 30 August.

During the meeting the team identified and recorded five assumptions, covering:

- Team participation
- Tool availability
- Sprint requirements
- Client collaboration
- Risk management

For constraints, the project brief does not set a minimum number. The team decided that two constraints were enough for this draft. Nick remained responsible for completing the assumptions file. The remaining assumptions and constraints work was shared across the team.

### 3. Roles and Responsibilities

The team agreed the development roles for Sprint 1 as one database developer, one back-end developer, and three front-end developers. Page-level responsibilities would be written into the same document. The project brief requires these role details to be completed before the following week, so the team set that as the deadline for the role entries.

### 4. Communication and Escalation Strategy

Yonghao presented a draft communication and escalation strategy. It uses tables to list the major project meetings, and to list possible issues together with a mitigation or escalation action. The draft also needs meeting templates and the escalation procedure.

Paul clarified that these tables are a rough working format, not a fully written strategy. Example rows should be removed, and Yonghao's own entries should be kept. The meetings to include cover Sprint Planning and the later showcase events. Yonghao will finish this document.

### 5. Risk Management

Yonghao explained that the risk file should follow the format used in the previous week's workshop. Each row needs:

- a risk ID
- a risk statement
- the linked user story
- a probability rating
- an impact rating

Every team member will contribute at least one risk statement. Yonghao will assemble these into the risk table. One risk already raised in the meeting was the interactive map: the client was not yet sure which tools and data the feature needs, so the implementation approach is still unclear.

### 6. Product Backlog, Sprint Planning, and Sprint Backlog

Akhmad introduced the Product Backlog. Following the project brief, it records user stories, acceptance criteria, priority, estimation, and dependencies.

The team then separated Sprint Planning from the Sprint Backlog. Several descriptions were compared before the group settled on one:

- Vicky noted that Sprint Planning is the broader document. It includes the task breakdown and risk identification, while the Sprint Backlog is mainly the list of selected user stories.
- Yonghao clarified that the Sprint Planning document should hold the abstract tasks, and that the separate working files should hold the detailed versions of those tasks.
- Akhmad explained that Sprint Planning is the development team's initial plan. It is not meant to be revised continuously. The Sprint Backlog is the document used to track daily progress, and that is where the detailed tasks belong.

The agreed Sprint Planning document will include the Sprint goal, the selected user stories, acceptance criteria, estimation, and the initial Sprint Backlog tasks. Those initial backlog tasks stay at an abstract level and should match the selected user stories. The team will follow the provided templates for the Sprint goal, user stories, and acceptance criteria. Once the sprint is underway, progress updates and the more detailed tasks go into the separate Sprint Backlog, not back into the planning document. Paul will own the Sprint Planning and Sprint Backlog documents. Vicky will draft the planning content for the selected stories, including the goal, user stories, acceptance criteria, and estimates.

### 7. Sprint 1 Scope

Paul outlined the first sprint and the front-end pages it requires:

- Login
- Sign-up
- Event creation and editing
- Event search and filtering
- Event registration
- Event capacity management
- Event schedule management
- Interactive map

The team has three weeks for Sprint 1. Paul expected most of that time to go to documentation rather than coding. A detailed task breakdown was left for the Sprint Planning meeting, because the user stories still need more detail before the sprint can be planned properly. This meeting was therefore recorded as a stand-up, not as the Sprint Planning meeting.

The team discussed whether User Story 8 should be included. They decided against it. That story is intended for six-member teams, and this team has five members. User Story 6 will be included instead. The interactive map remains a known risk until the required API, tools, and data are clarified.

### 8. Development Platform and Page Ownership

The team agreed to build the website in WordPress. This platform was recommended for the project, not mandated.

Work was then split by area, and related pages were grouped so that each front-end developer owns a coherent set of stories:

| Team Member | Responsibility |
| --- | --- |
| Vicky | Front-end development for User Stories 3–5 |
| Nick | Front-end development for User Stories 1 and 2, and for User Story 6 (pages 1 and 2, plus the interactive map) |
| Akhmad | Front-end development for the remaining selected pages |
| Paul | Back-end development |
| Yonghao | Database development |

Paul stressed that the user stories, especially the interactive map, still need a clearer description of the API and the data the page will use. Those details will be confirmed in Sprint Planning before implementation tasks are broken down.

### 9. Meeting Records and the Next Meeting

The team agreed to convert meeting notes to Markdown and store them in the GitHub repository. Today's meeting will be entered in the meeting plan as a daily stand-up. The Sprint Planning meeting was scheduled for 1 September 2026 at 8:00 pm, with Paul as the host. The team will use that meeting to confirm the Sprint 1 goal, the selected stories, and the detailed tasks.
