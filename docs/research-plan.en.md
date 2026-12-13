# Research and Scientific Publication Plan

<p class="aag-meta">Josimar Hedler · December 2026 · Plan v0.3, aligned with AAG Core v0.2 (Draft)</p>

| | |
|---|---|
| **Plan version** | 0.3 — baseline research and development document |
| **Conceptual reference** | [AAG Core v0.2](core/index.md) |
| **Publication language** | English |
| **Initial target venue** | *Computers & Security* (Elsevier) |
| **Working title** | *Adaptive Access Governance: A Risk-Driven Framework for Integrated Enterprise Identity and Access Governance* |

!!! info "New in v0.3"
    - Scenario **S7** specified (section 5.2.1).
    - **Provisional study instrument** with tier criteria, validity ranges and a scoring rubric ([Appendix A](#appendix-a-provisional-study-instrument)).
    - **References verified** against primary sources ([Appendix C](#appendix-c-references)).
    - Venue preprint policy and **name check** ([Appendix B](#appendix-b-preprint-and-name-check)).
    - License chosen: **CC BY 4.0**.
    - Status of pre-submission actions updated (section 8.1).

!!! info "What changed from plan v0.1"
    - Terminology, principles, loop and identifiers are **aligned with Core v0.2**. The plan does not redefine concepts; it references the Core.
    - The hypothesis is broken down into **testable hypotheses** (H1–H4) with refutation criteria.
    - **Design Science Research** is adopted as the guiding method.
    - **Scientific validation metrics** (V1–V6) are kept separate from the framework's **operational indicators** (M1–M10).
    - **Threats to validity**, ethics with participants and mandatory pre-submission actions are added.

---

## 1. Originality and scientific contribution

### 1.1 Objective
Show that the AAG makes an original contribution to Identity and Access Governance. The contribution is **not** a new access control model. It is an **access appropriateness decision method**: how to decide whether an Access Relationship remains appropriate, who decides, by which criteria, for how long and when to decide again ([Core section 1.3](core/problem.md#13-why-current-approaches-do-not-solve-it)).

### 1.2 Scientific problem
We adopt the formulation in [Core section 1.1](core/problem.md#11-statement):

> Organizations cannot demonstrate, continuously and defensibly, that each relevant access remains appropriate. The information and decisions needed to do so are spread across disciplines, processes and tools that do not share a common decision model.

Literature and practice already cover many of the isolated parts: role- and attribute-based access control, continuous runtime evaluation, periodic certification, SoD and risk management. The research question is whether **integrating these parts into a common decision model** produces better decisions, measured against explicit criteria.

### 1.3 Research question and hypotheses
**RQ:** Does applying an explicit decision model that integrates ownership, purpose, risk, demonstrated control effectiveness, validity and reassessment triggers improve the quality of access governance decisions compared with prevailing practice?

| ID | Hypothesis | Refuted if… |
|---|---|---|
| **H1** | Independent evaluators applying the AAG reach more **consistent** decisions with each other than with the baseline practice | Agreement (V1) is not higher in the AAG group |
| **H2** | The AAG leads evaluators to identify more **relevant risk factors** per scenario | Coverage (V2) is not higher |
| **H3** | Decisions made with the AAG are more **traceable and justifiable** | Record completeness (V3) is not higher |
| **H4** | The AAG remains **applicable** to NHI and AI agents without creating a parallel process | Experts rate applicability (V5) below the predefined threshold for S2 or S5 |

The hypotheses have **not been tested yet**. Acceptance thresholds must be recorded before data collection (pre-registration).

### 1.4 Intended contributions
After the literature review, classify each one as **original**, **original integration of existing concepts** or **inherited concept**:

1. The **Access Relationship** as the unit of analysis and the verifiable definition of **appropriate access** ([Core 4.4](core/ontology.md#44-central-definition-appropriate-access)).
2. Normative principles P1–P10, with requirements and evidence ([Core 5](core/principles.md)).
3. The GOVERN + CONTEXTUALIZE → ASSESS → DECIDE → ASSURE architecture, driven by triggers ([Core 6](core/architecture.md)).
4. A closed decision taxonomy (D1–D6) with Decision Record, decision rights and validity ([Core 8](core/decision-model.md)).
5. Acceptance criteria for Compensating Controls (C1–C7) ([Core 9](core/compensating-controls.md)).
6. A taxonomy of Invalidation Triggers (T1–T9) and SoD extended to capability combinations and delegation ([Core 8](core/decision-model.md), [Core 10](core/sod.md)).
7. The extension of the model to AI agents (AI.1–AI.5, Autonomy Levels) ([Core 11](core/identity-domains.md)).

### 1.5 Deliverable
An **originality document** covering the problem, the differentiation from existing approaches, the RQ and hypotheses, the classification of contributions and the limits of the claimed originality.

**Completion criterion:** every item in section 1.4 is classified on the basis of bibliographic evidence.

---

## 2. State of the art and comparison with existing models

### 2.1 Objective
Map the models, standards and research related to the AAG, so existing concepts are not reinvented and the contribution can be located precisely.

### 2.2 Review protocol
Run a **structured review** with a recorded protocol:

- **Databases:** Scopus, Web of Science, IEEE Xplore, ACM Digital Library and ScienceDirect, plus standards (NIST, ISO/IEC) and qualified grey literature.
- **Search strings** documented per axis (see 2.3).
- Explicit **inclusion and exclusion criteria** and a defined coverage period.
- **Selection flow** recorded (for example, a PRISMA diagram).
- **Snowballing** from the core works.

### 2.3 Axes and references

| Axis | Investigate | Initial references |
|---|---|---|
| **A. RBAC** | Roles, permission assignment, structural rigidity, role explosion | Sandhu et al. (1996); ANSI/INCITS 359-2012 |
| **B. ABAC** | Attributes, policies, contextual conditions | NIST SP 800-162 |
| **C. Risk-Adaptive / Risk-Based Access Control** | Risk at authorization time, adaptation, residual risk | RAdAC (McGraw, 2009); Atlam et al. (2020) |
| **D. Zero Trust** | Continuous verification, contextual evaluation, least privilege | NIST SP 800-207; CISA Zero Trust Maturity Model |
| **E. IGA and PAM** | Lifecycle, certification, SoD, exceptions, just-in-time privilege | ISO/IEC 24760-1:2019, ISO/IEC 29146:2024; access review and role mining literature |
| **F. Governance, risk and controls** | Accountability, risk appetite, control effectiveness, compensating controls | ISO 31000:2018, ISO/IEC 27005:2022, COBIT 2019, COSO (2013), NIST CSF 2.0 |
| **G. Control standards** | Access control requirements | ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST SP 800-53 |
| **H. NHI and AI agents** | Non-human identities, delegation, autonomy | OWASP Non-Human Identities Top 10; NIST AI RMF; ISO/IEC 42001 |

The [Core section 14 crosswalk](core/positioning.md) is the starting point and must be updated with the evidence found in the review.

!!! warning "Reference integrity"
    Every reference cited in the paper **MUST** be verified against its primary source (DOI, edition and year). The initial references have been verified: see [Appendix C](#appendix-c-references). Corrections applied: INCITS 359-2012 (R2022), ISO/IEC 29146:2024 and SP 800-53 Rev. 5 Release 5.2.0.

### 2.4 Comparative matrix
The dimensions follow the Core's ontology and principles, so the comparison is made in the AAG's own terms:

| Dimension | RBAC | ABAC | RAdAC | Zero Trust | IGA | GRC | AAG |
|---|---|---|---|---|---|---|---|
| Unit of analysis | | | | | | | Access Relationship |
| Ownership (P1) | | | | | | | |
| Purpose (P2) | | | | | | | |
| Decision validity (P3) | | | | | | | |
| Standing vs. just-in-time privilege (P4) | | | | | | | |
| SoD, including cross-system and delegation (P5) | | | | | | | |
| Risk proportionality (P6) | | | | | | | |
| Demonstrated control effectiveness (P7) | | | | | | | |
| Exceptions and Risk Acceptance | | | | | | | |
| Event-driven reassessment (P9) | | | | | | | |
| Decision traceability (P10) | | | | | | | |
| Plane of operation (signal, governance, enforcement) | | | | | | | Governance |
| NHI and AI agents | | | | | | | |

**Rating scale:** *Addresses* · *Partially addresses* · *Does not address* · *Out of scope*. Every cell needs a **citation**.

!!! danger "Impartiality rule"
    Do not assume that other models lack a capability just to favour the AAG. A cell without evidence stays blank. It is not marked "Does not address".

### 2.5 Deliverable
A structured literature review, with the completed matrix and the gaps identified.

**Completion criterion:** a **real and demonstrable** gap, supported by the matrix, that justifies the AAG. If the gap is not confirmed, the intended contribution must be reformulated before continuing.

---

## 3. Theoretical foundations and principles

### 3.1 Objective
Ensure a consistent scientific language. The plan **does not redefine** concepts; the Core is the canonical source.

### 3.2 Definition
> *Adaptive Access Governance (AAG) is a technology-independent governance framework for deciding whether each relevant access relationship — of human, non-human and AI-agent identities — remains appropriate, who decides, by which criteria, for how long, and when the decision must be revisited.*

The AAG evaluates whether **keeping** an access is still justifiable, not only whether it was authorized.

### 3.3 Principles
The canonical source is [Core section 5](core/principles.md). This is how the plan v0.1 principles map to it:

| Plan v0.1 | Core v0.2 |
|---|---|
| Risk Proportionality | **P6** Risk Proportionality |
| Contextual Governance | **CONTEXTUALIZE** step and the unknown-context rule ([Core 6.3](core/architecture.md#63-contextualize)) |
| Least Privilege | **P4** Least Standing Privilege |
| Separation of Duties | **P5** Separation of Duties ([Extended SoD](core/sod.md)) |
| Operational Feasibility | **P8** Operational Feasibility |
| Control Effectiveness | **P7** Demonstrated Control Effectiveness |
| Accountability and Traceability | **P1** Accountable Ownership + **P10** Traceable and Explainable Decisions |
| Continuous Adaptation | **P9** Event-Driven Reassessment + **P3** Bounded Validity |
| — | **P2** Purpose Binding (new in v0.2) |

### 3.4 Conceptual entities
The canonical source is the [Core ontology](core/ontology.md):

| Plan v0.1 term | Canonical term |
|---|---|
| Identity | **Identity** |
| Access | **Access Relationship** (Identity + Resource + Privilege + Purpose + Accountable Owner) |
| Resource | **Resource** |
| Context | Context structured in the CONTEXTUALIZE step, including context quality |
| Risk | **Inherent Risk** (R1–R6) and **Residual Risk** (R7) ([Core 7](core/risk-model.md)) |
| Control | **Control** / **Compensating Control** |
| Exception | Handled as decision **D4 Compensate** or **D5 Accept** (Risk Acceptance) |
| Residual Risk | **Residual Risk**: only controls with **demonstrated** effectiveness count |
| Governance Authority | **Decision Authority**, defined per Risk Tier |
| — | **Access Decision**, **Justification**, **Validity**, **Invalidation Trigger**, **Evidence** |

### 3.5 Identity domains
Human, Non-Human (NHI) and AI Agent, as in [Core 3.2](core/scope.md). AI agents are treated as an **extension** of the common model with their own profile ([Core 11](core/identity-domains.md)), without assuming that the mechanisms are identical across domains.

### 3.6 Deliverable
The official glossary ([Glossary](glossary.md)), together with consolidated principles and ontology, with each canonical term defined exactly once.

**Completion criterion:** no concept used in the paper lacks a canonical definition, and no concept has two definitions.

---

## 4. Methodology and framework architecture

### 4.1 Research method
Adopt **Design Science Research** (Hevner et al., 2004; Peffers et al., 2007). The framework is the artefact, and the process follows these activities:

1. Problem identification (section 1).
2. Definition of solution objectives (sections 1 and 2).
3. Artefact design and development (Core).
4. Demonstration in scenarios (section 5, phase A).
5. Evaluation (section 5, phases B to D).
6. Communication (section 7).

### 4.2 Conceptual architecture
The canonical source is [Core section 6](core/architecture.md):

```mermaid
flowchart LR
    G["GOVERN"] -.-> C
    T(("Triggers<br/>T1–T9")) --> C["CONTEXTUALIZE"] --> A["ASSESS"] --> D["DECIDE<br/>D1–D6"] --> S["ASSURE"] --> T
    D -.->|hand-off| E[["Enforcement<br/>(outside the AAG)"]]
```

| Step | Input | Output |
|---|---|---|
| **GOVERN** | Risk appetite, organizational structure, regulatory requirements | Tier criteria, Decision Authority matrix, maximum validity, criteria C1–C7 |
| **CONTEXTUALIZE** | Trigger + inventory + signals | Contextualized Access Relationship, including context quality |
| **ASSESS** | Contextualized relationship | Inherent Risk (R1–R6), Residual Risk (R7), Risk Tier, SoD conflicts |
| **DECIDE** | Assessment + Decision Authority | Access Decision (D1–D6), with Decision Record, validity and Invalidation Triggers |
| **ASSURE** | Decision + enforcement result | Evidence, trigger monitoring, control testing |

**Changes from plan v0.1:**

- **ADAPT** was replaced by **DECIDE**. The v0.1 responses map to the closed taxonomy as follows: maintain → D1; reduce privileges or apply restrictions → D2; set conditions of use → D3 or D4; require additional controls → D4; route for approval → escalation via Decision Authority (not a decision); accept risk → D5; suspend or revoke → D6.
- **GOVERN** became the foundation layer.
- Reassessment is no longer a step. It is now driven by **Triggers**.

### 4.3 Decision model
The canonical source is [Core sections 7 and 8](core/decision-model.md). The model does **not** reduce to a single formula ([Core 7.3](core/risk-model.md)): it combines dominant factors, Risk Tiers, control criteria and decision rights. Weights and scales remain open in the Core ([Open Issues](core/open-issues.md)). For the study, the provisional instrument in [Appendix A](#appendix-a-provisional-study-instrument) is used; it does not change the Core.

### 4.4 Responsibility boundary
The AAG operates in the **Governance Plane**. It does not perform authentication, technical authorization, provisioning or monitoring ([Core 3.4](core/scope.md)). Acceptance of residual risk stays with the organizational Decision Authority.

### 4.5 Deliverable
Architecture, methodological flow, inputs and outputs per step, decision model and reassessment rules, plus an **application guide** for evaluators.

**Completion criterion:** an independent practitioner can apply the guide to an enterprise scenario without specific tools and without help from the author.

---

## 5. Scientific validation and experimentation

### 5.1 Objective
Produce verifiable evidence that the AAG is applicable, consistent and useful.

### 5.2 Scenarios
The canonical scenarios are [Core S1–S6](core/scenarios.md). The plan v0.1 scenarios map to them as follows:

| Plan v0.1 scenario | Core scenario |
|---|---|
| 1. Employee with privileged access after a role change | **S3** (and S1 for the standing privilege) |
| 2. Application with excessive permissions | **S2** (NHI without an owner and with excessive privilege) |
| 3. SoD conflict with a compensating control | **S6** |
| 4. Same permissions, resources of different criticality | **S7** (specific to this plan, see 5.2.1) |
| 5. AI agent that queries data and executes actions | **S5** |
| — | **S4** (third party with privileged remote access) |

Each scenario needs a **standardized description** (facts, available context and missing context) and a **reference answer** defined by experts who do not take part in the evaluation ([Appendix A.5](#a5-scenario-description-and-reference-answer-template)).

#### 5.2.1 S7 — Same privilege, different criticality
S7 is a **paired** scenario: S7a and S7b differ **only** in resource criticality (dimension R3). It exists only in this plan, as a validation instrument. Adding it to the Core requires a separate decision.

| Element | S7a | S7b |
|---|---|---|
| **Identity** | Operations analyst, internal employee, valid owner (line manager) | Same, a different person with the same profile |
| **Privilege** | Create and update records (no administration) | Same |
| **Resource** | Internal knowledge base, no personal data and no regulatory impact | Customer master data and bank details used for payments, with personal data and regulatory impact |
| **Purpose** | Keep operating procedures up to date | Keep records up to date for billing |
| **Usage** | Weekly use over the last 90 days | Same |
| **Exposure** | Standing access, corporate network only, with MFA | Same |
| **Controls** | No specific control | Monthly sample review of changes, with no evidence of recent testing |
| **Missing context** | — | — |

**Question to the evaluator:** classify the inherent and residual Risk Tier, and choose the decision (D1–D6), the validity, the Decision Authority and the applicable Invalidation Triggers.

**What S7 tests:** P6 (proportionality), R3, P7 (an untested control does not reduce risk) and how validity and authority vary by tier. If S7a and S7b receive the same assessment, dimension R3 is not influencing the decision.

### 5.3 Phases

**Phase A — Demonstration.** The author applies the AAG to S1–S6 and documents the artefact's gaps. The results feed the Core revision and are not used as evidence of effectiveness.

**Phase B — Inter-rater consistency.** Independent practitioners apply the guide to the same scenarios.

- **Design:** an AAG group compared with a baseline group (for example, a checklist based on ISO/IEC 27002 and NIST SP 800-53), with random allocation or a crossover design.
- **Measures:** V1 to V4.
- **Sample:** set in advance, with justification.

**Phase C — Comparison with existing approaches.** Analyse where decisions made with and without the AAG diverge, what additional information the AAG requires and which limitations remain. Superiority is not assumed.

**Phase D — Expert evaluation.** A panel covering IAM/IGA, cybersecurity, risk management, security architecture and AI governance. Use a structured method, such as a multi-round Delphi, to assess usefulness, completeness and applicability (V5 and V6). The phase must at least meet the roadmap target of review by 3 to 5 independent experts.

### 5.4 Validation metrics
These metrics evaluate the **framework as a research artefact**. They are different from the [operational indicators M1–M10](core/metrics.md), which an organization would use when adopting the AAG.

| ID | Metric | Operational definition (to be refined before collection) |
|---|---|---|
| **V1** | Decision Consistency | Inter-rater agreement on the D1–D6 decision and the Risk Tier (for example, Krippendorff's α) |
| **V2** | Risk Coverage | Share of the reference answer's risk factors identified by the evaluator |
| **V3** | Traceability | Share of minimum Decision Record attributes completed and justified |
| **V4** | Control Effectiveness Scrutiny | Share of compensating-control cases where the evaluator required evidence of effectiveness (C1–C7) |
| **V5** | Applicability | Expert rating per identity domain (on a predefined scale) |
| **V6** | Adaptability | Share of triggers injected into scenarios that led to the correct reassessment |

### 5.5 Threats to validity
- **Author bias:** the framework's author must not act as an evaluator or define the reference answers alone.
- **Construct validity:** V1–V6 must measure decision quality, not merely adherence to the AAG itself.
- **External validity:** synthetic scenarios do not capture full organizational complexity. A real-world case study is recommended as future work.
- **Learning effects** in crossover designs.

### 5.6 Ethics
Phases B and D involve human participants. They require informed consent, data anonymization and, where there is an institutional affiliation, ethics committee approval (in Brazil, via Plataforma Brasil).

### 5.7 Deliverable
A validation study with scenarios, protocol, participants and selection criteria, data, metrics, results, threats to validity and comparative analysis.

**Completion criterion:** reproducible results, with data and instruments made available, and limitations stated explicitly.

---

## 6. Limitations, scope and scientific positioning

### 6.1 Scope
The canonical source is [Core section 3](core/scope.md). In short, the AAG is a technology-independent access appropriateness decision method, applicable to humans, NHI and AI agents and complementary to standards and identity platforms. The AAG is **not** an IAM, IGA, PAM or CIEM platform, **not** a runtime authentication or authorization mechanism, **not** an access control model (such as RBAC or ABAC) and **not** a general AI governance framework.

### 6.2 Limitations to acknowledge
1. Dependence on the quality and availability of context (partly mitigated by the unknown-context rule).
2. Possible divergence between evaluators, which is exactly what phase B measures.
3. Difficulty of demonstrating the effectiveness of some controls.
4. Differences between organizational environments and regulated sectors.
5. The still-low maturity of NHI and AI-agent governance.
6. Tier criteria, validity ranges and weights that are still open ([Open Issues](core/open-issues.md)).
7. Operational cost of adoption at scale, addressed by [Enterprise stratification](core/enterprise.md).

### 6.3 Organizational responsibility
The AAG does not hand risk acceptance over to algorithms, tools or automated processes. Acceptance of residual risk stays with the formally designated Decision Authority.

### 6.4 Scientific positioning
A contribution to **Information Security Governance**, at the intersection of Identity and Access Governance and risk management. The contribution must be demonstrated through theoretical grounding, differentiation from the literature, formal definitions, a structured methodology, scenario demonstration and empirical validation.

**Completion criterion:** no claim in the paper goes beyond what the evidence in section 5 supports.

---

## 7. Paper structure

1. Abstract
2. Keywords
3. Introduction
4. Research Problem and Motivation
5. Related Work
6. Research Gap
7. Research Method (Design Science Research)
8. AAG Conceptual Foundations (ontology and principles)
9. AAG Core Framework (architecture, risk and decision models)
10. Evaluation Design
11. Results
12. Discussion
13. Threats to Validity and Limitations
14. Future Research
15. Conclusion
16. References

**Venues:** *Computers & Security* is the initial target. Alternatives, to be confirmed against scope and the type of evidence obtained, are *Journal of Information Security and Applications*, *Information & Computer Security* and access control conferences such as ACM SACMAT. A purely conceptual paper without section 5 is unlikely to hold up at the target venue.

---

## 8. Governance of the AAG's evolution

1. The **AAG Core** is the main conceptual reference. This plan references the Core and does not redefine it.
2. Sections 1 to 6 of this plan are the scientific development track.
3. Every change needs a rationale, a version and an entry in the [Change Log](changelog.md).
4. Concepts marked as stable are not rewritten without a technical or scientific rationale. Until version 1.0 the whole Core is Draft, so research-driven changes are expected.
5. New technologies do not change the Core's foundations without formal evaluation.
6. Vendor-specific specializations (Microsoft, Azure, Entra ID and others) are developed separately and stay out of the Core ([Core 3.3](core/scope.md)).
7. AI-agent governance is integrated progressively through the AI Agent Profile.
8. Every effectiveness claim needs matching evidence.

### 8.1 Mandatory actions before submission

| Action | Status |
|---|---|
| Resolve the identifier collision: "T1…T4" currently names both Risk Tiers ([Core 7.2](core/risk-model.md)) and Invalidation Triggers ([Core 8.5](core/decision-model.md)) | **Pending in the Core.** At the author's decision, the Core was not changed in this version. To avoid ambiguity, the plan and the study instruments write Risk Tiers as **Tier 1–Tier 4** and triggers as **T1–T9** |
| Define the tier criteria and validity ranges used in phase B | **Provisional:** [Appendix A](#appendix-a-provisional-study-instrument). It must be frozen (pre-registered) before data collection |
| Clear the name and trademark for "AAG" and "Adaptive Access Governance" | **Preliminary check done** ([Appendix B.2](#b2-name-check)). Trademark register searches (INPI, USPTO, EUIPO) are still needed |
| Choose the framework's license | **Done:** CC BY 4.0 |
| Check that the website is compatible with the venue's preprint policy | **Checked** ([Appendix B.1](#b1-preprint-policy)). Article types still need to be confirmed in the Guide for Authors |
| Verify every reference against its primary source | **Done** ([Appendix C](#appendix-c-references)). Items marked † must be reconfirmed via DOI |

---

## 9. Expected outcome

When this plan is complete, the AAG should have:

- a clearly classified scientific contribution;
- a structured literature review with a demonstrated gap;
- a consistent theoretical body, with single canonical definitions;
- a formalized architecture and decision model;
- a methodology that third parties can reproduce;
- an empirical validation with open data and instruments;
- documented scope and limitations;
- a paper ready for peer review.

!!! quote "Vision"
    The goal of the AAG is not to publish yet another IAM model. It is to develop an independent contribution to access governance in enterprise environments that treats identities, context, risk, controls, accountability and continuous reassessment as **a single governed decision**.

---

## Appendix A — Provisional study instrument

!!! warning "Nature of this appendix"
    This is a **research instrument**, created to make phase B reproducible. It is **non-normative** and **does not change the Core**. The proposed values are working hypotheses that the study itself must test. Before data collection, the final version must be frozen and pre-registered.

### A.1 Ordinal dimension scales
Each dimension is rated from 1 to 4 against anchored descriptors. The levels are **not multiplied** ([Core 7.3](core/risk-model.md#73-structural-rules)); they are used for table lookup and rules.

| Level | R2 Privilege Power | R3 Resource Criticality |
|---|---|---|
| **1** | Read access to non-sensitive data | No personal or regulated data; unavailability is tolerable |
| **2** | Limited write or transaction; read access to sensitive data | Relevant internal data; recoverable operational impact |
| **3** | Resource administration; large-scale write | Personal or financial data; regulatory impact or impact on a critical process |
| **4** | Ability to change or disable security controls or logs | Systemic resource (e.g., identity, payments, core production); severe impact |

### A.2 Inherent Tier classification
**Step 1 — Base Tier** (R2 × R3 lookup):

| R2 \ R3 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **1** | Tier 1 | Tier 1 | Tier 2 | Tier 2 |
| **2** | Tier 1 | Tier 2 | Tier 3 | Tier 3 |
| **3** | Tier 2 | Tier 2 | Tier 3 | Tier 4 |
| **4** | Tier 4 | Tier 4 | Tier 4 | Tier 4 |

**Step 2 — Aggravating factors** (each adds +1 Tier, up to a maximum of Tier 4):

- **R1:** external identity (third party or vendor) or unverified affiliation.
- **R4:** standing privilege **and** external access or authentication without MFA.
- **R6:** AI agent at Autonomy Level A2 or A3, or a Delegation Chain with more than one hop.

**Step 3 — Floors** (dominant factors from [Core 7.3](core/risk-model.md#73-structural-rules)):

- R2 = 4 → Tier 4.
- Administrative privilege (R2 = 3) on a resource with R3 ≥ 3 → at least Tier 3.
- No owner → at least Tier 3, and D1 Maintain is not allowed.
- Unknown owner, purpose or criticality → the affected dimension is rated at its highest plausible level ([Core 6.3](core/architecture.md#63-contextualize)).

**R5 (Usage)** does not change the Tier. No use in the last 90 days points to D2 Constrain or D6 Revoke as the starting hypothesis.

### A.3 Residual Tier
- A control reduces the Tier only if it meets **all** of criteria C1–C7 ([Core 9](core/compensating-controls.md)).
- Maximum reduction: **1 Tier**, even with several controls.
- The floors for no owner and for R2 = 4 are **not** reduced by controls.

### A.4 Maximum validity by Tier

| Tier | D1, D2, D4 | D3 JIT (per elevation) | D5 Accept |
|---|---|---|---|
| **Tier 1** | 12 months | — | 6 months |
| **Tier 2** | 6 months | 24 hours | 3 months |
| **Tier 3** | 3 months | 8 hours | 45 days |
| **Tier 4** | 1 month | 4 hours | 15 days |

Additional rules:

- For AI agents at Autonomy Level A2 or A3, validity periods are halved.
- **Decision expired without reassessment** (Core open issue 3): for the study, the relationship is no longer appropriate ([Core 4.4](core/ontology.md#44-central-definition-appropriate-access), condition 3). At Tier 3 or 4, the expected response is to suspend until reassessment. At Tier 1 or 2, notify the owner and allow up to 15 days for the new decision.
- Decision Authority follows the illustrative matrix in [Core 8.3](core/decision-model.md#83-decision-rights), read with Tier 1–4 in place of T1–T4.

### A.5 Scenario description and reference answer template
**Scenario description** (given to the evaluator):

1. Identity, domain and owner.
2. Resource and classification.
3. Effective privilege.
4. Declared purpose.
5. Usage data.
6. Exposure.
7. Existing controls and evidence.
8. Recent events.
9. **Missing context**, stated explicitly.

**Evaluator response** (fixed form): levels for R1–R6, inherent Tier, residual Tier, decision (D1–D6), validity, Decision Authority, Invalidation Triggers (T1–T9), required controls with the C criteria met, free-text justification and time spent.

**Reference answer:** prepared independently by at least 3 experts who do not take part in the evaluation, consolidated by consensus. Disagreements are recorded, not discarded. The framework's author is not on this panel.

### A.6 Metric scoring
| Metric | Unit of analysis | Calculation |
|---|---|---|
| **V1** | Scenario × evaluator | Krippendorff's α (nominal for D1–D6; ordinal for the Tier) |
| **V2** | Evaluator | Reference risk factors identified ÷ total reference risk factors |
| **V3** | Decision Record | Attributes from [Core 8.2](core/decision-model.md#82-decision-record-minimum-attributes) completed and justified ÷ 11 |
| **V4** | Cases with a compensating control | Cases where the evaluator required C5 (Tested) evidence ÷ total cases |
| **V5** | Expert × domain | 5-point Likert scale; H4 acceptance threshold: median ≥ 4 |
| **V6** | Injected trigger | Triggers handled with the correct reassessment ÷ total injected triggers |

---

## Appendix B — Preprint and name check

### B.1 Preprint policy
- Elsevier's sharing policy lets authors share their **preprint** "anytime and anywhere". Publishing on the website before submission is therefore compatible with the general policy ([Elsevier — Sharing](https://www.elsevier.com/about/policies-and-standards/sharing); [Policy FAQ](https://www.elsevier.com/about/policies-and-standards/sharing/policy-faq)).
- After acceptance, link the preprint to the published article's DOI.
- The website's **CC BY 4.0** license does not prevent submission. The accepted article, however, becomes subject to the publishing agreement, whether open access or subscription.
- **Pending:** confirm in the [Computers & Security Guide for Authors](https://www.sciencedirect.com/journal/computers-and-security/publish/guide-for-authors) which article types are accepted, the length limits and any journal-specific exceptions to the general policy.

### B.2 Name check
This is an informational survey, not legal advice.

| Term | Use found | Confusion risk |
|---|---|---|
| **AAG** | *Application Access Governance (AAG)*, a Pathlock product in the same market (access governance and SoD), launched in 2023 ([announcement](https://pathlock.com/pathlock-cloud-aag-release-announcement/)) | **Medium to high** |
| **Adaptive Access Governance** | Generic, descriptive use in an industry glossary ([NHIMG](https://nhimg.org/glossary/adaptive-access-governance/)). Close term: *Adaptive Identity Governance* ([SecureWorld, 2025](https://www.secureworld.io/industry-news/adaptive-identity-governance-access-decisions)) | **Low to medium** |

**Implications:**

1. The paper **must not** claim novelty for the term. The contribution is the method, not the name.
2. Spell out the acronym at first use and always use "Adaptive Access Governance (AAG)" in the title and keywords, to reduce confusion with the Pathlock product.
3. **Pending:** search the INPI, USPTO (TESS) and EUIPO (TMview) trademark registers, and run an exact-phrase search in Google Scholar and Scopus.

---

## Appendix C — References

APA 7 format. Items marked † have a confirmed title and source, but some detail (pages, authors or DOI) must still be reconfirmed via DOI before submission.

**Access control models**

- American National Standards Institute. (2012). *Information technology — Role based access control* (ANSI/INCITS 359-2012, reaffirmed 2022). ANSI.
- Atlam, H. F., Azad, M. A., Alassafi, M. O., Alshdadi, A. A., & Alenezi, A. (2020). Risk-based access control model: A systematic literature review. *Future Internet, 12*(6), 103. https://doi.org/10.3390/fi12060103
- Hu, V. C., Ferraiolo, D., Kuhn, R., Schnitzer, A., Sandlin, K., Miller, R., & Scarfone, K. (2014, updated 2019). *Guide to attribute based access control (ABAC) definition and considerations* (NIST SP 800-162). NIST. https://doi.org/10.6028/NIST.SP.800-162 †
- McGraw, R. W. (2009). *Risk-adaptable access control (RAdAC)*. NIST Privilege Management Workshop. https://csrc.nist.gov/csrc/media/events/privilege-management-workshop/documents/radac-paper0001.pdf †
- Sandhu, R. S., Coyne, E. J., Feinstein, H. L., & Youman, C. E. (1996). Role-based access control models. *Computer, 29*(2), 38–47. https://doi.org/10.1109/2.485845 †

**Zero Trust**

- Cybersecurity and Infrastructure Security Agency. (2023). *Zero trust maturity model* (Version 2.0). CISA. https://www.cisa.gov/resources-tools/resources/zero-trust-maturity-model
- Rose, S., Borchert, O., Mitchell, S., & Connelly, S. (2020). *Zero trust architecture* (NIST SP 800-207). NIST. https://doi.org/10.6028/NIST.SP.800-207

**Identity, controls and risk**

- COSO. (2013). *Internal control — Integrated framework*. Committee of Sponsoring Organizations of the Treadway Commission. †
- ISACA. (2018). *COBIT 2019 framework: Introduction and methodology*. ISACA. †
- ISO. (2018). *Risk management — Guidelines* (ISO 31000:2018).
- ISO/IEC. (2019). *IT security and privacy — A framework for identity management — Part 1: Terminology and concepts* (ISO/IEC 24760-1:2019).
- ISO/IEC. (2022). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC 27001:2022, incl. Amd 1:2024).
- ISO/IEC. (2022). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC 27002:2022). †
- ISO/IEC. (2022). *Information security, cybersecurity and privacy protection — Guidance on managing information security risks* (ISO/IEC 27005:2022).
- ISO/IEC. (2024). *A framework for access management* (ISO/IEC 29146:2024). †
- Joint Task Force. (2020). *Security and privacy controls for information systems and organizations* (NIST SP 800-53 Rev. 5, Release 5.2.0, 2025). NIST. https://doi.org/10.6028/NIST.SP.800-53r5 †
- National Institute of Standards and Technology. (2024). *The NIST cybersecurity framework (CSF) 2.0* (NIST CSWP 29). https://doi.org/10.6028/NIST.CSWP.29

**NHI and AI agents**

- ISO/IEC. (2023). *Information technology — Artificial intelligence — Management system* (ISO/IEC 42001:2023).
- OWASP Foundation. (2025). *OWASP non-human identities top 10 — 2025*. https://owasp.github.io/www-project-non-human-identities-top-10/2025/
- Tabassi, E. (2023). *Artificial intelligence risk management framework (AI RMF 1.0)* (NIST AI 100-1). NIST. https://doi.org/10.6028/NIST.AI.100-1

**Research method**

- Hayes, A. F., & Krippendorff, K. (2007). Answering the call for a standard reliability measure for coding data. *Communication Methods and Measures, 1*(1), 77–89. https://doi.org/10.1080/19312450709336664
- Hevner, A. R., March, S. T., Park, J., & Ram, S. (2004). Design science in information systems research. *MIS Quarterly, 28*(1), 75–105. https://doi.org/10.2307/25148625 †
- Okoli, C., & Pawlowski, S. D. (2004). The Delphi method as a research tool: An example, design considerations and applications. *Information & Management, 42*(1), 15–29. https://doi.org/10.1016/j.im.2003.11.002 †
- Page, M. J., McKenzie, J. E., Bossuyt, P. M., et al. (2021). The PRISMA 2020 statement: An updated guideline for reporting systematic reviews. *BMJ, 372*, n71. https://doi.org/10.1136/bmj.n71 †
- Peffers, K., Tuunanen, T., Rothenberger, M. A., & Chatterjee, S. (2007). A design science research methodology for information systems research. *Journal of Management Information Systems, 24*(3), 45–77. https://doi.org/10.2753/MIS0742-1222240302

---

<p style="text-align:center;"><strong>AAG — Adaptive Access Governance</strong><br/><em>Every access is a risk decision with an expiration date.</em><br/><em>From Static Access Control to Adaptive Access Governance.</em></p>
