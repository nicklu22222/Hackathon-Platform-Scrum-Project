# Quality Assurance

<div align="center">
  <img width="128" height="128" alt="backlog" <img width="128" height="128" alt="backlog" src="../etc/quality-assurance.png" />
  <br><br>
</div>

In Scrum, quality is built into the work performed during each Sprint rather than being deferred to a separate testing phase. Each Sprint should produce a usable product increment that satisfies the **Acceptance Criteria** for every relevant User Story (for the Sprint) and contributes to meeting the team's **Definition of Done (DoD)**. 

> **Important:** Testing should be planned and performed as part of Sprint execution rather than being left until the end of the Sprint. The purpose of this artefact is to document the team's approach to testing and the results of testing performed during the project.

---

## QA Guidelines in Scrum SDLC

Quality assurance is an ongoing activity throughout Sprint execution. Testing should be used to verify that the functionality developed:

- Satisfies the **Acceptance Criteria** defined for every relevant User Story (for the Sprint).
- Works as expected under relevant usage scenarios.
- Identifies defects or unexpected behaviour early.
- Contributes to satisfying the team's **Definition of Done**.

Teams can use approaches such as **Behaviour-Driven Development (BDD)** to structure test scenarios. 

---

## **Acceptance Criteria**

Acceptance Criteria (AC) describe the conditions that a User Story must satisfy to meet its specific functional and user requirements.
Acceptance Criteria should be defined and clarified before development of the User Story begins, ideally during backlog refinement and/or Sprint Planning.
Acceptance Criteria are primarily defined by the **Product Owner**, with input from stakeholders and Developers where appropriate.

---

## **Acceptance Criteria vs Definition of Done (DoD)**

| **Aspect** | **Acceptance Criteria** | **Definition of Done (DoD)** |
|---|---|---|
| **Scope** | Specific to an individual User Story | Applies consistently to work considered Done by the Scrum Team |
| **Purpose** | Ensures the User Story meets its specific requirements | Ensures the Increment meets the team's agreed quality and completeness standard |
| **Focus** | What the particular User Story must achieve | The overall standard that work must satisfy to be considered Done |
| **Example** | "User can reset their password using an email link." | "Code is tested, reviewed and meets the team's agreed quality standards." |

> **Note:** The purpose and importance of the Definition of Done are explained in the **Product Backlog** artefact. This QA Strategy focuses on how testing contributes to satisfying the Acceptance Criteria and the Definition of Done.

---

## Test Case Documentation Format

Teams should document relevant test scenarios using a structured format.
A useful format is **BDD syntax** (Behaviour Driven Development):
> **Given** `[Initial condition]`, **When** `[Action performed]`, **Then** `[Expected outcome]`

### Test Case Format

| **Test ID** | **User Story** | **Scenario (BDD Syntax)** | **Test Result** | **Tested By** | **Test Date** | **Comments** |
|---|---|---|---|---|---|---|
| TEST-XXX | `[User Story]` | **Given** `[Condition]`, **When** `[Scenario]`, **Then** `[Expected Behaviour]` | `[Pass/Fail]` | `[Tester]` | `[YYYY-MM-DD]` | `[Notes]` |

---

## Tracking Testing Progress

The **Test Case Documentation Table** should be kept up to date throughout Sprint execution.
Teams should:

- Record the outcome of tests after they are performed.
- Record failed tests and the relevant defect or issue.
- Retest functionality after defects have been addressed.
- Ensure that testing outcomes are considered when determining whether the relevant User Story satisfies its Acceptance Criteria and the team's Definition of Done.

---

## Example: Smart Parking System QA Documentation

### Acceptance Criteria for User Story

**User Story:**  
> As a user, I want to make an online parking reservation so that I can secure a parking spot in advance.

**Acceptance Criteria:**

1. Users must be able to select a parking lot and reserve an available spot.
2. The system must prevent double booking of a reserved spot.
3. A confirmation email should be sent after a successful booking.

### Test Cases: Booking a Parking Spot

| **Test ID** | **User Story** | **Scenario (BDD Syntax)** | **Test Result** | **Tested By** | **Test Date** | **Comments** |
|---|---|---|---|---|---|---|
| TEST-101 | Online Booking | **Given** a parking spot is available, **When** a user selects the spot and confirms the reservation, **Then** the system should successfully book the spot and send a confirmation email. | ✅ Pass | @alex | 2025-02-28 | Confirmation email received. |
| TEST-102 | Online Booking | **Given** a parking spot is already booked, **When** another user tries to reserve the same spot, **Then** the system should prevent the booking and display an appropriate error message. | ✅ Pass | @maria | 2025-02-28 | Double booking prevented. |
| TEST-103 | Payment Gateway | **Given** a user has entered valid payment details, **When** the user completes the transaction, **Then** the payment confirmation should be recorded successfully. | 🔄 In Progress | @james | 2025-03-01 | Awaiting API integration. |

#### Test Result Legend:
✅ Pass / Completed
❌ Fail
🔄 In Progress
⏳ Not Tested / Pending

---
