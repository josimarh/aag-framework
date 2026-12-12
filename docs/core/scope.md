# 3. Escopo e limites

## 3.1 Público
Organizações **Enterprise**: grande volume de identidades e recursos, ambientes híbridos ou multicloud, requisitos regulatórios e estruturas de responsabilidade em múltiplos níveis.

## 3.2 Domínios de identidade
O AAG governa **Access Relationships** de três domínios:

| Domínio | Abrange |
|---|---|
| **Human Identities** | Colaboradores, terceiros, fornecedores, administradores, parceiros |
| **Non-Human Identities (NHI)** | Contas de serviço, aplicações, workloads, identidades gerenciadas, automações, chaves e tokens com identidade associada |
| **AI Agent Identities** | Agentes de IA com identidade, permissões e capacidade de executar ações sobre recursos organizacionais |

## 3.3 Estrutura: Core + Profiles
- O **AAG Core** define a ontologia, os princípios, a arquitetura e a lógica de decisão comuns aos três domínios.
- Os **AAG Profiles** (Human, NHI e AI Agent) definem as especificidades de cada domínio: ciclo de vida, gatilhos, fatores de risco e controles típicos.

O Core **NÃO DEVE** conter elementos dependentes de tecnologia, protocolo ou fabricante específico.

## 3.4 Planos de operação
O AAG opera no **plano de governança**. Ele consome sinais e entrega decisões, mas não executa controles.

```mermaid
flowchart LR
    SIG["Signal Plane<br/>RH, CMDB, logs, uso,<br/>detecção de ameaças, sinais de risco"] --> GOV["Governance Plane<br/>AAG"]
    GOV --> ENF["Enforcement Plane<br/>IGA, PAM, IdP, PDP/PEP,<br/>provisionamento"]
    ENF --> SIG
```

- **Signal Plane:** fontes de contexto e eventos.
- **Governance Plane:** onde o AAG define, avalia, decide e assegura.
- **Enforcement Plane:** onde as decisões são executadas por tecnologia.

## 3.5 O que o AAG é
- Um framework conceitual e metodológico de **decisão de adequação de acesso**.
- Agnóstico de tecnologia e de fabricante.
- Aplicável a humanos, NHI e agentes de IA.
- Complementar a normas de controle e a plataformas de identidade.

## 3.6 O que o AAG não é
- Não é uma plataforma de IAM, IGA, PAM, PIM ou CIEM.
- Não é um mecanismo de autenticação ou de autorização em tempo de execução.
- Não é um modelo de controle de acesso (como RBAC ou ABAC). Ele pode ser aplicado sobre qualquer um deles.
- Não é um framework de governança de IA em geral. Trata exclusivamente de **identidade e acesso** de agentes de IA.
- Não substitui normas de controle (NIST, ISO). Complementa essas normas no ponto em que elas não definem método de decisão.
