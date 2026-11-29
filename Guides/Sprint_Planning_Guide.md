# Sprint Planning

<div align="center">
  <img width="128" height="128" alt="backlog" <img width="128" height="128" alt="backlog" src="../etc/sprint_planning.png" />
  <br><br>
</div>

**Sprint Planning** is a key Scrum event in which the Scrum Team establishes a shared understanding of what the Sprint should achieve and develops a plan for delivering the work.

In a typical Scrum project, Sprint Planning involves:

1. Understanding the Product Backlog and the value and priority of the available work.
2. Defining a clear **Sprint Goal**.
3. Selecting Product Backlog items that support the Sprint Goal.
4. Estimating the effort involved.
5. Breaking User Stories into manageable Tasks.
6. Developing a plan for delivering the Sprint outcome.

The purpose of Sprint Planning is therefore not simply to select work. It helps the team develop a **shared understanding of the Sprint outcome, the work required and how that work can be delivered**.

---

## Steps in Sprint Planning

| **Step** | **What the Team Does** |
|---|---|
| 1 - Understand the Sprint Outcome | Review the User Stories and requirements provided for the Sprint. Ensure that everyone understands what each User Story is intended to achieve, its Acceptance Criteria, how it contributes to the intended Sprint outcome, and any dependencies or technical considerations. |
| 2 - Establish a Shared Understanding of the Sprint Goal | Although the Sprint outcome is predefined in this controlled Scrum process, the team should understand **what the Sprint is intended to achieve and why the planned User Stories contribute to that outcome**. |
| 3 - Select and Estimate the User Stories | Estimate the User Stories using **Story Points**. Teams may use techniques such as Planning Poker, T-Shirt Sizing, Bucket System, etc. The important principle is that estimation is a **team activity**. Team members should discuss the complexity, uncertainty, dependencies and technical considerations before reaching a consensus. The team should discuss complexity, uncertainty, dependencies and technical considerations before reaching a consensus. |
| 4 - Break Down User Stories into Tasks | Break each User Story into the Tasks required for implementation. Tasks may include design, development, database implementation, API integration, testing, documentation and configuration. Tasks should be sufficiently clear that team members understand the work required to complete the User Story. |
| 5 - Develop the Sprint Backlog | Transfer the estimated User Stories and associated Tasks to the **Sprint Backlog**. Note any relevant dependencies or blockers. |
| 6. Adapt Sprint Scope When Necessary | During Sprint execution, if circumstances change and the planned scope may no longer be achievable, the team discusses the situation with the Product Owner and may negotiate scope adjustments while protecting the Sprint Goal. |

---

## Sprint Planning in This Project — Controlled Scrum

In this project, Scrum is executed as a **controlled process** so that all teams can focus on learning and applying Scrum SDLC practices consistently. As part of this controlled process, the client provides the intended outcomes and User Stories for each Sprint. These User Stories have been designed to be achievable by a team of approximately 4–6 students. Consequently, some activities that would normally take place during Sprint Planning are limited or predefined in this project:

| Typical Scrum Activity | Project Application |
|---|---|
| Review and prioritise the Product Backlog with the Product Owner | Largely predefined by the client |
| Define the Sprint Goal | Sprint outcome is provided as part of the controlled process |
| Select User Stories | User Stories for the Sprint are generally predefined (by the Client before Sprint 1) |
| Estimate User Stories | **Performed by the team** |
| Break User Stories into Tasks | **Performed by the team** |
| Develop the Sprint Backlog | **Performed by the team** |
| Adapt Sprint scope when circumstances change | **Performed by the team** (Only if necessary during Sprint execution) |

Therefore, although teams do not independently determine the entire Sprint scope, **Sprint Planning remains an important activity**. The team still needs to understand the User Stories, estimate their relative effort, identify the work required to implement them, allocate responsibilities and develop a shared understanding of how the Sprint outcome can be achieved.

---

## Why User Story Estimation Matters

Even though the client has already determined the intended Sprint outcomes, teams are required to estimate the User Stories using **Story Points**. The purpose is not to determine how many hours the team should work or to guarantee that a particular number of Story Points will be completed. Instead, estimation helps the team:

