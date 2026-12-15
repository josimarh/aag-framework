# 15. Cenários de referência

Todo conceito do AAG **DEVE** ser testado contra estes cenários. Um conceito que não contribui para decidir nenhum deles deverá ser revisto ou removido.

## 15.1 Conjunto de cenários

| ID | Cenário | O que testa |
|---|---|---|
| **S1** | DBA com acesso administrativo permanente à base de produção | P4, D3, fatores dominantes — resolvido em [7.5](risk-model.md#75-exemplo-resolvido) |
| **S2** | Conta de serviço com privilégio de administração de domínio e sem owner identificável | P1, regra do contexto desconhecido, D4 com validade curta |
| **S3** | Colaborador transferido de área que manteve acessos anteriores | TR1, saída da Class Decision, P5 |
| **S4** | Terceiro com acesso remoto privilegiado a infraestrutura crítica | R1, R4, D4, critérios C1–C7 |
| **S5** | Agente de IA com acesso a email, ERP e dados de clientes, agindo em nome de usuários | AI.1–AI.5, R6, combinação de capacidades |
| **S6** | Conflito de SoD no ERP sem possibilidade de remoção, com controle compensatório que falha | D4, P7, TR5, ciclo de vida da decisão |

## 15.2 Cenários percorridos do início ao fim

### S2 — Conta de serviço sem owner com privilégio de administração de domínio

| Etapa | Aplicação do AAG |
|---|---|
| **CONTEXTUALIZE** | Owner e finalidade desconhecidos. Os logs mostram uso recente: a conta está ativa e algo depende dela. Aplica-se a regra do contexto desconhecido. |
| **ASSESS** | Fatores dominantes: administração de identidade em escopo amplo (**RT4**) e ausência de owner (Maintain proibido). Nenhum controle demonstrado. Inherent e residual: **RT4**. |
| **DECIDE** | Revogar às cegas violaria o P8 (pode parar um processo crítico). Decisão: **D4 Compensate** com validade curta. Controles: rotação imediata da credencial e monitoramento de uso com resposta definida. Ação obrigatória: atribuir owner provisório (owner do sistema onde a conta é usada). Autoridade: Segurança + executivo responsável (RT4). |
| **Enforcement** | Rotação da credencial, regra de monitoramento e registro do owner provisório no diretório. |
| **ASSURE** | Verificar se a rotação foi executada e testar o alerta. Ao final da validade, nova decisão individual, com o owner identificado. O resultado esperado é **D2 Constrain** (reduzir ao necessário) ou **D6 Revoke**. |

### S5 — Agente de IA com email, ERP e dados de clientes

| Etapa | Aplicação do AAG |
|---|---|
| **CONTEXTUALIZE** | O agente opera sobre uma identidade técnica, com owner do produto definido. Age em nome de usuários (Delegation Chain), em nível **A2**. Hoje usa permissões próprias amplas, e não a interseção com as do usuário (viola AI.2). |
| **ASSESS** | Combinação tóxica: leitura de dados de clientes + envio de email externo + ações no ERP (fator dominante **RT3**). Nível base: Privilege Power Alto × Resource Criticality Crítica = RT3. Modificador R6 (A2 e delegação) → Inherent **RT4**. |
| **DECIDE** | **D2 Constrain**: privilégio efetivo limitado à interseção agente ∩ usuário, e envio externo passa a exigir aprovação humana (A1 para essa ação). Gatilhos TR7 explícitos. Autoridade: Segurança + executivo responsável (RT4). |
| **Enforcement** | Escopos de token por delegação, restrição de ferramentas do agente e fluxo de aprovação para envio externo. |
| **ASSURE** | Teste sintético: tentar, pelo agente, uma ação que o usuário representado não poderia executar; o resultado esperado é a recusa. Qualquer mudança de modelo ou de ferramentas aciona o TR7 e reabre a decisão. |

### S6 — Conflito de SoD com controle compensatório que falha

| Etapa | Aplicação do AAG |
|---|---|
| **CONTEXTUALIZE** | Analista de Contas a Pagar pode cadastrar fornecedor e aprovar pagamento. O time é pequeno e não há como separar as funções. |
| **ASSESS** | Conflito de SoD intra-system (fator dominante **RT3**). Controle: revisão mensal independente das alterações no cadastro de fornecedores, com teste de desenho e de efetividade aprovados. Residual **RT2**. |
| **DECIDE** | **D4 Compensate**, com validade de RT3 e gatilho TR5. Autoridade: Segurança + Gestão de risco. |
| **ASSURE** | O teste trimestral encontra dois meses sem a revisão. C5 falha e o TR5 é acionado; a decisão fica suspensa. Na reavaliação, o residual volta a RT3, acima do apetite. As opções são: restabelecer o controle com evidência e emitir nova D4, decidir **D5 Accept** pelo comitê de risco com validade curta, ou **D2 Constrain**, removendo a capacidade de aprovação. |

## 15.3 Limites identificados
Situações que o AAG v0.3 ainda não resolve de forma completa:

- **Descoberta de finalidade** de NHI legadas: o AAG exige Purpose, mas não define o método para descobri-la.
- **Cadeias de múltiplos agentes**: o cálculo do privilégio efetivo em cadeias longas ainda não está formalizado (Questão em aberto 4).
- **Falha de execução**: o tratamento de uma decisão que o Enforcement Plane não executou ainda não está detalhado no ciclo de vida da decisão.
