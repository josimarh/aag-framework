# 4. Ontology — Fundamental Concepts

The ontology is the foundation of AAG. All principles, stages and decisions operate on the concepts below. This section is also the core of the [official glossary](../glossary.md).

```mermaid
flowchart TB
    ID["Identity"] --> AR["Access Relationship"]
    RS["Resource"] --> AR
    PV["Privilege"] --> AR
    PU["Purpose"] --> AR
    OW["Accountable Owner"] --> AR
    AR --> DEC["Access Decision"]
    DEC --> JU["Justification"]
    DEC --> VA["Validity"]
    DEC --> IT["Invalidation Triggers"]
    DEC --> CT["Controls / Compensating Controls"]
    DEC --> EV["Evidence"]
    DA["Decision Authority"] --> DEC
```

## 4.1 Core concepts

**Access Relationship**
The fundamental unit of analysis in AAG. It is the association between an **Identity**, a **Resource** and a **Privilege**, established for a **Purpose**, under the accountability of an **Accountable Owner**. All governance in AAG applies to Access Relationships, never to generic "accesses".

**Identity**
Any entity, human, non-human or AI agent, capable of authenticating or being represented in order to obtain access.

**Resource**
A system, data set, application, infrastructure component, API, tool or capability on which access is exercised.

**Privilege**
The set of actions the identity can perform on the resource. It can be expressed as an entitlement, role, permission, scope or capability.

**Purpose**
The declared business or operational reason that justifies the existence of the relationship.

**Accountable Owner**
The human accountable for the existence and appropriate use of an identity or access relationship. For human identities, this is usually the manager. For NHI and AI agents, it is the person accountable for the system or the agent.

**Access Decision**
The formal, recorded act that determines how an Access Relationship is treated. It is the primary object governed by AAG.

**Justification**
The rationale for the decision, linking purpose, risk, controls and context.

**Validity**
The period during which a decision is considered current. **No decision in AAG is indefinite.**

**Invalidation Trigger**
An event or condition that suspends the validity of a decision and requires reassessment before its expiration.

**Decision Authority**
The role with the legitimacy to make a given decision, according to the level of risk involved.

**Evidence**
The verifiable record showing what was decided, by whom, on what basis and with what outcome.

## 4.2 Risk and control concepts

**Inherent Risk**
The risk of the Access Relationship without considering existing controls.

**Residual Risk**
The risk that remains after considering controls whose effectiveness has been **demonstrated**.

**Risk Appetite / Risk Tolerance**
The level of risk the organization accepts, defined by the GOVERN layer. It is the reference point for all proportionality.

**Control**
A preventive, detective or corrective measure that reduces the likelihood or impact of access misuse.

**Compensating Control**
A control adopted when the ideal treatment (for example, removing an SoD conflict) is not feasible. It must meet the criteria in [section 9](compensating-controls.md).

**Risk Acceptance**
The formal decision to retain a residual risk above the expected level. It has an owner, a justification and a shortened validity.

## 4.3 Concepts specific to NHI and AI agents

**Delegation Chain**
The sequence of identities on whose behalf an action is executed. Example: user → agent → sub-agent → tool.

**Effective Privilege**
The privilege the identity can actually exercise, considering delegation, inheritance and permission composition.

**Autonomy Level**
The degree to which an agent executes actions without prior human intervention (see [Identity Domain Profiles](identity-domains.md#113-autonomy-levels-preliminary)).

**Capability Combination**
The set of capabilities simultaneously available to an identity. It is the basis for identifying toxic combinations (see [section 10](sod.md)).

## 4.4 Central definition: appropriate access

!!! abstract "Definition"
    An Access Relationship is **appropriate** when, simultaneously, it:

    1. has a valid **Accountable Owner**;
    2. has a declared and current **Purpose**;
    3. is covered by an **Access Decision** within its **Validity**;
    4. has a **Residual Risk** within the defined appetite, or covered by a current **Risk Acceptance**;
    5. has no pending **Invalidation Trigger**.

This definition turns "appropriateness" into a **verifiable** state rather than an opinion. It is the success criterion for the entire framework.
