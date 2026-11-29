# Sprint Planning

<div align="center">
  <img width="128" height="128" alt="backlog" <img width="128" height="128" alt="backlog" src="../etc/sprint_planning.png" />
  <br><br>
</div>

## Sprint 2 Planning

### Sprint Goal

Extend the hackathon platform so that Participants can present their skills in detailed profiles, discover suitable teammates and teams, create and manage hackathon teams, join or leave a team, and discuss opportunities through private messages and connections.

### Controlled Scrum Process

Sprint 2 follows the controlled Scrum process used in this project. The client predefined the Sprint Goal and User Stories 9 to 15, and those stories are the Sprint scope. During Sprint Planning the Scrum Team built a shared understanding of each User Story and its Acceptance Criteria, estimated relative effort against the baseline agreed in Sprint 1, and recorded a consensus Story Point value for every story. Story Points measure relative effort and complexity. The team did not convert them into hours.

### Baseline User Story

Sprint 1 established **User Story 1: User Authentication and Role-Based Access** as the baseline at **3 Story Points**. The Scrum Team kept that baseline for Sprint 2 so that 3 and 5 mean the same relative size in both Sprints.

User Story 1 remains the reference because login, logout and role-based access are familiar WordPress behaviour, uncertainty is low, and the story does not depend on another story. Where a Sprint 2 story resembled work already estimated in Sprint 1, the team used that story as a second check. Event search and filtering (User Story 3, 5 Story Points) was the check for participant search.

| Item | Detail |
|---|---|
| **Baseline User Story** | User Story 1 — User Authentication and Role-Based Access |
| **Baseline Story Points** | 3 |
| **Established in** | Sprint 1, and reused for Sprint 2 |
| **Scale** | Fibonacci values used in this Sprint: 1, 2, 3, 5, 8, 13, 21. A story estimated at 5 is one step more complex than the 3-point baseline. |

### Estimation Consensus

Estimation was a team consensus activity. The Scrum Team reviewed each User Story together and discussed its complexity, uncertainty, dependencies and risk before agreeing one Story Point value. Where views differed, the team compared the story again with User Story 1 and agreed the value recorded in this plan. User Stories 9, 10, 13 and 15 are one Fibonacci step above the baseline, at 5 Story Points. User Stories 11, 12 and 14 match the baseline, at 3 Story Points. The Sprint total is **29 Story Points**.

### User Story 9: Extended Participant Profiles

**As a** Participant,  
**I want to** edit and view detailed profiles,  
**so that** I can highlight my skills and discover potential teammates.

#### Acceptance Criteria

- A logged-in Participant can open their profile page.
- A Participant can create and edit profile information, including name, profile image, university, discipline or study area, skills, interests, and preferred hackathon role.
- When a logged-in Participant updates university, discipline, skills, interests, and preferred role and saves, the updated profile information is stored.
- The saved profile is displayed on the Participant's profile page.
- Other Participants can view these profile details.
- Profile information is extended using the plugin's profile functionality.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Moderate — several profile fields, image upload, and create, edit and display | The story adds name, profile image, university, discipline, skills, interests and preferred role to the profile. Skills and interests can hold more than one value, and the saved profile must be visible to other Participants. |
| Uncertainty | Medium — depends on the profile plugin | The required behaviour is clear, but the team must confirm how the plugin supports custom fields, a profile image and multi-value fields such as skills and interests. |
| Dependencies | Medium — depends on US01 | A Participant must be logged in before they can edit a profile. Later participant features rely on these fields, so this story needs to be available early in the Sprint. |
| Risk | Medium — incomplete fields or incorrect visibility | The plugin may not support every required field directly. Incorrect settings could prevent a profile from saving, or hide updated details from other Participants. |
| **Estimated Story Points** | **5** | **Compared with the baseline User Story 1 (3 Story Points), this story adds several custom profile fields, a profile image, multi-value skills and interests, and visibility to other Participants. The team discussed these factors and agreed that the story is one step more complex than basic authentication, so it is estimated at 5 Story Points.** |

### User Story 10: Participant Directory & Search

**As a** Participant,  
**I want to** search and filter a directory of participants,  
**so that** I can find suitable teammates.

#### Acceptance Criteria

