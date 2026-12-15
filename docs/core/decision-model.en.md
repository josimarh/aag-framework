# 8. Decision Model

## 8.1 Decision taxonomy (closed)
Every Access Decision **MUST** result in exactly one of the six decisions below.

| ID | Decision | Meaning | Typical condition |
|---|---|---|---|
| **D1** | **Maintain** | Keep the relationship as it is | Residual risk within appetite, with a valid owner and purpose |
| **D2** | **Constrain** | Reduce privilege, scope or reach | Privilege exceeds the purpose |
| **D3** | **Convert to Just-in-Time** | Replace standing access with on-demand, time-bound access | Real but intermittent need |
| **D4** | **Compensate** | Maintain, conditional on a Compensating Control | The ideal treatment is unfeasible and a control meets [section 9](compensating-controls.md) |
| **D5** | **Accept** | Formally accept a residual risk above the expected level | No feasible alternative; decided by a higher authority, with shortened validity |
| **D6** | **Revoke** | Remove the relationship | No purpose, no owner, no usage or unacceptable risk |

**Rules:**

- **Enhanced monitoring** is not a standalone decision. It is a form of Compensating Control within D4.
- **Escalating** is not a decision. It is a change of Decision Authority within the process.
- The absence of a decision by the end of the validity period **MUST NOT** be equivalent to Maintain. The organization **MUST** define the default treatment for expired decisions.

## 8.2 Decision Record — minimum attributes
Every Access Decision **MUST** record:

1. The **Decision Scope**: individual (the Access Relationship) or class (the membership criterion).
2. The decision (D1–D6).
3. The Purpose.
4. The Accountable Owner.
5. The Risk Tier, inherent and residual, and the steps that justify it ([section 7.4](risk-model.md#74-classification-method-preliminary)).
6. The controls considered and the evidence of effectiveness for each.
7. The Justification, including assumptions made due to missing data.
8. The Decision Authority (who decided and in what role).
9. The decision date and the Validity.
10. The applicable Invalidation Triggers.
11. The execution reference in the Enforcement Plane.

## 8.3 Decision rights
The matrix below is **illustrative**. Each organization defines its own in the GOVERN layer.

| Risk Tier | Maintain / Constrain / JIT / Revoke | Compensate | Accept |
|---|---|---|---|
| **RT1** | Owner or automated Class Decision | Owner | Resource owner |
| **RT2** | Owner + resource owner | Resource owner + Security | Risk management |
| **RT3** | Resource owner + Security | Security + Risk management | Accountable risk executive |
| **RT4** | Security + Accountable executive | Accountable executive + Risk management | Risk committee or equivalent |

**Invariant rules:**

- The beneficiary of an access **MUST NOT** be the Decision Authority for their own relationship.
- An AI agent **MUST NOT** be the Decision Authority for any relationship, including its own.
- The authority to accept a risk **MUST** be higher than the authority to maintain a risk within appetite.
- A Class Decision **MUST** be made by the authority corresponding to the highest risk level it covers.

## 8.4 Validity
- Maximum validity is defined per Risk Tier in the GOVERN layer.
- The higher the risk, the shorter the maximum validity.
- Accept always has a shorter validity than other decisions at the same tier.
- Renewal **MUST** be a new decision, with a new assessment. It **MUST NOT** be an automatic extension.

## 8.5 Invalidation Triggers taxonomy

| ID | Category | Examples |
|---|---|---|
| **TR1** | Identity | Role change, transfer, termination, end of contract, loss of owner |
| **TR2** | Resource | Criticality or data reclassification, change of resource owner |
| **TR3** | Privilege | Privilege change, new inheritance, change in effective privilege |
| **TR4** | Usage | Dormancy, use outside the purpose, anomalous pattern |
| **TR5** | Control | Failed test, deactivation or change of a control the decision depends on |
| **TR6** | Risk signal | Incident, compromised credential, identity threat alert |
| **TR7** | AI and automation | Change of model, tools, Autonomy Level or Delegation Chain |
| **TR8** | Time | Validity expiration |
| **TR9** | Regulatory and organizational | New regulatory requirement, reorganization, merger or acquisition |

## 8.6 Decision Scope — Individual and Class Decisions
A large organization has millions of access relationships. Deciding each one individually is unfeasible and would create exactly the review fatigue AAG aims to eliminate. AAG therefore distinguishes two decision scopes.

**Class Decision:** covers every relationship that meets an explicit membership criterion.

> *Example:* "Finance analysts receive read access to the Accounts Payable module of the ERP. Purpose: monthly reconciliation. Maximum level covered: RT1. Validity per RT1. Authority: ERP owner."

**Requirements:**

- A Class Decision **MUST** record: membership criterion, resources and privileges covered, Purpose, maximum risk level covered, Validity, Decision Authority and Invalidation Triggers.
- RT1 and RT2 relationships **SHOULD** be governed by Class Decisions.
- RT3 and RT4 relationships **MUST** have an Individual Decision.
- A relationship **leaves class coverage** and requires an individual decision when it:
    - no longer meets the membership criterion;
    - exceeds the maximum risk level covered by the class;
    - presents a dominant factor ([section 7.4](risk-model.md#74-classification-method-preliminary));
    - is hit by an Invalidation Trigger specific to it.
- Renewal of a Class Decision **MUST** reassess the class as a whole, including sample-based verification of the relationships it covers.
- Automation executes the Class Decision; accountability remains with the Decision Authority that approved it (P6.4).

**Effect on scale:** most of an organization's relationships can be covered by a much smaller number of Class Decisions. Individual human decision effort concentrates on exceptions and on RT3 and RT4, where the risk justifies the effort.
