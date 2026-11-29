# Quality Assurance - Sprint 2

**User Story 9:**  

> As a Participant, I want to edit and view detailed profiles so that I can highlight my skills and discover potential teammates.

**Acceptance Criteria:**

1. A logged-in Participant can open their profile page.
2. A Participant can create and edit profile information, including name, profile image, university, discipline or study area, skills, interests, and preferred hackathon role.
3. When a logged-in Participant updates university, discipline, skills, interests, and preferred role and saves, the updated profile information is stored.
4. The saved profile is displayed on the Participant's profile page.
5. Other Participants can view these profile details.
6. Profile information is extended using the plugin's profile functionality.



### Test Cases: Extended Participant Profiles


| **Test ID** | **User Story**                     | **Scenario (BDD Syntax)**                                                                                                                                                                                                                                                         | **Test Result** | **Tested By** | **Test Date** | **Comments**    |
| ----------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | ------------- | ------------- | --------------- |
| TEST-901    | Open own profile                   | **Given** a Participant is logged in, **When** the Participant navigates to their profile page, **Then** the system should display the Participant's own profile page.                                                                                                            | ✅ Pass       | @Vicky           | Oct 17    | Logged in as Ryan, clicked the profile link from the menu and confirmed that Ryan's own profile page opened (AC1).      |
| TEST-902    | Edit full profile                  | **Given** a logged-in Participant is on their profile edit page, **When** the Participant enters name, profile image, university, discipline, skills, interests and preferred hackathon role and saves, **Then** the system should save all entered profile fields without error. | ✅ Pass       | @Vicky           | Oct 17           | Opened Edit Profile as Ryan, uploaded a profile image, entered university, discipline, skills, interests and preferred role, then saved and confirmed the contents with no errors (AC2, AC6). |
| TEST-903    | Update profile fields              | **Given** a logged-in Participant already has a saved profile, **When** the Participant changes university, discipline, skills, interests and preferred role and saves, **Then** the system should store the updated values and replace the previous ones.                        | ✅ Pass      | @Vicky           | Oct 17           | Changed university, discipline, skills, interests and preferred role on an existing profile, saved, and confirmed that the new values replaced the old ones on the edit page (AC3).   |
| TEST-904    | Display saved profile              | **Given** a Participant has saved their profile information, **When** the Participant reloads or revisits their profile page, **Then** the page should display the latest saved name, image, university, discipline, skills, interests and preferred role.                        | ✅ Pass      | @Vicky           | Oct 17           | Reloaded and revisited Ryan's profile page and confirmed that the latest name, image, university, discipline, skills, interests and preferred role were all displayed (AC4).     |
| TEST-905    | View another Participant's profile | **Given** Participant A has a saved profile, **When** Participant B opens Participant A's profile, **Then** the system should display Participant A's profile details to Participant B in read-only form.                                                                         | ✅ Pass      | @Vicky           | Oct 17           | Logged in as Ryan, opened Amy's profile from the user directory and confirmed that all profile details were shown with no Edit option (AC5). |


**User Story 10:**  

> As a Participant, I want to search and filter a directory of participants so that I can find suitable teammates.

**Acceptance Criteria:**

1. A Participant can browse a directory of other Participants.
2. Each directory entry is shown as a summary card.
3. A Participant can search the directory using keywords.
4. A Participant can filter the directory by profile attributes, including university, discipline, skills, interests and preferred role.
5. When keywords or filters are applied, the directory displays only matching Participants.
6. Selecting a summary card opens that Participant's full profile.
7. The directory supports teammate discovery across the platform.



### Test Cases: Participant Directory and Search


