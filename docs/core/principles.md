# 5. Princípios

Os princípios do AAG são **normativos**: cada um gera requisitos verificáveis e evidências esperadas. Estão organizados em quatro grupos.

| Grupo | Princípios |
|---|---|
| **A — Fundamentos da relação de acesso** | P1 Accountable Ownership · P2 Purpose Binding · P3 Bounded Validity |
| **B — Limitação de poder** | P4 Least Standing Privilege · P5 Separation of Duties |
| **C — Decisão sobre risco** | P6 Risk Proportionality · P7 Demonstrated Control Effectiveness · P8 Operational Feasibility |
| **D — Continuidade e prova** | P9 Event-Driven Reassessment · P10 Traceable and Explainable Decisions |

---

## Grupo A — Fundamentos da relação de acesso

### P1. Accountable Ownership
**Enunciado:** Toda identidade e toda Access Relationship resolvem para um humano responsável.

**Fundamento:** Responsabilidade que não chega a uma pessoa não existe na prática. Esse é o principal ponto de falha em NHI e agentes de IA.

- **P1.1** Toda identidade **DEVE** ter um Accountable Owner identificado.
- **P1.2** A responsabilidade **NÃO DEVE** se diluir ao longo de uma Delegation Chain.
- **P1.3** Quando o owner deixar o cargo ou a organização, a responsabilidade **DEVE** ser transferida formalmente. A ausência de owner é um Invalidation Trigger.

**Evidência esperada:** inventário de identidades com owner atribuído e histórico de transferências.

### P2. Purpose Binding
**Enunciado:** Todo acesso existe para uma finalidade declarada, e seu escopo é limitado por ela.

**Fundamento:** Sem finalidade não há critério para julgar necessidade, excesso ou desvio.

