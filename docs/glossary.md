# Glossário

Glossário oficial do AAG. As definições completas estão na [Ontologia](core/ontology.md).

## Termos do framework

| Termo | Definição resumida |
|---|---|
| **Access Decision** | Ato formal e registrado que determina o tratamento de uma ou mais Access Relationships |
| **Access Relationship** | Unidade de análise do AAG: identidade + recurso + privilégio, para uma finalidade, sob um owner |
| **Accountable Owner** | Humano responsável por uma identidade (sua existência) ou por uma relação de acesso (sua adequação) |
| **Appropriate (acesso apropriado)** | Relação com owner válido, finalidade vigente, decisão vigente, risco residual aceito e sem gatilho pendente |
| **Autonomy Level** | Grau em que um agente executa ações sem intervenção humana prévia (A0–A3) |
| **Capability Combination** | Conjunto de capacidades simultâneas de uma identidade, base para identificar combinações tóxicas |
| **Class Decision** | Access Decision que cobre todas as relações que atendem a um critério de pertencimento explícito |
| **Compensating Control** | Controle adotado quando o tratamento ideal é inviável; precisa atender aos critérios C1–C7 e ao método de verificação |
| **Control** | Medida preventiva, detectiva ou corretiva que reduz probabilidade ou impacto de uso indevido |
| **Decision Authority** | Papel com legitimidade para tomar uma decisão conforme o nível de risco |
| **Decision Record** | Registro com os atributos mínimos de uma Access Decision |
| **Decision Scope** | Conjunto de relações coberto por uma decisão: individual ou por classe |
| **Delegation Chain** | Sequência de identidades em nome das quais uma ação é executada |
| **Design Test** | Verificação de que um controle, se operar como descrito, reduz o risco específico |
| **Dominant Factor** | Condição que, por si só, define um nível mínimo de risco |
| **Effective Privilege** | Privilégio efetivamente exercível, considerando delegação, herança e composição |
| **Enforcement Plane** | Camada tecnológica que executa as decisões (IGA, PAM, IdP, PDP/PEP) |
| **Evidence** | Registro verificável do que foi decidido, por quem, com base em quê e com qual resultado |
| **Governance Plane** | Camada em que o AAG define, avalia, decide e assegura |
| **Identity** | Entidade humana, não humana ou agente de IA capaz de obter acesso |
| **Individual Decision** | Access Decision que cobre uma única Access Relationship; obrigatória para RT3 e RT4 |
| **Inherent Risk** | Risco da relação sem considerar controles |
| **Invalidation Trigger** | Evento que suspende a validade de uma decisão e exige reavaliação (TR1–TR9) |
| **Justification** | Fundamentação da decisão |
| **Operating Effectiveness Test** | Verificação de que um controle de fato operou como descrito durante o período |
| **Privilege** | Conjunto de ações que a identidade pode executar sobre o recurso |
| **Purpose** | Razão declarada que justifica a existência da relação; própria ou herdada de Class Decision |
| **Residual Risk** | Risco que permanece após considerar controles com efetividade demonstrada |
| **Resource** | Sistema, dado, aplicação, infraestrutura, API, ferramenta ou capacidade acessada |
| **Risk Acceptance** | Decisão formal de manter risco residual acima do esperado, com dono e prazo reduzido |
| **Risk Appetite / Tolerance** | Nível de risco que a organização aceita, definido na camada GOVERN |
| **Risk Tier** | Nível de risco da relação: RT1 Low, RT2 Moderate, RT3 High, RT4 Critical |
| **Signal Plane** | Fontes de contexto e eventos consumidas pelo AAG |
| **Standing Privilege** | Privilégio permanente, não concedido sob demanda |
| **Validity** | Período em que uma decisão é considerada vigente |

## Termos técnicos relacionados
Termos usados no AAG com significado técnico usual. Não são unidades de governança do framework.

| Termo | Significado no contexto do AAG |
|---|---|
| **Account (conta)** | Representação de uma identidade em um sistema específico. Uma identidade pode ter várias contas. |
| **Credential (credencial)** | Meio de autenticação de uma conta: senha, chave, certificado, token. |
| **Principal** | Entidade autenticada reconhecida por um sistema no momento do acesso (usuário, service principal, workload). |
| **Session (sessão)** | Período de uso autenticado de uma conta. É o objeto da autorização em tempo de execução, fora do escopo do AAG. |
