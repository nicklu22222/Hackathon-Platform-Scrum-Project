# Quality Assurance




**User Story 1:**  
> As a Logged-in Participant or Event Organiser, I want to log in and log out securely so that I can access features specific to my role.

**Acceptance Criteria:**
1. Users can log in using valid account credentials.
2. Users with invalid credentials are denied access and shown an appropriate error message.
3. Logged-in users can log out securely.
4. Participants can access participant features, including viewing and registering for events.
5. Event Organisers can access participant features as well as event and attendee management features.
6. Participants cannot access Event Organiser functions.
7. Users are redirected to an appropriate page after login or logout.


### Test Cases: User Authentication & Authorization

| **Test ID** | **User Story**         | **Scenario (BDD Syntax)**                                                                                                                                                                                                                                                     | **Test Result**   | **Tested By**                       | **Test Date**   | **Comments**                     |
|-------------|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|-------------------------------------|-----------------|----------------------------------|
| TEST-101    | User registration      | **Given** a participant/organiser attempts to register for an account,<br/> **When** the participant/organiser provide all required account details,<br/> **Then** the system should successfully register the participant using the provided details.                     -  | ✅ Pass            | Nick LU, Yonghao Xu                 | 2026-09-17      | Covers AC1                       | 
| TEST-102    | User registration      | **Given** a participant/organiser attempts to register for an account, <br/>**When** the participant/organiser has already registered using the same account details, <br/>**Then** the system should display a warning message and prevent duplicate registration.           | ✅ Pass            | Nick LU, Yonghao Xu                 | 2026-09-17      | Covers AC1                       | 
| TEST-103    | Participant Login      | **Given** a  participant has successfully logged in,<br/> **When** the participant enters the website,<br/> **Then** the participants should only be granted access to the pages available to their role.                                                                     | ✅ Pass            | Nick LU, Yonghao Xu                 | 2026-09-17      | Covers AC4, AC6                  | 
| TEST-104    | Event Organiser Login  | **Given** a  organiser has successfully logged in,<br/> **When** the organiser enters the website,<br/> **Then** the organiser should be granted access to all pages and dashboard features available to the organiser role.                                                  | ✅ Pass            | Nick LU, Yonghao Xu                 | 2026-09-17      | Covers AC5                       | 
| TEST-105    | User Logout            | **Given** a user is successfully logged in,<br/> **When** the user selects the logout option,<br/> **Then** the system should log the user out and prevent access to authenticated pages until they log in again.                                                             | ✅ Pass            | Nick LU, Yonghao Xu                 | 2026-09-17      | Covers AC3                       | 
| TEST-106    | Password reset         | **Given** a user forgot his valid account's password,<br/> **When** the user selects the forgot password option and provides their registed email address,<br/> **Then** the system should send a password reset link to the user's email address that bind with the account. | ✅ Pass            | Nick LU, Yonghao Xu                 | 2026-09-17      | Covers AC1                       | 
| TEST-107    | Access Control         | **Given** a user is successfully logged in,<br/> **When** the user attempts to access a page or function outside their permissions,<br/> **Then** the system should deny access and redirect the user to a proper page.                                                       | ✅ Pass            | Xiangpeng Lai, Nick LU, Yonghao Xu  | 2026-09-17      | Covers AC6, AC7                  | 
| TEST-108    | User Login             | **Given** a registered participant/organiser is on the login page,<br/> **When** the user enters a valid email address and password and submits the login form,<br/> **Then** the system should authenticate the user, create a session and show the user as logged in.       | ✅ Pass            | Yonghao Xu                          | 2026-09-17      | Covers AC1                       | 
| TEST-109    | Login Redirect         | **Given** a registered participant/organiser has entered valid account credentials,<br/> **When** the user logs in successfully,<br/> **Then** the system should redirect a participant to the event listing page and an organiser to the organiser dashboard.                | ✅ Pass            | Yonghao Xu                          | 2026-09-17      | Covers AC7                       | 
| TEST-110    | Logout Redirect        | **Given** a user is successfully logged in,<br/> **When** the user selects the logout option,<br/> **Then** the system should redirect the user to the login page (or public home page) and no longer show the user as logged in.                                             | ✅ Pass            | Yonghao Xu                          | 2026-09-17      | Covers AC3, AC7                  | 

