# Daily Stand-up Meeting

<div align="center">
  <img width="128" height="128" alt="backlog" <img width="128" height="128" alt="backlog" src="../etc/meeting.png" />
  <br><br>
</div>

The **Daily Scrum (often referred to as the Daily Stand-up)** is an important Scrum event used by the Developers to inspect progress towards the **Sprint Goal** and adapt their plan where necessary. In a typical industry Scrum project, the Daily Scrum is held **every working day** and is normally a short meeting of approximately **15 minutes**. It is not intended to be a lengthy status-reporting meeting or a session for detailed problem-solving. If a specific issue requires further discussion, the relevant team members should discuss it separately after the Daily Scrum.

The Daily Scrum helps the team:

- Understand what has been completed since the previous Daily Scrum.
- Coordinate the work that needs to be completed next.
- Identify blockers, dependencies and other issues that may affect Sprint progress.
- Make problems visible early rather than discovering them near the end of the Sprint.
- Identify issues that may require further action to protect the Sprint Goal.

### Daily Stand-up in This Project

Team members worked on this project **part-time** alongside other commitments. Requiring a traditional Daily Scrum every working day would therefore be impractical for many teams. For this project, teams are expected to conduct **one or two stand-up meetings per week**, depending on their agreed team availability and communication plan. The terminology **"Daily Stand-up"** is retained because this is the standard Scrum terminology. However, for this project, the ceremony is adapted to the students' part-time availability. The meeting questions are therefore also adapted to the frequency of the meetings.

### Industry Daily Standup vs This Project

In a project where the Scrum team meets every working day, the traditional questions would be expressed as:

1. **What did I do yesterday?**
2. **What will I do today?**
3. **Do I have any blockers?**

For this project, teams may meet only once or twice per week. Therefore, teams could should therefore use the following questions:

1. **What have I completed since the last stand-up?**
2. **What will I work on before the next stand-up?**
3. **Do I have any blockers or issues?**
4. **Are there any significant actions or follow-ups I need to take?**

---

## Why Document the Stand-up Meetings in This Project?

In industry Scrum projects, teams do **not normally maintain a detailed written transcript of every Daily Scrum**. The Daily Scrum is primarily a communication and coordination event.

For this project, the stand-up meeting is documented for **educational and project accountability purposes**.

Documenting the meetings helps team members:

- Understand the purpose and operation of the Daily Scrum.
- Practise communicating concise progress updates.
- Make individual progress, blockers and planned work visible to the team.
- Ensure that all team members regularly participate in the Scrum process.
- Identify participation or contribution problems during the project rather than only at the end.
- Identify blockers and issues early enough for the team to take corrective action.
- Provide evidence that Scrum ceremonies are actually being conducted as planned.

The purpose is **not** to turn the Daily Stand-up into a bureaucratic reporting exercise.

The documentation should provide sufficient evidence of the team's participation and progress without attempting to record every conversation that takes place during the meeting.

> **Important:** Attendance at a stand-up meeting does not by itself demonstrate equal contribution. The purpose of documenting the stand-up is to provide visibility of each member's participation, progress, blockers and commitments so that the team can identify and address participation or contribution problems during project execution.

---

## Stand-up Meeting Format and Guidelines

Each participant should provide a concise update covering the following:

1. **What have I completed since the last stand-up?**
2. **What will I work on before the next stand-up?**
3. **Do I have any blockers or issues?**
4. **Are there any significant actions or follow-ups I need to take?**

The meeting should remain short and focused.

- Ensure all team members are aware of the agreed stand-up timing.
- Have the Sprint Backlog and relevant issue tracking system available.
- Keep the stand-up to approximately **15–30 minutes**.
- Use a timekeeper where necessary to keep the meeting focused.
- Avoid detailed problem-solving during the stand-up.
- If an issue requires detailed discussion, arrange a separate discussion with the relevant team members.
- Ensure blockers and significant issues are made visible.
- Identify appropriate follow-up actions where required.
- Continue monitoring Sprint progress against the Sprint Goal.

---

## Identifying and Managing Slippage

The Daily Stand-up should not simply become a process where team members repeatedly report that the same task or user story is delayed. For example, if a user story expected to be completed early in the Sprint continues to be reported as delayed at multiple stand-up meetings, the team should identify the reason for the slippage and determine what action is required.

Repeated slippage may:

- Reduce the likelihood of achieving the Sprint Goal.
- Require changes to how the team executes the remaining Sprint work.
- Create dependencies or blockers for other team members.
- Create a project risk that needs to be monitored.
- Require discussion with the Product Owner and Scrum Master if the Sprint Goal may be compromised.

The purpose of the Daily Stand-up is therefore not merely to **report the delay**, but to make the problem visible early enough for the team to **inspect, adapt and take appropriate action**.

---

## From Stand-up Issues to Key Decisions and Actions

