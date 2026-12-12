# 3. Scope and Boundaries

## 3.1 Audience
**Enterprise** organizations: large numbers of identities and resources, hybrid or multicloud environments, regulatory requirements and multi-level accountability structures.

## 3.2 Identity domains
AAG governs **Access Relationships** across three domains:

| Domain | Covers |
|---|---|
| **Human Identities** | Employees, contractors, suppliers, administrators, partners |
| **Non-Human Identities (NHI)** | Service accounts, applications, workloads, managed identities, automations, keys and tokens with an associated identity |
| **AI Agent Identities** | AI agents with identity, permissions and the ability to execute actions on organizational resources |

## 3.3 Structure: Core + Profiles
- The **AAG Core** defines the ontology, principles, architecture and decision logic common to all three domains.
- The **AAG Profiles** (Human, NHI and AI Agent) define the specifics of each domain: lifecycle, triggers, risk factors and typical controls.

The Core **MUST NOT** contain elements that depend on a specific technology, protocol or vendor.

## 3.4 Planes of operation
AAG operates in the **governance plane**. It consumes signals and delivers decisions, but does not execute controls.

```mermaid
flowchart LR
    SIG["Signal Plane<br/>HR, CMDB, logs, usage,<br/>threat detection, risk signals"] --> GOV["Governance Plane<br/>AAG"]
    GOV --> ENF["Enforcement Plane<br/>IGA, PAM, IdP, PDP/PEP,<br/>provisioning"]
    ENF --> SIG
```

- **Signal Plane:** sources of context and events.
- **Governance Plane:** where AAG defines, assesses, decides and assures.
- **Enforcement Plane:** where decisions are executed by technology.

## 3.5 What AAG is
- A conceptual and methodological framework for **access appropriateness decisions**.
- Technology- and vendor-agnostic.
- Applicable to humans, NHI and AI agents.
- Complementary to control standards and identity platforms.

## 3.6 What AAG is not
- It is not an IAM, IGA, PAM, PIM or CIEM platform.
- It is not a runtime authentication or authorization mechanism.
- It is not an access control model (such as RBAC or ABAC). It can be applied on top of any of them.
- It is not a general AI governance framework. It deals exclusively with the **identity and access** of AI agents.
- It does not replace control standards (NIST, ISO). It complements them where they do not define a decision method.