| **Test ID** | **User Story**               | **Scenario (BDD Syntax)**                                                                                                                                                                                                                                                                              | **Test Result**        | **Tested By**  | **Test Date**   | **Comments**                                                                                                                                      |
| ----------- |------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------|----------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| TEST-1001   | Browse participant directory | **Given** a Participant is logged in, **When** the Participant opens the participant directory, **Then** the system should list other Participants on the platform.                                                                                                                                    | ✅ Pass                 | @Yonghao Xu    | 17-10-2026      | The "Search Users" page displayed all the registered participant in the system. (AC1, AC7)                                                        |
| TEST-1002   | Summary cards                | **Given** a Participant is viewing the participant directory, **When** the directory loads, **Then** each entry should be shown as a summary card with the Participant's key profile information.                                                                                                      | ✅ Pass                 | @Yonghao Xu    | 17-10-2026      | Each user in the page shows as a small card with details: Name, University, Area Of Study, number of: skills, interests and preffered role. (AC2) |
| TEST-1003   | Participant search           | **Given** the directory contains Participants, **When** the Participant A searches participant B ny thier name, **Then** the directory should display only Participants whose name match the input name.                                                                                               | ✅ Pass                 | @Yonghao Xu    | 17-10-2026      | A participant enter name "Jerry", the directory only shows the participant who name Jerry. (AC3, AC5)                                             |
| TEST-1004   | Filter by attributes         | **Given** the directory contains Participants from different universities, disciplines and roles, **When** the Participant applies filters for university, discipline, skills, interests and/or preferred role, **Then** the directory should display only Participants matching all selected filters. | ✅ Pass                 | @Yonghao Xu    | 17-10-2026      | The filter is correctly identify the participants who have relevant details. (AC4, AC5)                                                           |
| TEST-1005   | No matching results          | **Given** a Participant is viewing the directory, **When** the Participant applies a keyword or filter combination that matches no Participants, **Then** the directory should show an empty-result message instead of unrelated Participants.                                                         | ✅ Pass                 | @Yonghao Xu    | 17-10-2026      | The filter correctly identify no participant have relavent details. (AC5)                                                                         |
| TEST-1006   | Clear search and filters     | **Given** a Participant has applied a keyword and filters, **When** the Participant clears the search and filters, **Then** the directory should display the full list of Participants again.                                                                                                          | ✅ Pass                 | @Yonghao Xu    | 17-10-2026      | Each individual filter have a clear button to clean out the selection, also a global clear button can clear all filters at once. (AC1, AC5)       |
| TEST-1007   | Open full profile from card  | **Given** a Participant is viewing the directory, **When** the Participant selects a summary card, **Then** the system should open that Participant's full profile page.                                                                                                                               | ✅ Pass                 | @Yonghao Xu    | 17-10-2026      | By clicking the participant summary card, a new page open display the personal page of the participant. (AC6)                                     |


**User Story 11:**  

> As a Hackaton Manager, I want to create and configure a hackathon team so that other participants can view and join it.

**Acceptance Criteria:**

1. Only an authenticated Hackathon Manager can create or configure a hackathon team.
2. A Hackathon Manager can create a team using the plugin's Group functionality.
3. The Hackathon Manager can set the team name, description, image or badge, and a positive maximum member capacity.
4. The team name must be completed before the team can be saved.
5. A saved team shows its name, description, image or badge, capacity, and current members to Participants.
6. A Hackathon Manager can update these team settings after the team has been created.
7. A Hackathon Manager can designate one existing team member as the Team Manager.
8. The team can have maximum one designated Team Manager at a time.
9. If the current Team Manager leaves, the role is not transferred automatically. A Hackathon Manager can designate another existing member as the new Team Manager.
10. If every Participant leaves, the team remains in the system and is not deleted automatically.
11. A Participant who later joins an empty team does not automatically become the Team Manager. A Hackathon Manager designates the Team Manager separately.
12. Participants cannot create or configure teams.



### Test Cases: Hackathon Teams


