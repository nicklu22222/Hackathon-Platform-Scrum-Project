# Sprint Retrospective

<div align="center">
  <img width="128" height="128" alt="backlog" <img width="128" height="128" alt="backlog" src="../etc/retrospective.png" />
  <br><br>
</div>

A **Sprint Retrospective** is a Scrum event in which the Scrum Team reflects on how the previous Sprint went and identifies ways to improve the team's quality and effectiveness. The Scrum Guide identifies the purpose of the Sprint Retrospective as **planning ways to increase quality and effectiveness**. The Scrum Team inspects how the Sprint went with respect to individuals, interactions, processes, tools and the Definition of Done. The team discusses what went well, what problems were encountered, and how those problems were or were not resolved. The team then identifies the most helpful changes to improve its effectiveness and addresses the most impactful improvements as soon as possible. The Retrospective is therefore not simply a meeting to discuss what happened in the previous Sprint. Its main purpose is to **learn from the Sprint and adapt how the team works in the future**.

---

## Why Is the Sprint Retrospective Important?

The Sprint Retrospective provides the Scrum Team with an opportunity to:

- Reflect on how effectively the team worked during the Sprint.
- Identify practices and behaviours that contributed positively to the Sprint.
- Identify problems, inefficiencies, communication issues and other areas for improvement.
- Consider whether Scrum events and practices were being used effectively.
- Identify the most helpful improvements that can make the team more effective.
- Agree on practical changes to implement in the next Sprint.
- Continuously improve the way the team works rather than repeating the same problems in subsequent Sprints.

---

## Sprint Retrospective in This Project

In professional Scrum projects, Scrum does not prescribe a particular format for documenting the outcomes of a Sprint Retrospective. Teams may use meeting notes, collaboration tools, project-management tools, boards or other mechanisms to retain useful information and track improvements. For this project, the Retrospective is documented to help students understand and practise this important Scrum ceremony.

Documenting the Retrospective also provides visibility of:

- Each team member's participation in the ceremony.
- The team's reflection on its Sprint execution.
- Problems and successes identified by the team.
- Improvements that the team has agreed to implement.
- Whether significant improvement actions are subsequently followed through.

> **Important:** The purpose of documenting the Retrospective is not to record every discussion that takes place during the meeting. Focus on the significant observations, learnings and improvements that are relevant to how the team will work in future Sprints.

---

## Sprint Retrospective Format

### Overview

| Category | Details |
|----------|---------|
| **Sprint** | Sprint XX |
| **Date** | YYYY-MM-DD |
| **Meeting Facilitator** | Scrum Master / Team Member |
| **Goal of the Meeting** | Reflect on the Sprint and identify ways to improve team effectiveness |
| **Attendees** | List all team members who participated |
| **Absentees** | @username — [Reason / Advanced Notice: Yes/No] |

All team members are expected to participate in the Sprint Retrospective.

**Absentees:** Record any team member who did not attend and indicate whether advance notice was provided. If everyone attended, record **None** for this item.

The facilitator should ensure that the discussion remains constructive and focused on **improving the team's way of working**, rather than assigning blame to individual team members.

---

### ✅ What Went Well

Identify practices, behaviours, decisions or activities that contributed positively to the Sprint.

Examples may include:

- Effective communication between team members.
- Good use of Scrum ceremonies.
- Effective task allocation.
- Successful collaboration between different areas of development.
- Clear User Stories and Acceptance Criteria.
- Effective testing practices.
- Successful completion of Sprint objectives.
- Practices that helped the team identify and resolve problems early.

#### Example

- ✅ Team members communicated blockers early through the stand-up meetings.
- ✅ User Stories were sufficiently detailed before development commenced.
- ✅ Code reviews helped identify defects before Sprint completion.

---

### ⚠️ What Could Have Been Improved?

Identify areas where the team experienced difficulties or where its way of working could be improved. Focus on **processes, practices and team interactions**, rather than simply identifying individual mistakes.

Consider areas such as:

- Team collaboration and communication.
- Effectiveness of Scrum ceremonies.
- Sprint Planning and preparation.
- Daily Stand-up effectiveness.
- Sprint Backlog and task management.
- Estimation and task allocation.
- User Story and Acceptance Criteria clarity.
- Backlog refinement.
- Testing and quality assurance practices.
- Configuration management and version control.
- Timeliness of completing Sprint work.
- Management of blockers and dependencies.
- Team participation and coordination.

#### Example

- ⏳ Some Daily Stand-ups exceeded the agreed time limit.
- ⏳ Several User Stories did not have sufficiently clear Acceptance Criteria before development started.
- ⏳ Testing activities were concentrated towards the end of the Sprint rather than being performed throughout the Sprint.

---

### 💡 What Did We Learn?

The team should consider what the identified successes and problems tell them about their way of working.

For example:

- What caused the problem?
- Why did the existing process not prevent or identify the problem earlier?
- What practice should the team continue?
- What practice should the team change?
- What should the team do differently in the next Sprint?

This section helps the team move from simply identifying problems to understanding **why they occurred and how the team can improve**.

#### Example

The team learned that leaving testing until the final days of the Sprint increased pressure on team members and made it difficult to resolve defects before the Sprint ended. The team should therefore integrate testing into the development of each User Story rather than treating testing as a final Sprint activity.

