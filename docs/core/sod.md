# 10. Segregation of Duties ampliada

O AAG reconhece quatro formas de conflito:

| Tipo | Descrição | Exemplo |
|---|---|---|
| **Intra-system** | Conflito dentro de um mesmo sistema | Criar fornecedor e aprovar pagamento no ERP |
| **Cross-system** | Conflito distribuído entre sistemas | Alterar código e aprovar a implantação em produção, em plataformas diferentes |
| **Capability combination** | Combinação de capacidades que permite executar e ocultar uma ação, ou extrair e exfiltrar dados | Agente com leitura de dados sensíveis + envio externo + execução de ações |
| **Delegated / Inherited** | Conflito que surge pela delegação ou pela composição de identidades | Usuário que controla um agente cujas capacidades, somadas às dele, configuram conflito |

**Regra:** conflitos dos tipos *Delegated / Inherited* **DEVEM** ser atribuídos ao Accountable Owner da cadeia, e não apenas à identidade técnica.
