# 12. Enterprise Applicability

## 12.1 Scale through tiering
AAG does not assume a human decision on each of the millions of relationships in a large organization.

| Risk Tier | Predominant governance mode |
|---|---|
| **T1** | Automated policy; human decision by exception |
| **T2** | Automated policy with sampling and human validation |
| **T3** | Individual human decision, supported by context |
| **T4** | Individual human decision, with elevated authority and reinforced controls |

## 12.2 Automatability
AAG criteria **SHOULD** be expressible as executable policy. A criterion that can only be applied through human judgment does not scale and **SHOULD** be restricted to tiers T3 and T4.

## 12.3 Progressive adoption
AAG does not require full implementation. The organization **MAY** start with:

1. One identity domain (for example, NHI).
2. A set of critical resources.
3. Tiers T3 and T4.

It then expands progressively.

## 12.4 Coexistence
AAG **MUST** be able to incorporate existing processes such as certifications, SoD rulesets, exception management and GRC. It reorients these processes. It does not require replacing them.
