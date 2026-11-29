# Stand-up Meeting Minutes

## Meeting Attendance

| Team Member | Role | Stand-Up Attendance | Notes / Reason for Absence |
| --- | --- | --- | --- |
| Xiangpeng Lai | Scrum Master / Developer | Present | --- |
| AKHMAD JAMALUDDIN AL HUSAINI | Product Owner / Developer | Absent | Did not respond in group chat |
| Nick Lu | Developer | Present | --- |
| Vicky Lin | Developer | Present | --- |
| Yonghao Xu | Testing Leader / Developer | Present | --- |

## Meeting Details

- **Meeting type:** Stand-up Meeting
- **Date:** 27 September 2026
- **Host of meeting:** Paul (Scrum Master)
- **Attendees:** Vicky, Nick, Yonghao (Testing Leader)

## Meeting Purpose

The meeting focused on reviewing Sprint 2 progress. Each developer demonstrated the participant user story they had been working on. The team then discussed open design and configuration issues, agreed that most of the assigned stories were substantially complete, and reassigned the remaining development, investigation, and documentation work.

## Key Discussion Points

### 1. Participant Registration and Profile Fields

Vicky demonstrated the current participant registration form and the extended profile work. She showed how profile information is collected, how it is displayed for a user, and how that information supports search.

Paul, Vicky, and Yonghao then discussed two design questions. The first was whether a user should have to fill in personal profile details at the point of registration. The second was how fields that allow more than one choice should be presented. The current form uses drop-down lists. The team compared that with checkboxes and agreed that checkboxes make a multiple selection clearer.

The checkbox layout was adopted as a provisional design. Vicky will replace the relevant drop-down fields with checkboxes and test that the updated form still saves the selection and displays it correctly. Paul will check with the client next week whether these profile details actually need to be collected during registration. The form can stay on the provisional checkbox layout until that confirmation.

### 2. Team Directory, Search, and Group Management

Paul demonstrated the team directory he has been developing. The walkthrough covered the built-in search, the available filter options, and the group interface. From a group, a user can view the member list and the manager information, and can join or leave the group.

Most of this directory and group-management work is complete. The remaining participant-filtering requirement was reviewed separately. Users still need to be able to narrow a participant search by profile information such as university, interests, and skills. Yonghao will develop that filter.

### 3. Group Link and Group Page Setting

While creating a new group in the settings, Paul found a configuration constraint: in some cases the group page has to be left null. He also found a related defect. If a group is accidentally linked to the creator's own personal page, the interface displays incorrectly.

Newly created groups need to open the group page, not a personal page. Paul will investigate how the group link and the group page setting should be configured so that this does not happen. Apart from that defect, he reported that his Sprint 2 work is substantially complete, including the investigation for User Story 13, Joining and Leaving Teams.

### 4. Primary Messaging and Email Notification

Yonghao demonstrated the primary messaging function for User Story 14. The feature is available in the global settings and has already been turned on. A user can send a private message from another participant's profile, or start a new chat from the messaging interface. If the recipient is not on the website when the message is sent, the system notifies them by email.

Yonghao reported that most of the User Story 14 requirements are done. Paul did not assign further messaging work at that point. He preferred to hear the remaining demonstrations before redistributing whatever was still open.

### 5. Participant Connections and Friend Requests

Nick demonstrated the participant connection function. He showed how a user searches for another participant, sends a friend request, handles an incoming request, rejects a request, and removes an existing friend.

Two limits came up during the demonstration. The current setup can block a second friend request after an earlier one, and the team discussed whether a user should be allowed to apply again. Yonghao noted that the configuration includes a switch that can control repeated requests. Separately, Paul pointed out that a user receives no prompt when a friend request arrives, because friend-request notification is not turned on. Nick will investigate both the setting that allows a later request and the setting that turns request notifications on.

### 6. Remaining Work and Follow-up

Paul then closed the progress review. Most of the Sprint 2 user stories are substantially complete, so the team can reduce its workload next week rather than taking on new stories. He also set a working rule for that week: if a member is not continuing the shared tasks, any further development should be done on that member's own site, not in the shared repository.

The remaining work was assigned as follows:

- Vicky will change the multi-select profile fields on the registration form from drop-down lists to checkboxes, and test that the updated fields display correctly.
- Paul will confirm with the client next week whether users need to provide these profile details during registration.
- Paul will investigate the group-link defect so that a new group points to its group page.
- Yonghao will develop the participant filter, so users can be narrowed by university, interests, and similar profile fields.
- Nick will investigate how to allow a user to send a friend request again after an earlier request.
- Nick will investigate how to turn on notifications for incoming friend requests.
- Nick will update the decision file before 12:00 on 27 September 2026 and record the decisions made in this meeting.

After the meeting, every member will update their project progress, the daily stand-up record, the meeting notes, and the Communication Plan.
