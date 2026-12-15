# 15. Reference Scenarios

Every AAG concept **MUST** be tested against these scenarios. A concept that does not help decide any of them should be revised or removed.

## 15.1 Scenario set

| ID | Scenario | What it tests |
|---|---|---|
| **S1** | DBA with standing administrative access to the production database | P4, D3, dominant factors — worked in [7.5](risk-model.md#75-worked-example) |
| **S2** | Service account with domain administration privilege and no identifiable owner | P1, unknown context rule, D4 with short validity |
| **S3** | Employee transferred to another department who kept previous accesses | TR1, leaving a Class Decision, P5 |
| **S4** | Contractor with privileged remote access to critical infrastructure | R1, R4, D4, criteria C1–C7 |
| **S5** | AI agent with access to email, ERP and customer data, acting on behalf of users | AI.1–AI.5, R6, capability combination |
| **S6** | SoD conflict in the ERP that cannot be removed, with a compensating control that fails | D4, P7, TR5, decision lifecycle |

## 15.2 End-to-end walkthroughs

### S2 — Service account without an owner holding domain administration privilege

| Stage | How AAG applies |
|---|---|
| **CONTEXTUALIZE** | Owner and purpose unknown. Logs show recent use: the account is active and something depends on it. The unknown context rule applies. |
| **ASSESS** | Dominant factors: broad identity administration (**RT4**) and no owner (Maintain forbidden). No demonstrated controls. Inherent and residual: **RT4**. |
| **DECIDE** | Revoking blindly would violate P8 (it may stop a critical process). Decision: **D4 Compensate** with short validity. Controls: immediate credential rotation and usage monitoring with a defined response. Mandatory action: assign a provisional owner (the owner of the system where the account is used). Authority: Security + accountable executive (RT4). |
| **Enforcement** | Credential rotation, monitoring rule and provisional owner recorded in the directory. |
| **ASSURE** | Verify that rotation was performed and test the alert. At the end of the validity, a new individual decision is made with the identified owner. The expected outcome is **D2 Constrain** (reduce to what is needed) or **D6 Revoke**. |

### S5 — AI agent with email, ERP and customer data

| Stage | How AAG applies |
|---|---|
| **CONTEXTUALIZE** | The agent runs on a technical identity, with a defined product owner. It acts on behalf of users (Delegation Chain) at level **A2**. Today it uses its own broad permissions rather than the intersection with the user's (violates AI.2). |
| **ASSESS** | Toxic combination: reading customer data + sending external email + ERP actions (dominant factor **RT3**). Baseline: Privilege Power High × Resource Criticality Critical = RT3. Modifier R6 (A2 and delegation) → Inherent **RT4**. |
| **DECIDE** | **D2 Constrain**: effective privilege limited to the agent ∩ user intersection, and external sending now requires human approval (A1 for that action). Explicit TR7 triggers. Authority: Security + accountable executive (RT4). |
| **Enforcement** | Delegated token scopes, restricted agent tools and an approval flow for external sending. |
| **ASSURE** | Synthetic test: attempt, through the agent, an action the represented user could not perform; the expected result is refusal. Any change of model or tools fires TR7 and reopens the decision. |

### S6 — SoD conflict with a compensating control that fails

| Stage | How AAG applies |
|---|---|
| **CONTEXTUALIZE** | An Accounts Payable analyst can create vendors and approve payments. The team is small and the duties cannot be separated. |
| **ASSESS** | Intra-system SoD conflict (dominant factor **RT3**). Control: independent monthly review of vendor master changes, with design and operating effectiveness tests passed. Residual **RT2**. |
| **DECIDE** | **D4 Compensate**, with RT3 validity and trigger TR5. Authority: Security + Risk management. |
| **ASSURE** | The quarterly test finds two months without the review. C5 fails and TR5 fires; the decision is suspended. On reassessment, residual returns to RT3, above appetite. The options are: restore the control with evidence and issue a new D4, decide **D5 Accept** by the risk committee with short validity, or **D2 Constrain**, removing the approval capability. |

## 15.3 Identified limits
Situations AAG v0.3 does not yet fully resolve:

- **Purpose discovery** for legacy NHI: AAG requires a Purpose but does not define the method to discover it.
- **Multi-agent chains**: computing effective privilege across long chains is not yet formalized (Open Issue 4).
- **Execution failure**: handling a decision that the Enforcement Plane did not execute is not yet detailed in the decision lifecycle.
