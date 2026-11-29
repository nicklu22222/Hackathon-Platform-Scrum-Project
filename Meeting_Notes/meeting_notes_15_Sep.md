# Stand-up Meeting Minutes

## Meeting Attendance

| Team Member | Role | Stand-Up Attendance | Notes / Reason for Absence |
| --- | --- | --- | --- |
| Xiangpeng Lai | Scrum Master / Developer | Present | --- |
| AKHMAD JAMALUDDIN AL HUSAINI | Product Owner / Developer | Present | --- |
| Nick Lu | Developer | Present | --- |
| Vicky Lin | Developer | Present | --- |
| Yonghao Xu | Testing Leader / Developer | Present | --- |

## Meeting Details

- **Meeting type:** Stand-up Meeting
- **Date:** 15 September 2026
- **Host of meeting:** Paul (Scrum Master)
- **Attendees:** Vicky, Nick, Yonghao (Testing Leader), Akhmad (Product Owner)

## Meeting Purpose

The meeting focused on reviewing progress from the previous week, demonstrating the venue map, event registration, ticketing, and user-role functionality, identifying defects and access-control issues, and assigning the remaining development, quality assurance, and documentation work so the website is functionally complete by Friday.

## Key Discussion Points

### 1. Venue Map Implementation

Vicky demonstrated the venue map she had built with Leaflet. Each venue appears as a marker, and selecting a marker shows that venue's name and address.

The team discussed whether the venue labels on the map could open the corresponding event detail pages. Vicky clarified that the current map is drawn in code. It is not connected to a live external API, and the markers are not yet linked to real event detail pages. Paul confirmed that a live API connection is not required for the client's assessment. Links from the map labels to the relevant event pages can still be added later if they can be done without that API.

### 2. Event Categories, Tags, and Ticket Limits

Yonghao reported that event categories and tags had been configured according to the Sprint requirements. He also demonstrated the ticket-purchase limits. One email address can purchase only one ticket for an event, and a total ticket capacity can be set for that event.

The team tested these controls with a total limit of three tickets. Duplicate-registration prevention and the ticket-availability check both worked: once the configured limit is reached, the same participant cannot register again.

Registration is also limited by the ticket sales window. The team verified that a participant cannot register for an event that has already expired, or for an event whose ticket sales have not started. In the configuration discussed, the purchase period opens one month before the event. The team also confirmed that an attendee cannot register without an account, because the guest-registration setting in FN10 is turned off.

Akhmad reported that he had implemented some of the related requirements directly, while most of the booking behaviour can already be provided by the existing EventIn plugin. He will keep investigating how the plugin applies these rules so the team does not rebuild behaviour it already provides.

Paul clarified two requirement points in this discussion. A connection to a real external API is not required. Under the current requirements, every organiser can edit every event, rather than being limited to the events they created.

### 3. Event Registration and Attendee Records

The team walked through ticket registration settings and the attendee list. Yonghao explained that specific attendee columns have to be enabled before a booking is recorded properly. He tested the configuration and confirmed that if the two required columns, attendee name and email, are left closed, the system does not generate a QR code and the ticket does not appear in the attendee list.

That setting also exposed a defect. When the name and email fields are not enabled, the attendee is missing from the list. When they are enabled, the form can accept names and email addresses that are not the user's real account details. Entering that arbitrary information can create an extra user account, including accounts with random names. The team noted that these fields are expected to stay linked to the logged-in account, so random values should not be accepted as a normal registration path. Random names and emails can still be used while testing, which is how the extra-account behaviour was found. Paul asked for the defect to be logged for investigation, and he suggested that the form may only need the attendee name, because the email is already held on the user account.

Akhmad will correct the attendee-list defect and stop registration from creating extra accounts, while keeping the working duplicate-registration and ticket-limit controls.

### 4. User Roles and Access Permissions

Nick presented the role-management work. He created Hackathon Manager, Organiser, and Subscriber roles, with Subscriber used on the participant side. The Hackathon Manager role can create and edit events, manage attendance, and view event settings. He confirmed that the role-based access controls were in place and that he had tested login for these users.

Paul questioned whether a separate Hackathon Manager role is needed. The existing Participant and Organiser roles may be enough for the current requirements, so the team will check that role against the requirements before adding further permissions.

Two access problems remain. Nick reported difficulty assigning different rights to users on the profile grid group page. A participant can also still see organiser-related areas in the dashboard, including booking and plugin functions that a participant should not use. Paul and Nick agreed that those areas should stay visible to organisers and be hidden from participants. Paul asked Nick to check the code-level restrictions as well, so a user's role limits access to plugin functions and not only the visible menu.

Nick will correct the participant dashboard visibility, including the booking-area filtering, and update the related user story in the project tracking system. Paul then demonstrated account creation for a participant and showed that a new user can select a role during registration.

### 5. Sign-up, Login, and Navigation

Paul tested registration, login, password authentication, password reset, and the event booking flow. A new user cannot register with an email address that is already stored in the system. After the account exists, the user can log in and purchase a ticket. Paul and Akhmad also worked through a failed login on one test account and stepped through password authentication until that account could sign in.

Akhmad suggested adding a sign-up button on the login page, so a new user does not have to leave that page to create an account. Paul noted that this depends on whether the Customize Custom Login Page Customizer plugin can change the login page in that way. The team will check the plugin before treating the button as committed work.

Paul will continue testing role and access permissions, and he will redesign the navigation bar so participants and organisers see the links that match their role after login.

### 6. Quality Assurance, Defects, and Task Assignment

The team agreed that the website must work as a complete flow by Friday. Quality assurance and bug fixing come before any demonstration video. The video will be recorded after the site is functionally complete.

Paul assigned the immediate work as follows:

- Yonghao will run quality assurance across the implemented website features and confirm that each feature behaves correctly before Friday. He will also update this stand-up record in the markdown file as soon as possible.
- Nick will hide organiser-only dashboard areas from participants, including the booking area that participants can currently see.
- Akhmad will fix the defect where an attendee does not appear in the attendee list unless the attendee name and email settings are enabled, and he will stop registration from creating extra accounts when arbitrary details are entered.
- Paul will test role and access permissions and redesign the post-login navigation bar for participants and organisers.
- Vicky will review the client feedback on the PEP discussion and identify the documentation that needs to change.

Every team member will update current tasks in the project management system, add the new development, testing, and defect tasks to the backlog, and post problems, test results, and progress in the WeChat group. The attendee-list defect, the unexpected account creation, and the dashboard-visibility issue must be recorded in the Defect Log.

### 7. Documentation

The team had been concentrating on the website, so the GitHub documentation still needs to be revised against the client feedback. Vicky will review the PEP discussion feedback first and list the sections that need more detail. All team members will then update the relevant documents over the weekend. Demonstration videos stay on hold until the Friday functionality target has been met.
