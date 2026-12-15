# Annex A — Reference Implementation: Microsoft Entra ID

!!! info "Nature of this annex"
    **Informative**, non-normative content. It shows how AAG concepts can be supported by Microsoft Entra ID capabilities and where the platform does not reach on its own. It is not a vendor recommendation. Feature names, availability and licensing change over time and **must be confirmed in official Microsoft documentation**. Several of the capabilities cited require Entra ID P2 or Microsoft Entra ID Governance licensing.

## A.1 Concept mapping

| AAG concept | Supporting Entra capabilities | Gap |
|---|---|---|
| **Access Relationship** | Directory role and Azure RBAC assignments, group membership, app roles, service principal API permissions | No single object representing the relationship with purpose and owner |
| **Accountable Owner** | Group, application and service principal owners; sponsors for external users | Relationship owner is not modeled per assignment |
| **Purpose** | Justification in access package requests and PIM activation | No persistent per-relationship purpose attribute; can be complemented with custom attributes or an external repository |
| **Class Decision** | Access package policies (Entitlement Management), including automatic assignment policies; dynamic groups | The policy does not explicitly record risk level and authority in the Decision Record format |
| **Individual Decision** | Approval in access package requests; PIM assignments | — |
| **Validity** | Access package assignment expiration; PIM end dates; access review recurrence | Decision validity is conflated with assignment expiration |
| **Convert to JIT (D3)** | Privileged Identity Management for Entra roles, Azure resources and groups (eligible assignments) | — |
| **Invalidation Triggers** | Lifecycle Workflows (joiner, mover, leaver); user and workload identity risk in ID Protection; access reviews with inactivity recommendations | No native reopening of a "decision"; the trigger must be wired to the reassessment process |
| **SoD** | Incompatible access package and group checks in Entitlement Management | Cross-system conflicts outside Entra's scope |
| **Compensating Controls** | Conditional Access, PIM approval and notification, audit logs sent to Log Analytics or a SIEM | Design and operating effectiveness testing are not native |
| **Decision Record** | Access review history with justification, request history, PIM audit logs | No unified decision record; a GRC or equivalent repository is recommended |
| **NHI** | Workload identities, application owners, review of service principals in privileged roles | Coverage depends on licensing and identity type |
| **AI agents** | Microsoft has announced agent-specific identity capabilities (Microsoft Entra Agent ID) | Assess availability and maturity before relying on them |

## A.2 Example: standing Global Administrator
**Relationship:** user with the Global Administrator role permanently assigned.

| Stage | How it applies |
|---|---|
| **CONTEXTUALIZE** | Inventory of directory roles; owner = user's manager; declared purpose: tenant administration. |
| **ASSESS** | Dominant factor: ability to grant access and alter controls → **RT4**. Modifier R4 (standing). Inherent **RT4**. |
| **DECIDE** | **D3 Convert to Just-in-Time**. Authority: Security + accountable executive. Triggers: TR1, TR6, TR8. |
| **Enforcement in Entra** | Assignment converted to **eligible** in PIM, with activation requiring MFA, approval and a maximum duration defined by the organization; Conditional Access for activation. |
| **ASSURE** | PIM audit logs; periodic access review of eligible assignments; alert on standing assignments created outside the process. |

## A.3 What Entra does not replace
Entra executes and records much of what AAG decides. The elements below still depend on the governance process:

- The **definition of appropriate access** and the risk classification criteria.
- The unified **Decision Record**, with risk level, justification and authority.
- Governance of **relationships outside Entra** (applications with their own authorization, other clouds, legacy systems).
- **Testing of compensating controls**.
