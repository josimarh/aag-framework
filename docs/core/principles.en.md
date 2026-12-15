# 5. Principles

AAG principles are **normative**: each one produces verifiable requirements and expected evidence. They are organized into four groups.

| Group | Principles |
|---|---|
| **A — Foundations of the access relationship** | P1 Accountable Ownership · P2 Purpose Binding · P3 Bounded Validity |
| **B — Limiting power** | P4 Least Standing Privilege · P5 Separation of Duties |
| **C — Risk-based decision** | P6 Risk Proportionality · P7 Demonstrated Control Effectiveness · P8 Operational Feasibility |
| **D — Continuity and proof** | P9 Event-Driven Reassessment · P10 Traceable and Explainable Decisions |

---

## Group A — Foundations of the access relationship

### P1. Accountable Ownership
**Statement:** Every identity and every Access Relationship resolves to an accountable human.

**Rationale:** Accountability that does not reach a person does not exist in practice. This is the main point of failure for NHI and AI agents.

- **P1.1** Every identity **MUST** have an identified Accountable Owner.
- **P1.2** Accountability **MUST NOT** be diluted along a Delegation Chain.
- **P1.3** When the owner leaves the role or the organization, accountability **MUST** be formally transferred. The absence of an owner is an Invalidation Trigger.

**Expected evidence:** identity inventory with assigned owners and transfer history.

### P2. Purpose Binding
**Statement:** Every access exists for a declared purpose, and its scope is bounded by it.

**Rationale:** Without a purpose, there is no criterion to judge necessity, excess or deviation.

- **P2.1** Every Access Relationship **MUST** have a declared Purpose, either its own or inherited from a Class Decision (see [section 8.6](decision-model.md#86-decision-scope-individual-and-class-decisions)).
- **P2.2** Relationships at RT3 or higher **MUST** have an individually declared Purpose.
- **P2.3** Use of an access outside its declared purpose **SHOULD** be treated as an Invalidation Trigger.

**Expected evidence:** purpose recorded in the decision (individual or class) and linked to the relationship.

### P3. Bounded Validity
**Statement:** Every access decision has an expiration date.

**Rationale:** Justifications degrade over time. A decision without an expiration date is a decision nobody will revisit.

- **P3.1** Every Access Decision **MUST** have a defined Validity.
- **P3.2** Maximum validity **MUST** be inversely proportional to risk.
- **P3.3** Risk Acceptances **MUST** have a shorter validity than a regular decision of the same risk level.

**Expected evidence:** expiration date on every decision and records of renewals and expirations.

---

## Group B — Limiting power

### P4. Least Standing Privilege
**Statement:** Privilege must be the minimum necessary and, whenever feasible, granted only at the moment of need.

**Rationale:** Least Privilege, an inherited principle, limits **how much**. Least Standing Privilege also limits **for how long**.

- **P4.1** Administrative or high-impact privileges **SHOULD** be granted just-in-time and for a limited period.
- **P4.2** A high-risk standing privilege **MUST** be treated as an exception, with a specific justification.
- **P4.3** Privileges not used during a period defined by the organization **MUST** trigger reassessment.

**Expected evidence:** ratio of standing to just-in-time privileges by risk level, and usage data.

### P5. Separation of Duties
**Statement:** No identity, alone or through delegation or composition, may concentrate capabilities that allow it to execute and conceal, or execute and approve, a risky action.

**Rationale:** SoD is an inherited principle. AAG extends it to cross-system conflicts, capability combinations and delegation chains.

- **P5.1** SoD conflicts **MUST** be assessed across systems, not only within each system.
- **P5.2** An identity **MUST NOT** approve its own access or the expansion of its own privilege. This applies to AI agents.
- **P5.3** Conflicts inherited through delegation **MUST** be treated as conflicts of the delegating identity.

**Expected evidence:** record of identified conflicts, treatment applied and associated controls.

---

## Group C — Risk-based decision

### P6. Risk Proportionality
**Statement:** Governance effort, decision authority and response must be proportional to risk, using the organization's appetite as the reference.

**Rationale:** Treating every access equally creates noise, review fatigue and low-quality decisions.

- **P6.1** The organization **MUST** classify Access Relationships into risk levels (Risk Tiers).
- **P6.2** The Decision Authority **MUST** be compatible with the Risk Tier.
- **P6.3** Low-risk relationships **SHOULD** be governed by Class Decisions executed through automated policy, reserving individual decisions for higher risks.
- **P6.4** Automation executes decisions; it **MUST NOT** replace the Decision Authority. Every automated decision **MUST** be traceable to its Class Decision and to the human authority that approved it.

**Expected evidence:** classification criteria, decision rights matrix and distribution of decisions by tier.

### P7. Demonstrated Control Effectiveness
**Statement:** A control reduces residual risk only if its effectiveness has been demonstrated.

**Rationale:** A declared control is not an effective control.

- **P7.1** Controls considered in the Residual Risk **MUST** have evidence of effectiveness within the defined validity period.
- **P7.2** A failed control test **MUST** trigger reassessment of the decisions that depend on it.

**Expected evidence:** control test records and links between controls and decisions.

### P8. Operational Feasibility
**Statement:** Governance must enable legitimate operations, not prevent them.

**Rationale:** Unfeasible controls get bypassed, and the bypass creates a larger, invisible risk.

- **P8.1** When choosing between treatment options with equivalent risk reduction, the one with the lowest operational impact **SHOULD** prevail.
- **P8.2** The operational impossibility of applying the ideal treatment **MUST** be recorded and result in Compensate or Accept. It must never result in omission.

**Expected evidence:** operational justification recorded in exception decisions.

---

## Group D — Continuity and proof

### P9. Event-Driven Reassessment
**Statement:** Relevant context changes reopen the decision, regardless of the calendar.

**Rationale:** Risk changes when context changes, not when the review cycle comes around. This is the operational meaning of "adaptive" in AAG.

- **P9.1** The organization **MUST** define which Invalidation Triggers apply to each Risk Tier (see [section 8.5](decision-model.md#85-invalidation-triggers-taxonomy)).
- **P9.2** The time between a trigger and the reassessment **SHOULD** be proportional to risk.
- **P9.3** Periodic review **MAY** coexist with event-driven reassessment as a complementary mechanism.

**Expected evidence:** record of triggers that occurred, time to reassessment and resulting decision.

### P10. Traceable and Explainable Decisions
**Statement:** Every decision must be reconstructable and explainable: what was decided, by whom, on what basis, until when and why.

**Rationale:** Adaptive governance is only acceptable to auditors and regulators if it is **consistent and explainable**. Two equivalent cases must lead to equivalent decisions.

- **P10.1** Every Access Decision **MUST** contain the minimum attributes of the Decision Record (see [section 8.2](decision-model.md#82-decision-record-minimum-attributes)).
- **P10.2** Decision criteria **SHOULD** be documented in a way that allows reproducibility.
- **P10.3** Evidence **MUST** be produced at the time of the decision (*evidence by design*), not reconstructed afterwards.

**Expected evidence:** complete and searchable Decision Records.

---

## Note on the evolution of the principles
- **Contextual Governance** (previous version) was incorporated into the method, in the CONTEXTUALIZE stage. As a standalone principle, it was not verifiable.
- **Continuous Adaptation** was replaced by **Event-Driven Reassessment**, which is operational and measurable.
- **Least Privilege** and **SoD** are principles inherited from established practice and extended by AAG.
