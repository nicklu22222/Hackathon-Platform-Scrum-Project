# Sprint Planning

<div align="center">
  <img width="128" height="128" alt="backlog" <img width="128" height="128" alt="backlog" src="../etc/sprint_planning.png" />
  <br><br>
</div>

## Sprint 1 Planning

### Sprint Goal

Deliver a functional hackathon event platform that enables organisers to create and manage venue-based events, while allowing participants to securely discover, view and register for suitable events.

### Controlled Scrum Process

Sprint 1 follows the controlled Scrum process used in this project. The client predefined the Sprint Goal and the seven User Stories in this plan, and those stories are the Sprint scope. During Sprint Planning the Scrum Team built a shared understanding of each User Story and its Acceptance Criteria, estimated relative effort against an agreed baseline, and recorded a consensus Story Point value for every story. Story Points measure relative effort and complexity. The team did not convert them into hours.

### Baseline User Story

The team had no completed stories from an earlier Sprint to use as estimation benchmarks. The Scrum Team therefore selected **User Story 1: User Authentication and Role-Based Access** as the baseline for relative estimation.

| Item | Detail |
|---|---|
| **Baseline User Story** | User Story 1 — User Authentication and Role-Based Access |
| **Baseline Story Points** | 3 |
| **Scale** | Fibonacci values used in this Sprint: 1, 2, 3, 5, 8, 13, 21. A story estimated at 5 is one step more complex than the 3-point baseline. |

**Why User Story 1 is the baseline:**

- Every team member understands the required behaviour: secure login, logout, and role-based access for Participants and Event Organisers.
- The work uses standard WordPress accounts and roles. It does not depend on an external service or on another User Story.
- Uncertainty is low. The main effort is configuring permissions and testing that each role reaches only the correct functions.
- The story is simpler than event creation, search and filtering, and the venue map, so it is a stable reference point for the rest of the Sprint.

The team agreed the baseline at **3 Story Points**. On this scale, 3 means familiar, low-to-moderate WordPress configuration and testing. Each later estimate below states how that story compares with this baseline.

### Estimation Consensus

Estimation was a team consensus activity. The Scrum Team reviewed each User Story together and discussed its complexity, uncertainty, dependencies and risk before agreeing one Story Point value. Where views differed, the team compared the story again with User Story 1 and agreed the value recorded in this plan. User Stories 2, 3 and 6 are one Fibonacci step above the baseline, at 5 Story Points. User Stories 4, 5 and 7 match the baseline, at 3 Story Points. The Sprint total is **27 Story Points**.

### User Story 1: User Authentication and Role-Based Access

**As a** Participant or Event Organiser,  
**I want to** log in and log out securely,  
**so that** I can access features specific to my role.

#### Acceptance Criteria

- Users can log in using valid account credentials.
- Users with invalid credentials are denied access and shown an appropriate error message.
- Logged-in users can log out securely.
- Participants can access participant features, including viewing and registering for events.
- Event Organisers can access participant features as well as event and attendee management features.
- Participants cannot access Event Organiser functions.
- Users are redirected to an appropriate page after login or logout.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Low to moderate — authentication and role-based access | WordPress provides standard account and role functionality, but permissions and role-specific access must still be configured and tested. |
| Uncertainty | Low — standard WordPress functionality | The required authentication behaviour is well understood and supported by WordPress. |
| Dependencies | Low — relies mainly on WordPress accounts and roles | No major external service is required, but other stories depend on the correct role configuration. |
| Risk | Medium — incorrect permission configuration | Incorrect permissions could allow Participants to access organiser-only functions or prevent Organisers from managing events. |
| **Estimated Story Points** | **3** | **The team selected this User Story as the estimation baseline and agreed it at 3 Story Points. Login, logout and role-based access are familiar WordPress behaviour with low uncertainty. Role permissions still need careful configuration and testing, but the whole team understands the story and it does not depend on another story, so it is the reference for every estimate below.** |

---

### User Story 2: Create and Edit Hackathon Events

**As an** Event Organiser,  
**I want to** create and edit hackathon events,  
**so that** participants can see up-to-date event details.

#### Acceptance Criteria

