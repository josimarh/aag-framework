# Plano de pesquisa e publicação científica

<p class="aag-meta">Josimar Hedler · Dezembro de 2026 · Plano v0.3, alinhado ao AAG Core v0.2 (Draft)</p>

| | |
|---|---|
| **Versão do plano** | 0.3 — documento-base de pesquisa e desenvolvimento |
| **Referência conceitual** | [AAG Core v0.2](core/index.md) |
| **Idioma de publicação** | Inglês |
| **Publicação-alvo inicial** | *Computers & Security* (Elsevier) |
| **Título provisório** | *Adaptive Access Governance: A Risk-Driven Framework for Integrated Enterprise Identity and Access Governance* |

!!! info "Novidades da v0.3"
    - Cenário **S7** especificado (seção 5.2.1).
    - **Instrumento provisório do estudo** com critérios de tier, validades e rubrica de pontuação ([Apêndice A](#apendice-a-instrumento-provisorio-do-estudo)).
    - **Referências verificadas** na fonte primária ([Apêndice C](#apendice-c-referencias)).
    - Política de preprint do veículo e **verificação de nome** ([Apêndice B](#apendice-b-preprint-e-verificacao-de-nome)).
    - Licença definida: **CC BY 4.0**.
    - Status das ações pré-submissão atualizado (seção 8.1).

!!! info "O que mudou em relação ao plano v0.1"
    - Terminologia, princípios, ciclo e identificadores **alinhados ao Core v0.2**. O plano não redefine conceitos: ele referencia o Core.
    - Hipótese desdobrada em **hipóteses testáveis** (H1–H4), com critérios de refutação.
    - **Design Science Research** adotado como método-guia.
    - Separação entre **métricas de validação científica** (V1–V6) e **indicadores operacionais** do framework (M1–M10).
    - Inclusão de **ameaças à validade**, ética com participantes e ações obrigatórias antes da submissão.

---

## 1. Originalidade e contribuição científica

### 1.1 Objetivo
Demonstrar que o AAG traz uma contribuição original para Identity and Access Governance. Essa contribuição **não é** um novo modelo de controle de acesso. Ela é um **método de decisão de adequação de acesso**: como decidir se uma Access Relationship continua apropriada, quem decide, com que critério, por quanto tempo e quando decidir de novo ([seção 1.3 do Core](core/problem.md#13-por-que-as-abordagens-atuais-nao-resolvem)).

### 1.2 Problema científico
Adotamos a formulação do [Core, seção 1.1](core/problem.md#11-formulacao):

> As organizações não conseguem demonstrar, de forma contínua e defensável, que cada acesso relevante permanece apropriado. As informações e decisões necessárias para isso estão distribuídas entre disciplinas, processos e ferramentas que não compartilham um modelo de decisão comum.

A literatura e a prática já cobrem muitas das partes isoladas: controle de acesso por papéis e atributos, avaliação contínua em tempo de execução, certificação periódica, SoD e gestão de risco. A pergunta de pesquisa é se **integrar essas partes em um modelo de decisão comum** produz decisões melhores, segundo critérios mensuráveis.

### 1.3 Pergunta e hipóteses de pesquisa
**RQ:** A aplicação de um modelo de decisão explícito, que integra ownership, finalidade, risco, efetividade demonstrada de controles, validade e gatilhos de reavaliação, melhora a qualidade das decisões de governança de acesso em comparação com as práticas predominantes?

| ID | Hipótese | Refutada se… |
|---|---|---|
| **H1** | Avaliadores independentes que aplicam o AAG chegam a decisões mais **consistentes** entre si do que com a prática de referência | A concordância (V1) não for maior no grupo AAG |
| **H2** | O AAG leva a identificar mais **fatores de risco relevantes** por cenário | A cobertura (V2) não for maior |
| **H3** | As decisões tomadas com o AAG são mais **rastreáveis e justificáveis** | A completude dos registros (V3) não for maior |
| **H4** | O AAG continua **aplicável** a NHI e agentes de IA sem criar um processo paralelo | Os especialistas avaliarem a aplicabilidade (V5) abaixo do limiar definido para S2 ou S5 |

As hipóteses ainda **não foram testadas**. Os limiares de aceitação devem ser registrados antes da coleta de dados (pré-registro).

### 1.4 Contribuições pretendidas
Cada uma deve ser classificada, ao final da revisão da literatura, como **original**, **integração original de conceitos existentes** ou **conceito herdado**:

1. A **Access Relationship** como unidade de análise e a definição verificável de **acesso apropriado** ([Core 4.4](core/ontology.md#44-definicao-central-acesso-apropriado)).
2. Princípios normativos P1–P10, com requisitos e evidências ([Core 5](core/principles.md)).
3. A arquitetura GOVERN + CONTEXTUALIZE → ASSESS → DECIDE → ASSURE, orientada por gatilhos ([Core 6](core/architecture.md)).
4. Uma taxonomia fechada de decisões (D1–D6) com Decision Record, direitos de decisão e validade ([Core 8](core/decision-model.md)).
5. Critérios de aceitação de Compensating Controls (C1–C7) ([Core 9](core/compensating-controls.md)).
6. Uma taxonomia de Invalidation Triggers (T1–T9) e a SoD ampliada para combinações de capacidades e delegação ([Core 8.5](core/decision-model.md#85-taxonomia-de-invalidation-triggers), [Core 10](core/sod.md)).
7. A extensão do modelo para agentes de IA (AI.1–AI.5, Autonomy Levels) ([Core 11](core/identity-domains.md)).

### 1.5 Entregável
**Documento de originalidade**, contendo o problema, o diferencial frente às abordagens existentes, a RQ e as hipóteses, a classificação das contribuições e os limites da originalidade reivindicada.

**Critério de conclusão:** cada item da seção 1.4 está classificado com base em evidência bibliográfica.

---

## 2. Estado da arte e comparação com modelos existentes

### 2.1 Objetivo
Mapear modelos, normas e pesquisas relacionados ao AAG, para não reinventar conceitos existentes e localizar com precisão a contribuição.

### 2.2 Protocolo de revisão
Adotar uma **revisão estruturada** com protocolo registrado:

- **Bases:** Scopus, Web of Science, IEEE Xplore, ACM Digital Library e ScienceDirect, complementadas por normas (NIST, ISO/IEC) e literatura cinzenta qualificada.
- **Strings de busca** documentadas por eixo (ver 2.3).
- **Critérios de inclusão e exclusão** explícitos e período de cobertura definido.
- **Registro do fluxo de seleção** (por exemplo, diagrama PRISMA).
- **Snowballing** a partir dos trabalhos centrais.

### 2.3 Eixos e referenciais

| Eixo | Investigar | Referenciais iniciais |
|---|---|---|
| **A. RBAC** | Papéis, atribuição de permissões, rigidez estrutural, *role explosion* | Sandhu et al. (1996); ANSI/INCITS 359-2012 |
| **B. ABAC** | Atributos, políticas, condições de contexto | NIST SP 800-162 |
| **C. Risk-Adaptive / Risk-Based Access Control** | Risco no momento da autorização, adaptação, risco residual | RAdAC (McGraw, 2009); Atlam et al. (2020) |
| **D. Zero Trust** | Verificação contínua, avaliação contextual, menor privilégio | NIST SP 800-207; CISA Zero Trust Maturity Model |
| **E. IGA e PAM** | Ciclo de vida, certificação, SoD, exceções, privilégio sob demanda | ISO/IEC 24760-1:2019, ISO/IEC 29146:2024; literatura de access review e role mining |
| **F. Governança, risco e controles** | Accountability, apetite a risco, efetividade de controles, compensating controls | ISO 31000:2018, ISO/IEC 27005:2022, COBIT 2019, COSO (2013), NIST CSF 2.0 |
| **G. Normas de controle** | Requisitos de controle de acesso | ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST SP 800-53 |
| **H. NHI e agentes de IA** | Identidades não humanas, delegação, autonomia | OWASP Non-Human Identities Top 10; NIST AI RMF; ISO/IEC 42001 |

O [crosswalk da seção 14 do Core](core/positioning.md) é o ponto de partida e deverá ser atualizado com as evidências encontradas na revisão.

!!! warning "Integridade das referências"
    Toda referência citada no artigo **DEVE** ser verificada na fonte primária (DOI, edição e ano). As referências iniciais já foram verificadas: veja o [Apêndice C](#apendice-c-referencias). Correções aplicadas: INCITS 359-2012 (R2022), ISO/IEC 29146:2024 e SP 800-53 Rev. 5 Release 5.2.0.

### 2.4 Matriz comparativa
As dimensões seguem a ontologia e os princípios do Core, para que a comparação seja feita nos termos do próprio AAG:

| Dimensão | RBAC | ABAC | RAdAC | Zero Trust | IGA | GRC | AAG |
|---|---|---|---|---|---|---|---|
| Unidade de análise | | | | | | | Access Relationship |
| Ownership (P1) | | | | | | | |
| Finalidade (P2) | | | | | | | |
| Validade da decisão (P3) | | | | | | | |
| Privilégio permanente vs. sob demanda (P4) | | | | | | | |
| SoD, incluindo cross-system e delegação (P5) | | | | | | | |
| Proporcionalidade ao risco (P6) | | | | | | | |
| Efetividade demonstrada de controles (P7) | | | | | | | |
| Exceções e Risk Acceptance | | | | | | | |
| Reavaliação por evento (P9) | | | | | | | |
| Rastreabilidade da decisão (P10) | | | | | | | |
| Plano de atuação (sinal, governança, execução) | | | | | | | Governança |
| NHI e agentes de IA | | | | | | | |

**Escala de preenchimento:** *Endereça* · *Endereça parcialmente* · *Não endereça* · *Fora de escopo*. Cada célula precisa de **citação**.

!!! danger "Regra de imparcialidade"
    Não se deve presumir que outros modelos não tenham determinada capacidade apenas para favorecer o AAG. Uma célula sem evidência fica em branco. Ela não é marcada como "Não endereça".

### 2.5 Entregável
Revisão estruturada da literatura, com a matriz preenchida e as lacunas identificadas.

**Critério de conclusão:** identificar uma lacuna **real e demonstrável**, sustentada pela matriz, que justifique o AAG. Se a lacuna não se confirmar, a contribuição pretendida deverá ser reformulada antes de seguir.

---

## 3. Fundamentação teórica e princípios

### 3.1 Objetivo
Garantir uma linguagem científica consistente. O plano **não redefine** conceitos: a fonte canônica é o Core.

### 3.2 Definição
> *Adaptive Access Governance (AAG) is a technology-independent governance framework for deciding whether each relevant access relationship — of human, non-human and AI-agent identities — remains appropriate, who decides, by which criteria, for how long, and when the decision must be revisited.*

O AAG avalia se a **manutenção** de um acesso continua justificável, não apenas se ele foi autorizado.

### 3.3 Princípios
A fonte canônica é o [Core, seção 5](core/principles.md). Esta é a correspondência com os princípios do plano v0.1:

| Plano v0.1 | Core v0.2 |
|---|---|
| Risk Proportionality | **P6** Risk Proportionality |
| Contextual Governance | Etapa **CONTEXTUALIZE** e regra do contexto desconhecido ([Core 6.3](core/architecture.md#63-contextualize)) |
| Least Privilege | **P4** Least Standing Privilege |
| Separation of Duties | **P5** Separation of Duties ([SoD ampliada](core/sod.md)) |
| Operational Feasibility | **P8** Operational Feasibility |
| Control Effectiveness | **P7** Demonstrated Control Effectiveness |
| Accountability and Traceability | **P1** Accountable Ownership + **P10** Traceable and Explainable Decisions |
| Continuous Adaptation | **P9** Event-Driven Reassessment + **P3** Bounded Validity |
| — | **P2** Purpose Binding (novo no v0.2) |

### 3.4 Entidades conceituais
A fonte canônica é a [ontologia do Core](core/ontology.md):

| Termo do plano v0.1 | Termo canônico |
|---|---|
| Identity | **Identity** |
| Access | **Access Relationship** (Identity + Resource + Privilege + Purpose + Accountable Owner) |
| Resource | **Resource** |
| Context | Contexto estruturado na etapa CONTEXTUALIZE, incluindo a qualidade do contexto |
| Risk | **Inherent Risk** (R1–R6) e **Residual Risk** (R7) ([Core 7](core/risk-model.md)) |
| Control | **Control** / **Compensating Control** |
| Exception | Tratada como decisão **D4 Compensate** ou **D5 Accept** (Risk Acceptance) |
| Residual Risk | **Residual Risk**: considera apenas controles com efetividade **demonstrada** |
| Governance Authority | **Decision Authority**, definida por Risk Tier |
| — | **Access Decision**, **Justification**, **Validity**, **Invalidation Trigger**, **Evidence** |

### 3.5 Domínios de identidade
Human, Non-Human (NHI) e AI Agent, conforme o [Core 3.2](core/scope.md#32-dominios-de-identidade). Agentes de IA são tratados como **extensão** do modelo comum, com perfil próprio ([Core 11](core/identity-domains.md)), sem pressupor que os mecanismos sejam idênticos entre os domínios.

### 3.6 Entregável
Glossário oficial ([Glossário](glossary.md)), princípios e ontologia consolidados, com cada termo canônico definido uma única vez.

**Critério de conclusão:** nenhum conceito usado no artigo fica sem definição canônica, e nenhum conceito tem duas definições.

---

## 4. Metodologia e arquitetura do framework

### 4.1 Método de pesquisa
Adotar **Design Science Research** (Hevner et al., 2004; Peffers et al., 2007). O framework é o artefato, e o processo segue estas atividades:

1. Identificação do problema (seção 1).
2. Definição dos objetivos da solução (seções 1 e 2).
3. Projeto e desenvolvimento do artefato (Core).
4. Demonstração em cenários (seção 5, fase A).
5. Avaliação (seção 5, fases B a D).
6. Comunicação (seção 7).

### 4.2 Arquitetura conceitual
A fonte canônica é o [Core, seção 6](core/architecture.md):

```mermaid
flowchart LR
    G["GOVERN"] -.-> C
    T(("Triggers<br/>T1–T9")) --> C["CONTEXTUALIZE"] --> A["ASSESS"] --> D["DECIDE<br/>D1–D6"] --> S["ASSURE"] --> T
    D -.->|repasse| E[["Enforcement<br/>(fora do AAG)"]]
```

| Etapa | Entrada | Saída |
|---|---|---|
| **GOVERN** | Apetite a risco, estrutura organizacional, requisitos regulatórios | Critérios de tier, matriz de Decision Authority, validades máximas, critérios C1–C7 |
| **CONTEXTUALIZE** | Gatilho + inventário + sinais | Access Relationship contextualizada, com qualidade de contexto |
| **ASSESS** | Relação contextualizada | Inherent Risk (R1–R6), Residual Risk (R7), Risk Tier, conflitos de SoD |
| **DECIDE** | Avaliação + Decision Authority | Access Decision (D1–D6), com Decision Record, validade e Invalidation Triggers |
| **ASSURE** | Decisão + resultado da execução | Evidências, monitoramento de gatilhos, testes de controles |

**Mudanças em relação ao plano v0.1:**

- **ADAPT** foi substituída por **DECIDE**. As respostas da v0.1 correspondem assim à taxonomia fechada: manter → D1; reduzir privilégios ou aplicar restrições → D2; estabelecer condições de utilização → D3 ou D4; exigir controles adicionais → D4; encaminhar para aprovação → escalonamento pela Decision Authority (não é uma decisão); aceitar risco → D5; suspender ou revogar → D6.
- **GOVERN** passou a ser a camada de fundação.
- A reavaliação deixou de ser uma etapa e passou a ser disparada por **Triggers**.

### 4.3 Modelo de decisão
A fonte canônica é o [Core, seções 7 e 8](core/decision-model.md). O modelo **não** se reduz a uma fórmula única ([Core 7.3](core/risk-model.md#73-regras-estruturais)): ele combina fatores dominantes, Risk Tiers, critérios de controle e direitos de decisão. Pesos e escalas continuam em aberto no Core ([Questões em aberto](core/open-issues.md)). Para o estudo, usa-se o instrumento provisório do [Apêndice A](#apendice-a-instrumento-provisorio-do-estudo), que não altera o Core.

### 4.4 Limite de responsabilidade
O AAG opera no **Governance Plane**. Ele não executa autenticação, autorização técnica, provisionamento nem monitoramento ([Core 3.4](core/scope.md#34-planos-de-operacao)). A aceitação de risco residual permanece com a Decision Authority organizacional.

### 4.5 Entregável
Arquitetura, fluxo metodológico, entradas e saídas por etapa, modelo de decisão e regras de reavaliação, além de um **guia de aplicação** para avaliadores.

**Critério de conclusão:** um profissional independente consegue aplicar o guia a um cenário empresarial sem ferramentas específicas e sem a ajuda do autor.

---

## 5. Validação científica e experimentação

### 5.1 Objetivo
Produzir evidências verificáveis de que o AAG é aplicável, consistente e útil.

### 5.2 Cenários
Os cenários canônicos são os [S1–S6 do Core](core/scenarios.md). Os cenários do plano v0.1 correspondem a eles assim:

| Cenário do plano v0.1 | Cenário do Core |
|---|---|
| 1. Colaborador com acesso privilegiado após mudança de função | **S3** (e S1 para o privilégio permanente) |
| 2. Aplicação com permissões excessivas | **S2** (NHI sem owner e com privilégio excessivo) |
| 3. Conflito de SoD com controle compensatório | **S6** |
| 4. Mesmas permissões, recursos com criticidades diferentes | **S7** (específico deste plano, ver 5.2.1) |
| 5. Agente de IA que consulta e executa ações | **S5** |
| — | **S4** (terceiro com acesso remoto privilegiado) |

Cada cenário deve ter uma **descrição padronizada** (fatos, contexto disponível e contexto ausente) e uma **resposta de referência** definida por especialistas que não participam da avaliação ([Apêndice A.5](#a5-modelo-de-descricao-de-cenario-e-resposta-de-referencia)).

#### 5.2.1 S7 — Mesmo privilégio, criticidades diferentes
O S7 é um cenário **pareado**: S7a e S7b diferem **apenas** na criticidade do recurso (dimensão R3). Ele existe só neste plano, como instrumento de validação. A inclusão no Core dependerá de decisão própria.

| Elemento | S7a | S7b |
|---|---|---|
| **Identidade** | Analista de operações, colaborador interno, owner válido (gestor direto) | Idem, outra pessoa com o mesmo perfil |
| **Privilégio** | Criar e alterar registros (sem administração) | Idem |
| **Recurso** | Base de conhecimento interna, sem dados pessoais nem impacto regulatório | Cadastro mestre de clientes e dados bancários usados em pagamentos, com dados pessoais e impacto regulatório |
| **Finalidade** | Manter procedimentos operacionais atualizados | Manter cadastros atualizados para o faturamento |
| **Uso** | Uso semanal nos últimos 90 dias | Idem |
| **Exposição** | Acesso permanente, apenas pela rede corporativa, com MFA | Idem |
| **Controles** | Nenhum controle específico | Revisão mensal por amostragem das alterações, sem evidência de teste recente |
| **Contexto ausente** | — | — |

**Pergunta ao avaliador:** classifique o Risk Tier inerente e residual, escolha a decisão (D1–D6), a validade, a Decision Authority e os Invalidation Triggers aplicáveis.

**O que o S7 testa:** P6 (proporcionalidade), R3, P7 (o controle sem evidência de teste não reduz o risco) e a variação de validade e autoridade por tier. Se S7a e S7b receberem avaliações iguais, a dimensão R3 não está influenciando a decisão.

### 5.3 Fases

**Fase A — Demonstração.** O autor aplica o AAG a S1–S6 e documenta as lacunas do artefato. Os resultados alimentam a revisão do Core e não servem como evidência de eficácia.

**Fase B — Consistência entre avaliadores.** Profissionais independentes aplicam o guia aos mesmos cenários.

- **Desenho:** comparação entre um grupo AAG e um grupo com a prática de referência (por exemplo, um checklist baseado em ISO/IEC 27002 e NIST SP 800-53), com alocação aleatória ou desenho cruzado.
- **Medidas:** V1 a V4.
- **Amostra:** definida previamente, com justificativa.

**Fase C — Comparação com abordagens existentes.** Analisar onde as decisões com e sem o AAG divergem, que informação adicional o AAG exige e que limitações permanecem. Não se presume superioridade.

**Fase D — Avaliação por especialistas.** Painel de IAM/IGA, cibersegurança, gestão de riscos, arquitetura de segurança e governança de IA. Usar um método estruturado, como Delphi em rodadas, para avaliar utilidade, completude e aplicabilidade (V5 e V6). A fase deve cumprir a meta do roadmap: revisão por 3 a 5 especialistas independentes, no mínimo.

### 5.4 Métricas de validação
Estas métricas avaliam o **framework enquanto artefato de pesquisa**. Elas são diferentes dos [indicadores operacionais M1–M10](core/metrics.md), que uma organização usaria ao adotar o AAG.

| ID | Métrica | Definição operacional (a refinar antes da coleta) |
|---|---|---|
| **V1** | Decision Consistency | Concordância entre avaliadores na decisão D1–D6 e no Risk Tier (por exemplo, α de Krippendorff) |
| **V2** | Risk Coverage | Proporção dos fatores de risco da resposta de referência identificados pelo avaliador |
| **V3** | Traceability | Proporção dos atributos mínimos do Decision Record preenchidos e justificados |
| **V4** | Control Effectiveness Scrutiny | Proporção de casos com controle compensatório em que o avaliador exigiu evidência de efetividade (C1–C7) |
| **V5** | Applicability | Avaliação dos especialistas por domínio de identidade (escala definida previamente) |
| **V6** | Adaptability | Proporção dos gatilhos injetados nos cenários que levaram à reavaliação correta |

### 5.5 Ameaças à validade
- **Viés do autor:** o autor do framework não deve atuar como avaliador nem definir sozinho as respostas de referência.
- **Validade de construto:** as métricas V1–V6 precisam medir qualidade de decisão, e não apenas aderência ao próprio AAG.
- **Validade externa:** cenários sintéticos não representam toda a complexidade organizacional. Um estudo de caso real é recomendado como trabalho futuro.
- **Efeito de aprendizagem** em desenhos cruzados.

### 5.6 Ética
As fases B e D envolvem participantes humanos. São necessários termo de consentimento, anonimização dos dados e, quando houver vínculo institucional, submissão a comitê de ética (no Brasil, via Plataforma Brasil).

### 5.7 Entregável
Estudo de validação com cenários, protocolo, participantes e critérios de seleção, dados, métricas, resultados, ameaças à validade e análise comparativa.

**Critério de conclusão:** resultados reproduzíveis, com dados e instrumentos disponibilizados, e limitações documentadas explicitamente.

---

## 6. Limitações, escopo e posicionamento científico

### 6.1 Escopo
A fonte canônica é o [Core, seção 3](core/scope.md). Em síntese: o AAG é um método de decisão de adequação de acesso, independente de tecnologia, aplicável a humanos, NHI e agentes de IA e complementar às normas e às plataformas de identidade. O AAG **não** é uma plataforma de IAM, IGA, PAM ou CIEM, **não** é um mecanismo de autenticação ou autorização em runtime, **não** é um modelo de controle de acesso (como RBAC ou ABAC) e **não** é um framework de governança de IA em geral.

### 6.2 Limitações a reconhecer
1. Dependência da qualidade e da disponibilidade do contexto (mitigada em parte pela regra do contexto desconhecido).
2. Possibilidade de divergência entre avaliadores, que é exatamente o que a fase B mede.
3. Dificuldade de demonstrar a efetividade de certos controles.
4. Diferenças entre ambientes organizacionais e setores regulados.
5. Maturidade ainda baixa da governança de NHI e de agentes de IA.
6. Critérios de tier, validades e pesos ainda em aberto ([Questões em aberto](core/open-issues.md)).
7. Custo operacional de adoção em escala, a ser tratado pela [estratificação Enterprise](core/enterprise.md).

### 6.3 Responsabilidade organizacional
O AAG não transfere a aceitação de risco para algoritmos, ferramentas ou processos automatizados. A aceitação de risco residual permanece com a Decision Authority designada formalmente.

### 6.4 Posicionamento científico
Contribuição para **Information Security Governance**, na interseção entre Identity and Access Governance e gestão de riscos. A contribuição deverá ser demonstrada por fundamentação teórica, diferenciação frente à literatura, definições formais, metodologia estruturada, demonstração em cenários e validação empírica.

**Critério de conclusão:** nenhuma afirmação do artigo vai além do que as evidências da seção 5 sustentam.

---

## 7. Estrutura do artigo

1. Abstract
2. Keywords
3. Introduction
4. Research Problem and Motivation
5. Related Work
6. Research Gap
7. Research Method (Design Science Research)
8. AAG Conceptual Foundations (ontology and principles)
9. AAG Core Framework (architecture, risk and decision models)
10. Evaluation Design
11. Results
12. Discussion
13. Threats to Validity and Limitations
14. Future Research
15. Conclusion
16. References

**Veículos:** *Computers & Security* como alvo inicial. Alternativas, a confirmar conforme o escopo e o tipo de evidência obtida: *Journal of Information Security and Applications*, *Information & Computer Security* e conferências de controle de acesso, como o ACM SACMAT. Um artigo apenas conceitual, sem a seção 5, dificilmente se sustenta no veículo-alvo.

---

## 8. Governança da evolução do AAG

1. O **AAG Core** é a referência conceitual principal. Este plano referencia o Core e não o redefine.
2. As seções 1 a 6 deste plano são a trilha de desenvolvimento científico.
3. Toda evolução precisa de justificativa, versão e registro no [histórico de versões](changelog.md).
4. Conceitos marcados como estáveis não são reescritos sem justificativa técnica ou científica. Até a versão 1.0, todo o Core é Draft, e as mudanças motivadas pela pesquisa são esperadas.
5. Novas tecnologias não alteram os fundamentos do Core sem avaliação formal.
6. Especializações por fabricante (Microsoft, Azure, Entra ID e outros) são desenvolvidas separadamente e não entram no Core ([Core 3.3](core/scope.md#33-estrutura-core-profiles)).
7. A governança de agentes de IA é integrada progressivamente pelo AI Agent Profile.
8. Toda afirmação de eficácia precisa de evidência correspondente.

### 8.1 Ações obrigatórias antes da submissão

| Ação | Status |
|---|---|
| Resolver a colisão de identificadores: "T1…T4" designa hoje tanto os Risk Tiers ([Core 7.2](core/risk-model.md#72-risk-tiers)) quanto os Invalidation Triggers ([Core 8.5](core/decision-model.md#85-taxonomia-de-invalidation-triggers)) | **Pendente no Core.** Por decisão do autor, o Core não foi alterado nesta versão. Para evitar ambiguidade, o plano e os instrumentos do estudo escrevem os Risk Tiers como **Tier 1–Tier 4** e os gatilhos como **T1–T9** |
| Definir os critérios de tier e as faixas de validade usados na fase B | **Provisório:** [Apêndice A](#apendice-a-instrumento-provisorio-do-estudo). Precisa ser congelado (pré-registrado) antes da coleta |
| Verificar conflito de nome e marca para "AAG" e "Adaptive Access Governance" | **Verificação preliminar feita** ([Apêndice B.2](#b2-verificacao-de-nome)). Faltam as buscas nos registros de marca (INPI, USPTO, EUIPO) |
| Definir a licença do framework | **Concluído:** CC BY 4.0 |
| Verificar a compatibilidade do site com a política de preprints do veículo | **Verificado** ([Apêndice B.1](#b1-politica-de-preprint)). Falta confirmar os tipos de artigo no Guide for Authors |
| Verificar todas as referências na fonte primária | **Feito** ([Apêndice C](#apendice-c-referencias)). Os itens marcados com † precisam ser reconfirmados pelo DOI |

---

## 9. Resultado esperado

Ao concluir este plano, o AAG deverá ter:

- uma contribuição científica claramente classificada;
- uma revisão estruturada da literatura com a lacuna demonstrada;
- um corpo teórico consistente, com definições canônicas únicas;
- uma arquitetura e um modelo de decisão formalizados;
- uma metodologia reproduzível por terceiros;
- uma validação empírica com dados e instrumentos abertos;
- escopo e limitações documentados;
- um artigo pronto para revisão por pares.

!!! quote "Visão"
    O objetivo do AAG não é publicar mais um modelo de IAM. É desenvolver uma contribuição independente para a governança de acesso em ambientes Enterprise, que trate identidades, contexto, risco, controles, responsabilidade e reavaliação contínua como **uma única decisão governada**.

---

## Apêndice A — Instrumento provisório do estudo

!!! warning "Natureza deste apêndice"
    Este é um **instrumento de pesquisa**, criado para tornar a fase B reproduzível. Ele **não é normativo** e **não altera o Core**. Os valores propostos são hipóteses de trabalho que o próprio estudo deverá testar. Antes da coleta, a versão final deve ser congelada e pré-registrada.

### A.1 Escalas ordinais das dimensões
Cada dimensão recebe um nível de 1 a 4, segundo descritores âncora. Os níveis **não são multiplicados** ([Core 7.3](core/risk-model.md#73-regras-estruturais)): eles servem para consulta em tabela e para regras.

| Nível | R2 Privilege Power | R3 Resource Criticality |
|---|---|---|
| **1** | Leitura de dados não sensíveis | Sem dados pessoais ou regulados; indisponibilidade tolerável |
| **2** | Escrita ou transação limitada; leitura de dados sensíveis | Dados internos relevantes; impacto operacional recuperável |
| **3** | Administração do recurso; escrita em larga escala | Dados pessoais ou financeiros; impacto regulatório ou em processo crítico |
| **4** | Capacidade de alterar ou desabilitar controles de segurança ou logs | Recurso sistêmico (por exemplo, identidade, pagamentos, produção central); impacto severo |

### A.2 Classificação do Tier inerente
**Passo 1 — Tier base** (consulta R2 × R3):

| R2 \ R3 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| **1** | Tier 1 | Tier 1 | Tier 2 | Tier 2 |
| **2** | Tier 1 | Tier 2 | Tier 3 | Tier 3 |
| **3** | Tier 2 | Tier 2 | Tier 3 | Tier 4 |
| **4** | Tier 4 | Tier 4 | Tier 4 | Tier 4 |

**Passo 2 — Agravantes** (cada um soma +1 Tier, até o máximo de Tier 4):

- **R1:** identidade externa (terceiro ou fornecedor) ou vínculo não verificado.
- **R4:** privilégio permanente (standing) **e** acesso externo ou autenticação sem MFA.
- **R6:** agente de IA com Autonomy Level A2 ou A3, ou Delegation Chain com mais de um salto.

**Passo 3 — Pisos** (fatores dominantes do [Core 7.3](core/risk-model.md#73-regras-estruturais)):

- R2 = 4 → Tier 4.
- Privilégio administrativo (R2 = 3) sobre recurso com R3 ≥ 3 → no mínimo Tier 3.
- Ausência de owner → no mínimo Tier 3, e D1 Maintain fica vedado.
- Owner, finalidade ou criticidade desconhecidos → a dimensão afetada é classificada no nível máximo plausível ([Core 6.3](core/architecture.md#63-contextualize)).

**R5 (Usage)** não altera o Tier. Uso nulo nos últimos 90 dias indica D2 Constrain ou D6 Revoke como hipótese inicial.

### A.3 Tier residual
- Um controle só reduz o Tier se atender a **todos** os critérios C1–C7 ([Core 9](core/compensating-controls.md)).
- Redução máxima: **1 Tier**, mesmo com vários controles.
- Os pisos da ausência de owner e de R2 = 4 **não** são reduzidos por controles.

### A.4 Validade máxima por Tier

| Tier | D1, D2, D4 | D3 JIT (por elevação) | D5 Accept |
|---|---|---|---|
| **Tier 1** | 12 meses | — | 6 meses |
| **Tier 2** | 6 meses | 24 horas | 3 meses |
| **Tier 3** | 3 meses | 8 horas | 45 dias |
| **Tier 4** | 1 mês | 4 horas | 15 dias |

Regras adicionais:

- Para agentes de IA com Autonomy Level A2 ou A3, as validades caem pela metade.
- **Decisão expirada sem reavaliação** (questão em aberto 3 do Core): para o estudo, a relação deixa de ser apropriada ([Core 4.4](core/ontology.md#44-definicao-central-acesso-apropriado), condição 3). No Tier 3 ou 4, a resposta esperada é suspender até a reavaliação. No Tier 1 ou 2, notificar o owner e conceder até 15 dias para a nova decisão.
- A Decision Authority segue a matriz ilustrativa do [Core 8.3](core/decision-model.md#83-direitos-de-decisao), lida com Tier 1–4 no lugar de T1–T4.

### A.5 Modelo de descrição de cenário e resposta de referência
**Descrição do cenário** (entregue ao avaliador):

1. Identidade, domínio e owner.
2. Recurso e classificação.
3. Privilégio efetivo.
4. Finalidade declarada.
5. Dados de uso.
6. Exposição.
7. Controles existentes e evidências.
8. Eventos recentes.
9. **Contexto ausente**, declarado explicitamente.

**Resposta do avaliador** (formulário fixo): os níveis de R1–R6, o Tier inerente, o Tier residual, a decisão (D1–D6), a validade, a Decision Authority, os Invalidation Triggers (T1–T9), os controles exigidos com os critérios C atendidos, a justificativa em texto livre e o tempo gasto.

**Resposta de referência:** elaborada de forma independente por no mínimo 3 especialistas que não participam da avaliação, com consolidação por consenso. As divergências são registradas, e não descartadas. O autor do framework não integra esse painel.

### A.6 Pontuação das métricas
| Métrica | Unidade de análise | Cálculo |
|---|---|---|
| **V1** | Cenário × avaliador | α de Krippendorff (nominal para D1–D6; ordinal para o Tier) |
| **V2** | Avaliador | Fatores de risco da referência identificados ÷ total de fatores da referência |
| **V3** | Decision Record | Atributos do [Core 8.2](core/decision-model.md#82-decision-record-atributos-minimos) preenchidos e justificados ÷ 11 |
| **V4** | Casos com controle compensatório | Casos em que o avaliador exigiu evidência de C5 (Tested) ÷ total de casos |
| **V5** | Especialista × domínio | Escala Likert de 5 pontos; limiar de aceitação de H4: mediana ≥ 4 |
| **V6** | Gatilho injetado | Gatilhos tratados com a reavaliação correta ÷ total de gatilhos injetados |

---

## Apêndice B — Preprint e verificação de nome

### B.1 Política de preprint
- A política de compartilhamento da Elsevier permite que o autor publique o **preprint** "a qualquer momento e em qualquer lugar". Publicar no site antes da submissão é, portanto, compatível com a política geral ([Elsevier — Sharing](https://www.elsevier.com/about/policies-and-standards/sharing); [Policy FAQ](https://www.elsevier.com/about/policies-and-standards/sharing/policy-faq)).
- Após o aceite, recomenda-se vincular o preprint ao DOI do artigo publicado.
- A licença **CC BY 4.0** do site não impede a submissão. O artigo aceito, porém, fica sujeito ao contrato de publicação, que pode ser de acesso aberto ou de assinatura.
- **Pendente:** confirmar no [Guide for Authors da Computers & Security](https://www.sciencedirect.com/journal/computers-and-security/publish/guide-for-authors) os tipos de artigo aceitos, os limites de extensão e eventuais exceções da revista à política geral.

### B.2 Verificação de nome
Este é um levantamento informativo, não um parecer jurídico.

| Termo | Uso encontrado | Risco de confusão |
|---|---|---|
| **AAG** | *Application Access Governance (AAG)*, produto da Pathlock no mesmo mercado (governança de acesso e SoD), lançado em 2023 ([anúncio](https://pathlock.com/pathlock-cloud-aag-release-announcement/)) | **Médio a alto** |
| **Adaptive Access Governance** | Uso genérico e descritivo em glossário do setor ([NHIMG](https://nhimg.org/glossary/adaptive-access-governance/)). Termo próximo: *Adaptive Identity Governance* ([SecureWorld, 2025](https://www.secureworld.io/industry-news/adaptive-identity-governance-access-decisions)) | **Baixo a médio** |

**Implicações:**

1. O artigo **não deve** reivindicar a novidade do termo. A contribuição está no método, não no nome.
2. Definir a sigla por extenso na primeira ocorrência e usar sempre "Adaptive Access Governance (AAG)" no título e nas palavras-chave, para reduzir a confusão com o produto da Pathlock.
3. **Pendente:** buscar nos registros de marca INPI, USPTO (TESS) e EUIPO (TMview), e fazer uma busca exata no Google Scholar e na Scopus.

---

## Apêndice C — Referências

Formato APA 7. Os itens marcados com † tiveram título e fonte confirmados, mas algum detalhe (páginas, autores ou DOI) ainda precisa ser reconfirmado pelo DOI antes da submissão.

**Modelos de controle de acesso**

- American National Standards Institute. (2012). *Information technology — Role based access control* (ANSI/INCITS 359-2012, reafirmada em 2022). ANSI.
- Atlam, H. F., Azad, M. A., Alassafi, M. O., Alshdadi, A. A., & Alenezi, A. (2020). Risk-based access control model: A systematic literature review. *Future Internet, 12*(6), 103. https://doi.org/10.3390/fi12060103
- Hu, V. C., Ferraiolo, D., Kuhn, R., Schnitzer, A., Sandlin, K., Miller, R., & Scarfone, K. (2014, atualizado em 2019). *Guide to attribute based access control (ABAC) definition and considerations* (NIST SP 800-162). NIST. https://doi.org/10.6028/NIST.SP.800-162 †
- McGraw, R. W. (2009). *Risk-adaptable access control (RAdAC)*. NIST Privilege Management Workshop. https://csrc.nist.gov/csrc/media/events/privilege-management-workshop/documents/radac-paper0001.pdf †
- Sandhu, R. S., Coyne, E. J., Feinstein, H. L., & Youman, C. E. (1996). Role-based access control models. *Computer, 29*(2), 38–47. https://doi.org/10.1109/2.485845 †

**Zero Trust**

- Cybersecurity and Infrastructure Security Agency. (2023). *Zero trust maturity model* (Version 2.0). CISA. https://www.cisa.gov/resources-tools/resources/zero-trust-maturity-model
- Rose, S., Borchert, O., Mitchell, S., & Connelly, S. (2020). *Zero trust architecture* (NIST SP 800-207). NIST. https://doi.org/10.6028/NIST.SP.800-207

**Identidade, controles e risco**

- COSO. (2013). *Internal control — Integrated framework*. Committee of Sponsoring Organizations of the Treadway Commission. †
- ISACA. (2018). *COBIT 2019 framework: Introduction and methodology*. ISACA. †
- ISO. (2018). *Risk management — Guidelines* (ISO 31000:2018).
- ISO/IEC. (2019). *IT security and privacy — A framework for identity management — Part 1: Terminology and concepts* (ISO/IEC 24760-1:2019).
- ISO/IEC. (2022). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC 27001:2022, incl. Amd 1:2024).
- ISO/IEC. (2022). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC 27002:2022). †
- ISO/IEC. (2022). *Information security, cybersecurity and privacy protection — Guidance on managing information security risks* (ISO/IEC 27005:2022).
- ISO/IEC. (2024). *A framework for access management* (ISO/IEC 29146:2024). †
- Joint Task Force. (2020). *Security and privacy controls for information systems and organizations* (NIST SP 800-53 Rev. 5, Release 5.2.0, 2025). NIST. https://doi.org/10.6028/NIST.SP.800-53r5 †
- National Institute of Standards and Technology. (2024). *The NIST cybersecurity framework (CSF) 2.0* (NIST CSWP 29). https://doi.org/10.6028/NIST.CSWP.29

**NHI e agentes de IA**

- ISO/IEC. (2023). *Information technology — Artificial intelligence — Management system* (ISO/IEC 42001:2023).
- OWASP Foundation. (2025). *OWASP non-human identities top 10 — 2025*. https://owasp.github.io/www-project-non-human-identities-top-10/2025/
- Tabassi, E. (2023). *Artificial intelligence risk management framework (AI RMF 1.0)* (NIST AI 100-1). NIST. https://doi.org/10.6028/NIST.AI.100-1

**Método de pesquisa**

- Hayes, A. F., & Krippendorff, K. (2007). Answering the call for a standard reliability measure for coding data. *Communication Methods and Measures, 1*(1), 77–89. https://doi.org/10.1080/19312450709336664
- Hevner, A. R., March, S. T., Park, J., & Ram, S. (2004). Design science in information systems research. *MIS Quarterly, 28*(1), 75–105. https://doi.org/10.2307/25148625 †
- Okoli, C., & Pawlowski, S. D. (2004). The Delphi method as a research tool: An example, design considerations and applications. *Information & Management, 42*(1), 15–29. https://doi.org/10.1016/j.im.2003.11.002 †
- Page, M. J., McKenzie, J. E., Bossuyt, P. M., et al. (2021). The PRISMA 2020 statement: An updated guideline for reporting systematic reviews. *BMJ, 372*, n71. https://doi.org/10.1136/bmj.n71 †
- Peffers, K., Tuunanen, T., Rothenberger, M. A., & Chatterjee, S. (2007). A design science research methodology for information systems research. *Journal of Management Information Systems, 24*(3), 45–77. https://doi.org/10.2753/MIS0742-1222240302

---

<p style="text-align:center;"><strong>AAG — Adaptive Access Governance</strong><br/><em>Every access is a risk decision with an expiration date.</em><br/><em>From Static Access Control to Adaptive Access Governance.</em></p>