| **Test ID** | **User Story**                   | **Scenario (BDD Syntax)**                                                                                                                                                                                                                                        | **Test Result** | **Tested By** | **Test Date** | **Comments**     |
| ----------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | ------------- | ------------- | ---------------- |
| TEST-1101   | Create team as Hackathon Manager | **Given** a Hackathon Manager is logged in, **When** the Hackathon Manager creates a team using the Group functionality with a name **Then** the system should save the team and show it as a new team.                                    | ✅ Pass       | @Akhmad           | 17/10/2026      | Logged in as Hackaton manager, goto ProfileGrid Plugin and choose "New Group" then filling group name and save, then a new group with typed name appears|
| TEST-1102   | Configure team details           | **Given** a logged-in Hackathon Manager is creating a team, **When** the Hackathon Manager enters a team name, description, image or badge and a positive maximum capacity and saves, **Then** the system should store all entered team settings.               | ✅ Pass       | @Akhmad           | 17/10/2026          | Select a new created group, then choose settings, then menu to edit point in the scenario occurred, after click save the setting is confirmed applied.    |
| TEST-1103   | Missing required team fields     | **Given** a logged-in Hackathon Manager is creating a team, **When** the Hackathon Manager leaves the team name empty and tries to save, **Then** the system should prevent saving and display a validation message for the missing fields. | ✅ Pass       | @Akhmad           | 17/10/2026           | When saving without name this error occurred "This is required field."    |
| TEST-1104   | Invalid capacity                 | **Given** a logged-in Hackathon Manager is creating or editing a team, **When** the Hackathon Manager enters a negative number or a non-numeric value as capacity and saves, **Then** the system should reject the value and display a validation message. | ✅ Pass       | @Akhmad           | 17/10/2026      | When saving maximum capacity empty, negative or less than current member, then this error occurred "Value must be greater than "current member". Additionally, maximum capacity equal to zero can be set     |
| TEST-1105   | Display saved team               | **Given** a team has been saved, **When** a Participant views the team, **Then** the team should show its name, description, image or badge, capacity and current members.                                                                                       | ✅ Pass       | @Akhmad           | 17/10/2026         | All parameters (except capacity) in the scenario can be found when opening group page, while capacity can be found when viewing team directory   |
| TEST-1106   | Update team settings             | **Given** a team already exists, **When** the Hackathon Manager edits the team name, description, image or capacity and saves, **Then** the system should save the changes and display the updated settings.                                                     | ✅ Pass       | @Akhmad           | 17/10/2026        | Choosing a group that already have parameter, then edit it and save it, it will show updated value. Similar with TEST-1102    |
| TEST-1107   | Designate Team Manager           | **Given** a team has at least one existing member, **When** the Hackathon Manager designates one member as Team Manager, **Then** that member should be shown as the team's Team Manager.                                                                        | ✅ Pass       | @Akhmad           | 17/10/2026         | A dedicated team manager show up whether it in plugin, team directory, or team page.     |
| TEST-1108   | Single Team Manager              | **Given** a team already has a designated Team Manager, **When** the Hackathon Manager designates a different member as Team Manager, **Then** the new member should become the only Team Manager and the previous one should become a regular member.           | ✅ Pass       | @Akhmad           | 17/10/2026       | A choosen member become new team manager, and old team manager become member (swapped)  |
| TEST-1109   | Team Manager leaves              | **Given** the current Team Manager leaves the team, **When** the Hackathon Manager views the team, **Then** the team should have no Team Manager assigned automatically, and the Hackathon Manager should be able to designate another existing member.          | ✅ Pass       | @Akhmad           | 17/10/2026       | It is confirmed after team manager leaves, the group will not have team manager, even if in that group still have member      |
| TEST-1110   | All members leave                | **Given** a team has members, **When** every Participant leaves the team, **Then** the team should remain in the system with zero members and not be deleted.                                                                                                   | ✅ Pass       | @Akhmad           | 17/10/2026          | After last team member leaves group, then checking availability group, the group still can be found.    |
| TEST-1111   | Join empty team                  | **Given** a team has no members, **When** a Participant joins the team, **Then** the Participant should become a regular member and not automatically become Team Manager.                                                                                       | ✅ Pass       | @Akhmad           | 17/10/2026         | Logged in as Participant, and then join a group, then the status of this participant is member in that group     |
| TEST-1112   | Participant cannot create team   | **Given** a Participant is logged in, **When** the Participant attempts to access the team creation or configuration page/function, **Then** the system should deny access and not create or change any team.                                                   | ✅ Pass       | @Akhmad           | 17/10/2026         | As a participant, there is no menu to edit group, and if trying to access using direct link, then will go to page that tells "Sorry, you are not allowed to access this page." |


