# 8. Decision Model — Logic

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

1. The Access Relationship (identity, resource, privilege).
2. The decision (D1–D6).
3. The Purpose.
4. The Accountable Owner.
5. The Risk Tier, inherent and residual.
6. The controls considered and the evidence of effectiveness for each.
7. The Justification.
8. The Decision Authority (who decided and in what role).
9. The decision date and the Validity.
10. The applicable Invalidation Triggers.
11. The execution reference in the Enforcement Plane.

## 8.3 Decision rights
The matrix below is **illustrative**. Each organization defines its own in the GOVERN layer.

| Risk Tier | Maintain / Constrain / JIT / Revoke | Compensate | Accept |
|---|---|---|---|
| **T1** | Owner or automated policy | Owner | Resource owner |
| **T2** | Owner + resource owner | Resource owner + Security | Risk management |
| **T3** | Resource owner + Security | Security + Risk management | Accountable risk executive |
| **T4** | Security + Accountable executive | Accountable executive + Risk management | Risk committee or equivalent |

**Invariant rules:**

- The beneficiary of an access **MUST NOT** be the Decision Authority for their own relationship.
- An AI agent **MUST NOT** be the Decision Authority for any relationship, including its own.
- The authority to accept a risk **MUST** be higher than the authority to maintain a risk within appetite.

## 8.4 Validity
- Maximum validity is defined per Risk Tier in the GOVERN layer.
- The higher the risk, the shorter the maximum validity.
- Accept always has a shorter validity than other decisions at the same tier.
- Renewal **MUST** be a new decision, with a new assessment. It **MUST NOT** be an automatic extension.

## 8.5 Invalidation Triggers taxonomy

| ID | Category | Examples |
|---|---|---|
| **T1** | Identity | Role change, transfer, termination, end of contract, loss of owner |
| **T2** | Resource | Criticality or data reclassification, change of resource owner |
| **T3** | Privilege | Privilege change, new inheritance, change in effective privilege |
| **T4** | Usage | Dormancy, use outside the purpose, anomalous pattern |
| **T5** | Control | Failed test, deactivation or change of a control the decision depends on |
| **T6** | Risk signal | Incident, compromised credential, identity threat alert |
| **T7** | AI and automation | Change of model, tools, Autonomy Level or Delegation Chain |
| **T8** | Time | Validity expiration |
| **T9** | Regulatory and organizational | New regulatory requirement, reorganization, merger or acquisition |

!!! note "Naming note"
    Identifiers T1–T9 in this table refer to **triggers**, while T1–T4 in [section 7.2](risk-model.md#72-risk-tiers) refer to **Risk Tiers**. In version 1.0 the prefixes will be differentiated (for example, **RT1–RT4** for tiers and **TR1–TR9** for triggers).
