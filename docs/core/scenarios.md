# 15. Cenários de referência para validação

Todo conceito do AAG **DEVE** ser testado contra estes cenários. Um conceito que não contribui para decidir nenhum deles deverá ser revisto ou removido.

| ID | Cenário | O que testa |
|---|---|---|
| **S1** | DBA com acesso administrativo permanente à base de produção | P4, D3, fatores dominantes |
| **S2** | Conta de serviço com privilégio de administração de domínio e sem owner identificável | P1, regra do contexto desconhecido, D6 |
| **S3** | Colaborador transferido de área que manteve acessos anteriores | Gatilho T1, acúmulo de privilégios, P5 |
| **S4** | Terceiro com acesso remoto privilegiado a infraestrutura crítica | R1, R4, D4, critérios C1–C7 |
| **S5** | Agente de IA com acesso a email, ERP e dados de clientes, agindo em nome de usuários | AI.1–AI.5, R6, combinação de capacidades |
| **S6** | Conflito de SoD no ERP sem possibilidade de remoção, mantido com controle compensatório | D4, P7, gatilho T5, validade |
