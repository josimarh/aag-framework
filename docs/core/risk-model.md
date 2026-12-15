# 7. Modelo de risco

!!! info "Escopo desta versão"
    O Core define as dimensões, as regras estruturais e um **método qualitativo preliminar** de classificação. O AAG **não calcula uma pontuação**: ele classifica por critérios explícitos e verificáveis. Não há pesos nem fórmulas. O método será calibrado com casos reais antes da versão 1.0.

## 7.1 Dimensões de risco

| Dimensão | Questão central | Exemplos de fatores |
|---|---|---|
| **R1. Identity** | Quão confiável e controlada é a identidade? | Tipo, vínculo, verificação, histórico, owner válido |
| **R2. Privilege Power** | Quanto dano o privilégio permite? | Leitura ou escrita, administração, alcance (*blast radius*), capacidade de alterar controles ou logs |
| **R3. Resource Criticality** | Quanto o recurso importa? | Criticidade para o negócio, classificação dos dados, impacto regulatório |
| **R4. Exposure** | Quão exposto está o acesso? | Permanente ou sob demanda, credenciais de longa duração, acesso externo |
| **R5. Usage** | O acesso é efetivamente necessário? | Uso recente, padrão de uso, dormência |
| **R6. Autonomy & Delegation** | Quem age, em nome de quem e com que liberdade? | Autonomy Level, Delegation Chain, privilégio efetivo |
| **R7. Control Effectiveness** | Quanto do risco é de fato mitigado? | Controles com efetividade demonstrada |

**Papel de cada dimensão:**

- **R1 a R4 e R6** determinam o **Inherent Risk**.
- **R5 (Usage) não reduz o risco.** Ausência de uso não torna um acesso mais seguro: um privilégio dormente continua explorável. O uso é **evidência de necessidade** e orienta a decisão (Constrain, Convert to JIT ou Revoke). Em níveis RT3 ou superiores, privilégio dormente é tratado como modificador de exposição (7.4).
- **R7 não é dimensão do risco inerente.** É a avaliação dos controles que transforma o Inherent Risk em **Residual Risk**.

## 7.2 Risk Tiers

| Tier | Nome | Caracterização geral |
|---|---|---|
| **RT1** | Low | Uso indevido com impacto limitado e contido |
| **RT2** | Moderate | Impacto relevante, porém recuperável |
| **RT3** | High | Impacto material em operação, dados ou conformidade |
| **RT4** | Critical | Impacto severo, sistêmico ou capacidade de comprometer controles |