- **P2.1** Toda Access Relationship **DEVE** ter uma Purpose declarada, própria ou herdada de uma Class Decision (ver [seção 8.6](decision-model.md#86-decision-scope-individual-e-class-decisions)).
- **P2.2** Relações de nível RT3 ou superior **DEVEM** ter Purpose declarada individualmente.
- **P2.3** O uso de um acesso fora da finalidade declarada **DEVERIA** ser tratado como Invalidation Trigger.

**Evidência esperada:** finalidade registrada na decisão (individual ou por classe) e vinculada à relação.

### P3. Bounded Validity
**Enunciado:** Toda decisão de acesso tem prazo de validade.

**Fundamento:** As justificativas se degradam com o tempo. Uma decisão sem prazo é uma decisão que ninguém revisitará.

- **P3.1** Toda Access Decision **DEVE** ter uma Validity definida.
- **P3.2** A validade máxima **DEVE** ser inversamente proporcional ao risco.
- **P3.3** Risk Acceptances **DEVEM** ter validade inferior à de uma decisão comum de mesmo nível de risco.

**Evidência esperada:** data de expiração em toda decisão e registro de renovações e expirações.

---

## Grupo B — Limitação de poder

### P4. Least Standing Privilege
**Enunciado:** O privilégio deve ser o mínimo necessário e, sempre que viável, concedido somente no momento da necessidade.

**Fundamento:** Least Privilege, princípio herdado, limita o **quanto**. Least Standing Privilege limita também o **por quanto tempo**.

- **P4.1** Privilégios administrativos ou de alto impacto **DEVERIAM** ser concedidos sob demanda (just-in-time) e por tempo limitado.
- **P4.2** Um privilégio permanente (standing privilege) de alto risco **DEVE** ser tratado como exceção, com justificativa específica.
- **P4.3** Privilégios não utilizados durante um período definido pela organização **DEVEM** acionar reavaliação.

**Evidência esperada:** proporção de privilégios permanentes versus sob demanda, por nível de risco, e dados de uso.

### P5. Separation of Duties
**Enunciado:** Nenhuma identidade, isoladamente ou por meio de delegação ou composição, deve concentrar capacidades que permitam executar e ocultar, ou executar e aprovar, uma ação de risco.

**Fundamento:** SoD é um princípio herdado. O AAG o estende para conflitos entre sistemas, combinações de capacidades e cadeias de delegação.

- **P5.1** Conflitos de SoD **DEVEM** ser avaliados entre sistemas, não apenas dentro de cada sistema.
- **P5.2** Uma identidade **NÃO DEVE** aprovar o próprio acesso nem a expansão do próprio privilégio. Isso vale para agentes de IA.
- **P5.3** Conflitos herdados por delegação **DEVEM** ser tratados como conflitos da identidade delegante.

**Evidência esperada:** registro de conflitos identificados, tratamento aplicado e controles associados.

---

## Grupo C — Decisão sobre risco

### P6. Risk Proportionality
**Enunciado:** O esforço de governança, a autoridade de decisão e a resposta devem ser proporcionais ao risco, tomando o apetite da organização como referência.

**Fundamento:** Tratar todo acesso igualmente gera ruído, fadiga de revisão e decisões de baixa qualidade.

- **P6.1** A organização **DEVE** classificar as Access Relationships em níveis de risco (Risk Tiers).
- **P6.2** A Decision Authority **DEVE** ser compatível com o Risk Tier.
- **P6.3** Relações de baixo risco **DEVERIAM** ser governadas por Class Decisions executadas por política automatizada, reservando a decisão individual para riscos mais altos.
- **P6.4** A automação executa decisões; ela **NÃO DEVE** substituir a Decision Authority. Toda decisão automatizada **DEVE** ser rastreável até a Class Decision e até a autoridade humana que a aprovou.

**Evidência esperada:** critérios de classificação, matriz de direitos de decisão e distribuição das decisões por nível.

### P7. Demonstrated Control Effectiveness
**Enunciado:** Um controle só reduz o risco residual se sua efetividade tiver sido demonstrada.

**Fundamento:** Controle declarado não é controle efetivo.

- **P7.1** Controles considerados no cálculo do Residual Risk **DEVEM** ter evidência de efetividade dentro do período de validade definido.
- **P7.2** A falha em um teste de controle **DEVE** acionar a reavaliação das decisões que dependem dele.

**Evidência esperada:** registro de testes de controle e vínculo entre controles e decisões.

### P8. Operational Feasibility
**Enunciado:** A governança deve viabilizar a operação legítima, e não impedi-la.

**Fundamento:** Controles inviáveis são contornados, e o contorno cria um risco maior e invisível.

- **P8.1** Ao escolher entre opções de tratamento com redução de risco equivalente, **DEVERIA** prevalecer a de menor impacto operacional.
- **P8.2** A impossibilidade operacional de aplicar o tratamento ideal **DEVE** ser registrada e resultar em Compensate ou Accept. Nunca deve resultar em omissão.

**Evidência esperada:** justificativa operacional registrada em decisões de exceção.

---

## Grupo D — Continuidade e prova

### P9. Event-Driven Reassessment
**Enunciado:** Mudanças relevantes de contexto reabrem a decisão, independentemente do calendário.

**Fundamento:** O risco muda quando o contexto muda, não quando o ciclo de revisão chega. Este é o significado operacional de "adaptativo" no AAG.

- **P9.1** A organização **DEVE** definir quais Invalidation Triggers se aplicam a cada Risk Tier (ver [seção 8.5](decision-model.md#85-taxonomia-de-invalidation-triggers)).
- **P9.2** O tempo entre a ocorrência de um gatilho e a reavaliação **DEVERIA** ser proporcional ao risco.
- **P9.3** A revisão periódica **PODE** coexistir com a reavaliação por evento, como mecanismo complementar.

**Evidência esperada:** registro de gatilhos ocorridos, tempo até a reavaliação e decisão resultante.

### P10. Traceable and Explainable Decisions
**Enunciado:** Toda decisão deve poder ser reconstruída e explicada: o que foi decidido, por quem, com base em quê, até quando e por quê.

**Fundamento:** Uma governança adaptativa só é aceitável para auditores e reguladores se for **consistente e explicável**. Dois casos equivalentes devem chegar a decisões equivalentes.

- **P10.1** Toda Access Decision **DEVE** conter os atributos mínimos do Decision Record (ver [seção 8.2](decision-model.md#82-decision-record-atributos-minimos)).
- **P10.2** Os critérios de decisão **DEVERIAM** ser documentados de forma que permitam reprodutibilidade.
- **P10.3** A evidência **DEVE** ser gerada no momento da decisão (*evidence by design*), não reconstruída depois.

**Evidência esperada:** Decision Records completos e consultáveis.

---

## Nota sobre a evolução dos princípios
- **Contextual Governance** (versão anterior) foi incorporado ao método, na etapa CONTEXTUALIZE. Como princípio isolado, não era verificável.
- **Continuous Adaptation** foi substituído por **Event-Driven Reassessment**, que é operacional e mensurável.
- **Least Privilege** e **SoD** são princípios herdados de práticas consolidadas e foram estendidos pelo AAG.
