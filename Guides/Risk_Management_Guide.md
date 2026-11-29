# Risk Management and Monitoring

<div align="center">
  <img width="128" height="128" alt="backlog" <img width="128" height="128" alt="backlog" src="../etc/risk.png" />
  <br>
</div>

Risk management in Scrum is a **continuous activity**. Rather than waiting until the end of a project to deal with problems, the Scrum Team should identify significant risks early, assess their potential impact, and take appropriate action during Sprint execution.

The purpose of this artefact is to provide a **lightweight Risk Register** that allows your team to:

- Identify and assess significant project risks.
- Decide how each risk will be managed.
- Document the planned mitigation or other response.
- Monitor risks throughout the project and update their status when circumstances change.
- Maintain visibility of risks that could affect a Sprint or the overall project.

For this project, the aim is to demonstrate that your team understands **proactive risk management integration with Scrum activities**.

---

## Risk Assessment Framework

Each significant risk should include the following information:

| **Element** | **What to Document** |
|---|---|
| Risk Statement | Describe the risk using **Action → Consequence → Impact**. |
| Justification | Explain briefly why the team considers this a significant risk. |
| Related User Story / Feature | Identify the user story or feature affected by the risk, where applicable. Use `Project-wide` if the risk is not associated with a specific feature. |
| Probability | Likelihood that the risk will occur. For this project, use values such as 10%, 20%, 30%, etc. |
| Impact | Severity if the risk occurs, using a 0–10 scale. |
| Exposure | Probability × Impact. |
| Response Strategy | How the team intends to manage the risk. |
| Mitigation / Response Plan | Actions the team will take to reduce the probability or impact of the risk, or otherwise manage it. |
| Documented / Updated In | When the risk was first documented or subsequently updated, e.g., Project Initiation, Sprint 1, or Sprint Retrospective. |

### Risk Response Strategies

| **Risk Response** | **Description** |
|---|---|
| **Accept** 🟢 | The team consciously accepts the risk and will monitor it. |
| **Mitigate** 🟡 | Take proactive action to reduce the probability or impact of the risk. |
| **Avoid** 🔴 | Change the approach so that the risk is eliminated. |
| **Transfer** 🔵 | Shift responsibility or impact of the risk to an external party or service, where appropriate. |

> **Important:** Risk management is primarily **proactive**. A mitigation action may be undertaken before a risk occurs. A contingency or fallback plan is different: it describes what the team will do if the risk actually materialises (even after having applied the 'mitigation' or other risk response strategy proactively).

---

## Risk Management Throughout the Sprint

The Risk Register is a **living artefact**. It should not be created once and then forgotten. Risks may be identified or reassessed during normal Scrum activities, for example:

| **Scrum Activity** | **How Risk Management Can Be Incorporated** |
|---|---|
| Project Initiation / Sprint Planning | Identify significant risks, assess them and plan appropriate responses. |
| Stand-up Meetings | Discuss significant emerging risks or changes to existing risks when relevant. |
| Sprint Execution | Implement planned mitigation actions and monitor whether risks are changing. |
| Sprint Showcase / Review | Consider whether significant risks affected the Sprint outcome or future work. |
| Sprint Retrospective | Reflect on how effectively risks were managed and identify improvements where appropriate. |

Whenever a significant risk is identified, reassessed, mitigated, or otherwise changes, update the Risk Register accordingly.

The **"Documented / Updated In"** field should indicate when the relevant information was added or updated. For example:

- `Project Initiation`
- `Sprint 1`
- `Sprint 1 Retrospective`
- `Sprint 2`

This demonstrates that risk management is a **continuous Scrum activity**, rather than a one-time planning exercise.

---

### Risks and User Stories

Where a risk affects a particular user story or feature, identify the relevant user story in the **Related User Story / Feature** field of the Risk Register.

For example:

> `US3 – View Available Parking Slots`

This helps the team understand which planned work may be affected by the risk.

However, **not every risk needs to be associated with a specific user story**. Some risks may affect the entire project or Sprint. In such cases, use:

> `Project-wide`

### Risk Mitigation as Part of Normal Sprint Work

Many risks can be managed through tasks that are already part of delivering a user story.

For example, if a user story depends on an external API that may be unavailable, the team might include a task to implement a temporary mock API or caching mechanism.

In this situation:

- The **risk is recorded in the Risk Register**.
- The **mitigation work is represented as a task** associated with the relevant user story.
- The task is estimated in the normal way if estimation is required.

If mitigating a risk requires substantial independent work that cannot reasonably be represented as part of an existing user story, the team may represent that work separately in the appropriate backlog.