- Only authenticated Event Organisers can access event creation and editing functions.
- An Event Organiser can create an event with a name, description, date and time, venue, category or tag, eligibility information and maximum capacity.
- Required fields, including event name, date and time, venue and capacity, must be completed before the event can be published.
- The venue must be selected from the supplied venue dataset.
- A newly published event is visible to Participants.
- An Event Organiser can edit an existing event.
- Updated information is displayed on the event details page after changes are saved.
- Invalid or incomplete event information produces an appropriate validation message.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Moderate to high — multiple event fields and create/edit workflows | The story requires form creation, validation, publishing, editing and displaying the updated event information. |
| Uncertainty | Medium — depends on the selected event plugin | The team must confirm how the WordPress event plugin supports custom fields, categories, capacity and venue selection. |
| Dependencies | High — depends on UC-1 and UC-6 | Role-based permissions must be available, and venues must be connected to the supplied dataset. |
| Risk | Medium — plugin limitations or inconsistent event data | The selected plugin may not support every required field directly, and incorrect validation could result in incomplete event information. |
| **Estimated Story Points** | **5** | **Compared with the baseline User Story 1 (3 Story Points), this story adds several event fields, validation, publishing, editing and integration with the supplied venue data. The team discussed these factors and agreed that the story is one step more complex, so it is estimated at 5 Story Points.** |

---

### User Story 3: Search and Filter Hackathons

**As a** Participant,  
**I want to** search and filter hackathons,  
**so that** I can find events matching my interests and availability.

#### Acceptance Criteria

- Participants can browse all published hackathon events.
- Each event listing displays summary information, including its name, date, category and venue.
- Participants can search for events using keywords.
- Participants can filter events by date.
- Participants can filter events by category or tag.
- The event list updates to display only events matching the selected search terms and filters.
- Participants can clear the search and filters to view all events again.
- Participants can select an event to open its full details page.
- A clear message is displayed when no events match the search criteria.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Moderate — event listing, search and multiple filters | The story requires event data to be displayed consistently and updated according to keyword, date and category criteria. |
| Uncertainty | Medium — plugin search and filter capabilities | The team must determine whether the chosen plugin supports combined filters or requires additional configuration. |
| Dependencies | Medium — depends on UC-2 | Published events and complete event information are required before browsing and filtering can be fully implemented and tested. |
| Risk | Medium — inaccurate or incompatible filtering | Combined search and filter conditions may produce incorrect results, particularly for date ranges and categories. |
| **Estimated Story Points** | **5** | **Compared with the baseline User Story 1 (3 Story Points), this story adds event listing, keyword search, multiple filters and dynamic result updates, and the plugin's combined-filter behaviour is less certain. The team agreed it is one step more complex than the baseline, so it is estimated at 5 Story Points.** |

---

### User Story 4: Event Registration

**As a** logged-in Participant,  
**I want to** register for an event,  
**so that** I can secure my spot.

#### Acceptance Criteria

- A logged-in Participant can register for an active event.
- Logged-out users are asked to log in before registering.
- A Participant cannot register for the same event more than once.
- A successful registration displays a clear confirmation message.
- Registration or ticket information is generated and shown to the Participant.
- The registered Participant is automatically added to the event's attendee list.
- The registration is associated with the correct Participant account and event.
- Registration is unavailable for events that are no longer active or have reached capacity.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Moderate — connects users, events and attendee records | Registration requires validation, confirmation and automatic updates to the attendee list. |
| Uncertainty | Low to medium — standard event plugin functionality | Registration is commonly supported by event plugins, but ticket and confirmation behaviour must be configured. |
| Dependencies | High — depends on UC-1 and UC-2 | Participants must be authenticated, and an active event must exist before registration can occur. |
| Risk | Medium — duplicate or incorrect registrations | Errors could allow duplicate registrations or fail to add a successfully registered Participant to the attendee list. |
| **Estimated Story Points** | **3** | **Compared with the baseline User Story 1 (3 Story Points), registration is similar in size. The selected plugin already supports registration, and the main work is validation and attendee-list updates. The team agreed it matches the baseline, so it is estimated at 3 Story Points.** |

---

### User Story 5: Event Capacity and Attendee Management

**As an** Event Organiser,  
**I want to** set capacities and manage attendees,  
**so that** events do not overbook.

#### Acceptance Criteria

