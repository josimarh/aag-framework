---
hide:
  - navigation
  - toc
---

# AAG — Adaptive Access Governance

<p style="font-size:1.4em; font-weight:300; margin-top:-0.5em;"><em>Every access is a risk decision with an expiration date.</em></p>

O **AAG** é um framework de governança adaptativa de acessos para organizações Enterprise. Ele define **como decidir** se um acesso continua apropriado, **quem decide**, **com que critério**, **por quanto tempo** e **quando decidir novamente**. Aplica-se a identidades humanas, não humanas e agentes de IA.

[Conheça o AAG Core](core/index.md){ .md-button .md-button--primary }
[Princípios](core/principles.md){ .md-button }
[Roadmap](roadmap.md){ .md-button }

!!! warning "Status: AAG Core v0.2 — Draft"
    Este conteúdo está em consolidação e **não é normativo** até a publicação da versão 1.0, que ocorrerá após validação e revisão externa.

---

## O problema

As organizações não conseguem demonstrar, de forma contínua e defensável, que cada acesso relevante permanece apropriado. As informações e decisões necessárias para isso estão distribuídas entre disciplinas, processos e ferramentas que não compartilham um modelo de decisão comum.

| Camada | Quem ocupa | O que responde |
|---|---|---|
| **Normas e frameworks** | NIST, ISO, COBIT, CIS | **O que** deve ser controlado |
| **Lacuna — AAG** | — | **Como decidir** se um acesso específico é apropriado |
| **Tecnologia** | IGA, PAM, IdP, CIEM, ITDR | **Como** executar e automatizar controles |

---

## Pilares do framework

<div class="grid cards" markdown>

-   **Access Relationship como unidade de análise**

    ---

    A governança incide sobre relações formais: identidade, recurso, privilégio, finalidade e responsável.

    [:octicons-arrow-right-24: Ontologia](core/ontology.md)

-   **Decisões governadas, com prazo de validade**

    ---

    Toda decisão tem autoridade, justificativa, evidência e validade. Nenhuma é indefinida.

    [:octicons-arrow-right-24: Modelo de decisão](core/decision-model.md)

-   **Reavaliação orientada a eventos**

    ---

    Mudanças de contexto reabrem a decisão, independentemente do calendário.

    [:octicons-arrow-right-24: Arquitetura conceitual](core/architecture.md)

-   **Humanos, NHI e agentes de IA**

    ---

    Uma lógica comum, com perfis específicos para cada domínio de identidade.

    [:octicons-arrow-right-24: Identity Domains](identity-domains.md)

</div>

---

## Da governança estática à governança adaptativa

| De (modelo predominante) | Para (AAG) |
|---|---|
| Governar **permissões** | Governar **decisões sobre permissões** |
| Revisão por **calendário** | Reavaliação por **evento** e por **validade** |
| Aprovação **sem prazo** | Toda decisão **expira** |
| Mesmo esforço para todo acesso | Esforço **proporcional ao risco** |
| Controle compensatório **declarado** | Controle compensatório **demonstrado** |
| Responsabilidade **difusa** | Toda identidade resolve para um **humano responsável** |
| Humanos, NHI e IA em **silos** | **Lógica comum** com perfis por domínio |

---

<p style="text-align:center;"><strong>AAG — Adaptive Access Governance</strong><br/><em>From Static Access Control to Adaptive Access Governance.</em></p>