- A Participant can browse a directory of other Participants.
- Each directory entry is shown as a summary card.
- A Participant can search the directory using keywords.
- A Participant can filter the directory by profile attributes, including university, discipline, skills, interests and preferred role.
- When keywords or filters are applied, the directory displays only matching Participants.
- Selecting a summary card opens that Participant's full profile.
- The directory supports teammate discovery across the platform.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Moderate — directory listing, keyword search and several profile filters | The story must show participant summary cards, update the list for keywords and profile attributes, and link each card to a full profile. |
| Uncertainty | Medium — plugin directory and search capabilities | Browsing participants is commonly supported, but the team must confirm whether the plugin can combine keyword search with filters on custom profile fields. |
| Dependencies | High — depends on US09 | University, discipline, skills, interests and role must already be stored on participant profiles before they can be searched and filtered. |
| Risk | Medium — inaccurate or incomplete search results | Combined keywords and filters may return the wrong participants, and incomplete profiles from US09 could make suitable teammates hard to find. |
| **Estimated Story Points** | **5** | **Compared with the baseline User Story 1 (3 Story Points), this story adds a participant directory, keyword search, several profile filters and links to full profiles. The team agreed it is similar in effort to event search and filtering in Sprint 1 (User Story 3, 5 Story Points) and one step above the baseline, so it is estimated at 5 Story Points.** |

### User Story 11: Create & Manage Hackathon Teams

**As a** Hackathon Manager,  
**I want to** create and configure a hackathon team,  
**so that** other Participants can view and join it.

#### Acceptance Criteria

- Only an authenticated Hackathon Manager can create or configure a hackathon team.
- A Hackathon Manager can create a team using the plugin's Group functionality.
- The Hackathon Manager can set the team name, description, image or badge, and a positive maximum member capacity.
- The team name and maximum member capacity must be completed before the team can be saved.
- A saved team shows its name, description, image or badge, capacity, and current members to Participants.
- A Hackathon Manager can update these team settings after the team has been created.
- A Hackathon Manager can designate one existing team member as the Team Manager.
- The team has one designated Team Manager at a time.
- If the current Team Manager leaves, the role is not transferred automatically. A Hackathon Manager can designate another existing member as the new Team Manager.
- If every Participant leaves, the team remains in the system and is not deleted automatically.
- A Participant who later joins an empty team does not automatically become the Team Manager. A Hackathon Manager designates the Team Manager separately.
- Participants cannot create or configure teams.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Low to moderate — group creation, team fields, and a manual Team Manager designation | The plugin's Group functionality provides team creation. The story adds a name, description, image or badge, maximum capacity, a visible member list, and a separate designation of one Team Manager. Automatic role transfer, team deletion, and automatic promotion are not required. |
| Uncertainty | Low to medium — standard plugin group settings | Creating a group with a name, description, image, and capacity is commonly supported. The team must confirm how a Hackathon Manager designates the Team Manager. |
| Dependencies | Medium — depends on US01 | A Hackathon Manager must be logged in before creating a team. User Stories 12 and 13 depend on a team that already has these settings. |
| Risk | Medium — missing team details or an unclear Team Manager | A team could be saved without a capacity, or the Team Manager role could be unclear after the current manager leaves, because the role is not transferred automatically. |
| **Estimated Story Points** | **3** | **Compared with the baseline User Story 1 (3 Story Points), this story is similar in size. The plugin provides group creation, and the main work is configuring the team fields, the member display, and a manual Team Manager designation. The team agreed it matches the baseline, so it is estimated at 3 Story Points.** |

### User Story 12: Team Directory & Discovery

**As a** Participant,  
**I want to** browse a directory of teams,  
**so that** I can find a project that matches my interests.

#### Acceptance Criteria

- A Participant can browse a directory of teams.
- Each team entry displays the team name, image or badge, summary, Team Manager and current member count.
- When a Participant selects a team entry, they are taken to the full team page.
- The full team page displays the team details, the Team Manager and the current members.
- Team capacity and the member list are displayed clearly.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Low to moderate — a team directory and a detail page | The story shows summary information in a directory and opens a page with team details, the Team Manager and current members. It does not require keyword search or multiple filters. |
| Uncertainty | Low to medium — standard group directory functionality | Team listing and group pages are commonly supported by the plugin, but the team must confirm how the Team Manager, member count and capacity are displayed. |
| Dependencies | Medium — depends on US01 | A Participant must be logged in before browsing teams. Teams also need to exist before the directory can show them. |
| Risk | Low to medium — incorrect member information or the wrong page | Member counts or capacity could be displayed incorrectly, or selecting a team could open a page that does not show the team details. |
| **Estimated Story Points** | **3** | **Compared with the baseline User Story 1 (3 Story Points), this story is similar in size. The plugin provides a group directory and group pages, and the main work is configuring the summary fields, the detail page and the capacity and member display. It is less complex than participant search (User Story 10). The team agreed it matches the baseline, so it is estimated at 3 Story Points.** |

