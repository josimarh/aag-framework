# 9. Compensating Controls

## 9.1 Acceptance criteria
A control may support a **Compensate** decision (D4) **only** if it meets all the criteria below:

| Criterion | Requirement |
|---|---|
| **C1. Specific** | Addresses the specific risk that motivated the exception, not a generic risk |
| **C2. Independent** | Is not operated by, and cannot be influenced by, the beneficiary of the access |
| **C3. Timely** | Acts before misuse produces material impact |
| **C4. Testable** | Has an objective operating criterion |
| **C5. Tested** | Has had its effectiveness demonstrated within the defined period (9.2) |
| **C6. Owned** | Has someone accountable for its operation and testing |
| **C7. Bounded** | Is tied to the validity of the decision it supports |

Failure of any criterion during the validity period is an **Invalidation Trigger (TR5)**.

## 9.2 Verification method
To demonstrate that a control works, AAG adopts the distinction established in internal control audit practice between **design** and **operating effectiveness**.

| Test | Question | When |
|---|---|---|
| **Design test** | If the control operates as described, does it reduce the specific risk (C1, C3)? | Before supporting a D4 decision |
| **Operating effectiveness test** | Did the control actually operate as described during the period? | Periodically, during the validity period |

**Acceptable evidence types:**

| Evidence | Description |
|---|---|
| **Execution record** | Logs or records showing that the control operated on each occurrence |
| **Sampling** | Selecting occurrences from the period and verifying that the control acted on each |
| **Synthetic test** | Controlled triggering of the event (for example, a simulated action) to verify that the control detects it and that there is a response |
| **Independent re-performance** | Repetition of the control by an independent party, comparing results |

**Requirements:**

- A control **MUST** have passed a design test before supporting a D4 decision.
- A control **MUST** have evidence of operating effectiveness within the period defined by the organization for the risk level.
- The test **MUST** be performed or validated by someone who neither operates the control nor benefits from the access.
- For **detective controls**, evidence **MUST** demonstrate detection **and** response within the defined timeframe. An alert that is raised but not handled is an ineffective control.
- Testing frequency **SHOULD** be proportional to the risk level of the decisions the control supports.

## 9.3 Example
**Control:** alert on privileged session use outside the approved change window, reviewed by the Security team.

- **Design test:** does the alert cover the risk of privilege misuse (C1)? Is it operated by a team other than the one holding the access (C2)? Is the response time shorter than the time needed to cause material impact (C3)?
- **Operating effectiveness test:** sample the quarter's alerts, verifying that each was analyzed and closed within the deadline; and run a synthetic test, simulating a session outside the window and verifying that the alert was raised **and** handled.
- **Outcome:** if a single sample shows an alert not handled on time, criterion C5 fails and trigger TR5 fires.

## 9.4 Compensate and Accept
- **Compensate (D4)** reduces risk through a control with demonstrated effectiveness.
- **Accept (D5)** retains the risk without sufficient reduction, by formal decision of a higher authority.
- When a compensating control fails, the D4 decision does **NOT** automatically become D5. A new decision by the competent authority is required.
