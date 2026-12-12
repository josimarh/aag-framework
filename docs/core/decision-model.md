# 8. Modelo de decisão — lógica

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

1. A Access Relationship (identidade, recurso, privilégio).
2. A decisão (D1–D6).
3. A Purpose.
4. O Accountable Owner.
5. O Risk Tier, inerente e residual.
6. Os controles considerados e a evidência de efetividade de cada um.
7. A Justification.
8. A Decision Authority (quem decidiu e em que papel).
9. A data da decisão e a Validity.
10. Os Invalidation Triggers aplicáveis.
11. A referência de execução no Enforcement Plane.

## 8.3 Direitos de decisão
A matriz abaixo é **ilustrativa**. Cada organização define a sua própria na camada GOVERN.

| Risk Tier | Maintain / Constrain / JIT / Revoke | Compensate | Accept |
|---|---|---|---|
| **T1** | Owner ou política automatizada | Owner | Owner do recurso |
| **T2** | Owner + owner do recurso | Owner do recurso + Segurança | Gestão de risco |
| **T3** | Owner do recurso + Segurança | Segurança + Gestão de risco | Executivo responsável pelo risco |
| **T4** | Segurança + Executivo responsável | Executivo responsável + Gestão de risco | Comitê de risco ou equivalente |

**Regras invariáveis:**

- O beneficiário do acesso **NÃO DEVE** ser a Decision Authority da própria relação.
- Um agente de IA **NÃO DEVE** ser a Decision Authority de nenhuma relação, nem da própria.
- A autoridade para aceitar um risco **DEVE** ser superior à autoridade para manter um risco dentro do apetite.

## 8.4 Validade
- A validade máxima é definida por Risk Tier na camada GOVERN.
- Quanto maior o risco, menor a validade máxima.
- Accept sempre tem validade menor que as demais decisões do mesmo nível.
- A renovação **DEVE** ser uma nova decisão, com nova avaliação. **NÃO DEVE** ser uma extensão automática.

## 8.5 Taxonomia de Invalidation Triggers

| ID | Categoria | Exemplos |
|---|---|---|
| **T1** | Identidade | Mudança de função, transferência, desligamento, fim de contrato, perda do owner |
| **T2** | Recurso | Reclassificação de criticidade ou de dados, mudança de owner do recurso |
| **T3** | Privilégio | Alteração do privilégio, nova herança, mudança no privilégio efetivo |
| **T4** | Uso | Dormência, uso fora da finalidade, padrão anômalo |
| **T5** | Controle | Falha em teste, desativação ou alteração de um controle do qual a decisão depende |
| **T6** | Sinal de risco | Incidente, credencial comprometida, alerta de ameaça à identidade |
| **T7** | IA e automação | Mudança de modelo, de ferramentas, de Autonomy Level ou de Delegation Chain |
| **T8** | Tempo | Expiração da validade |
| **T9** | Regulatório e organizacional | Nova exigência regulatória, reorganização, fusão ou aquisição |

!!! note "Nota de nomenclatura"
    Os identificadores T1–T9 desta tabela referem-se a **gatilhos**, enquanto T1–T4 na [seção 7.2](risk-model.md#72-risk-tiers) referem-se a **Risk Tiers**. Na versão 1.0, os prefixos serão diferenciados (por exemplo, **RT1–RT4** para tiers e **TR1–TR9** para triggers).