<br><br>
**User Story 2:**  
> As an Event Organiser, I want to create and edit hackathon events so that participants can see up-to-date event details.

**Acceptance Criteria:**
1. Only authenticated Event Organisers can access event creation and editing functions.
2. An Event Organiser can create an event with a name, description, date and time, venue, category or tag, eligibility information and maximum capacity.
3. Required fields, including event name, date and time, venue and capacity, must be completed before the event can be published.
4. The venue must be selected from the supplied venue dataset.
5. A newly published event is visible to Participants.
6. An Event Organiser can edit an existing event.
7. Updated information is displayed on the event details page after changes are saved.
8. Invalid or incomplete event information produces an appropriate validation message.


### Test Cases: Create & Edit Hackathon Event

| **Test ID** | **User Story**                 | **Scenario (BDD Syntax)**                                                                                                                                                                                                                                                                                                            | **Test Result**     | **Tested By**         | **Test Date**  | **Comments**    |
|-------------|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------|-----------------------|----------------|-----------------|
| TEST-201    | Create Event                   | **Given** a organiser is logged in and plans to create an event,<br/> **When** the organiser provide all required event detail,<br/> **then** the system should publish the event and allow participaints to view and register for it.                                                                                               | ✅ Pass              | Nick LU, Yonghao Xu   | 2026-09-17     | Covers AC3, AC5 |
| TEST-202    | Edit Event                     | **Given**an event has been published publicly and its information needs to be updated,<br/> **When** the organiser edits the event details and saves the changes,<br/> **then** the system should update the event and display the latest information to Participants.                                                               | ✅ Pass              | Nick LU, Yonghao Xu   | 2026-09-17     | Covers AC6, AC7 |
| TEST-203    | Hide/Cancel Event              | **Given**an event has been published publicly,<br/> **When** the Organiser chooses to hide/cancel the event,<br/> **then** the event should no longer be visible to Participants but should remain available to the Organiser for future editing or republishing.                                                                    | ✅ Pass              | Nick LU, Yonghao Xu   | 2026-09-17     | Covers AC5      |
| TEST-204    | Add event categories           | **Given** a logged-in Event Organiser is creating or editing an event,<br/> **When** the Organiser selects or adds a valid event category,<br/> **Then** the system should save the category and display it on the corresponding event page.                                                                                         | ✅ Pass              | Nick LU, Yonghao Xu   | 2026-09-17     | Covers AC2      |
| TEST-205    | Add event tags                 | **Given** a logged-in Event Organiser is creating or editing an event,<br/> **When** the Organiser selects or adds a valid event tags,<br/> **Then** the system should save the tags and display it on the corresponding event page.                                                                                                 | ✅ Pass              | Nick LU, Yonghao Xu   | 2026-09-17     | Covers AC2      |
| TEST-206    | Restrict event management      | **Given** a logged-in Participant,<br/> **When** the Participant attempts to access the event creation or editing page/function,<br/> **Then** the system should deny access and redirect the Participant to an appropriate page.                                                                                                    | ✅ Pass              | Yonghao Xu            | 2026-09-17     | Covers AC1      |
| TEST-207    | Missing required fields        | **Given** a logged-in Organiser is creating an event,<br/> **When** the Organiser leaves the event name, date and time, venue or capacity empty and attempts to publish,<br/> **Then** the system should prevent the event from being published and display a validation message indicating the missing fields.                      | ✅ Pass              | Yonghao Xu            | 2026-09-17     | Covers AC3, AC8 |


<br><br>
**User Story 3:**  
> As a Logged-in Participant, I want to search and filter hackathons so that I can find events matching my interests and availability.