- Understand the relative complexity and effort of the User Stories.
- Identify User Stories that may require more investigation or coordination.
- Compare the complexity of different User Stories.
- Develop a shared understanding of the work.
- Understand the team's capacity and progress as Sprint execution proceeds.
- Develop estimation experience that can be applied to future Scrum projects.

> **Important:** Story Points are a relative measure of effort and complexity. They should not be converted directly into hours.

---

## Adapting During Sprint Execution

The fact that the intended Sprint outcome and User Stories are predefined does **not** mean that software development will always proceed exactly according to plan.

Unexpected circumstances can occur, including:

- Technical difficulties.
- Dependencies that take longer than expected.
- Unrealistic effort estimates.
- Integration problems.
- Testing difficulties.
- Unforeseen technical complexity.
- Team availability issues.

Many of these circumstances could be relevant for teams who are learning to execute a project using Scrum for the first time (and more so with effort estimates, wherein the team's initial Story Point estimates for User Stories may turn out to be higher or lower than expected as the team gains a better understanding of the work. This is normal, particularly for teams new to estimation, and should be used as a learning opportunity rather than treated as an error or failure). The team should therefore **inspect progress throughout the Sprint** rather than waiting until the end to discover that planned work may not be achievable. For example:

> If the team notices through its Daily Stand-ups, Sprint Backlog and Burn-down Chart that progress is significantly behind expectations, it should investigate the reason and determine whether the intended Sprint outcome remains achievable.

---

### Reconsidering Sprint Scope

The User Stories provided for a Sprint should generally be treated as important to achieving the intended Sprint outcome. However, if significant problems arise and the team determines that completing every planned User Story may not be possible, the team should **not simply remove User Stories independently**.

Instead, the team should:

1. Identify the problem early.
2. Assess the likely impact on the Sprint Goal.
3. Discuss the situation with the **Product Owner and Scrum Master** where appropriate.
4. Consider the value and importance of the remaining User Stories.
5. Use appropriate prioritisation techniques, such as **MoSCoW**, if scope negotiation becomes necessary.
6. Determine whether some User Stories can be treated as **Should Have** or **Could Have** without compromising the Sprint Goal.
7. Document significant decisions and actions in the **Key Decisions and Actions** artefact.

The purpose of this process is **not to avoid completing planned work**. Most teams should still expect to deliver the intended Sprint outcome.

Rather, it demonstrates an important Scrum principle:

> **When circumstances change, the team should inspect the situation and adapt rather than continuing with an unrealistic plan until the end of the Sprint.**

---

### Using Value Prioritisation

If scope negotiation becomes necessary, the team should consider the **value of the User Stories in relation to the Sprint Goal**, rather than simply dropping the easiest or most difficult User Story. 
For example, if several User Stories contribute incrementally to the same feature area, the team may be able to argue that:

- Some User Stories are essential to achieving the Sprint Goal (**Must Have**).
- Some provide additional value but could be deferred (**Should Have**).
- Some provide useful additional functionality but are not essential (**Could Have**).

Any such change should be discussed and agreed with the Product Owner rather than being made unilaterally by the development team.

---

## Sprint Planning Outcome

At the end of Sprint Planning, the team should have:

- A clear understanding of the intended Sprint outcome.
- A shared understanding of the User Stories.
- Story Point estimates for the User Stories.
- User Stories broken down into Tasks.
- An initial Sprint Backlog.
- An understanding of potential dependencies, risks and blockers.

Note that Task ownership does not need to be assigned during Sprint Planning. During Sprint execution, Developers should self-manage the allocation of Tasks based on availability, expertise, dependencies and the needs of the Sprint. The Sprint Backlog is then used during Sprint execution and may be updated as the team learns more.

---

## Estimation Guidelines for New Teams

| Estimation Guideline | Project Application |
|---|---|
| Consensus-Based Estimation | Use techniques such as Planning Poker to encourage discussion and reach a team consensus. |
| Compare with Similar Stories | If the team has already estimated or completed a similar User Story, use it as a reference point. |
| Consider Complexity, Risk and Uncertainty | Higher technical complexity, uncertainty, dependencies or unfamiliar technology may justify a higher Story Point estimate. |
| Use Relative Estimation | Compare the complexity of a User Story against a well-understood baseline rather than attempting to estimate the number of hours required. |
| Fibonacci Sequence | Teams may use values such as: **1, 2, 3, 5, 8, 13, 21**<br>The increasing gaps between the values reflect increasing uncertainty as the complexity of work increases. |
| Complexity Factors | Consider factors such as:<br>• Technical difficulty<br>• New learning required<br>• Dependencies on other components<br>• Integration complexity<br>• Testing requirements<br>• Security or other considerations<br>• Uncertainity in the implementation |
|Team Consensus|Estimation is a **team activity**. Discuss each User Story and agree collectively on the Story Points.|
|Recalibration|As the team gains experience, compare previous estimates with actual experience and use Sprint Retrospectives to identify ways to improve future estimation.|

---

## Establishing a Baseline User Story

Teams may not have sufficient historical data to use previous User Stories as estimation benchmarks. A team can therefore establish a **baseline User Story** that is relatively simple and well understood by all team members. The baseline provides a reference point for relative estimation.

### Example Baseline User Story

**User Story:**

> As a registered user, I want to log into the system using my email and password so that I can access my dashboard.

**Estimated Story Points:** 5

**Rationale:** The team considers authentication, form validation and database interaction to represent a moderate level of complexity.

### Estimating Another User Story

**User Story:**

> As a security-conscious user, I want to enable two-factor authentication (2FA) so that my account remains protected from unauthorised access.

The team may consider:

- Additional security mechanisms.
- OTP generation and verification.
- Additional backend logic.
- UI changes.
- External API integration.
- Additional testing requirements.

If the team considers this User Story more complex than the 5-point baseline, it might estimate it as **8 Story Points**. The important point is the **relative comparison**, not the numerical value itself.

---

## Relationship with Other Scrum Artefacts

| Artefact | Relationship with Sprint Planning |
|---|---|
| **Product Backlog** | Provides the User Stories from which Sprint work would normally be selected. In this project, the Sprint User Stories are largely predefined. |
| **Sprint Backlog** | Contains the User Stories and Tasks that form the team's working plan for the Sprint. |
| **Risk Management** | Records and monitors significant risks identified during Sprint Planning. |
| **Sprint Retrospective** | Provides an opportunity to reflect on the effectiveness of Sprint Planning, estimation and execution and identify improvements for future Sprints. |

---

Although the Sprint outcomes are controlled and predefined for this project, the team is still expected to apply the **inspection and adaptation principles of Scrum** throughout Sprint execution. The objective is to learn how Sprint Planning provides the foundation for effective Sprint execution while recognising that **software projects rarely proceed exactly according to the original plan**.

## Example: Sprint Planning for Smart Parking System

### Sprint Goal

Implement user authentication and basic parking slot booking functionality.

### User Story

**As a** new user,  
**I want to** register and log in securely,  
**so that** I can access the parking system.

### Acceptance Criteria

- Users can register using an email address and password.
- Users receive a verification email before activating their account.
- Registered users can log in securely.
- Credentials are stored securely.

### Estimation

| Factor | Consideration | Team's Estimation Rationale |
|---|---|---|
| Complexity | Moderate — authentication, validation and verification | Moderate complexity due to multiple related components. |
| Uncertainty | Low — authentication is a familiar functionality | Team has reasonable familiarity with the required functionality. |
| Dependencies | Medium — relies on an email service | Email verification introduces an external dependency. |
| Risk | Medium — security considerations | Secure credential handling and verification introduce additional considerations. |
| **Estimated Story Points** | **5** | **The team considers this User Story moderately complex compared with the team's baseline User Story and therefore estimates it at 5 Story Points.** |

---

### Sprint Backlog Tasks

| Tasks for User Story |
|---|
| Design authentication database schema |
| Implement user registration and validation |
| Integrate email verification |
| Develop login functionality |
| Write unit tests for authentication |

---
