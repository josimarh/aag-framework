# 6. Arquitetura conceitual — AAG Decision Loop

## 6.1 Visão geral
O AAG organiza a governança em uma **camada de fundação** (GOVERN) e um **ciclo de decisão** (CONTEXTUALIZE → ASSESS → DECIDE → ASSURE), iniciado por **Triggers**.

```mermaid
flowchart TB
    G["GOVERN<br/>apetite a risco · direitos de decisão · ownership · políticas · critérios"]
    T(("Triggers"))
    C["CONTEXTUALIZE"]
    A["ASSESS"]
    D["DECIDE"]
    E[["Enforcement<br/>(fora do AAG)"]]
    S["ASSURE"]
    T --> C --> A --> D --> S --> T
    D -.->|repasse| E
    E -.->|resultado| S
    G -.-> C
    G -.-> A
    G -.-> D
    G -.-> S
```

O ciclo **não é periódico por natureza**. Ele é iniciado por gatilhos, entre eles a expiração da validade. A periodicidade passa a ser um gatilho entre outros.

## 6.2 GOVERN — camada de fundação
**Propósito:** estabelecer as referências sem as quais nenhuma decisão é proporcional nem legítima.

**Define:**

- O apetite e a tolerância a risco de acesso.
- Os critérios de classificação em Risk Tiers.
- A matriz de Decision Authority.
- O modelo de ownership para os três domínios de identidade.
- A validade máxima por Risk Tier.
- Os Invalidation Triggers aplicáveis.
- Os critérios de aceitação de Compensating Controls.
- As fontes autoritativas de contexto.

**Pergunta-chave:** *Com que referências, e com que autoridade, as decisões de acesso são tomadas?*

## 6.3 CONTEXTUALIZE
**Propósito:** estabelecer o que existe e em que contexto.

**Inclui:**

- **Descoberta e inventário:** identidades, recursos, privilégios e relações. É uma pré-condição.
- Atribuição do owner e da finalidade.
- Criticidade do recurso e classificação dos dados.
- Privilégio efetivo, incluindo herança e delegação.
- Relações com outros acessos da mesma identidade ou cadeia.
- Dados de uso.
- **Qualidade do contexto:** o quanto se sabe e com que confiabilidade.

!!! danger "Regra do contexto desconhecido"
    *Contexto desconhecido não é contexto neutro.*

    Uma relação cujo owner, finalidade ou criticidade não pode ser determinado **DEVE** ser tratada no mínimo como de risco elevado e **NÃO DEVE** receber a decisão Maintain com validade padrão.

**Pergunta-chave:** *O que é esta relação de acesso, por que ela existe e quanto sabemos sobre ela?*

## 6.4 ASSESS
**Propósito:** determinar o risco inerente e o residual da relação.

**Inclui:**

- A avaliação das dimensões de risco (ver [seção 7](risk-model.md)).
- A identificação de conflitos de SoD e de combinações tóxicas.
- A consideração **apenas** dos controles com efetividade demonstrada.
- A classificação em Risk Tier.
- A comparação com o apetite a risco.

**Distinção em relação ao ASSURE:** o ASSESS considera a efetividade **demonstrada até o momento da decisão**. O ASSURE verifica a efetividade **observada durante a vigência**.

**Pergunta-chave:** *Qual é o risco desta relação e ele está dentro do que aceitamos?*

## 6.5 DECIDE
**Propósito:** determinar o tratamento da relação, com autoridade e registro.

**Inclui:**

- A seleção de uma decisão da taxonomia fechada (ver [seção 8.1](decision-model.md#81-taxonomia-de-decisoes-fechada)).
- A validação de que a Decision Authority é compatível com o Risk Tier.
- A definição da validade e dos gatilhos de invalidação.
- A geração do Decision Record.
- O **repasse** da decisão ao Enforcement Plane.

O AAG decide; a tecnologia executa. O DECIDE **não** executa revogação, restrição ou provisionamento.

**Pergunta-chave:** *O que fazemos com esta relação, quem decide e até quando a decisão vale?*

## 6.6 ASSURE
**Propósito:** verificar que a decisão foi executada, permanece válida e produz o efeito esperado.

**Inclui:**

- A confirmação de que o Enforcement executou a decisão.
- O monitoramento da validade e dos gatilhos.
- O teste contínuo ou periódico dos controles dos quais a decisão depende.
- A consolidação de evidências.
- Os indicadores de resultado (ver [seção 13](metrics.md)).

**Pergunta-chave:** *A decisão foi executada, continua válida e o risco está de fato onde dissemos que estaria?*
