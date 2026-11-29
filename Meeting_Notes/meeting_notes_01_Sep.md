# Stand-up Meeting Minutes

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
- **Date:** 1 September 2026
- **Host of meeting:** Paul (Scrum Master)
- **Attendees:** Vicky, Nick, Yonghao (Testing Leader), Akhmad (Product Owner)

## Meeting Purpose

The meeting focused on revising the team's development approach after the first experience with WordPress, reassigning work by user story, reviewing task dependencies, refining the Definition of Done, and updating the relevant GitHub documentation and communication plan.

## Key Discussion Points

### 1. WordPress Development Strategy

Paul reported that WordPress was more complex than the team had expected, and that building pages in WordPress was different from traditional coding. The team agreed that the work requires a full-stack approach. Separate front-end, back-end, and database roles are not practical for this project, particularly because there is no dedicated back-end or database developer for the current sprint work.

To give every developer direct experience with the tool, the team agreed that each developer would take one user story, corresponding to one page, during the first week. The aim is for developers to learn WordPress by completing real pages rather than by dividing the same page across several people. Paul shared a diagram of the website structure during the meeting so the team could see how the pages fit together.

The interactive map page will be postponed. It is more complex than the other pages, and its data and API requirements are not yet settled. The team set a working target of completing two user stories in the first week and five user stories in total once the team is more familiar with WordPress.

The team also agreed not to spend a long time on detailed UI design at this stage. Paul and Akhmad noted that mockups are useful for understanding how a page should work, but design work is different from implementation and could delay learning WordPress. Paul and Yonghao discussed using a web UI tool so a page layout can be shown to the team in a form that is easier to review than code alone. The group agreed to keep the emphasis on project documentation. The implemented website contributes only a small part of the assessment, so documentation of progress, including defect records, is as important as building pages. Akhmad suggested using a bug report to show development progress, and Vicky confirmed that she would maintain the user story section of the wiki documentation.

### 2. User Story and Page Structure

The team agreed to assign work by user story rather than by the earlier split into front-end, back-end, and database tasks in the Sprint Backlog. One user story corresponds to one page, and one developer will own that story, so ownership stays clear.

Paul asked whether the event management page and the event activity management page could be merged. Vicky and Akhmad preferred to keep them separate, because combining them would make the page more complicated. The team therefore decided to leave the two pages separate.

The team considered several ways to cover seven user stories with five developers:

- One option was to put two developers on each selected story. Paul and Nick volunteered to work together on one story. Yonghao noted that pairing could finish about three pages in the first week and about six pages by the second week. Under that option, two developers would take US1 (sign-in, sign-up, and login) and two would take US2 (event creation). Yonghao volunteered to take responsibility for US2.
- Paul and Akhmad then argued that sharing one story would not give each person enough experience with WordPress. They proposed that each developer complete one user story independently in the first week.

The team adopted the second approach for the first week: one developer per user story. They will try this arrangement first and can change it during the week if a story is blocked or too large for one person. The Sprint Backlog remains the place where individual tasks and progress are recorded. Developers should review the tasks they are given and change the task sequence themselves where the order does not match the work.

### 3. User Story Dependencies

The main dependency discussed was between event creation and the map. Creating an event in US2 produces the event content that the map view in US6 needs to display, so US6 depends on US2. The team agreed to record this kind of dependency in the notes section of the GitHub tracking board.

Paul clarified that a dependency does not mean the second page must wait until the first page is finished. If the data structure is agreed first, developers can work on related pages at the same time. Where a dependency does block progress, the developer should consult the Scrum Master rather than waiting without raising the issue.

### 4. Roles and Responsibilities

Because each developer will work across the page, its behaviour, and its data, the team agreed to record **Developer** as the development role for every team member in the Roles and Responsibilities document. The same responsibility statement can be used for each developer entry. Scrum roles, such as Scrum Master and Product Owner, can still be shown alongside the developer role when the role allocation changes.

Individual user story assignments will not be written into that document. They will be managed in the Sprint Backlog. Vicky will update the Roles and Responsibilities document in the GitHub repository after the meeting. Paul will also check with the client whether this way of updating the role documentation is acceptable.

### 5. Sprint Backlog and Progress Tracking

Paul reassigned the tasks during the meeting and asked each developer to review the assigned user story and adjust the task sequence if needed. Developers should update those sequences directly in the Sprint Backlog, and any task that has started should be marked **In Progress**. Significant changes should also be reported in the team WeChat group.

Progress, blockers, and defects should be recorded in the Defect Log. Questions about task dependencies should be raised with the Scrum Master.

### 6. Definition of Done

Akhmad had prepared a draft Definition of Done and proposed adding it to `product-backlog.md` as a checklist. The team reviewed the draft and agreed on the checks that apply to this project:

- The required functionality is implemented and connected to the appropriate data.
- Relevant unit testing and integration testing have been completed. A unit test checks behaviour within one page. An integration test checks how a change on one page affects other pages.
- The functionality has been tested in the major browsers.
- Identified defects have been recorded and addressed appropriately.
- Relevant project and technical documentation has been updated.
- The completed functionality is in a releasable state and can be demonstrated. System testing and the product demonstration are treated as one releasable outcome rather than as two separate gates.

Paul confirmed that code-quality metrics are not required for this project and should be left out unless the client requirements ask for them. The team will also check the client requirements so the Definition of Done matches what will actually be reviewed. Akhmad will add the agreed draft to `product-backlog.md`.

### 7. Communication Plan

The team agreed to record this kind of meeting as a **stand-up meeting** in the Communication Plan. Short daily stand-ups will be held in the WeChat group. They do not need to be scheduled as separate formal meetings.