---

## Retrospective Improvement Items

The team should identify the **most helpful and practical improvements** that it intends to implement. Not every issue discussed during the Retrospective needs to become an improvement item. The team should focus on improvements that are likely to have a meaningful positive effect on its effectiveness. A Retrospective improvement should describe something the team intends to **change or improve**, rather than simply restating a problem.

| **Improvement ID** | **Area for Improvement** | **Improvement to Implement** | **Expected Benefit** | **Sprint to Apply** |
|---|---|---|---|---|
| RI-01 | Daily Stand-ups | Keep stand-ups within the agreed time limit and move detailed problem-solving to separate discussions. | Improve communication efficiency. | Sprint 2 |
| RI-02 | Acceptance Criteria | Review Acceptance Criteria before beginning development of each User Story. | Reduce ambiguity and rework. | Sprint 2 |
| RI-03 | Testing | Begin testing as part of User Story development rather than leaving testing until the end of the Sprint. | Identify and resolve defects earlier. | Sprint 2 |

---

## Tracking Significant Improvement Actions

Some Retrospective improvement items may require a specific team member to take responsibility for implementing the improvement. Where an improvement requires **significant follow-up, an assigned owner, a completion date, or status tracking**, it should also be recorded in the **Key Decisions and Actions** artefact. The Key Decisions and Actions entry should clearly identify the source as the relevant Sprint Retrospective.

For example:

| Date | Source / Stakeholder | Key Decision / Action | Impact on Project | Owner | Status | Actioned Date | Notes / Follow-up |
|---|---|---|---|---|---|---|---|
| 2026-08-18 | **Sprint Retrospective – Sprint 1** | Introduce an Acceptance Criteria checklist before development begins on each User Story. | Reduce ambiguity and rework in Sprint 2. | @alex | In Progress | - | **Retrospective Improvement Item RI-02.** Review effectiveness during Sprint 2 Retrospective. |

This creates a clear relationship between the two artefacts:

> **Sprint Retrospective** → identifies and agrees on the improvement.  
>
> **Key Decisions and Actions** → tracks significant improvement actions to completion.

Not every improvement needs to be entered separately into Key Decisions and Actions. Improvements that can be implemented immediately as part of the team's normal way of working do not necessarily require a separate tracking entry.

---

## Risks Identified During the Retrospective

A Retrospective may identify a problem or observation that represents a **significant project risk**. The Retrospective should not be used as a second Risk Register. If a significant risk is identified or an existing risk changes, the relevant information should be recorded or updated in the **Risk Management** artefact. The Retrospective identifies lessons and improvements. The Risk Management artefact remains the authoritative location for tracking project risks.

For example:

> During the Retrospective, the team identifies that its continued reliance on an unstable external API could affect the completion of future Sprint work.

The team should update the appropriate Risk Management entry rather than maintaining a separate risk record in this Retrospective document.

---

## Relationship with Other SDLC Artefacts

| Artefact | Purpose |
|---|---|
| **Sprint Retrospective** | Reflect on the completed Sprint and identify the most helpful improvements to the team's way of working. |
| **Key Decisions and Actions** | Track significant decisions and actions, including Retrospective Improvement Items that require follow-up, to closure. |
| **Risk Management** | Record and monitor significant project risks identified during the Retrospective or other project activities. |

---

## 🏗️ Smart Parking System — Sprint 1

## Overview

| Category | Details |
|----------|---------|
| **Sprint** | Sprint 1 |
| **Date** | 2026-08-18 |
| **Meeting Facilitator** | Scrum Master |
| **Goal of the Meeting** | Identify how the team can improve its effectiveness in Sprint 2 |
| **Attendees** | @alex, @maria, @james, @priya, @daniel |

---

## What Went Well

- ✅ Team members regularly attended the agreed stand-up meetings.
- ✅ Major blockers were communicated early.
- ✅ Frontend and backend team members coordinated effectively.
- ✅ Most planned User Stories were completed within the Sprint.

---

## What Could Have Been Improved

- ⏳ Some Daily Stand-ups exceeded the agreed time limit.
- ⏳ Some User Stories did not have sufficiently clear Acceptance Criteria before development started.
- ⏳ Testing was concentrated towards the end of the Sprint.
- ⏳ One significant blocker was not escalated early enough.

---

## What Did We Learn?

The team identified that unclear Acceptance Criteria resulted in rework during development.

The team also recognised that delaying testing until the end of the Sprint increased pressure and reduced the time available to resolve defects.

---

## Retrospective Improvement Items

| **Improvement ID** | **Area for Improvement** | **Improvement to Implement** | **Expected Benefit** | **Sprint to Apply** |
|---|---|---|---|---|
| RI-01 | Acceptance Criteria | Review Acceptance Criteria before development starts. | Reduce ambiguity and rework. | Sprint 2 |
| RI-02 | Testing | Integrate testing into User Story development throughout the Sprint. | Identify defects earlier. | Sprint 2 |
| RI-03 | Stand-ups | Keep stand-ups within the agreed time limit and move detailed discussions outside the stand-up. | Improve communication efficiency. | Sprint 2 |

RI-01 and RI-02 require follow-up and are therefore also recorded in the **Key Decisions and Actions** artefact as significant **Sprint 1 Retrospective Improvement Items**.

---
