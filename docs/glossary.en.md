# Glossary

Official AAG glossary. Full definitions are in the [Ontology](core/ontology.md).

## Framework terms

| Term | Short definition |
|---|---|
| **Access Decision** | Formal, recorded act that determines how one or more Access Relationships are treated |
| **Access Relationship** | AAG's unit of analysis: identity + resource + privilege, for a purpose, under an owner |
| **Accountable Owner** | Human accountable for an identity (its existence) or an access relationship (its appropriateness) |
| **Appropriate (access)** | Relationship with a valid owner, current purpose, current decision, accepted residual risk and no pending trigger |
| **Autonomy Level** | Degree to which an agent executes actions without prior human intervention (A0–A3) |
| **Capability Combination** | Set of simultaneous capabilities of an identity, the basis for identifying toxic combinations |
| **Class Decision** | Access Decision covering every relationship that meets an explicit membership criterion |
| **Compensating Control** | Control adopted when the ideal treatment is unfeasible; must meet criteria C1–C7 and the verification method |
| **Control** | Preventive, detective or corrective measure that reduces likelihood or impact of misuse |
| **Decision Authority** | Role with the legitimacy to make a decision according to the risk level |
| **Decision Record** | Record containing the minimum attributes of an Access Decision |
| **Decision Scope** | Set of relationships covered by a decision: individual or class |
| **Delegation Chain** | Sequence of identities on whose behalf an action is executed |
| **Design Test** | Verification that a control, if it operates as described, reduces the specific risk |
| **Dominant Factor** | Condition that on its own defines a minimum risk level |
| **Effective Privilege** | Privilege actually exercisable, considering delegation, inheritance and composition |
| **Enforcement Plane** | Technology layer that executes decisions (IGA, PAM, IdP, PDP/PEP) |
| **Evidence** | Verifiable record of what was decided, by whom, on what basis and with what outcome |
| **Governance Plane** | Layer in which AAG defines, assesses, decides and assures |
| **Identity** | Human, non-human or AI agent entity capable of obtaining access |
| **Individual Decision** | Access Decision covering a single Access Relationship; mandatory for RT3 and RT4 |
| **Inherent Risk** | Risk of the relationship without considering controls |
| **Invalidation Trigger** | Event that suspends a decision's validity and requires reassessment (TR1–TR9) |
| **Justification** | Rationale for the decision |
| **Operating Effectiveness Test** | Verification that a control actually operated as described during the period |
| **Privilege** | Set of actions the identity can perform on the resource |
| **Purpose** | Declared reason that justifies the existence of the relationship; own or inherited from a Class Decision |
| **Residual Risk** | Risk remaining after considering controls with demonstrated effectiveness |
| **Resource** | System, data, application, infrastructure, API, tool or capability being accessed |
| **Risk Acceptance** | Formal decision to retain residual risk above the expected level, with an owner and shortened validity |
| **Risk Appetite / Tolerance** | Level of risk the organization accepts, defined in the GOVERN layer |
| **Risk Tier** | Risk level of the relationship: RT1 Low, RT2 Moderate, RT3 High, RT4 Critical |
| **Signal Plane** | Sources of context and events consumed by AAG |
| **Standing Privilege** | Permanent privilege, not granted on demand |
| **Validity** | Period during which a decision is considered current |

## Related technical terms
Terms used in AAG with their usual technical meaning. They are not framework units of governance.

| Term | Meaning in the AAG context |
|---|---|
| **Account** | Representation of an identity in a specific system. One identity may have several accounts. |
| **Credential** | Authentication means for an account: password, key, certificate, token. |
| **Principal** | Authenticated entity recognized by a system at access time (user, service principal, workload). |
| **Session** | Period of authenticated use of an account. It is the object of runtime authorization, outside AAG's scope. |