**Acceptance Criteria:**
1. Participants can browse all published hackathon events.
2. Each event listing displays summary information, including its name, date, category and venue.
3. Participants can search for events using keywords.
4. Participants can filter events by date.
5. Participants can filter events by category or tag.
6. The event list updates to display only events matching the selected search terms and filters.
7. Participants can clear the search and filters to view all events again.
8. Participants can select an event to open its full details page.
9. A clear message is displayed when no events match the search criteria.



### Test Cases: Browse, Search & Filter Events

| **Test ID** | **User Story**                         | **Scenario (BDD Syntax)**                                                                                                                                                                                                                              | **Test Result** | **Tested By**              | **Test Date**  | **Comments**    |
|-------------|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|----------------------------|----------------|-----------------|
| TEST-301    | Search event by date                   | **Given** a logged-in participant is looking for an event,<br/> **When** the participant applies a date filter,<br/> **then** the system should display only the relevant events associated with the selected date.                                    | ✅ Pass          | Yonghao Xu                 | 2026-09-17     | Covers AC4, AC6 |
| TEST-302    | Search event by categories             | **Given** a logged-in participant is looking for an event,<br/> **When** the participant applies a categories filter,<br/> **then** the system should display only the relevant events associated with the selected categories.                        | ✅ Pass          | Yonghao Xu                 | 2026-09-17     | Covers AC5, AC6 |
| TEST-303    | Search a specific event                | **Given** a logged-in participant is looking for an event,<br/> **When** the participant searchs for an event by its name,<br/> **then** the system should display relevant events that match the entered keyword or the exact event name.             | ✅ Pass          | Yonghao Xu                 | 2026-09-17     | Covers AC3, AC6 |
| TEST-304    | Search event by using multiple filters | **Given** a logged-in participant is looking for an event,<br/> **When** the participant applies multiple filters,<br/> **then** the system should display relevant events that match all the selected filters.                                        | ✅ Pass          | Yonghao Xu                 | 2026-09-17     | Covers AC6      |
| TEST-305    | Clear all filters                      | **Given** a logged-in participant is looking for an event,<br/> **When** the participant clears all filters,<br/> **then** the system should display all events without any filters.                                                                   | ✅ Pass          | Xiangpeng Lai, Yonghao Xu  | 2026-09-17     | Covers AC7      |
| TEST-306    | Browse all events                      | **Given** a logged-in participant is on the event listing page,<br/> **When** no search keyword or filter is applied,<br/> **then** the system should display all published events and should not display hidden or unpublished events.                | ✅ Pass          | Yonghao Xu                 | 2026-09-17     | Covers AC1      |
| TEST-307    | Event summary information              | **Given** a logged-in participant is browsing the event listing page,<br/> **When** the event list is displayed,<br/> **then** each event listing should show its name, date, category and venue.                                                      | ✅ Pass          | Yonghao Xu                 | 2026-09-17     | Covers AC2      |
| TEST-308    | Search event by tags                   | **Given** a logged-in participant is looking for an event,<br/> **When** the participant applies a tag filter,<br/> **then** the system should display only the events associated with the selected tag.                                               | ✅ Pass          | Yonghao Xu                 | 2026-09-17     | Covers AC5      |
| TEST-309    | Clear search and filters               | **Given** a logged-in participant has entered a search keyword and applied filters,<br/> **When** the participant clears the search and filters,<br/> **then** the keyword field and filters should be reset and all published events displayed again. | ✅ Pass          | Yonghao Xu                 | 2026-09-17     | Covers AC7      |
| TEST-310    | Open event details                     | **Given** a logged-in participant is viewing the event list,<br/> **When** the participant selects an event,<br/> **then** the system should open the full details page of the selected event.                                                         | ✅ Pass          | Yonghao Xu                 | 2026-09-17     | Covers AC8      |
| TEST-311    | No matching events                     | **Given** a logged-in participant is looking for an event,<br/> **When** the participant enters a keyword or filters that match no events,<br/> **then** the system should display a clear message stating that no events were found.                  | ✅ Pass          | Yonghao Xu                 | 2026-09-17     | Covers AC9      |


<br><br>
**User Story 4:**  
> As a Logged-in Participant, I want to register for an event so that I can secure my spot.

