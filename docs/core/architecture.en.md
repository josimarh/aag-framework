# 6. Conceptual Architecture — AAG Decision Loop

## 6.1 Overview
AAG organizes governance into a **foundation layer** (GOVERN) and a **decision loop** (CONTEXTUALIZE → ASSESS → DECIDE → ASSURE), initiated by **Triggers**.

```mermaid
flowchart TB
    G["GOVERN<br/>risk appetite · decision rights · ownership · policies · criteria"]
    T(("Triggers"))
    C["CONTEXTUALIZE"]
    A["ASSESS"]
    D["DECIDE"]
    E[["Enforcement<br/>(outside AAG)"]]
    S["ASSURE"]
    T --> C --> A --> D --> S --> T
    D -.->|handoff| E
    E -.->|outcome| S
    G -.-> C
    G -.-> A
    G -.-> D
    G -.-> S
```

The loop is **not periodic by nature**. It is initiated by triggers, including validity expiration. Periodicity becomes one trigger among others.

## 6.2 GOVERN — foundation layer
**Purpose:** establish the references without which no decision is proportional or legitimate.

**Defines:**

- Access risk appetite and tolerance.
- Risk Tier classification criteria.
- The Decision Authority matrix.
- The ownership model for all three identity domains.
- Maximum validity per Risk Tier.
- Applicable Invalidation Triggers.
- Acceptance criteria for Compensating Controls.
- Authoritative sources of context.

**Key question:** *With what references, and under what authority, are access decisions made?*

## 6.3 CONTEXTUALIZE
**Purpose:** establish what exists and in what context.

**Includes:**

- **Discovery and inventory:** identities, resources, privileges and relationships. This is a precondition.
- Owner and purpose assignment.
- Resource criticality and data classification.
- Effective privilege, including inheritance and delegation.
- Relationships with other accesses of the same identity or chain.
- Usage data.
- **Context quality:** how much is known and how reliably.

!!! danger "Unknown context rule"
    *Unknown context is not neutral context.*

    A relationship whose owner, purpose or criticality cannot be determined **MUST** be treated as at least elevated risk and **MUST NOT** receive a Maintain decision with standard validity.

**Key question:** *What is this access relationship, why does it exist and how much do we know about it?*

## 6.4 ASSESS
**Purpose:** determine the inherent and residual risk of the relationship.

**Includes:**

- Assessment of the risk dimensions (see [section 7](risk-model.md)).
- Identification of SoD conflicts and toxic combinations.
- Consideration of **only** those controls with demonstrated effectiveness.
- Classification into a Risk Tier.
- Comparison against the risk appetite.

**Distinction from ASSURE:** ASSESS considers effectiveness **demonstrated up to the time of the decision**. ASSURE verifies effectiveness **observed during the validity period**.

**Key question:** *What is the risk of this relationship, and is it within what we accept?*

## 6.5 DECIDE
**Purpose:** determine the treatment of the relationship, with authority and a record.

**Includes:**

- Selecting a decision from the closed taxonomy (see [section 8.1](decision-model.md#81-decision-taxonomy-closed)).
- Validating that the Decision Authority is compatible with the Risk Tier.
- Defining the validity and invalidation triggers.
- Producing the Decision Record.
- **Handing off** the decision to the Enforcement Plane.

AAG decides; technology executes. DECIDE does **not** perform revocation, restriction or provisioning.

**Key question:** *What do we do with this relationship, who decides and until when is the decision valid?*

## 6.6 ASSURE
**Purpose:** verify that the decision was executed, remains valid and produces the expected effect.

**Includes:**

- Confirming that Enforcement executed the decision.
- Monitoring validity and triggers.
- Continuous or periodic testing of the controls the decision depends on.
- Consolidating evidence.
- Outcome indicators (see [section 13](metrics.md)).

**Key question:** *Was the decision executed, is it still valid, and is the risk actually where we said it would be?*
