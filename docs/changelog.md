# Histórico de versões

## v0.3 — Dezembro de 2026 (Draft)
Aplicabilidade prática: escala, classificação de risco, prova de controles, diferenciação e implementação de referência.

- **Decision Scope** (Individual e Class Decisions) na ontologia e no modelo de decisão, com regras de saída da classe; RT3 e RT4 exigem decisão individual.
- **Método qualitativo preliminar de classificação de risco** (fatores dominantes, matriz de nível base, modificadores e residual), com exemplo resolvido. Sem pesos nem pontuações.
- Usage (R5) reinterpretado como evidência de necessidade; Control Effectiveness (R7) separado do risco inerente.
- **Método de verificação de controles compensatórios** (teste de desenho e de efetividade operacional, tipos de evidência, controles detectivos) e distinção entre Compensate e Accept.
- Seção 14 reescrita: o que é herdado, adaptado e proposto; comparação com IGA; referências oficiais.
- Cenários S2, S5 e S6 percorridos do início ao fim, e limites identificados.
- Roteiro de adoção Enterprise (12.5).
- **Anexo A** — implementação de referência no Microsoft Entra ID (informativo).
- Correções: Risk Tiers passam a RT1–RT4 e gatilhos a TR1–TR9; Purpose obrigatória em toda relação (própria ou herdada), individual a partir de RT3 (P2); novo P6.4 sobre automação e accountability; distinção entre owner da identidade e owner da relação.
- Glossário ampliado com termos de decisão, teste de controles e termos técnicos relacionados (conta, credencial, principal, sessão).

## v0.2 — Dezembro de 2026 (Draft)
Reestruturação completa do AAG Core após avaliação crítica.

- Problema reformulado de forma verificável, com sintomas observáveis.
- Introdução da ontologia, com a **Access Relationship** como unidade de análise.
- Definição formal de **acesso apropriado**.
- Princípios reescritos como normativos (P1–P10), com requisitos e evidências.
- Ciclo revisado: camada **GOVERN**, etapa **DECIDE** no lugar de ADAPT, **Triggers** explícitos e separação entre decisão e enforcement.
- Estrutura do modelo de risco (R1–R7, Risk Tiers, fatores dominantes).
- Modelo de decisão: taxonomia D1–D6, Decision Record, direitos de decisão, validade e Invalidation Triggers.
- Critérios de aceitação de Compensating Controls (C1–C7).
- SoD ampliada para conflitos entre sistemas, combinações de capacidades e delegação.
- Identity Domain Profiles, princípios para agentes de IA e Autonomy Levels.
- Indicadores de resultado, crosswalk, cenários de referência e questões em aberto.

## v0.1 — Concepção inicial
Documento Mestre original (então numerado como 1.0): visão, problema, princípios iniciais e ciclo CONTEXTUALIZE → ASSESS → ADAPT → ASSURE.
