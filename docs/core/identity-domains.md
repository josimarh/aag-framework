# 11. Identity Domain Profiles

Os Profiles serão documentos próprios. O Core estabelece suas diferenças essenciais.

## 11.1 Comparativo

| Aspecto | Human | Non-Human (NHI) | AI Agent |
|---|---|---|---|
| **Ciclo de vida** | Meses a anos, guiado por RH | Variável, guiado por sistemas | De segundos a anos, frequentemente efêmero |
| **Owner típico** | Gestor | Owner do sistema ou da aplicação | Owner do agente ou da solução |
| **Escala relativa** | Base de referência | Frequentemente muito superior à humana | Crescente |
| **Gatilhos dominantes** | TR1, TR4 | TR2, TR3, TR5 | TR3, TR6, TR7 |
| **Risco característico** | Acúmulo de privilégios, conflito de SoD | Credenciais estáticas, ausência de owner, privilégio excessivo | Ação autônoma, delegação, combinação de capacidades, manipulação por entrada maliciosa |
| **Revisão periódica** | Útil como complemento | Limitada | Insuficiente; prevalece a reavaliação por evento |

## 11.2 Princípios específicos para agentes de IA
- **AI.1** Todo agente **DEVE** ter um Accountable Owner humano (P1).
- **AI.2** Ao agir em nome de um usuário, o privilégio efetivo do agente **DEVERIA** ser a **interseção** entre os privilégios do agente e os do usuário. O agente **NÃO DEVE** permitir que o usuário exceda seus próprios privilégios.
- **AI.3** A responsabilidade **NÃO DEVE** se diluir em cadeias de agentes (P1.2).
- **AI.4** Mudanças de modelo, de ferramentas ou de nível de autonomia **DEVEM** ser Invalidation Triggers (TR7).
- **AI.5** Um agente **NÃO DEVE** ampliar os próprios privilégios nem aprovar a ampliação de outro agente.

## 11.3 Autonomy Levels (preliminar)

| Nível | Nome | Descrição |
|---|---|---|
| **A0** | Assistive | Sugere; não executa ações |
| **A1** | Supervised | Executa ações mediante aprovação humana prévia a cada ação |
| **A2** | Bounded | Executa ações de forma autônoma dentro de escopo e limites predefinidos |
| **A3** | Autonomous | Planeja e executa sequências de ações com ampla discricionariedade |

Quanto maior o nível de autonomia, maior o risco inerente (dimensão R6), menor a validade máxima e mais exigentes os controles.
