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
- **Date:** 8 September 2026
- **Host of meeting:** Paul (Scrum Master)
- **Attendees:** Vicky, Nick, Yonghao (Testing Leader), Akhmad (Product Owner)

## Meeting Purpose

The meeting focused on reviewing weekly progress on the WordPress event management website. Team members demonstrated completed and in-progress work, including event browsing, event creation, registration controls, and user authentication. The team also identified plugin limitations, integration gaps, and functionality that may be unavailable because of cost, then revised task assignments and documentation in response to client feedback.

## Key Discussion Points

### 1. Event Browsing, Search, and Filtering

Paul demonstrated the event browsing page he had built and connected to the EventIn plugin. The page supports browsing, searching, and filtering events, and it reads event data managed through the plugin. He explained that the page functions themselves were complete.

Only one event was available during the demonstration. Other test events had recently been deleted from the system by Yonghao, so Paul could not show search and filter behaviour across a larger set of events. His next step is to link this page to the login and sign-up functionality.

### 2. Event Creation, Capacity, and Venue Mapping

Yonghao explained his work on event creation and management through the WordPress dashboard using the EventIn plugin. He and Paul confirmed that an organiser can create, edit, and manage events directly in the event dashboard. A separate custom interface is not required for this part of the work. The plugin already provides capacity management and attendee tracking, including the ability to view an attendee list.

Because those features are already available, the team noted that several related user stories may be able to share one implementation. User stories 2, 4, and 5 were identified as candidates to merge, provided each requirement is still clearly addressed and documented.

A remaining access-control requirement was also identified. WordPress rules still need to distinguish one organiser's account from another, so that events created by one organiser are not visible to, or manageable by, other organisers. Those permissions must be configured and tested.

Yonghao then asked about linking a venue to an event. Paul clarified that the team is not implementing the map plugin at this time. That work corresponds to user story 6 or 7, and the required venue-mapping and other paid plugin features may not be available under the project's cost restrictions. The team agreed to leave this functionality out until the available options and assessment requirements are clearer, and to reassess the related approach and task assignments.

### 3. Event Registration and Duplicate Prevention

Akhmad demonstrated two registration controls he had implemented:

- A login restriction, written as a snippet, that redirects a user who is not logged in to the login page before they can use participant-only registration functionality.
- A check intended to stop a participant from registering for the same event more than once.

The login restriction was working. The duplicate-registration and ticket-limit behaviour could not be fully tested or demonstrated, because the event registration button and ticket display were not yet available on the page. Yonghao clarified that ticket functionality depends on a specific plugin, which the team is still investigating.

### 4. User Authentication and Roles

Nick presented his work on user sign-up and login. He created two test accounts, one for an organiser and one for a participant, so the team could check access rights. Both accounts could be created and signed in with email and password authentication.

The difficulty was the set of roles WordPress actually offers. The accounts could be given roles such as Subscriber and Customer, but WordPress did not provide labels that match the project's organiser and participant roles. Nick will create new user groups and assign each role only the access it needs.

Paul noted that the team has decided to use the existing event management plugin rather than build this behaviour from scratch. That decision is what makes it possible to combine some user stories into a single solution.

### 5. Dependencies and Integration

Vicky reported that she had been waiting for the event and registration pages to be finished before continuing. The functions assigned to her depend on those pages, so she could not proceed usefully while they were still incomplete.

The discussion treated this as a wider risk: features built separately may not connect when they are brought together. Connection problems between different parts of the project need to be recorded as risks. The team agreed that everyone should become familiar with the relevant WordPress and EventIn behaviour, coordinate work that depends on other pages, and avoid developing features in isolation without confirming how they fit the rest of the website.

Defects and integration problems found during development are to be entered in the Defect Log. Yonghao will add the current defect. New integration and plugin-related risks, including the difficulty of connecting separately developed parts, are to be added to the Risk Management document.

### 6. Sprint Tasks, Story Points, and Documentation

Paul reported client feedback that the project files were not detailed enough, and that the tasks needed to be redesigned. He will reassign all tasks against the revised requirements, update the story points for user stories whose scope or implementation has changed, and share the updated assignments in the team WeChat group.

The team also agreed on the documentation that needs to be brought into line with that feedback:

- Every team member will read the client feedback and add more detailed explanations to the project documentation.
- Every team member will review and update the Communication and Escalation Strategy.
- Every team member will check the Risk Management file and add anything still missing for the areas they own. Yonghao will lead the risk file update, including the new risk around connecting different parts of the project.
- The Defect Log is the place to record errors and bugs found during development.

Vicky also found that the Roles and Responsibilities document does not include a quality assurance testing role. Yonghao volunteered to take on the QA responsibilities.