**User Story 12:**  

> As a Participant, I want to browse a directory of teams so that I can find a project that matches my interests.

**Acceptance Criteria:**

1. A Participant can browse a directory of teams.
2. Each team entry displays the team name, image or badge, summary, Team Manager and current member count.
3. When a Participant selects a team entry, they are taken to the full team page.
4. The full team page displays the team details, the Team Manager and the current members.
5. Team capacity and the member list are displayed clearly.



### Test Cases: Team Directory and Discovery


| **Test ID** | **User Story**            | **Scenario (BDD Syntax)**                                                                                                                                                                                                  | **Test Result** | **Tested By** | **Test Date** | **Comments** |
| ----------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | ------------- | ------------- | ------------ |
| TEST-1201   | Browse team directory     | **Given** a Participant is logged in and teams exist, **When** the Participant opens the team directory, **Then** the system should list the available teams.                                                              | ✅ Pass          | @Paul         | 16 Oct        | Opened the Team Directory and confirmed that all available teams were listed after logging in as a participant (AC1). |
| TEST-1202   | Team entry details        | **Given** a Participant is viewing the team directory, **When** the directory loads, **Then** each team entry should display the team name, image or badge, summary, Team Manager and current member count.                | ✅ Pass          | @Paul         | 16 Oct        | Checked all team card for its image, name, summary, manager member count on Team Directory Page (AC2). |
| TEST-1203   | Team without Team Manager | **Given** a team has no designated Team Manager, **When** a Participant views that team in the directory, **Then** the entry should still display correctly and indicate that no Team Manager is assigned.                 | ✅ Pass          | @Paul         | 16 Oct        | Checked a team without team manager and confirmed that it displayed correctly without a manager name (AC2). |
| TEST-1204   | Open full team page       | **Given** a Participant is viewing the team directory, **When** the Participant selects a team entry, **Then** the system should open that team's full team page.                                                          | ✅ Pass          | @Paul         | 16 Oct        | Selected a team in the directory and confirmed that its full team page opened (AC3). |
| TEST-1205   | Full team page content    | **Given** a Participant is on a full team page, **When** the page loads, **Then** the page should display the team details, the Team Manager and the list of current members.                                              | ✅ Pass          | @Paul         | 16 Oct        | Opened a team and verified its details, leader and member cards were displayed (AC4). |
| TEST-1206   | Capacity and member list  | **Given** a team has some members and a maximum capacity, **When** a Participant views the full team page, **Then** the page should clearly show the current member count against capacity (e.g. 3/5) and the member list. | ✅ Pass          | @Paul         | 16 Oct        | Checked a team and confirmed the capacity, available seats and member information (AC5). |


**User Story 13:**  

> As a Participant, I want to join or leave hackathon teams so that I can manage my team membership.

**Acceptance Criteria:**

1. A Participant on an available team page with open spots can join that team.
2. A Participant can leave a team they have joined.
3. Joining or leaving updates the Participant's membership status.
4. The member count changes to match the updated membership.
5. The system blocks a join when the team has reached its maximum capacity.
6. The team retains a single Team Manager.



### Test Cases: Joining and Leaving Teams