## 7.3 Regras estruturais
1. **Sem multiplicação de escalas ordinais.** O AAG **NÃO DEVE** ser implementado multiplicando notas ordinais (como "probabilidade 1–5 × impacto 1–5") como se fossem grandezas.
2. **Fatores dominantes** definem, por si só, um nível mínimo de risco.
3. **Contexto desconhecido eleva o risco** (ver [seção 6.3](architecture.md#63-contextualize)). Quando uma dimensão não puder ser avaliada com dados confiáveis, **DEVE** ser assumido o nível mais desfavorável plausível, e essa premissa **DEVE** constar do Decision Record.
4. **Controle não demonstrado não reduz o risco** (P7).
5. **Toda classificação DEVE ser explicável** a partir dos passos de 7.4 (P10).

## 7.4 Método de classificação (preliminar)

### Passo 1 — Fatores dominantes

| Condição | Nível mínimo |
|---|---|
| Capacidade de alterar ou desabilitar controles de segurança, logs ou trilhas de auditoria | **RT4** |
| Capacidade de conceder ou alterar acessos de outras identidades em escopo amplo (administração de identidade) | **RT4** |
| Privilégio administrativo sobre recurso de criticidade Alta ou Crítica | **RT3** |
| Ausência de Accountable Owner | **RT3**, e Maintain não é permitido |
| Conflito de SoD não tratado ([seção 10](sod.md)) | **RT3** |
| Combinação tóxica de capacidades ([seção 10](sod.md)) | **RT3** |

### Passo 2 — Nível base: Privilege Power × Resource Criticality

**Privilege Power (R2):**

| Nível | Critério |
|---|---|
| **Baixo** | Leitura de informações não sensíveis |
| **Médio** | Leitura de informações sensíveis ou escrita de escopo limitado |
| **Alto** | Escrita ou alteração ampla, ou administração de escopo limitado |
| **Crítico** | Administração ampla, capacidade de conceder acesso ou de alterar controles |

**Resource Criticality (R3):**

| Nível | Critério |
|---|---|
| **Baixa** | Comprometimento sem impacto material |
| **Média** | Impacto operacional contido |
| **Alta** | Impacto material em operação, dados pessoais ou confidenciais, ou obrigação regulatória |
| **Crítica** | Processo essencial, dados altamente restritos ou componente de controle de segurança |

**Matriz de nível base:**

| Resource Criticality ↓ / Privilege Power → | Baixo | Médio | Alto | Crítico |
|---|---|---|---|---|
| **Baixa** | RT1 | RT1 | RT1 | RT2 |
| **Média** | RT1 | RT1 | RT2 | RT3 |
| **Alta** | RT1 | RT2 | RT3 | RT3 |
| **Crítica** | RT2 | RT3 | RT3 | RT4 |

### Passo 3 — Modificadores de contexto
A presença de **um ou mais** modificadores eleva o nível base em **um nível**:

- **R1:** identidade externa (terceiro, parceiro) ou sem verificação forte.
- **R4:** privilégio permanente; credencial de longa duração ou sem rotação; acesso a partir de fora dos controles da organização.
- **R5 (somente RT3+):** privilégio dormente.
- **R6:** Autonomy Level A2 ou A3; ação em nome de outra identidade por Delegation Chain.

Os modificadores elevam no máximo um nível em conjunto. Isso evita falsa precisão na soma de fatores qualitativos; condições graves devem estar listadas como fatores dominantes.

**Inherent Risk** = o maior entre o resultado do Passo 1 e o do Passo 2 + Passo 3 (limitado a RT4).

### Passo 4 — Residual Risk
Controles que atendem ao P7 (e, quando compensatórios, à [seção 9](compensating-controls.md)) **PODEM** reduzir o nível em **até um nível**. Controles mitigam o uso indevido; não eliminam o poder do privilégio. A redução **DEVE** ser justificada no Decision Record.

### Passo 5 — Comparação com o apetite
A camada GOVERN define, por classe de recurso ou tipo de privilégio, o **nível residual máximo aceitável**. Acima dele, a decisão Maintain (D1) não é permitida; as opções são Constrain, Convert to JIT, Compensate, Accept ou Revoke.

## 7.5 Exemplo resolvido

**Relação:** DBA com acesso administrativo permanente à base de produção que contém dados de clientes.

| Passo | Análise | Resultado |
|---|---|---|
| 1. Fatores dominantes | Privilégio administrativo sobre recurso de criticidade Crítica | Mínimo **RT3** |
| 2. Nível base | Privilege Power **Alto** (administra o banco, mas não controla os logs centrais) × Resource Criticality **Crítica** | **RT3** |
| 3. Modificadores | Privilégio permanente (R4) | **RT4** |
| Inherent Risk | Maior entre RT3 e RT4 | **RT4** |
| 4. Controles | Gravação de sessão com revisão independente, testada no período (C1–C7 atendidos) | Residual **RT3** |
| 5. Apetite | Apetite definido: RT2 para acesso administrativo a dados de clientes | **Acima do apetite** |

**Decisão:** D3 — Convert to Just-in-Time. Sem o privilégio permanente, o modificador R4 deixa de existir (inerente RT3) e, com os controles demonstrados, o residual fica em **RT2**, dentro do apetite.

**Decision Authority:** owner do recurso + Segurança (RT3). **Gatilhos:** TR1, TR5, TR6. A decisão é registrada individualmente, por se tratar de RT3+.
