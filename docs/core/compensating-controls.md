# 9. Compensating Controls

## 9.1 Critérios de aceitação
Um controle **somente** pode sustentar uma decisão **Compensate** (D4) se atender a todos os critérios abaixo:

| Critério | Requisito |
|---|---|
| **C1. Specific** | Endereça o risco específico que motivou a exceção, não um risco genérico |
| **C2. Independent** | Não é operado nem pode ser influenciado pelo beneficiário do acesso |
| **C3. Timely** | Atua antes que o uso indevido produza impacto material |
| **C4. Testable** | Possui critério objetivo de funcionamento |
| **C5. Tested** | Teve sua efetividade demonstrada dentro do período definido (9.2) |
| **C6. Owned** | Possui um responsável pela operação e pelo teste |
| **C7. Bounded** | Está vinculado à validade da decisão que sustenta |

A falha em qualquer critério durante a vigência é um **Invalidation Trigger (TR5)**.

## 9.2 Método de verificação
Para demonstrar que um controle funciona, o AAG adota a distinção consolidada na prática de auditoria entre **desenho** e **efetividade operacional**.

| Teste | Pergunta | Quando |
|---|---|---|
| **Teste de desenho** | Se o controle operar como descrito, ele reduz o risco específico (C1, C3)? | Antes de sustentar uma decisão D4 |
| **Teste de efetividade operacional** | O controle de fato operou como descrito durante o período? | Periodicamente, durante a vigência |

**Tipos de evidência aceitáveis:**

| Evidência | Descrição |
|---|---|
| **Registro de execução** | Logs ou registros que demonstram que o controle operou em cada ocorrência |
| **Amostragem** | Seleção de ocorrências do período e verificação de que o controle atuou em cada uma |
| **Teste sintético** | Provocação controlada do evento (por exemplo, uma ação simulada) para verificar se o controle detecta e se há resposta |
| **Reexecução independente** | Repetição do controle por alguém independente, comparando os resultados |

**Requisitos:**

- Um controle **DEVE** ter teste de desenho aprovado antes de sustentar uma decisão D4.
- Um controle **DEVE** ter evidência de efetividade operacional dentro do período definido pela organização para o nível de risco.
- O teste **DEVE** ser executado ou validado por quem não opera o controle e não é beneficiário do acesso.
- Para **controles detectivos**, a evidência **DEVE** demonstrar detecção **e** resposta dentro do prazo definido. Um alerta gerado e não tratado é um controle ineficaz.
- A frequência de teste **DEVERIA** ser proporcional ao nível de risco das decisões que o controle sustenta.

## 9.3 Exemplo
**Controle:** alerta de uso de sessão privilegiada fora da janela de mudança aprovada, revisado pela equipe de Segurança.

- **Teste de desenho:** o alerta cobre o risco de uso indevido do privilégio (C1)? Ele é operado por uma equipe diferente da equipe que tem o acesso (C2)? O prazo de resposta é menor que o tempo necessário para causar impacto material (C3)?
- **Teste de efetividade operacional:** amostragem dos alertas do trimestre, verificando se cada um foi analisado e encerrado dentro do prazo; e um teste sintético, simulando uma sessão fora da janela e verificando se o alerta foi gerado **e** tratado.
- **Resultado:** se uma única amostra mostrar um alerta não tratado no prazo, o critério C5 falha e o gatilho TR5 é acionado.

## 9.4 Compensate e Accept
- **Compensate (D4)** reduz o risco por meio de um controle de efetividade demonstrada.
- **Accept (D5)** mantém o risco sem redução suficiente, por decisão formal de autoridade superior.
- Quando um controle compensatório falha, a decisão D4 **NÃO** se converte automaticamente em D5. É necessária uma nova decisão, tomada pela autoridade competente.
