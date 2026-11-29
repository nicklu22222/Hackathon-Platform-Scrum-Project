# Burn-down Chart

<div align="center">
  <img width="128" height="128" alt="backlog" <img width="128" height="128" alt="backlog" src="../etc/burn-down-chart.png" />
  <br><br>
</div>

A **Burn-down Chart** is a visual Scrum tool used to track the progress of work during a Sprint. It shows the **remaining Story Points associated with the User Stories committed to the Sprint** and provides the Scrum Team with a simple way to assess whether it is progressing towards the Sprint Goal. The Burn-down Chart is not simply a chart prepared for reporting purposes. It is a **project execution and inspection tool** that helps the team identify potential delays, blockers or other problems while there is still time remaining in the Sprint to respond appropriately.

### Why is a Burn-down Chart Important?

A Burn-down Chart helps the Scrum Team **inspect Sprint progress while the Sprint is in progress**. By comparing the actual remaining Story Points with the expected trend, the team can identify whether progress is broadly on track or whether there may be issues requiring attention. For example, if the actual remaining Story Points remain significantly above the ideal trend for several days, this may indicate that:

- User Stories are taking longer than expected.
- User Stories are blocked.
- The team has underestimated the effort required.
- Development or testing activities are taking longer than expected.
- Dependencies are affecting progress.
- The team may be at risk of not achieving the Sprint Goal.

---

## What Does the Burn-down Chart Track?

The Burn-down Chart tracks **only the remaining Story Points associated with the User Stories committed to the Sprint**. It does **not** track:

- Hours worked.
- Estimated hours remaining.
- Individual tasks.
- Number of tasks completed.
- Number of User Stories completed.

Tasks are used by the Scrum Team to implement User Stories, but the Burn-down Chart measures the **remaining Story Points of the User Stories**. More importantly, **Story Points are assigned only to User Stories**, not to the individual Tasks used to implement them. Tasks may be broken down and assigned to team members, but they are not separately estimated in Story Points; this avoids double-counting effort and keeps the team's velocity and Burn-down Chart focused on the delivery of User Stories.

---

## Key Components of a Burn-down Chart

- **X-Axis:** Sprint Days (Day 1 to Day 14 for a 2-week Sprint).
- **Y-Axis:** Remaining Story Points.
- **Ideal Burn-down Line:** A reference line showing the expected reduction in remaining Story Points if the planned Sprint work progresses at a steady rate.
- **Actual Burn-down Line:** The actual remaining Story Points during the Sprint.

The actual Burn-down Line does **not** have to follow the Ideal Burn-down Line exactly. Real projects rarely progress in a perfectly linear manner. The important consideration is whether the team understands significant deviations from the expected trend and takes appropriate action where necessary.

---

## Interpreting the Burn-down Chart

### Ideal Burn-down Line

The Ideal Burn-down Line provides a reference for how the remaining Story Points would reduce if Sprint work progressed at a relatively steady rate. It is a **reference**, not a requirement for the team to follow exactly.

### Actual Burn-down Line

The Actual Burn-down Line represents the team's actual remaining Story Points. The actual line may:

- Remain above the ideal line for a period.
- Drop more quickly when larger User Stories are completed.
- Remain unchanged when no User Story is completed.
- Change more rapidly towards the end of the Sprint.

These variations are normal. However, a persistent or significant deviation from the expected trend should prompt the team to investigate why progress is different from what was expected.

---

## What Should the Team Do When Progress Deviates?

If the Actual Burn-down Line remains significantly above the Ideal Burn-down Line, the team should investigate the reason. Possible questions include:

- Is a User Story blocked?
- Is the User Story taking longer than estimated?
- Are there technical dependencies?
- Is testing delaying completion?
- Are team members unavailable?
- Was the Story Point estimate reasonable?
- Is the team experiencing a recurring process problem?

The team should discuss significant issues during appropriate Scrum activities, such as the **Daily Stand-up**, and take corrective action where appropriate. If the issue is significant enough to threaten the Sprint Goal, the team should follow the appropriate escalation and decision-making process. 

