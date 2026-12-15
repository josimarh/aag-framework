# 12. Aplicabilidade Enterprise

## 12.1 Escala por estratificação
O AAG não pressupõe decisão humana sobre cada uma das milhões de relações de uma grande organização. A escala é obtida pela combinação de Risk Tiers e Decision Scope ([seção 8.6](decision-model.md#86-decision-scope-individual-e-class-decisions)).

| Risk Tier | Decision Scope | Modo de governança predominante |
|---|---|---|
| **RT1** | Class Decision | Política automatizada; decisão humana por exceção |
| **RT2** | Class Decision | Política automatizada com verificação por amostragem |
| **RT3** | Individual Decision | Decisão humana individual, apoiada por contexto |
| **RT4** | Individual Decision | Decisão humana individual, com autoridade elevada e controles reforçados |

## 12.2 Automatizabilidade
Os critérios do AAG **DEVERIAM** poder ser expressos como política executável. Um critério que só pode ser aplicado por julgamento humano não escala e **DEVERIA** ficar restrito aos níveis RT3 e RT4. A automação executa decisões, mas não substitui a Decision Authority (P6.4).

## 12.3 Adoção progressiva
O AAG não exige implantação integral. A organização **PODE** começar por:

1. Um domínio de identidade (por exemplo, NHI).
2. Um conjunto de recursos críticos.
3. Os níveis RT3 e RT4.

Depois, expande progressivamente.

## 12.4 Coexistência
O AAG **DEVE** ser capaz de incorporar processos existentes, como certificações, rulesets de SoD, gestão de exceções e GRC. Ele reorienta esses processos. Não exige que sejam substituídos.

## 12.5 Roteiro de adoção
Sequência recomendada para organizações que estão começando (informativo):

| Etapa | Ação | Resultado |
|---|---|---|
| **1. Inventário** | Consolidar identidades, recursos, privilégios e owners a partir das fontes autoritativas | Base de Access Relationships e mapa de lacunas de contexto |
| **2. Triagem automática** | Aplicar os fatores dominantes (7.4, Passo 1) sobre o inventário | Lista priorizada de relações RT3+ e de relações sem owner |
| **3. Primeiras decisões individuais** | Tratar NHI sem owner, privilégios administrativos permanentes e conflitos de SoD | Redução imediata da exposição mais grave |
| **4. Class Decisions** | Definir classes para os acessos de base por papel e área (RT1/RT2) | Cobertura da maior parte das relações com esforço humano reduzido |
| **5. Gatilhos** | Conectar eventos de RH, de mudança de recurso e sinais de risco | Reavaliação orientada a eventos (P9) |
| **6. ASSURE** | Medir os indicadores da [seção 13](metrics.md) e testar controles | Evidência contínua de adequação |