**Acceptance Criteria:**
1. A logged-in Participant can register for an active event.
2. Logged-out users are asked to log in before registering.
3. A Participant cannot register for the same event more than once.
4. successful registration displays a clear confirmation message.
5. Registration or ticket information is generated and shown to the Participant.
6. The registered Participant is automatically added to the event's attendee list.
7. The registration is associated with the correct Participant account and event.
8. Registration is unavailable for events that are no longer active or have reached capacity.


### Test Cases: Event Registration

| **Test ID** | **User Story**                 | **Scenario (BDD Syntax)**                                                                                                                                                                                                                                                                                        | **Test Result** | **Tested By**        | **Test Date**  | **Comments**    |
|-------------|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|----------------------|----------------|-----------------|
| TEST-401    | Register event                 | **Given** a logged-in participant is looking to register for an active event,<br/> **When** the Participant successfully purchases a ticket,<br/> **then** the system should send the ticket and a booking confirmation notification to the Participant's registered email address.                              | ✅ Pass          | Nick LU, Yonghao Xu  | 2026-09-17     | Covers AC1, AC5 |
| TEST-402    | Register event                 | **Given** a logged-in participant is looking to register for an active event,<br/> **When** the Participant has already successfully purchased a ticket for the same event,<br/> **then** the system should display a warning message and prevent the Participant from making a duplicate booking.               | ✅ Pass          | Nick LU, Yonghao Xu  | 2026-09-17     | Covers AC3      |
| TEST-403    | Register inactive event        | **Given** a logged-in participant is looking to register for an inactive event,<br/> **When** the Participant accesses the event details page and attempts to purchase a ticket,<br/> **then** the system should prevent the Participant from purchasing a ticket by disabling the ticket purchase button.       | ✅ Pass          | Nick LU, Yonghao Xu  | 2026-09-17     | Covers AC8      |   
| TEST-404    | Check registration information | **Given** a logged-in participant has successfully registered for an event,<br/> **When** the Participant accesses their registration information page (My bookings page),<br/> **then** the system should display the registration details, including the event name, date, and ticket information.             | ✅ Pass          | Nick LU, Yonghao Xu  | 2026-09-17     | Covers AC5, AC7 |   
| TEST-405    | Register while logged out      | **Given** a user who is not logged in is viewing an active event,<br/> **When** the user attempts to register for the event,<br/> **then** the system should ask the user to log in before the registration can proceed.                                                                                         | ✅ Pass          | Yonghao Xu           | 2026-09-17     | Covers AC2      |
| TEST-406    | Registration confirmation      | **Given** a logged-in participant is registering for an active event,<br/> **When** the Participant completes the registration,<br/> **then** the system should display a clear on-screen confirmation message.                                                                                                  | ✅ Pass          | Yonghao Xu           | 2026-09-17     | Covers AC4      |
| TEST-407    | Added to attendee list         | **Given** a logged-in participant has successfully registered for an event,<br/> **When** the Organiser of that event views its attendee list,<br/> **then** the Participant should appear in the attendee list.                                                                                                 | ✅ Pass          | Yonghao Xu           | 2026-09-17     | Covers AC6      |
| TEST-408    | Registration linked correctly  | **Given** two participants have each registered for a different event,<br/> **When** each Participant views their My bookings page and the Organiser views each event's attendee list,<br/> **then** each registration should be associated only with the correct Participant account and event.                 | ✅ Pass          | Yonghao Xu           | 2026-09-17     | Covers AC7      |
| TEST-409    | Register full event            | **Given** an event has reached its maximum capacity,<br/> **When** a logged-in participant accesses the event details page and attempts to register,<br/> **then** the system should make registration unavailable for the Participant.                                                                          | ✅ Pass          | Yonghao Xu           | 2026-09-17     | Covers AC8      |

<br><br>
**User Story 5:**  
> As an Event Organiser, I want to set capacities and manage attendees so that events do not overbook.

