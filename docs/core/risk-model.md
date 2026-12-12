# 7. Modelo de risco — estrutura

!!! info "Escopo desta versão"
    O Core define as **dimensões** e as **regras estruturais** do modelo de risco. Pesos, escalas e critérios quantitativos serão definidos em documento próprio.

## 7.1 Dimensões de risco

| Dimensão | Questão central | Exemplos de fatores |
|---|---|---|
| **R1. Identity** | Quão confiável e controlada é a identidade? | Tipo, vínculo, verificação, histórico, owner válido |
| **R2. Privilege Power** | Quanto dano o privilégio permite? | Leitura ou escrita, administração, alcance (*blast radius*), capacidade de alterar controles ou logs |
| **R3. Resource Criticality** | Quanto o recurso importa? | Criticidade para o negócio, classificação dos dados, impacto regulatório |
| **R4. Exposure** | Quão exposto está o acesso? | Permanente ou sob demanda, superfície, mecanismos de autenticação, acesso externo |
| **R5. Usage** | O acesso é efetivamente necessário? | Uso recente, padrão de uso, dormência |
| **R6. Autonomy & Delegation** | Quem age, em nome de quem e com que liberdade? | Autonomy Level, Delegation Chain, privilégio efetivo |
| **R7. Control Effectiveness** | Quanto do risco é de fato mitigado? | Controles com efetividade demonstrada |

O **Inherent Risk** é derivado de R1 a R6. O **Residual Risk** considera o R7.

## 7.2 Risk Tiers
O AAG adota quatro níveis de risco:

| Tier | Nome | Caracterização geral |
|---|---|---|
| **T1** | Low | Uso indevido com impacto limitado e contido |
| **T2** | Moderate | Impacto relevante, porém recuperável |
| **T3** | High | Impacto material em operação, dados ou conformidade |
| **T4** | Critical | Impacto severo, sistêmico ou capacidade de comprometer controles |

## 7.3 Regras estruturais
1. **Sem multiplicação de escalas ordinais.** O AAG **NÃO DEVE** ser implementado multiplicando notas ordinais (como "probabilidade 1–5 × impacto 1–5") como se fossem grandezas.
2. **Fatores dominantes.** Algumas condições definem por si só um nível mínimo de risco. Exemplos ilustrativos:
    - Capacidade de alterar ou desabilitar controles de segurança ou logs → **mínimo T4**.
    - Privilégio administrativo sobre um recurso crítico → **mínimo T3**.
    - Ausência de owner → **mínimo T3** e impedimento de Maintain.
3. **Contexto desconhecido eleva o risco** (ver [seção 6.3](architecture.md#63-contextualize)).
4. **Controle não demonstrado não reduz o risco** (P7).
