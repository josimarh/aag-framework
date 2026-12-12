# 1. O problema

## 1.1 Formulação

> As organizações não conseguem demonstrar, de forma contínua e defensável, que cada acesso relevante permanece apropriado. As informações e decisões necessárias para isso estão distribuídas entre disciplinas, processos e ferramentas que não compartilham um modelo de decisão comum.

## 1.2 Sintomas observáveis
O problema se manifesta em sinais mensuráveis:

- **Certificações de acesso com altas taxas de aprovação e baixa taxa de revogação.** O revisor aprova o que não entende, porque os entitlements não têm semântica de negócio.
- **Exceções e aceitações de risco sem prazo**, que se tornam permanentes.
- **Privilégios permanentes (standing privileges)** em recursos críticos, sem justificativa vigente.
- **Entitlements concedidos e nunca utilizados.**
- **Identidades não humanas sem responsável identificável.**
- **Controles compensatórios declarados, mas nunca testados.**
- **Conflitos de SoD tratados só dentro de sistemas isolados**, sem visão entre sistemas.
- **Agentes de IA** operando com permissões herdadas, amplas ou sem cadeia de responsabilidade definida.
- **Auditorias que verificam se o processo foi executado**, mas não se a decisão foi adequada.

## 1.3 Por que as abordagens atuais não resolvem
O ecossistema atual tem duas camadas bem desenvolvidas e uma lacuna entre elas:

| Camada | Quem ocupa | O que responde |
|---|---|---|
| **Normas e frameworks** | NIST, ISO, COBIT, CIS | **O que** deve ser controlado |
| **Lacuna** | — | **Como decidir** se um acesso específico é apropriado, quem decide, com que critério, por quanto tempo e o que invalida a decisão |
| **Tecnologia** | Plataformas de IGA, PAM, IdP, CIEM, ITDR | **Como** executar e automatizar controles |

**O AAG ocupa essa lacuna.** O AAG não é mais um modelo de controle nem uma plataforma: é um **método de decisão de adequação de acesso**.