**Acceptance Criteria:**
1. An Event Organiser can set a positive maximum participant capacity for an event.
2. The capacity can be entered when an event is created and updated when the event is edited.
3. An Event Organiser can view the list of registered attendees.
4. The system displays the number of used and remaining places.
5. Each successful registration reduces the number of available places by one.
6. When an event reaches its maximum capacity, further registrations are blocked.
7. A Participant attempting to register for a full event sees a clear “Capacity Full” notification.
8. Duplicate registration does not reduce the remaining capacity.
9. Only authorised Event Organisers can access attendee management information.

### Test Cases: Capacity & Attendee Management

| **Test ID** | **User Story**                      | **Scenario (BDD Syntax)**                                                                                                                                                                                                                                                                                                 | **Test Result**   | **Tested By**                      | **Test Date**  | **Comments**    |
|-------------|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|------------------------------------|----------------|-----------------|
| TEST-501    | Update available spots              | **Given** a logged-in Organiser wants to reduce the available capacity of an event,<br/> **When** the Organiser decreases the number of available spots,<br/> **Then** the system should update the event capacity accordingly and prevent additional Participants from registering once the new capacity is reached.     | ✅ Pass            | Nick LU, Yonghao Xu                | 2026-09-17     | Covers AC2, AC6 |
| TEST-502    | Update available spots              | **Given** a logged-in Organiser wants to reduce the available capacity of an event,<br/> **When** the Organiser decreases the vailable spots to a number that lower than the number of registered participants,<br/> **Then** the system should prevent Organizer from decreasing the available capacity of this event.   | ✅ Pass            | Nick LU, Yonghao Xu                | 2026-09-17     | Covers AC2      |
| TEST-503    | Update available spots              | **Given** a logged-in Organiser wants to increase the available capacity of an event,<br/> **When** the Organiser increases the number of available spots,<br/> **Then** the system should update the event capacity accordingly and allow additional Participants from registering before new capacity is reached.       | ✅ Pass            | Nick LU, Yonghao Xu                | 2026-09-17     | Covers AC2      |
| TEST-504    | Update available spots              | **Given** a logged-in Participant is registering for an event,<br/> **When** the participant succuessfully completes the registration,<br/> **Then** the system should decrease the number of available spots by one.                                                                                                     | ✅ Pass            | Nick LU, Yonghao Xu                | 2026-09-17     | Covers AC5      |
| TEST-505    | Registration capacity               | **Given** a logged-in Organiser has set a maximum capacity for an event,<br/> **When** the number of registered Participants reaches the maximum capacity,<br/> **Then** the system should prevent any additional participants from registering for the event.                                                            | ✅ Pass            | Nick LU, Yonghao Xu                | 2026-09-17     | Covers AC6      |
| TEST-506    | Review attendee                     | **Given** a registered Participant does not meet the event eligibility requirements,<br/> **When** the organiser removes the participant from the attendee list,<br/> **Then** the system should remove the participant's registration and update the number of available spots accordingly.                              | ✅ Pass            | Nick LU, Yonghao Xu，Xiangpeng Lai  | 2026-09-17     | Covers AC3      |
| TEST-507    | Invalid capacity                    | **Given** a logged-in Organiser is creating or editing an event,<br/> **When** the Organiser enters a capacity of zero, a negative number or a non-numeric value,<br/> **Then** the system should reject the value and display an appropriate validation message.                                                         | ✅ Pass            | Yonghao Xu                         | 2026-09-17     | Covers AC1      |
| TEST-508    | Set capacity on creation            | **Given** a logged-in Organiser is creating a new event,<br/> **When** the Organiser enters a valid maximum capacity and publishes the event,<br/> **Then** the system should save the capacity and display it for the event.                                                                                             | ✅ Pass            | Yonghao Xu                         | 2026-09-17     | Covers AC2      |
| TEST-509    | View attendee list                  | **Given** an event has registered Participants,<br/> **When** the logged-in Organiser opens the attendee list of the event,<br/> **Then** the system should display all Participants registered for the event.                                                                                                            | ✅ Pass            | Yonghao Xu                         | 2026-09-17     | Covers AC3      |
| TEST-510    | Display used and remaining places   | **Given** an event has a maximum capacity and some registrations,<br/> **When** the event is viewed,<br/> **Then** the system should display the number of used and remaining places, matching the actual number of registrations.                                                                                        | ✅ Pass            | Yonghao Xu                         | 2026-09-17     | Covers AC4      |
| TEST-511    | Capacity full notification          | **Given** an event has reached its maximum capacity,<br/> **When** a logged-in Participant attempts to register for the event,<br/> **Then** the system should display a clear "Capacity Full" notification.                                                                                                              | ✅ Pass            | Yonghao Xu                         | 2026-09-17     | Covers AC7      |
| TEST-512    | Duplicate registration capacity     | **Given** a logged-in Participant has already registered for an event,<br/> **When** the Participant attempts to register for the same event again,<br/> **Then** the system should reject the registration and the number of remaining places should stay unchanged.                                                     | ✅ Pass            | Yonghao Xu                         | 2026-09-17     | Covers AC8      |
| TEST-513    | Restrict attendee management        | **Given** a logged-in Participant,<br/> **When** the Participant attempts to access the attendee management page or information,<br/> **Then** the system should deny access and redirect the Participant to an appropriate page.                                                                                         | ✅ Pass            | Yonghao Xu                         | 2026-09-17     | Covers AC9      |