- An Event Organiser can set a positive maximum participant capacity for an event.
- The capacity can be entered when an event is created and updated when the event is edited.
- An Event Organiser can view the list of registered attendees.
- The system displays the number of used and remaining places.
- Each successful registration reduces the number of available places by one.
- When an event reaches its maximum capacity, further registrations are blocked.
- A Participant attempting to register for a full event sees a clear “Capacity Full” notification.
- Duplicate registration does not reduce the remaining capacity.
- Only authorised Event Organisers can access attendee management information.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Moderate — capacity calculation and attendee management | The system must connect registration records with capacity values and prevent registration at the correct point. |
| Uncertainty | Medium — relies on available plugin capabilities | The team must confirm how the plugin tracks capacity, attendee records and remaining places. |
| Dependencies | High — depends on UC-2 and UC-4 | Events must have configured capacities, and the registration workflow must correctly create attendee records. |
| Risk | Medium to high — overbooking or incorrect capacity counts | Simultaneous or duplicate registration attempts could create inaccurate remaining-place counts or overbooking. |
| **Estimated Story Points** | **3** | **Compared with the baseline User Story 1 (3 Story Points), this story is similar in size. Capacity enforcement and attendee records are mainly configuration and testing of existing plugin behaviour. The team agreed it matches the baseline, so it is estimated at 3 Story Points.** |

---

### User Story 6: Interactive Venue Map

**As a** Participant,  
**I want to** view hackathon venues on an interactive map,  
**so that** I can check event locations visually.

#### Acceptance Criteria

- Participants can access an interactive venue map.
- All venues from the supplied dataset are displayed on the map.
- Each venue is displayed using a distinct location marker.
- Each marker is positioned at the correct venue location.
- Selecting a marker displays an information window containing the venue name and address.
- Venue information shown on the map matches the supplied dataset.
- Event details pages display the matching venue name.
- Users can zoom and move around the map.
- If the map or venue data cannot be loaded, an appropriate error message is displayed.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Moderate to high — map configuration and venue-data integration | The story requires dataset processing, geographic coordinates, markers, information windows and integration with event details. |
| Uncertainty | Medium to high — map technology and dataset quality | The team may need to investigate map plugins, coordinate formats and whether the dataset requires cleaning or geocoding. |
| Dependencies | Medium — depends on the supplied dataset and map service | The map requires valid venue data and may rely on an external mapping service or WordPress plugin. |
| Risk | High — inaccurate coordinates or external service issues | Missing or incorrect coordinates could place markers incorrectly, while API limits or plugin issues could prevent the map from loading. |
| **Estimated Story Points** | **5** | **Compared with the baseline User Story 1 (3 Story Points), this story is more complex and less certain. It connects the supplied venue dataset, geographic coordinates, an interactive map and event details, and it may depend on an external mapping service. The team agreed it is one step above the baseline, so it is estimated at 5 Story Points.** |

---

### User Story 7: Chronological Event Schedule

**As an** Event Organiser,  
**I want to** add chronological activities to an event schedule,  
**so that** participants know the event timeline.

#### Acceptance Criteria

- Only an authenticated Event Organiser can create or edit an event schedule.
- An Event Organiser can add multiple activities to an event.
- Each activity includes a name, start time and end time.
- Required activity fields must be completed before the activity can be saved.
- An activity's end time must be later than its start time.
- Activities must fall within the overall date and time of the associated event.
- The Event Organiser can edit existing schedule activities.
- The Event Organiser can remove activities from the schedule.
- Activities are automatically displayed in chronological order based on their start times.
- Participants can view the complete schedule on the event details page.
- Updates to the schedule are displayed to Participants after being saved.
- If an activity contains invalid or incomplete information, an appropriate validation message is displayed.

#### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Moderate — multiple activities, time validation and chronological ordering | The feature must support creating, editing and removing multiple activities while validating their times and displaying them in the correct order. |
| Uncertainty | Low to medium — depends on the event plugin's schedule functionality | The required behaviour is well understood, but the team must confirm whether the selected plugin supports multiple scheduled activities or requires custom configuration. |
| Dependencies | Medium — depends on UC-2 | An event must exist before activities can be added to its schedule, and the schedule must be displayed on the corresponding event page. |
| Risk | Medium — invalid or incorrectly ordered activity times | Incorrect time validation could produce activities outside the event period, invalid time ranges or a schedule displayed in the wrong order. |
| **Estimated Story Points** | **3** | **Compared with the baseline User Story 1 (3 Story Points), this story is similar in size. It extends an existing event with multiple activities, time validation and chronological ordering. The team agreed that this configuration and testing effort matches the baseline, so it is estimated at 3 Story Points.** |