| **Test ID** | **User Story**                      | **Scenario (BDD Syntax)**                                                                                                                                                                                                      | **Test Result** | **Tested By** | **Test Date** | **Comments**    |
| ----------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------- | ------------- | ------------- | --------------- |
| TEST-1301   | Join team with open spots           | **Given** a logged-in Participant is on a team page that has open spots, **When** the Participant selects Join, **Then** the Participant should be added as a member of the team.                                              | ✅ Pass          | @Paul         | Oct 16        | Joined as paul2 and confirmed that paul2 appeared in the member list and the count changed from 2 to 3 (AC1, AC3). |
| TEST-1302   | Leave joined team                   | **Given** a Participant is a member of a team, **When** the Participant selects Leave, **Then** the Participant should be removed from the team's members.                                                                     | ✅ Pass          | @Paul         | Oct 16        | Left as paul2 and confirmed that paul2 disappeared from the member list and the count changed from 3 to 2 (AC2, AC3). |
| TEST-1303   | Member count updates                | **Given** a team shows its current member count, **When** a Participant joins or leaves the team, **Then** the member count should increase or decrease by one to match the membership.                                        | ✅ Pass          | @Paul         | Oct 16        | Compared the member counts before and after joining and leaving, confirming a change of one (AC4). |
| TEST-1304   | Full team blocks join               | **Given** a team has reached its maximum capacity, **When** another Participant attempts to join, **Then** the system should block the join and display a message that the team is full.                                       | ✅ Pass          | @Paul         | Oct 16        | Opened a 5/5 team and confirmed that “Sorry we are full” appeared and joining was unavailable (AC5). |
| TEST-1305   | Duplicate join                      | **Given** a Participant is already a member of a team, **When** the Participant attempts to join the same team again, **Then** the system should not add a duplicate membership and the member count should stay unchanged.    | ✅ Pass          | @Paul         | Oct 16        | Logged in as an existing member and confirmed that Join Group was replaced by Leave Group (AC3, AC4). |
| TEST-1306   | Team Manager retained on join/leave | **Given** a team has a designated Team Manager, **When** a Hackathon Manager wants to add multiple Team Managers, **Then** the system should prevent this action and explain that there can be only one Team Manager per team. | ✅ Pass          | @Paul         | Oct 16        | Opened Group Manager settings and confirmed that only one existing member, or no manager, could be selected (AC6). |


**User Story 14:**  

> As a Participant, I want to send private messages to other participants so that we can discuss team opportunities securely.

**Acceptance Criteria:**

1. A logged-in Participant can start a private message from another Participant's profile.
2. Sending a text message creates a new private conversation or updates an existing one.
3. Conversations can be viewed and managed in a dedicated inbox.
4. A new message triggers a notification for the recipient.
5. Only the Participants involved in the conversation can view it.



### Test Cases: Private Messaging


| **Test ID** | **User Story**                 | **Scenario (BDD Syntax)**                                                                                                                                                                                                                                                  | **Test Result**        | **Tested By**      | **Test Date**   | **Comments**                                                                                                                                                                                         |
| ----------- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |------------------------|--------------------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TEST-1401   | Start message from profile     | **Given** a logged-in Participant is viewing another Participant's profile, **When** the Participant selects the private message option, **Then** the system should open a message composer addressed to that Participant.                                                 | ✅ Pass                 | @Yonghao Xu        | 17-10-2026      | A logged-in Participant can start a conversation to any other participant. (AC1)                                                                                                                     |
| TEST-1402   | Send first message             | **Given** two Participants have no existing conversation, **When** one Participant sends a text message to the other, **Then** the system should create a new private conversation containing that message.                                                                | ✅ Pass                 | @Yonghao Xu        | 17-10-2026      | Participant A can start and open a new chat room to send message to participant B. (AC2)                                                                                                             |
| TEST-1403   | Reply in existing conversation | **Given** two Participants already have a conversation, **When** either Participant sends another message, **Then** the message should be added to the existing conversation rather than creating a new one.                                                               | ✅ Pass                 | @Yonghao Xu        | 17-10-2026      | Participant B can rely to Participant A. (AC2)                                                                                                                                                       |
| TEST-1404   | Empty message                  | **Given** a Participant is composing a message, **When** the Participant tries to send an empty message, **Then** the system should not send it and should display a validation message.                                                                                   | ✅ Pass                 | @Yonghao Xu        | 17-10-2026      | Error message shows up when try to send an empty message. (AC2)                                                                                                                                      |
| TEST-1405   | Inbox management               | **Given** a Participant has one or more conversations, **When** the Participant opens their inbox, **Then** the system should list their conversations and allow them to open, mark as read/unread and delete conversations.                                               | ✅ Pass                 | @Yonghao Xu        | 17-10-2026      | Participants can view the conversation history of all other participants, open any conversation to continue sending messages, mark conversations as read or unread, and delete conversations.  (AC3) |
| TEST-1406   | Recipient notification         | **Given** Participant A sends a message to Participant B, **When** Participant B logs in or views the site, **Then** Participant B should receive a notification of the new message.                                                                                       | ✅ Pass                 | @Yonghao Xu        | 17-10-2026      | Participants will receive notifications at the bottom right when a new message arrives. (AC4)                                                                                                        |
| TEST-1407   | Conversation privacy           | **Given** a conversation exists between Participant A and Participant B, **When** Participant C (or a logged-out visitor) attempts to open that conversation, including by its direct URL, **Then** the system should deny access and not reveal the conversation content. | ✅ Pass                 | @Yonghao Xu        | 17-10-2026      | The conversation between Participants A and B is not able to view by participant C, and both Participant A and B must log in to access their conversation. (AC5)                                     |


