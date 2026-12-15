# 14. Positioning and Differentiation

AAG makes no claim of originality over established concepts. This section explicitly separates what is **inherited**, what is **adapted** and what is **proposed** as a contribution, subject to independent validation.

## 14.1 What AAG inherits

| Concept | Established origin |
|---|---|
| Least privilege | Established practice; required in NIST SP 800-53 (AC family) and ISO/IEC 27001 |
| Segregation of Duties | Established internal control practice (COSO, ITGC) |
| On-demand privilege (JIT) | Established PAM practice |
| Access certification and review | Established IGA practice |
| Attribute- and context-based authorization | NIST SP 800-162 (ABAC) |
| Continuous evaluation and no implicit trust | NIST SP 800-207 (Zero Trust Architecture) |
| Risk management, appetite and residual risk | ISO 31000, NIST RMF |
| Control design and operating effectiveness testing | Internal control audit practice |

## 14.2 What AAG adapts

| Element | Adaptation |
|---|---|
| Event-driven reassessment | Already exists in IGA tools as micro-certification. AAG makes it a **normative requirement** with a closed trigger taxonomy (TR1–TR9). |
| Compensating controls | Taken from audit practice. AAG brings them to the **access relationship level**, with criteria C1–C7 and a link to the decision's validity. |
| Risk classification | Impact matrices are common. AAG adopts **explainable qualitative classification**, without scoring, with dominant factors. |
| SoD | Extended to cross-system conflicts, capability combinations and delegation. |

## 14.3 Proposed contributions
Elements that, as far as this version could verify, are not formalized in an integrated, vendor-independent way. They are **proposals**, to be validated through independent review:

1. **A verifiable definition of appropriate access** (4.4): five objective conditions that turn "appropriateness" into an auditable state.
2. **The decision as a governed object**, with its own scope, authority, validity and triggers, separate from the technical assignment.
3. **Decision Scope** (individual and class), with explicit rules for leaving a class and requiring an individual decision.
4. **The unknown context rule**: missing data raises risk and shortens validity.
5. **A unified accountability chain** for humans, NHI and AI agents, including conflicts inherited through delegation.

## 14.4 AAG and IGA tools

| Aspect | IGA tools (in general) | AAG |
|---|---|---|
| Governed object | The assignment (who has which access) | The **decision** about the assignment |
| Nature | A product that executes processes | A normative, product-independent method |
| Validity | Assignment expiration, when configured | Decision validity, mandatory and proportional to risk |
| Appropriateness criterion | Defined by each implementation | A single, verifiable definition (4.4) |
| Compensating control | Usually recorded as an exception | A testable object, with criteria and a verification method |

AAG **does not compete** with IGA: it defines what an IGA (or PAM, or IdP) implementation should be able to demonstrate. [Annex A](../annex/entra-id.md) shows this relationship on a concrete platform.

## 14.5 Summary crosswalk

| Reference | What it addresses | Relationship with AAG |
|---|---|---|
| **NIST CSF 2.0** | Expected outcomes for governance (Govern) and identity and access management (PR.AA) | AAG provides a decision method to achieve and demonstrate those outcomes |
| **NIST SP 800-53** | Control catalog (AC, IA, AU) | AAG does not create controls; it defines how to decide on access relationships |
| **NIST SP 800-207 / CISA ZTMM** | Zero Trust architecture and maturity, with runtime decisions | AAG operates in the governance plane, complementary to runtime |
| **NIST SP 800-162** | ABAC authorization model | AAG governs the relationships and decisions that feed policies |
| **ISO/IEC 27001:2022** | Management system and access controls (Annex A) | AAG can serve as a method to operate and evidence those controls |
| **COBIT** | IT governance and management | AAG details the access decision within that governance |
| **ISO/IEC 42001 / NIST AI RMF** | Management of AI systems and their risks | AAG addresses only agent identity and access, not AI governance in general |
| **OWASP Non-Human Identities Top 10** | Top NHI risks | AAG provides the decision model to address those risks |

## 14.6 References
- NIST Cybersecurity Framework 2.0 — <https://www.nist.gov/cyberframework>
- NIST SP 800-53 Rev. 5 — <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>
- NIST SP 800-162 — <https://csrc.nist.gov/pubs/sp/800/162/upd2/final>
- NIST SP 800-207 — <https://csrc.nist.gov/pubs/sp/800/207/final>
- CISA Zero Trust Maturity Model — <https://www.cisa.gov/zero-trust-maturity-model>
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>
- ISO/IEC 27001 — <https://www.iso.org/standard/27001>
- ISO/IEC 42001 — <https://www.iso.org/standard/42001>
- COBIT (ISACA) — <https://www.isaca.org/resources/cobit>
- OWASP Non-Human Identities Top 10 — <https://owasp.org/www-project-non-human-identities-top-10/>

ISO standards are paid documents; the references point to their official description pages.