<br><br>
**User Story 6:**  
> As a Participant, I want to view hackathon venues on an interactive map so that I can check event locations visually.

**Acceptance Criteria:**
1. Participants can access an interactive venue map.
2. All venues from the supplied dataset are displayed on the map.
3. Each venue is displayed using a distinct location marker.
4. Each marker is positioned at the correct venue location.
5. Selecting a marker displays an information window containing the venue name and address.
6. Venue information shown on the map matches the supplied dataset.
7. Event details pages display the matching venue name.
8. Users can zoom and move around the map.
9. If the map or venue data cannot be loaded, an appropriate error message is displayed.

### Test Cases: Interactive Venue Map

| **Test ID** | **User Story**            | **Scenario (BDD Syntax)**                                                                                                                                                                                                              | **Test Result**  | **Tested By**  | **Test Date**  | **Comments**         |
|-------------|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------|----------------|----------------|----------------------|
| TEST-601    | Display Venue Markers     | **Given** a user is viewing the venue map,<br/> **When** the map is loaded,<br/> **Then** the system should display a marker for each available hackathon venue.                                                                       | ✅ Pass           | Yonghao Xu     | 2026-09-17     | Covers AC1, AC2, AC3 |
| TEST-602    | View Venue Information    | **Given** a user is viewing the venue map,<br/> **When** the user selects a venue marker,<br/> **Then** the system should display an information window containing the venue name and address.                                         | ✅ Pass           | Yonghao Xu     | 2026-09-17     | Covers AC5           |
| TEST-603    | Map Marker Persistence    | **Given** a user is interacting with the venue map,<br/> **When** the user zooms or moves around the map,<br/> **Then** the venue markers should remain visible at their correct locations.                                            | ✅ Pass           | Yonghao Xu     | 2026-09-17     | Covers AC8           |
| TEST-604    | Marker Location Accuracy  | **Given** a user is viewing the venue map,<br/> **When** the map is loaded,<br/> **Then** each venue marker should be positioned at the location given for that venue in the supplied dataset.                                         | ✅ Pass           | Yonghao Xu     | 2026-09-17     | Covers AC4           |
| TEST-605    | Venue Data Consistency    | **Given** a user is viewing the venue map,<br/> **When** the user selects each venue marker,<br/> **Then** the venue name and address shown in the information window should match the supplied dataset.                               | ✅ Pass           | Yonghao Xu     | 2026-09-17     | Covers AC6           |


<br><br>
**User Story 7:**  
> As an Event Organiser, I want to add chronological activities to an event schedule so that participants know the event timeline.

