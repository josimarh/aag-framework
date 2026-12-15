---
hide:
  - navigation
  - toc
---

<div class="aag-hero" markdown>

<p class="aag-eyebrow">Framework · AAG Core v0.3 — Draft</p>

# Adaptive Access Governance

<p class="aag-thesis">Every access is a risk decision with an expiration date.</p>

<p class="aag-lead">AAG is an access governance framework for Enterprise organizations. It defines <strong>how to decide</strong> whether an access remains appropriate, <strong>who decides</strong>, <strong>on what criteria</strong>, <strong>for how long</strong> and <strong>when to decide again</strong>, for human, non-human and AI agent identities.</p>

[Read the AAG Core](core/index.md){ .md-button .md-button--primary }
[Principles](core/principles.md){ .md-button }

</div>

## The problem

Organizations cannot demonstrate, continuously and defensibly, that each relevant access remains appropriate. The information and decisions required to do so are spread across disciplines, processes and tools that do not share a common decision model.

| Layer | Who occupies it | What it answers |
|---|---|---|
| **Standards and frameworks** | NIST, ISO, COBIT, CIS | **What** must be controlled |
| **Gap — AAG** | — | **How to decide** whether a specific access is appropriate |
| **Technology** | IGA, PAM, IdP, CIEM, ITDR | **How** to execute and automate controls |

## Framework pillars

<div class="grid cards" markdown>

-   **Access Relationship as the unit of analysis**

    ---

    Governance applies to formal relationships: identity, resource, privilege, purpose and accountable owner.

    [:octicons-arrow-right-24: Ontology](core/ontology.md)

-   **Governed decisions with an expiration date**

    ---

    Every decision has authority, justification, evidence and validity. None is indefinite.

    [:octicons-arrow-right-24: Decision Model](core/decision-model.md)

-   **Event-driven reassessment**

    ---

    Context changes reopen the decision, regardless of the calendar.

    [:octicons-arrow-right-24: Conceptual Architecture](core/architecture.md)

-   **Humans, NHI and AI agents**

    ---

    One common logic, with specific profiles for each identity domain.

    [:octicons-arrow-right-24: Identity Domain Profiles](core/identity-domains.md)

</div>

## From static governance to adaptive governance

| From (prevailing model) | To (AAG) |
|---|---|
| Governing **permissions** | Governing **decisions about permissions** |
| **Calendar-based** review | Reassessment driven by **events** and **validity** |
| Approval **without expiration** | Every decision **expires** |
| Same effort for every access | Effort **proportional to risk** |
| Compensating control **declared** | Compensating control **demonstrated** |
| **Diffuse** accountability | Every identity resolves to an **accountable human** |
| Humans, NHI and AI in **silos** | **Common logic** with domain profiles |

!!! warning "Status: AAG Core v0.3 — Draft"
    This content is being consolidated and is **non-normative** until the release of version 1.0, which will follow validation and external review.

<p class="aag-signature"><strong>AAG — Adaptive Access Governance</strong><br/><em>From Static Access Control to Adaptive Access Governance.</em><br/><span class="aag-meta">Josimar Hedler · December 2026</span></p>