**User Story 15:**  

> As a Participant, I want to send and accept connection requests so that I can build a networking contact list.

**Acceptance Criteria:**

1. A Participant viewing another Participant's profile can send a connection request.
2. The recipient can accept or reject a pending connection request.
3. When a request is accepted, both Participants are added to each other's connections list.
4. A Participant can view their current connections and their pending requests.
5. A Participant can remove an existing connection.
6. A rejected or removed connection is no longer shown as an active connection.



### Test Cases: Participant Connections


| **Test ID** | **User Story**                        | **Scenario (BDD Syntax)**                                                                                                                                                                                                                                  | **Test Result** | **Tested By** | **Test Date** | **Comments**    |
| ----------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | ------------- | ------------- | --------------- |
| TEST-1501   | Send connection request               | **Given** a logged-in Participant is viewing another Participant's profile, **When** the Participant selects Connect, **Then** the system should send a connection request and show it as pending.                                                         | ✅ Pass       | Nick           |  17-10-2026           | Steps: Open another Participant's profile and select Connect. Result: The request was sent and shown as pending. |
| TEST-1502   | Accept request                        | **Given** a Participant has a pending connection request, **When** the recipient accepts the request, **Then** both Participants should appear in each other's connections list.                                                                           | ✅ Pass       | Nick           |  17-10-2026           | Steps: Open a pending request as the recipient and accept it. Result: Both Participants appeared in each other's connections lists. |
| TEST-1503   | Reject request                        | **Given** a Participant has a pending connection request, **When** the recipient rejects the request, **Then** the request should be removed and neither Participant should be shown as an active connection.                                              | ✅ Pass       | Nick           |  17-10-2026           | Steps: Open a pending request and reject it. Result: The request was removed, and neither Participant appeared as an active connection. |
| TEST-1504   | View connections and pending requests | **Given** a Participant has existing connections and pending requests, **When** the Participant opens their connections page, **Then** the system should display the current connections and pending requests separately.                                  | ✅ Pass       | Nick           |  17-10-2026           | Steps: Open the connections page with existing connections and pending requests. Result: Connections and pending requests appeared separately. |
| TEST-1505   | Remove connection                     | **Given** two Participants are connected, **When** one Participant removes the connection, **Then** neither Participant should be shown in the other's active connections list.                                                                            | ✅ Pass       | Nick           |  17-10-2026           | Steps: Remove an existing connection. Result: Neither Participant appeared in the other's active connections list. |
| TEST-1506   | Duplicate request                     | **Given** a Participant has already sent a pending request or is already connected, **When** the Participant views that profile again, **Then** the system should not allow a duplicate request and should show the current status (pending or connected). | ✅ Pass       | Nick           |  17-10-2026           | Steps: Reopen a profile with a pending request or existing connection. Result: No duplicate request was allowed, and the current status was shown. |