### User Story 13: Joining & Leaving Teams

**As a** Participant,  
**I want to** join or leave hackathon teams,  
**so that** I can manage my team membership.

#### Acceptance Criteria

- A Participant on an available team page with open spots can join that team.
- A Participant can leave a team they have joined.
- Joining or leaving updates the Participant's membership status.
- The member count changes to match the updated membership.
- The system blocks a join when the team has reached its maximum capacity.
- The team retains a single Team Manager.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Moderate — join and leave, capacity, and membership rules | The story must update membership status and the member count, block joins at maximum capacity, keep a single Team Manager, and limit a Participant to one team. |
| Uncertainty | Medium — plugin membership rules | Joining and leaving a group is commonly supported, but the team must confirm how the plugin enforces capacity and a single Team Manager. |
| Dependencies | High — depends on US11 and US12 | A team must already exist with a capacity and a Team Manager, and the Participant needs the team page before they can join or leave. |
| Risk | Medium to high — over-capacity or inconsistent membership | A join could exceed the maximum capacity, the member count could become incorrect, or leaving a team could remove its only Team Manager. |
| **Estimated Story Points** | **5** | **Compared with the baseline User Story 1 (3 Story Points), joining and leaving must stay consistent with capacity, the member count, a single Team Manager and one team per Participant. The team agreed it involves more rules than browsing the team directory (User Story 12, 3 Story Points) and is one step above the baseline, so it is estimated at 5 Story Points.** |

### User Story 14: Private Messaging

**As a** Participant,  
**I want to** send private messages to other participants,  
**so that** we can discuss team opportunities securely.

#### Acceptance Criteria

- A logged-in Participant can start a private message from another Participant's profile.
- Sending a text message creates a new private conversation or updates an existing one.
- Conversations can be viewed and managed in a dedicated inbox.
- A new message triggers a notification for the recipient.
- Only the Participants involved in the conversation can view it.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Low to moderate — messaging from a profile, an inbox and notifications | The story starts a conversation from another Participant's profile, stores the messages, shows them in an inbox and notifies the recipient. The plugin provides most of this behaviour. |
| Uncertainty | Low to medium — standard private messaging | Private conversations and an inbox are commonly supported, but the team must confirm how notifications are sent and how a message is started from a profile. |
| Dependencies | Medium — depends on US01 and US09 | A Participant must be logged in, and another Participant's profile must exist before a private message can be started from that profile. |
| Risk | Medium — messages visible to the wrong people | Incorrect privacy settings could let other users read a conversation, or a new message could be saved without a notification. |
| **Estimated Story Points** | **3** | **Compared with the baseline User Story 1 (3 Story Points), this story is similar in size. The plugin provides private conversations, an inbox and notifications, and the main work is enabling messaging from a profile and testing that only the involved Participants can view each conversation. The team agreed it matches the baseline, so it is estimated at 3 Story Points.** |

### User Story 15: Participant Connections

**As a** Participant,  
**I want to** send and accept connection requests,  
**so that** I can build a networking contact list.

#### Acceptance Criteria

- A Participant viewing another Participant's profile can send a connection request.
- The recipient can accept or reject a pending connection request.
- When a request is accepted, both Participants are added to each other's connections list.
- A Participant can view their current connections and their pending requests.
- A Participant can remove an existing connection.
- A rejected or removed connection is no longer shown as an active connection.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Moderate — several request actions and two contact lists | The story must support sending, accepting, rejecting and removing a connection, then show current connections and pending requests. An accepted request has to update both Participants' lists. |
| Uncertainty | Medium — plugin connection states | Connection requests are commonly supported, but the team must confirm how the plugin handles pending, accepted, rejected and removed requests. |
| Dependencies | Medium — depends on US09 | A Participant needs another Participant's profile before a connection request can be sent from that profile. |
| Risk | Medium — one-sided or outdated connections | An accepted request might update only one connections list, or a rejected or removed connection might still appear as active. |
| **Estimated Story Points** | **5** | **Compared with the baseline User Story 1 (3 Story Points), a connection moves through several states and must stay consistent on both Participants' lists. The team agreed it involves more request handling than private messaging (User Story 14, 3 Story Points) and is one step above the baseline, so it is estimated at 5 Story Points.** |