> **Do not assign story points to the risk itself.** Story points estimate the effort/complexity of work. If responding to a risk requires significant work, estimate the **mitigation work**, not the risk.

There is therefore no single required way to represent mitigation work. The important requirement is that the **risk is visible in the Risk Register and the planned response is actionable and traceable**.

---

## Risk Register Template

Use the following template to document the significant risks identified by your team.

<table>
<tr>
<th>Risk ID</th>
<th>Risk Statement</th>
<th>Related User Story </th>
<th>Probability (0-99.99%)</th>
<th>Impact (1-10)</th>
<th>Exposure</th>
<th>Documented / Updated In</th>
</tr>

<tr>
<td>RXXX</td>
<td><i>[Action → Consequence → Impact]</i></td>
<td><i>[User Story / Feature / Project-wide]</i></td>
<td>XX%</td>
<td>X</td>
<td>Probability × Impact</td>
<td><i>[Project Initiation / Sprint X / Sprint X Retrospective]</i></td>
</tr>

<tr>
<td colspan="7"><b>Risk Justification:</b> <i>[Why is this a significant risk?]</i></td>
</tr>

<tr>
<td colspan="7"><b>Response Strategy:</b> 🟢 Accept / 🟡 Mitigate / 🔴 Avoid / 🔵 Transfer</td>
</tr>

<tr>
<td colspan="7"><b>Mitigation / Response Plan:</b> <i>[Actions the team will take to manage the risk]</i></td>
</tr>
</table>

> **Note:** The **Mitigation / Response Plan** and **Justification** should contain the relevant information across the row rather than creating unnecessary empty cells.

---

## Example: Smart Parking System Risk Register

The following example illustrates how a significant risk could be documented.

<table>
<tr>
<th>📌 Risk ID</th>
<th>Risk Statement</th>
<th>Related User Story / Feature</th>
<th>Probability</th>
<th>Impact</th>
<th>Exposure</th>
<th>Documented / Updated In</th>
</tr>

<tr>
<td>R101</td>
<td><i>Delayed API key approval from the payment provider → Payment integration cannot be tested on time → Sprint delivery may be delayed.</i></td>
<td><i>US4 – Make Parking Payment</i></td>
<td>70%</td>
<td>8</td>
<td>5.6</td>
<td><i>Sprint 1 Planning</i></td>
</tr>

<tr>
<td colspan="7">
<b>Risk Justification:</b>
The payment feature depends on an external service. A delay in obtaining access could prevent integration testing and affect the Sprint outcome.
</td>
</tr>

<tr>
<td colspan="7">
<b>Response Strategy:</b> 🟡 <b>Mitigate</b>
</td>
</tr>

<tr>
<td colspan="7">
<b>Mitigation / Response Plan:</b>
Follow up with the provider at the beginning of the Sprint; use a mock API for early integration testing; escalate the issue if access is not received within the agreed timeframe.
</td>
</tr>
</table>

---

## Example of a Risk Identified During Sprint Execution

A risk does not have to be identified at the beginning of the project. For example, during a Sprint 1 stand-up, the team may discover that the external parking API is responding very slowly. If this could affect the Sprint Goal, the team should assess the issue as a risk and update the Risk Register.

<table>
<tr>
<th>📌 Risk ID</th>
<th>Risk Statement</th>
<th>Related User Story / Feature</th>
<th>Probability</th>
<th>Impact</th>
<th>Exposure</th>
<th>Documented / Updated In</th>
</tr>

<tr>
<td>R102</td>
<td><i>External parking API may remain unstable → Live parking availability cannot be reliably displayed → Sprint Goal may be compromised.</i></td>
<td><i>US3 – View Available Parking Slots</i></td>
<td>60%</td>
<td>9</td>
<td>5.4</td>
<td><i>Sprint 1 Stand-up</i></td>
</tr>

<tr>
<td colspan="7">
<b>Risk Justification:</b>
The issue was observed during Sprint execution and could affect multiple features that depend on live parking data. If the instability continues, the Sprint Goal may be compromised.
</td>
</tr>

<tr>
<td colspan="7">
<b>Response Strategy:</b> 🟡 <b>Mitigate</b>
</td>
</tr>

<tr>
<td colspan="7">
<b>Mitigation / Response Plan:</b>
Implement a temporary mock API and caching mechanism so that development and testing can continue while the external API issue is investigated. Monitor the API during the remainder of the Sprint and reassess the risk if the situation changes.
</td>
</tr>
</table>

If the team later discusses the risk during the Sprint Retrospective and changes its mitigation approach, the Risk Register should be updated again.

---