**Acceptance Criteria:**
1. Only an authenticated Event Organiser can create or edit an event schedule.
2. An Event Organiser can add multiple activities to an event.
3. Each activity includes a name, start time and end time.
4. Required activity fields must be completed before the activity can be saved.
5. An activity's end time must be later than its start time.
6. Activities must fall within the overall date and time of the associated event.
7. The Event Organiser can edit existing schedule activities.
8. The Event Organiser can remove activities from the schedule.
9. Activities are automatically displayed in chronological order based on their start times.
10. Participants can view the complete schedule on the event details page.
11. Updates to the schedule are displayed to Participants after being saved.
12. If an activity contains invalid or incomplete information, an appropriate validation message is displayed.


### Test Cases: Event Schedule

| **Test ID** | **User Story**               | **Scenario (BDD Syntax)**                                                                                                                                                                                                                                                         | **Test Result**    | **Tested By**          | **Test Date**   | **Comments**     |
|-------------|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------|------------------------|-----------------|------------------|
| TEST-701    | Add event activities         | **Given** an Organiser is logged in and managing an event schedule,<br/> **When** the Organiser provides an activity name, start time, and end time and saves the activity,<br/> **Then** the system should successfully add the activity to the event schedule.                  | ✅ Pass             | Nick LU, Yonghao Xu    | 2026-09-17      | Covers AC3       |
| TEST-702    | Display event activities     | **Given** an event has a published schedule,<br/> **When** a Participant accesses the corresponding event page,<br/> **Then** the Participant should be able to view all scheduled activities in chronological order.                                                             | ✅ Pass             | Nick LU, Yonghao Xu    | 2026-09-17      | Covers AC9, AC10 |
| TEST-703    | Invalid Activity Time        | **Given** an Organiser is adding or editing an activity,<br/> **When** the Organiser sets the end time earlier than the start time,<br/> **Then** the system should prevent the activity from being saved and display an appropriate validation message.                          | ✅ Pass             | Nick LU, Yonghao Xu    | 2026-09-17      | Covers AC5, AC12 |
| TEST-704    | Edit Event Activity          | **Given** an Organiser has already added an activity to the event schedule,<br/> **When** the Organiser edits the activity details and saves the changes,<br/> **Then** the system should update the activity with the latest information.                                        | ✅ Pass             | Nick LU, Yonghao Xu    | 2026-09-17      | Covers AC7       |
| TEST-705    | Restrict schedule management | **Given** a logged-in Participant,<br/> **When** the Participant attempts to create or edit an event schedule,<br/> **Then** the system should deny access and redirect the Participant to an appropriate page.                                                                   | ✅ Pass             | Yonghao Xu             | 2026-09-17      | Covers AC1       |
| TEST-706    | Add multiple activities      | **Given** an Organiser is logged in and managing an event schedule,<br/> **When** the Organiser adds several activities and saves each one,<br/> **Then** all the activities should be added to the event schedule.                                                               | ✅ Pass             | Yonghao Xu             | 2026-09-17      | Covers AC2       |
| TEST-707    | Missing activity fields      | **Given** an Organiser is adding or editing an activity,<br/> **When** the Organiser leaves the activity name, start time or end time empty and saves,<br/> **Then** the system should prevent the activity from being saved and display an appropriate validation message.       | ✅ Pass             | Yonghao Xu             | 2026-09-17      | Covers AC4, AC12 |
| TEST-708    | Activity outside event time  | **Given** an Organiser is adding or editing an activity,<br/> **When** the Organiser sets the activity time outside the overall date and time of the event,<br/> **Then** the system should prevent the activity from being saved and display an appropriate validation message.  | ✅ Pass             | Yonghao Xu             | 2026-09-17      | Covers AC6, AC12 |
| TEST-709    | Remove event activity        | **Given** an Organiser has already added an activity to the event schedule,<br/> **When** the Organiser removes the activity,<br/> **Then** the activity should no longer appear in the event schedule.                                                                           | ✅ Pass             | Yonghao Xu             | 2026-09-17      | Covers AC8       |
| TEST-710    | Schedule updates visible     | **Given** an Organiser has edited and saved an activity in a published schedule,<br/> **When** a Participant accesses the corresponding event page,<br/> **Then** the Participant should see the updated activity information.                                                    | ✅ Pass             | Yonghao Xu             | 2026-09-17      | Covers AC11      |




