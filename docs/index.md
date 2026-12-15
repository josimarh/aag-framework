---
hide:
  - navigation
  - toc
---

<div class="aag-hero" markdown>

<p class="aag-eyebrow">Framework · AAG Core v0.3 — Draft</p>

# Adaptive Access Governance

<p class="aag-thesis">Todo acesso é uma decisão de risco com prazo de validade.</p>

<p class="aag-lead">O AAG é um framework de governança de acessos para organizações Enterprise. Ele define <strong>como decidir</strong> se um acesso continua apropriado, <strong>quem decide</strong>, <strong>com que critério</strong>, <strong>por quanto tempo</strong> e <strong>quando decidir novamente</strong>, para identidades humanas, não humanas e agentes de IA.</p>

[Ler o AAG Core](core/index.md){ .md-button .md-button--primary }
[Princípios](core/principles.md){ .md-button }

</div>

## O problema

As organizações não conseguem demonstrar, de forma contínua e defensável, que cada acesso relevante permanece apropriado. As informações e decisões necessárias para isso estão distribuídas entre disciplinas, processos e ferramentas que não compartilham um modelo de decisão comum.

| Camada | Quem ocupa | O que responde |
|---|---|---|
| **Normas e frameworks** | NIST, ISO, COBIT, CIS | **O que** deve ser controlado |
| **Lacuna — AAG** | — | **Como decidir** se um acesso específico é apropriado |
| **Tecnologia** | IGA, PAM, IdP, CIEM, ITDR | **Como** executar e automatizar controles |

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

    [:octicons-arrow-right-24: Identity Domain Profiles](core/identity-domains.md)

</div>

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

!!! warning "Status: AAG Core v0.3 — Draft"
    Este conteúdo está em consolidação e **não é normativo** até a publicação da versão 1.0, que ocorrerá após validação e revisão externa.

<p class="aag-signature"><strong>AAG — Adaptive Access Governance</strong><br/><em>From Static Access Control to Adaptive Access Governance.</em><br/><span class="aag-meta">Josimar Hedler · Dezembro de 2026</span></p>
