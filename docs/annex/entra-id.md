# Anexo A — Implementação de referência: Microsoft Entra ID

!!! info "Natureza deste anexo"
    Conteúdo **informativo**, não normativo. Mostra como os conceitos do AAG podem ser apoiados por recursos do Microsoft Entra ID e onde a plataforma não alcança sozinha. Não constitui recomendação de fabricante. Os nomes, a disponibilidade e o licenciamento dos recursos mudam com o tempo e **devem ser confirmados na documentação oficial da Microsoft**. Vários dos recursos citados exigem licenciamento de Entra ID P2 ou Microsoft Entra ID Governance.

## A.1 Mapeamento de conceitos

| Conceito do AAG | Recursos do Entra que apoiam | Lacuna |
|---|---|---|
| **Access Relationship** | Atribuições de papéis de diretório e de Azure RBAC, associação a grupos, app roles, permissões de API de service principals | Não há um objeto único que represente a relação com finalidade e owner |
| **Accountable Owner** | Owners de grupos, de aplicações e de service principals; sponsors de usuários externos | Owner da relação não é modelado por atribuição |
| **Purpose** | Justificativa na solicitação de access packages e na ativação do PIM | Não há atributo persistente de finalidade por relação; pode ser complementado com atributos personalizados ou repositório externo |
| **Class Decision** | Políticas de access packages (Entitlement Management), incluindo políticas de atribuição automática; grupos dinâmicos | A política não registra explicitamente nível de risco e autoridade no formato do Decision Record |
| **Individual Decision** | Aprovação em solicitações de access packages; atribuições no PIM | — |
| **Validity** | Expiração de atribuições de access packages; datas de término no PIM; recorrência de access reviews | A validade da decisão confunde-se com a expiração da atribuição |
| **Convert to JIT (D3)** | Privileged Identity Management para papéis do Entra, recursos do Azure e grupos (atribuições elegíveis) | — |
| **Invalidation Triggers** | Lifecycle Workflows (admissão, mudança, desligamento); risco de usuário e de workload identity no ID Protection; access reviews com recomendação por inatividade | Não há reabertura nativa de "decisão"; o gatilho precisa ser ligado ao processo de reavaliação |
| **SoD** | Verificação de access packages e grupos incompatíveis no Entitlement Management | Conflitos entre sistemas fora do escopo do Entra |
| **Compensating Controls** | Conditional Access, aprovação e notificação no PIM, logs de auditoria enviados para Log Analytics ou SIEM | Teste de desenho e de efetividade não são nativos |
| **Decision Record** | Histórico de access reviews com justificativa, histórico de solicitações, logs de auditoria do PIM | Não há registro unificado de decisão; recomenda-se repositório de GRC ou equivalente |
| **NHI** | Workload identities, owners de aplicações, revisão de service principals em papéis privilegiados | Cobertura depende de licenciamento e do tipo de identidade |
| **Agentes de IA** | A Microsoft anunciou recursos específicos de identidade para agentes (Microsoft Entra Agent ID) | Avaliar disponibilidade e maturidade antes de adotar como base |

## A.2 Exemplo: Global Administrator permanente
**Relação:** usuário com o papel Global Administrator atribuído de forma permanente.

| Etapa | Aplicação |
|---|---|
| **CONTEXTUALIZE** | Inventário dos papéis de diretório; owner = gestor do usuário; finalidade declarada: administração do tenant. |
| **ASSESS** | Fator dominante: capacidade de conceder acessos e alterar controles → **RT4**. Modificador R4 (permanente). Inherent **RT4**. |
| **DECIDE** | **D3 Convert to Just-in-Time**. Autoridade: Segurança + executivo responsável. Gatilhos: TR1, TR6, TR8. |
| **Enforcement no Entra** | Atribuição convertida para **elegível** no PIM, com ativação mediante MFA, aprovação e duração máxima definida pela organização; Conditional Access para a ativação. |
| **ASSURE** | Logs de auditoria do PIM; access review periódica das atribuições elegíveis; alerta para atribuições permanentes criadas fora do processo. |

## A.3 O que o Entra não substitui
O Entra executa e registra grande parte das decisões do AAG. Os elementos abaixo continuam dependendo do processo de governança:

- A **definição de acesso apropriado** e os critérios de classificação de risco.
- O **Decision Record** unificado, com nível de risco, justificativa e autoridade.
- A **governança de relações fora do Entra** (aplicações com autorização própria, outras nuvens, sistemas legados).
- O **teste de controles compensatórios**.
