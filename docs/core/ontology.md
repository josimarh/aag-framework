# 4. Ontologia — conceitos fundamentais

A ontologia é a base do AAG. Todos os princípios, etapas e decisões operam sobre os conceitos abaixo. Esta seção também é o núcleo do [glossário oficial](../glossary.md).

```mermaid
flowchart TB
    ID["Identity"] --> AR["Access Relationship"]
    RS["Resource"] --> AR
    PV["Privilege"] --> AR
    PU["Purpose"] --> AR
    OW["Accountable Owner"] --> AR
    AR -->|coberta por| DEC["Access Decision"]
    DEC --> SC["Decision Scope<br/>Individual · Class"]
    DEC --> JU["Justification"]
    DEC --> VA["Validity"]
    DEC --> IT["Invalidation Triggers"]
    DEC --> CT["Controls / Compensating Controls"]
    DEC --> EV["Evidence"]
    DA["Decision Authority"] --> DEC
```

## 4.1 Conceitos centrais

**Access Relationship (Relação de Acesso)**
A unidade fundamental de análise do AAG. É a associação entre uma **Identity**, um **Resource** e um **Privilege**, estabelecida para uma **Purpose**, sob a responsabilidade de um **Accountable Owner**. Toda governança no AAG incide sobre Access Relationships, nunca sobre "acessos" genéricos.

**Identity**
Qualquer entidade, humana, não humana ou agente de IA, capaz de se autenticar ou de ser representada para obter acesso. Contas, credenciais e sessões são meios pelos quais uma identidade exerce acesso; não são, por si só, unidades de governança do AAG (ver [glossário](../glossary.md)).

**Resource**
Sistema, dado, aplicação, infraestrutura, API, ferramenta ou capacidade sobre a qual se exerce acesso.

**Privilege**
O conjunto de ações que a identidade pode executar sobre o recurso. Pode ser expresso como entitlement, papel, permissão, escopo ou capacidade.

**Purpose (Finalidade)**
A razão de negócio ou operacional declarada que justifica a existência da relação. Pode ser declarada individualmente ou herdada de uma Class Decision.

**Accountable Owner**
O humano responsável pela existência e pelo uso adequado de uma identidade ou relação de acesso. O owner da **identidade** responde por sua existência (para humanos, normalmente o gestor; para NHI e agentes de IA, o responsável pelo sistema ou pelo agente). O owner da **relação** responde pela adequação daquele acesso (normalmente o owner do recurso ou da classe de acesso). Podem ser pessoas diferentes.

**Access Decision**
O ato formal e registrado que determina o tratamento de uma ou mais Access Relationships. É o principal objeto governado pelo AAG.

**Decision Scope**
O conjunto de relações coberto por uma Access Decision:

- **Individual Decision:** cobre uma única Access Relationship.
- **Class Decision:** cobre todas as relações que atendem a um critério de pertencimento explícito (por exemplo, papel, área, tipo de identidade ou recurso).

O Decision Scope é o mecanismo que permite aplicar o AAG em escala (ver [seção 8.6](decision-model.md#86-decision-scope-individual-e-class-decisions)).

**Justification**
A fundamentação da decisão, que relaciona finalidade, risco, controles e contexto.

**Validity**
O período durante o qual uma decisão é considerada vigente. **Nenhuma decisão no AAG é indefinida.**

**Invalidation Trigger**
Um evento ou condição que suspende a validade de uma decisão e exige reavaliação antes do prazo.

**Decision Authority**
O papel com legitimidade para tomar determinada decisão, conforme o nível de risco envolvido. Distingue-se do Accountable Owner: o owner responde pela relação; a Decision Authority decide sobre ela. Em níveis de risco baixos, podem coincidir.

**Evidence**
O registro verificável que demonstra o que foi decidido, por quem, com base em quê e com qual resultado.

## 4.2 Conceitos de risco e controle

**Inherent Risk**
O risco da Access Relationship sem considerar os controles existentes.

**Residual Risk**
O risco que permanece depois de considerar os controles cuja efetividade foi **demonstrada**.

**Risk Appetite / Risk Tolerance**
O nível de risco que a organização aceita, definido pela camada GOVERN. É a referência de toda proporcionalidade.

**Control**
Uma medida preventiva, detectiva ou corretiva que reduz a probabilidade ou o impacto do uso indevido de um acesso.

**Compensating Control**
Um controle adotado quando o tratamento ideal (por exemplo, remover um conflito de SoD) não é viável. Precisa atender aos critérios e ao método de verificação da [seção 9](compensating-controls.md).

**Risk Acceptance**
A decisão formal de manter um risco residual acima do esperado. Tem dono, justificativa e prazo de validade reduzido.

## 4.3 Conceitos específicos para NHI e agentes de IA

**Delegation Chain**
A sequência de identidades em nome das quais uma ação é executada. Exemplo: usuário → agente → subagente → ferramenta.

**Effective Privilege**
O privilégio que a identidade efetivamente consegue exercer, considerando a delegação, a herança e a composição de permissões.

**Autonomy Level**
O grau em que um agente executa ações sem intervenção humana prévia (ver [Identity Domain Profiles](identity-domains.md#113-autonomy-levels-preliminar)).

**Capability Combination**
O conjunto de capacidades simultaneamente disponíveis para uma identidade. É a base para identificar combinações tóxicas (ver [seção 10](sod.md)).

## 4.4 Definição central: acesso apropriado

!!! abstract "Definição"
    Uma Access Relationship é **apropriada** (*appropriate*) quando, simultaneamente:

    1. possui um **Accountable Owner** válido;
    2. possui uma **Purpose** declarada e vigente, própria ou herdada de uma Class Decision;
    3. está coberta por uma **Access Decision** vigente, individual ou por classe, dentro da **Validity**;
    4. tem **Residual Risk** dentro do apetite definido ou coberto por uma **Risk Acceptance** vigente;
    5. não possui **Invalidation Trigger** pendente de tratamento.

Essa definição torna "adequação" um estado **verificável**, não uma opinião. Ela é o critério de sucesso de todo o framework.
