# 8. Modelo de decisão

## 8.1 Taxonomia de decisões (fechada)
Toda Access Decision **DEVE** resultar em exatamente uma das seis decisões abaixo.

| ID | Decisão | Significado | Condição típica |
|---|---|---|---|
| **D1** | **Maintain** | Manter a relação como está | Risco residual dentro do apetite, com owner e finalidade válidos |
| **D2** | **Constrain** | Reduzir privilégio, escopo ou alcance | Privilégio excede a finalidade |
| **D3** | **Convert to Just-in-Time** | Substituir o acesso permanente por acesso sob demanda e temporário | Necessidade real, porém intermitente |
| **D4** | **Compensate** | Manter, condicionado a um Compensating Control | O tratamento ideal é inviável e há um controle que atende à [seção 9](compensating-controls.md) |
| **D5** | **Accept** | Aceitar formalmente um risco residual acima do esperado | Nenhuma alternativa viável; decisão de autoridade superior, com prazo reduzido |
| **D6** | **Revoke** | Remover a relação | Sem finalidade, sem owner, sem uso ou com risco inaceitável |

**Regras:**

- O **monitoramento reforçado** não é uma decisão autônoma. É uma forma de Compensating Control dentro do D4.
- **Escalonar** não é uma decisão. É uma mudança de Decision Authority dentro do processo.
- A ausência de decisão até o fim da validade **NÃO DEVE** equivaler a Maintain. A organização **DEVE** definir o tratamento padrão para decisões expiradas.

## 8.2 Decision Record — atributos mínimos
Toda Access Decision **DEVE** registrar:

1. O **Decision Scope**: individual (a Access Relationship) ou por classe (o critério de pertencimento).
2. A decisão (D1–D6).
3. A Purpose.
4. O Accountable Owner.
5. O Risk Tier, inerente e residual, e os passos que o justificam ([seção 7.4](risk-model.md#74-metodo-de-classificacao-preliminar)).
6. Os controles considerados e a evidência de efetividade de cada um.
7. A Justification, incluindo premissas adotadas por falta de dados.
8. A Decision Authority (quem decidiu e em que papel).
9. A data da decisão e a Validity.
10. Os Invalidation Triggers aplicáveis.
11. A referência de execução no Enforcement Plane.

## 8.3 Direitos de decisão
A matriz abaixo é **ilustrativa**. Cada organização define a sua própria na camada GOVERN.

| Risk Tier | Maintain / Constrain / JIT / Revoke | Compensate | Accept |
|---|---|---|---|
| **RT1** | Owner ou Class Decision automatizada | Owner | Owner do recurso |
| **RT2** | Owner + owner do recurso | Owner do recurso + Segurança | Gestão de risco |
| **RT3** | Owner do recurso + Segurança | Segurança + Gestão de risco | Executivo responsável pelo risco |
| **RT4** | Segurança + Executivo responsável | Executivo responsável + Gestão de risco | Comitê de risco ou equivalente |

**Regras invariáveis:**

- O beneficiário do acesso **NÃO DEVE** ser a Decision Authority da própria relação.
- Um agente de IA **NÃO DEVE** ser a Decision Authority de nenhuma relação, nem da própria.
- A autoridade para aceitar um risco **DEVE** ser superior à autoridade para manter um risco dentro do apetite.
- Uma Class Decision **DEVE** ser tomada pela autoridade correspondente ao maior nível de risco que ela cobre.

## 8.4 Validade
- A validade máxima é definida por Risk Tier na camada GOVERN.
- Quanto maior o risco, menor a validade máxima.
- Accept sempre tem validade menor que as demais decisões do mesmo nível.
- A renovação **DEVE** ser uma nova decisão, com nova avaliação. **NÃO DEVE** ser uma extensão automática.

## 8.5 Taxonomia de Invalidation Triggers

| ID | Categoria | Exemplos |
|---|---|---|
| **TR1** | Identidade | Mudança de função, transferência, desligamento, fim de contrato, perda do owner |
| **TR2** | Recurso | Reclassificação de criticidade ou de dados, mudança de owner do recurso |
| **TR3** | Privilégio | Alteração do privilégio, nova herança, mudança no privilégio efetivo |
| **TR4** | Uso | Dormência, uso fora da finalidade, padrão anômalo |
| **TR5** | Controle | Falha em teste, desativação ou alteração de um controle do qual a decisão depende |
| **TR6** | Sinal de risco | Incidente, credencial comprometida, alerta de ameaça à identidade |
| **TR7** | IA e automação | Mudança de modelo, de ferramentas, de Autonomy Level ou de Delegation Chain |
| **TR8** | Tempo | Expiração da validade |
| **TR9** | Regulatório e organizacional | Nova exigência regulatória, reorganização, fusão ou aquisição |

## 8.6 Decision Scope — Individual e Class Decisions
Uma grande organização tem milhões de relações de acesso. Decidir cada uma individualmente é inviável e geraria exatamente a fadiga de revisão que o AAG pretende eliminar. Por isso, o AAG distingue dois escopos de decisão.

**Class Decision:** cobre todas as relações que atendem a um critério de pertencimento explícito.

> *Exemplo:* "Analistas da área Financeira recebem leitura no módulo Contas a Pagar do ERP. Finalidade: conciliação mensal. Nível máximo coberto: RT1. Validade conforme RT1. Autoridade: owner do ERP."

**Requisitos:**

- Uma Class Decision **DEVE** registrar: critério de pertencimento, recursos e privilégios cobertos, Purpose, nível de risco máximo coberto, Validity, Decision Authority e Invalidation Triggers.
- Relações de nível RT1 e RT2 **DEVERIAM** ser governadas por Class Decisions.
- Relações de nível RT3 e RT4 **DEVEM** ter Individual Decision.
- Uma relação **sai da cobertura da classe** e passa a exigir decisão individual quando:
    - deixa de atender ao critério de pertencimento;
    - seu nível de risco excede o máximo coberto pela classe;
    - apresenta um fator dominante ([seção 7.4](risk-model.md#74-metodo-de-classificacao-preliminar));
    - sofre um Invalidation Trigger específico dela.
- A renovação de uma Class Decision **DEVE** reavaliar a classe como um todo, incluindo verificação por amostragem das relações cobertas.
- A automação executa a Class Decision; a responsabilidade permanece com a Decision Authority que a aprovou (P6.4).

**Efeito na escala:** a maior parte das relações de uma organização pode ser coberta por um número muito menor de Class Decisions. O esforço de decisão humana individual se concentra nas exceções e nos níveis RT3 e RT4, onde o risco justifica o esforço.
