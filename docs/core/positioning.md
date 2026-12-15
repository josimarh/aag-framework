# 14. Posicionamento e diferenciação

O AAG não alega originalidade sobre conceitos consolidados. Esta seção separa explicitamente o que é **herdado**, o que é **adaptado** e o que é **proposto** como contribuição, sujeita a validação independente.

## 14.1 O que o AAG herda

| Conceito | Origem consolidada |
|---|---|
| Least privilege | Prática estabelecida; requisito em NIST SP 800-53 (família AC) e ISO/IEC 27001 |
| Segregation of Duties | Prática estabelecida de controles internos (COSO, ITGC) |
| Privilégio sob demanda (JIT) | Prática consolidada de PAM |
| Certificação e revisão de acessos | Prática consolidada de IGA |
| Autorização por atributos e contexto | NIST SP 800-162 (ABAC) |
| Avaliação contínua e confiança não implícita | NIST SP 800-207 (Zero Trust Architecture) |
| Gestão de risco, apetite e risco residual | ISO 31000, NIST RMF |
| Teste de desenho e de efetividade de controles | Prática de auditoria de controles internos |

## 14.2 O que o AAG adapta

| Elemento | Adaptação |
|---|---|
| Reavaliação por evento | Já existe em ferramentas de IGA como micro-certificação. O AAG a torna **requisito normativo** com taxonomia fechada de gatilhos (TR1–TR9). |
| Controles compensatórios | Vindos da auditoria. O AAG os traz para o **nível da relação de acesso**, com critérios C1–C7 e vínculo à validade da decisão. |
| Classificação de risco | Matrizes de impacto são comuns. O AAG adota **classificação qualitativa explicável**, sem pontuação, com fatores dominantes. |
| SoD | Estendido para conflitos entre sistemas, combinação de capacidades e delegação. |

## 14.3 Contribuições propostas
Elementos que, até onde esta versão pôde verificar, não estão formalizados de forma integrada e independente de fabricante. São **propostas**, a serem validadas por revisão independente:

1. **Definição verificável de acesso apropriado** (4.4): cinco condições objetivas que tornam "adequação" um estado auditável.
2. **A decisão como objeto governado**, com escopo, autoridade, validade e gatilhos próprios, separada da atribuição técnica.
3. **Decision Scope** (individual e por classe), com regras explícitas de saída da classe para decisão individual.
4. **Regra do contexto desconhecido**: ausência de dados eleva o risco e encurta a validade.
5. **Cadeia de responsabilidade unificada** para humanos, NHI e agentes de IA, incluindo conflitos herdados por delegação.

## 14.4 AAG e ferramentas de IGA

| Aspecto | Ferramentas de IGA (em geral) | AAG |
|---|---|---|
| Objeto governado | A atribuição (quem tem qual acesso) | A **decisão** sobre a atribuição |
| Natureza | Produto que executa processos | Método normativo, independente de produto |
| Validade | Expiração da atribuição, quando configurada | Validade da decisão, obrigatória e proporcional ao risco |
| Critério de adequação | Definido por cada implementação | Definição única e verificável (4.4) |
| Controle compensatório | Normalmente registrado como exceção | Objeto testável, com critérios e método de verificação |

O AAG **não compete** com IGA: ele define o que uma implementação de IGA (ou PAM, ou IdP) deveria ser capaz de demonstrar. O [Anexo A](../annex/entra-id.md) mostra essa relação em uma plataforma concreta.

## 14.5 Crosswalk resumido

| Referência | O que resolve | Relação com o AAG |
|---|---|---|
| **NIST CSF 2.0** | Resultados esperados de governança (Govern) e de gestão de identidade e acesso (PR.AA) | O AAG oferece um método de decisão para atingir e demonstrar esses resultados |
| **NIST SP 800-53** | Catálogo de controles (AC, IA, AU) | O AAG não cria controles; define como decidir sobre relações de acesso |
| **NIST SP 800-207 / CISA ZTMM** | Arquitetura e maturidade Zero Trust, com decisão em tempo de execução | O AAG atua no plano de governança, complementar ao runtime |
| **NIST SP 800-162** | Modelo ABAC de autorização | O AAG governa as relações e decisões que alimentam políticas |
| **ISO/IEC 27001:2022** | Sistema de gestão e controles de acesso (Anexo A) | O AAG pode servir como método para operar e evidenciar esses controles |
| **COBIT** | Governança e gestão de TI | O AAG detalha a decisão de acesso dentro dessa governança |
| **ISO/IEC 42001 / NIST AI RMF** | Gestão de sistemas de IA e de seus riscos | O AAG trata apenas identidade e acesso de agentes, não a governança de IA em geral |
| **OWASP Non-Human Identities Top 10** | Principais riscos de NHI | O AAG oferece o modelo de decisão para tratar esses riscos |

## 14.6 Referências
- NIST Cybersecurity Framework 2.0 — <https://www.nist.gov/cyberframework>
- NIST SP 800-53 Rev. 5 — <https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final>
- NIST SP 800-162 — <https://csrc.nist.gov/pubs/sp/800/162/upd2/final>
- NIST SP 800-207 — <https://csrc.nist.gov/pubs/sp/800/207/final>
- CISA Zero Trust Maturity Model — <https://www.cisa.gov/zero-trust-maturity-model>
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>
- ISO/IEC 27001 — <https://www.iso.org/standard/27001>
- ISO/IEC 42001 — <https://www.iso.org/standard/42001>
- COBIT (ISACA) — <https://www.isaca.org/resources/cobit>
- OWASP Non-Human Identities Top 10 — <https://owasp.org/www-project-non-human-identities-top-10/>

As normas ISO são documentos pagos; as referências apontam para as páginas oficiais de descrição.