Not every issue mentioned during a stand-up needs to become a separate 'Key Decision or an Action' SDLC artefact entry. Routine progress updates and minor issues can simply be discussed and resolved by the team. However, if a **significant issue, blocker, decision or action** is identified during a stand-up and requires tracking to closure, it should be documented in the **Key Decisions and Actions** artefact. When documenting the item in the Key Decisions and Actions artefact, clearly identify that it originated from a specific stand-up meeting.

For example:

> **Source:** Daily Stand-up – 2026-08-18

The corresponding Key Decisions and Actions entry should identify:

- The issue or action identified.
- The team member responsible for resolving it.
- The expected completion date.
- The current status.
- Any relevant follow-up information.

Where an action is required to protect the Sprint Goal, the team should ensure that it has a **realistic completion date within the Sprint delivery cycle** so that the issue can be addressed before it compromises the Sprint outcome.

### Example

A team member reports during the Tuesday stand-up that an API required for their user story is not working.

The team determines that this is a significant blocker.

The team should:

1. Record the issue in the stand-up log.
2. Create a corresponding entry in the **Key Decisions and Actions** artefact.
3. Identify the responsible team member.
4. Set an appropriate completion date within the Sprint.
5. Track the status until the issue is resolved.
6. Follow up on the issue during subsequent stand-ups as necessary.

The Key Decisions and Actions entry could therefore look like:

| Date | Source / Stakeholder | Key Decision / Action | Impact on Project | Owner | Status | Actioned Date | Notes / Follow-up |
|---|---|---|---|---|---|---|---|
| 2026-08-18 | Daily Stand-up – 2026-08-18 | Investigate and resolve API integration failure affecting US-003. | May delay completion of US-003 and affect the Sprint Goal if not resolved. | @alex | In Progress | - | Follow up at the next stand-up. Must be resolved within the current Sprint. |

---

## When an Issue Becomes a Risk

A significant issue identified during a stand-up may also indicate a **project risk** if its consequences could affect future project outcomes. For example, if the team discovers that an external API may remain unavailable for several days, this is not only a current blocker but may also create a risk that the Sprint Goal cannot be achieved. In such cases, the team should consider whether the issue should also be recorded and monitored through the **Risk Management** artefact.

The same issue may therefore have relationships with more than one SDLC artefact:

> **Stand-up Log** → records when and how the issue was identified  
>
> **Key Decisions and Actions** → tracks the required action to closure  
>
> **Risk Management** → tracks the potential future impact if the issue represents a significant risk

---

## When the Sprint Goal May Be Compromised

If a significant issue identified during a stand-up could reasonably compromise the **Sprint Goal**, the team should not simply continue reporting the problem at subsequent stand-ups. The issue should be brought to the attention of the **Product Owner and Scrum Master** so that the appropriate way forward can be discussed.

The resulting significant decision should be documented in the **Key Decisions and Actions** artefact, including:

- The source of the issue.
- The decision made by the relevant Scrum roles.
- The impact on the Sprint.
- The person responsible for any resulting action.
- The status and expected completion date.
- Any required follow-up.

This ensures that important Sprint-level decisions are visible and traceable rather than being lost within informal meeting discussions.

---

## Stand-up Log Template

Each stand-up meeting should be documented below.

### 📅 Date: YYYY-MM-DD

| **Team Member** | **Completed Since Last Stand-up** | **Planned Before Next Stand-up** | **Blockers / Issues** | **Significant Actions / Follow-ups** |
|---|---|---|---|---|
| @username | What was completed since the previous stand-up? | What will be worked on before the next stand-up? | Mention any blockers or significant issues | Record significant actions or follow-ups |

> **Note:** If a significant action requires tracking to closure, record the action in the **Key Decisions and Actions** artefact rather than maintaining a separate action-item log in this document.

---

## Example: Smart Parking System

### 📅 Date: 2026-08-18

| **Team Member** | **Completed Since Last Stand-up** | **Planned Before Next Stand-up** | **Blockers / Issues** | **Significant Actions / Follow-ups** |
|---|---|---|---|---|
| @alex | Completed login validation and unit tests. | Complete parking reservation API integration. | API authentication is returning an error. | Investigate API authentication issue. Track in Key Decisions and Actions. |
| @maria | Completed reservation screen UI. | Connect reservation screen to backend API. | Waiting for API authentication issue to be resolved. | Coordinate with Alex after API issue is resolved. |
| @james | Completed parking-space database schema. | Implement parking availability query. | None. | None. |

The API authentication issue should not simply be reported again at every subsequent stand-up. Because it is a significant blocker, it should be recorded in the **Key Decisions and Actions** artefact, assigned to an owner and tracked to closure.

---

## Documentation Expectations

The stand-up documentation should be updated **as part of the normal project execution process**, rather than being completed retrospectively at the end of the Sprint. For example, if a stand-up is held on Tuesday, the corresponding stand-up record should be updated promptly after the meeting so that the project documentation accurately reflects what occurred. The client may monitor the SDLC artefacts during the project to check whether the documented Scrum activities are consistent with the team's agreed Communication Plan and actual project execution. The objective is to ensure that students understand the purpose of the Daily Scrum, participate consistently, identify problems early, and take appropriate action to protect successful Sprint outcomes.