> **Important:** The Actual Burn-down Line should reflect what actually happened. Teams should not change historical data simply to make the chart appear closer to the Ideal Burn-down Line.

---

## How to Create and Update the Burn-down Chart

### 1. Set up the chart

At the beginning of the Sprint:

- Identify the User Stories committed to the Sprint.
- Determine the total Story Points for those User Stories.
- Record the starting number of remaining Story Points.
- Create the Ideal Burn-down Line.
- Set the X-Axis to represent the Sprint days.
- Set the Y-Axis to represent Remaining Story Points.

---

### 2. Update the Actual Burn-down

Update the Actual Burn-down regularly during the Sprint. When a User Story is completed according to the agreed **Definition of Done**, its Story Points are no longer counted as remaining work.

For example:

> If the Sprint starts with User Stories totalling 18 Story Points and a completed User Story is worth 3 Story Points, the remaining work becomes 15 Story Points.

The Burn-down Chart should therefore represent the **remaining Story Points of User Stories that have not yet been completed**.

---

### 3. Inspect the trend

The team should regularly look at the Burn-down Chart and consider:

- Is the team making reasonable progress towards the Sprint Goal?
- Is the remaining work reducing as expected?
- Are there persistent periods where the remaining work does not change?
- Are there significant deviations from the expected trend?
- Are blockers or other problems affecting progress?

The purpose is to identify problems **while there is still time to respond**, rather than discovering at the end of the Sprint that planned work cannot be completed.

---

### 4. Take appropriate action

If the Burn-down Chart indicates that the team may be falling behind, the team should investigate and respond appropriately.

Possible actions may include:

- Resolving blockers.
- Reallocating work within the Scrum Team where appropriate.
- Addressing technical dependencies.
- Clarifying User Stories or Acceptance Criteria.
- Improving collaboration between team members.
- Escalating significant issues to the Product Owner and Scrum Master where appropriate.

The team should remain focused on achieving the **Sprint Goal** and completing the planned Sprint work to the required quality. If the team completes the planned Sprint work before the end of the Sprint, the team should verify that the intended Sprint outcome has been satisfactorily achieved and that the completed work meets the **Definition of Done**. The team should **not automatically add unrelated backlog items simply because capacity remains**.

---

## Relationship with Other Scrum Artefacts

The Burn-down Chart should be used together with other Scrum activities rather than as a standalone measurement.

| Scrum Activity / Artefact | Relationship with Burn-down Chart |
|---------------------------|-----------------------------------|
| **Daily Stand-up** | Team members discuss progress and blockers; the Burn-down Chart provides a visual indication of overall Sprint progress. |
| **Sprint Backlog** | Provides the User Stories and associated Story Points from which remaining Sprint work is determined. |
| **Key Decisions and Actions** | Significant issues identified through Burn-down analysis may result in decisions or actions that require tracking to closure. |
| **Risk Management** | A significant issue identified through Burn-down analysis may represent a project risk that needs to be recorded and monitored. |
| **Sprint Retrospective** | The team can reflect on Burn-down trends and identify improvements to estimation, planning, collaboration or Sprint execution. |

---

## Burn-down Chart for Sprint 1 — Smart Parking System

Assume the User Stories committed to Sprint 1 have a total estimate of **18 Story Points**.

| Day | Actual Remaining Story Points |
|-----|------------------------------|
| 1   | 18 |
| 2   | 17 |
| 3   | 16 |
| 4   | 14 |
| 5   | 13 |
| 6   | 11 |
| 7   | 9 |
| 8   | 7 |
| 9   | 6 |
| 10  | 4 |
| 11  | 3 |
| 12  | 2 |
| 13  | 1 |
| 14  | 0 |

The team starts the Sprint with **18 Story Points of remaining work** and reaches **0 remaining Story Points** by the end of Day 14.

---

## Example Representation of a Burn-down Chart

![Example Burn Down Chart](../etc/burn_down_chart_example.jpg)

---
