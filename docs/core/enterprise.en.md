# 12. Enterprise Applicability

## 12.1 Scale through tiering
AAG does not assume a human decision on each of the millions of relationships in a large organization. Scale is achieved by combining Risk Tiers and Decision Scope ([section 8.6](decision-model.md#86-decision-scope-individual-and-class-decisions)).

| Risk Tier | Decision Scope | Predominant governance mode |
|---|---|---|
| **RT1** | Class Decision | Automated policy; human decision by exception |
| **RT2** | Class Decision | Automated policy with sample-based verification |
| **RT3** | Individual Decision | Individual human decision, supported by context |
| **RT4** | Individual Decision | Individual human decision, with elevated authority and reinforced controls |

## 12.2 Automatability
AAG criteria **SHOULD** be expressible as executable policy. A criterion that can only be applied through human judgment does not scale and **SHOULD** be restricted to RT3 and RT4. Automation executes decisions but does not replace the Decision Authority (P6.4).

## 12.3 Progressive adoption
AAG does not require full implementation. The organization **MAY** start with:

1. One identity domain (for example, NHI).
2. A set of critical resources.
3. Tiers RT3 and RT4.

It then expands progressively.

## 12.4 Coexistence
AAG **MUST** be able to incorporate existing processes such as certifications, SoD rulesets, exception management and GRC. It reorients these processes. It does not require replacing them.

## 12.5 Adoption roadmap
Recommended sequence for organizations getting started (informative):

| Stage | Action | Outcome |
|---|---|---|
| **1. Inventory** | Consolidate identities, resources, privileges and owners from authoritative sources | Base of Access Relationships and a map of context gaps |
| **2. Automated triage** | Apply the dominant factors (7.4, Step 1) to the inventory | Prioritized list of RT3+ relationships and relationships without an owner |
| **3. First individual decisions** | Address NHI without owners, standing administrative privileges and SoD conflicts | Immediate reduction of the most severe exposure |
| **4. Class Decisions** | Define classes for baseline access by role and department (RT1/RT2) | Coverage of most relationships with reduced human effort |
| **5. Triggers** | Connect HR events, resource changes and risk signals | Event-driven reassessment (P9) |
| **6. ASSURE** | Measure the indicators in [section 13](metrics.md) and test controls | Continuous evidence of appropriateness |
