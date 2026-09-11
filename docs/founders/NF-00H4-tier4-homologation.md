# NF-00H4 — Tier 4 Experience & Admission Mechanics Homologation

Status: **TIER_4_HOMOLOGATED_READY_FOR_TIER_5_DECISION**. Data do registro humano: **2026-09-10**.

## Autoridade e continuidade

Fonte: instrução humana expressa NF-00H4 recebida por texto anexado nesta tarefa. As escolhas são humanas; o Codex registra e propaga consequências, sem presumir identidade civil do aprovador, parâmetros ou liberação de gates.

Preservadas as 14 escolhas dos [Tiers 1](NF-00H1-tier1-homologation.md), [2](NF-00H2-tier2-homologation.md) e [3](NF-00H3-tier3-homologation.md). Este marco acrescenta quatro: **18 homologadas e 3 PENDING**. O [pacote](NF-00R-decision-package.md) mantém Question, opções e análises históricas; Human Decision é o estado vigente.

## Quatro decisões humanas

| ID | Opção | Human Decision | Data |
|---|---|---|---|
| OD-20 | A | **APPROVED_WITH_FREE_ADMISSION_CLARIFICATION** | 2026-09-10 |
| OD-12 | B | **APPROVED_FOR_INITIAL_PHASE** | 2026-09-10 |
| OD-13 | B+ | **APPROVED_WITH_REFINEMENT** | 2026-09-10 |
| OD-14 | C | **APPROVED_FOR_INITIAL_PHASE** | 2026-09-10 |

### OD-20 — Option A

**HUMAN DECISION: APPROVED_WITH_FREE_ADMISSION_CLARIFICATION**, origem humana em **2026-09-10**.

HOLD finito de capacidade, sem Founder Number específico reservado. Coordena elegibilidade, aceite, confirmação, criação/vinculação de identidade, aceite de Termos quando aplicável, conclusão da admissão gratuita, concorrência e recuperação de falhas. HOLD reserva capacidade, não número. Founder Number somente no Admission Commit, com todos os requisitos obrigatórios satisfeitos e ordem da sequência efetiva de admissões formalmente concluídas.

**Justificativa registrada:** Coordenar as posições finitas e a conclusão formal sem prometer ordinal nem vincular a reserva ao pagamento de um título gratuito.

**Esclarecimentos e ressalvas:** Prazo exato do HOLD: TBD. Não mostrar número provisório, permitir escolha, vender ou reservar número específico, nem atribuir número pela mera aprovação de candidatura. HOLD expirado libera capacidade, não consome número, não cria Founder Identity e não gera RETIRED. Recuperações idempotentes e auditáveis. Sem implementação ou cobrança de membership.

### OD-12 — Option B

**HUMAN DECISION: APPROVED_FOR_INITIAL_PHASE**, origem humana em **2026-09-10**.

Adotar inicialmente feedback estruturado individual; comunidade coletiva própria não é requisito de lançamento. Priorizar qualidade, classificação, rastreabilidade, relação Founder ↔ NEXACT e retorno de status, para bugs, workflows, melhorias, Feature Requests, UX/UI, compatibilidade, performance e documentação.

**Justificativa registrada:** Concentrar a experiência inicial na qualidade do relacionamento e feedback, sem exigir operação coletiva antes de existir capacidade.

**Esclarecimentos e ressalvas:** Founder Community — FUTURE CANDIDATE. Evolução somente após avaliar capacidade operacional, moderação, privacidade, volume suficiente de Founders e aprendizado com feedback individual. Possíveis grupos, sessões de produto, discussões, fóruns, canais temáticos e eventos online mantêm foco em produto, desenvolvimento, workflows, feedback e evolução NEXACT; não rede social genérica. Nenhuma comunidade, ferramenta ou SLA criado.

### OD-13 — Option B+

**HUMAN DECISION: APPROVED_WITH_REFINEMENT**, origem humana em **2026-09-10**.

Cada Founder terá Founder Badge e Digital Founder Certificate verificável associado à identidade histórica. Badge conceitual: NEXACT FOUNDER · XXX/100, para superfícies compatíveis e autorizadas. Certificado mínimo: NEXACT, NEXACT Founders, Founding 100, nome, Founder Number, Founder Since, identificador verificável, data de emissão e mecanismo de verificação.

**Justificativa registrada:** Materializar reconhecimento individual por badge e certificado verificável sem confundir prova histórica, status operacional e exposição pública.

**Esclarecimentos e ressalvas:** Solução humana mais material que a recomendação anterior A do Codex. Não produzir layout final, certificado ou badge neste marco. Estudar posteriormente verification ID, signed identifier, QR Code, página/status de verificação e mínimo de dados públicos. Autenticidade não exige perfil público completo; Legal Gate aplicável. Após encerramento, preservar fato histórico e titular original, distinguindo certificado histórico de membership/entitlements ativos; número não é reatribuído.

### OD-14 — Option C

**HUMAN DECISION: APPROVED_FOR_INITIAL_PHASE**, origem humana em **2026-09-10**.

Não implementar perfil ou diretório público de Founders na primeira fase. Founder Identity permanece registrada internamente. Badge e certificado não autorizam automaticamente exposição pública pela NEXACT.

**Justificativa registrada:** Preservar reconhecimento sem exposição pública automática, preparando evolução voluntária quando houver condições.

**Esclarecimentos e ressalvas:** Public Founder Profile — OPT-IN CANDIDATE. Perfil/diretório futuro pode estudar nome, número, Founder Since, organização opcional, área profissional, contribuições e outros campos voluntários, sempre com consentimento apropriado, prévia, controle de campos, retirada conforme regras aplicáveis e minimização. Nenhum perfil publicado; verificação de certificado não equivale a perfil público.

## Admission Mechanics — HOLD e Admission Commit

**HOLD reserva capacidade, não número.** O fluxo é de admissão gratuita; não se modela primariamente como checkout ou reserva para pagamento de membership.

| Momento | Capacidade | Founder Number / Identity |
|---|---|---|
| Candidatura ou convite, sem admissão concluída | Não garante posição; eventual HOLD segue requisitos do processo futuro | Não cria número nem Founder Identity |
| HOLD válido | Retém temporariamente uma unidade ainda disponível | Nenhum ordinal específico prometido, exibido ou selecionado |
| HOLD expirado antes do commit | Libera capacidade | Não consome número, não cria Founder Identity e não gera RETIRED |
| Admission Commit com todos os requisitos satisfeitos | Consome historicamente a posição e encerra a reserva correspondente | Atribui número conforme sequência efetiva de admissões formalmente concluídas |
| Falha e recuperação | Reconciliar reserva/resultado de forma idempotente e auditável | Não duplicar identidade/número nem repetir atribuição já concluída |
| Encerramento definitivo posterior | Não devolve posição historicamente consumida | CLOSED + RETIRED permanece terminal, sem reatribuição |

Capacidade livre = 100 posições históricas − posições já atribuídas (incluindo RETIRED) − HOLDs válidos. O cálculo distingue capacidade temporariamente retida de posição historicamente consumida. Não é um contador implementado.

**Prazo exato do HOLD: TBD.** Um marco futuro determinará duração finita adequada à experiência, falhas técnicas e capacidade operacional; nenhum prazo ou renovação numérica foi inventado.

No Admission Commit, deverão estar satisfeitos requisitos obrigatórios de elegibilidade, aceite, confirmação, criação/vinculação de identidade e Termos quando aplicável. Criar/vincular uma conta antes desse momento não significa criar Founder Identity ou atribuir número. A ordem é a de admissões formalmente concluídas, não a de formulário, convite, compra, candidatura aprovada ou preferência por ordinal.

O vocabulário HELD do Tier 1 agora fica explicitamente associado à reserva de capacidade, sem ordinal. Não há número provisório em HELD. A separação conceitual de AdmissionHold e FounderNumber descrita no NF-00 é compatível com essa escolha; nenhum schema ou serviço foi implementado.

Proibidos pela decisão: escolher, vender, prometer ou reservar número específico durante candidatura/HOLD; atribuir número pela aprovação da candidatura; usar recuperação para gerar uma segunda atribuição. Pagamentos de produto continuam relações comerciais separadas.

## Founder Community — FUTURE CANDIDATE

A fase inicial terá feedback estruturado individual, com classificação e histórico, retorno de status e relação Founder ↔ NEXACT. Categorias: Bug, Workflow, Improvement, Feature Request, UX/UI, Compatibility, Performance e Documentation. Não se escolheu ferramenta, SLA, prazo de resposta ou comunidade.

A evolução coletiva poderá ser avaliada depois de existir capacidade operacional, moderação, privacidade adequada, volume suficiente de Founders e aprendizado do canal individual. Grupos moderados, sessões de produto, discussões de workflows, fóruns, canais temáticos, eventos online e outros formatos são candidatos, não entregas aprovadas agora.

Foco permanente: **produto + desenvolvimento + workflows + feedback + evolução NEXACT**. Não construir rede social genérica. Ausência de comunidade própria não bloqueia por si só lançamento futuro; os demais gates e prontidão permanecem necessários.

## Founder Recognition — badge e certificado

A escolha humana B+ exige conceito mais material que a recomendação histórica de identidade textual/badge simples: **Founder Badge + Digital Founder Certificate verificável para cada Founder**. Nenhum artefato final foi emitido.

### Founder Badge

Identidade conceitual: **NEXACT FOUNDER · XXX/100**. Exemplo apenas ilustrativo: **NEXACT FOUNDER · 027/100**; não representa número distribuído.

Superfícies futuras compatíveis e autorizadas: conta, dashboard, Feedback Center, comunicações, produtos, certificados e outras superfícies aprovadas. Não implica implementação ou presença imediata em todos os produtos.

### Digital Founder Certificate

Conteúdo conceitual mínimo:

- NEXACT.
- NEXACT Founders.
- Founding 100.
- Nome do Founder.
- Founder Number.
- Founder Since.
- Identificador verificável.
- Data de emissão.
- Mecanismo de verificação.

Founder Since é o ingresso histórico, distinto de data de emissão do certificado ou criação/migração da conta. O documento associa-se à PF original; organização opcional ou pagador não muda o titular.

### Verificação, privacidade e encerramento

A arquitetura futura deverá permitir verificar autenticidade com minimização. Verification ID, signed identifier, QR Code, página de verificação, status do certificado e mínimo de dados públicos são alternativas para estudo técnico posterior, não mecanismos escolhidos neste marco.

**Certificado verificável ≠ perfil público.** Não será criado diretório pesquisável ou perfil completo por inferência. Nome no certificado entregue ao membro não autoriza publicação pela NEXACT; visibilidade do verificador e dados eventualmente públicos dependem do Legal Gate e do desenho futuro.

A emissão registra fato histórico. Após encerramento definitivo, o número continua associado historicamente à mesma pessoa e fica RETIRED conforme Tier 1; não se reaproveita nem se redefine a autoria. A verificação, quando necessário, deverá distinguir autenticidade/reconhecimento histórico de status operacional atual. Certificado não comprova membership comercial ativo, licença, desconto vigente ou percentual definitivo.

Preservação histórica não cria autorização para retenção pessoal eterna. Exclusão/desvinculação e marcador mínimo permanecem sujeitos a OD-18, sem reciclagem do número. Nenhum status técnico de certificado, revogação, chave ou endpoint foi definido.

## Public Founder Profile — OPT-IN CANDIDATE

Na primeira fase, **sem perfil ou diretório público de Founders**. Identidade permanece interna; badge e certificado não constituem autorização automática de exposição.

Evolução futura poderá estudar perfil, diretório Founding 100, nome, número, Founder Since, empresa/organização opcional, área profissional, contribuições reconhecidas e outros campos voluntários. Qualquer publicação será OPT-IN, com consentimento apropriado, prévia, controle de campos, possibilidade de retirada conforme regras aplicáveis e minimização.

A ausência de perfil público não retira identidade nem condição econômica. Não se implementou perfil, verificador público, comunidade, badge ou certificado.

## Princípio consolidado do Tier 4

> A admissão reserva temporariamente capacidade, nunca um número específico. O Founder Number nasce somente na conclusão formal da admissão. A experiência inicial prioriza relacionamento e feedback estruturado individual. Cada Founder terá identidade materializada por badge e certificado digital verificável, enquanto exposição pública permanece desativada por padrão e poderá evoluir futuramente por opt-in.

## Alternativas históricas e efeitos

| Origem | Estado após decisão humana |
|---|---|
| OD-20 B — sem reserva | Não adotada; reserva de capacidade foi escolhida |
| OD-20 C — ordinal específico em HOLD | Não adotada e incompatível com a mecânica vigente de reserva sem número |
| OD-12 A/C — piloto coletivo/comunidade própria | Não adotadas para fase inicial; evolução coletiva continua FUTURE CANDIDATE sob requisitos |
| OD-13 A — recomendação anterior do Codex | Não adotada como solução suficiente: prevalece B+, badge e certificado verificável |
| OD-13 B original | Refinada para incluir badge e certificado associado à identidade, sem exposição automática |
| OD-13 C — somente solicitação como alternativa de escopo | Não adotada como substituta do direito de cada Founder ao reconhecimento previsto; forma de entrega ainda não implementada |
| OD-14 A/B — perfil/diretório inicial | Não adotadas na primeira fase; possibilidades futuras apenas opt-in |

Nenhuma análise foi apagada ou promovida a escolha humana por inferência.

## Estado acumulado

| Estado | IDs | Quantidade |
|---|---|---|
| APPROVED | OD-01 (C), OD-02 (A), OD-03 (A), OD-04 (A), OD-06 (A), OD-08 (A), OD-09 (A), OD-11 (A), OD-19 (A), OD-21 (A) | 10 |
| APPROVED_WITH_REFINEMENT | OD-05 (B+), OD-13 (B+) | 2 |
| APPROVED_WITH_EARLY_ACCESS_CLARIFICATION | OD-07 (A) | 1 |
| APPROVED_OPTION_A_WITH_REFINEMENT | OD-10 (A+) | 1 |
| APPROVED_CONCEPTUALLY_WITH_LEGAL_GATE | OD-18 (A) | 1 |
| APPROVED_WITH_FREE_ADMISSION_CLARIFICATION | OD-20 (A) | 1 |
| APPROVED_FOR_INITIAL_PHASE | OD-12 (B), OD-14 (C) | 2 |
| PENDING | OD-15, OD-16, OD-17 | 3 |

**18 homologadas**, incluindo direção conceitual OD-18; isso não conclui a validação jurídica.

## Propagação ao Tier 5

| OD | Human Decision | Consequência |
|---|---|---|
| OD-15 | **PENDING** | A/B/C permanecem opções editoriais. Nome/apresentação deve distinguir programa NEXACT Founders, geração Founding 100 e identidade pessoal. Badge/certificado materializam reconhecimento, sem título vendido, licença universal ou perfil público obrigatório. Exatamente 100 posições históricas possíveis não significa promessa de preenchimento, números provisórios ou disponibilidade fabricada. A nomenclatura final continua PENDING. |
| OD-16 | **PENDING** | A/B/C permanecem slogans candidatos. Mensagem deve destacar participação, feedback individual e reconhecimento, sem prometer comunidade coletiva no lançamento, acesso incondicional, número durante HOLD ou percentual final. Até 35% continua MODELING INPUT, não chamada comercial autorizada. Nenhuma frase foi homologada. |
| OD-17 | **PENDING** | A/B/C continuam estratégias pendentes. Piloto pode operar com feedback individual, sem comunidade coletiva nem diretório público como requisitos. Deve respeitar admissão gratuita, HOLD de capacidade, número somente no Admission Commit, badge/certificado previstos e verificação mínima sem exposição automática. Prazo de HOLD, oferta, percentual final, catálogo, controles e gates ainda faltam. Interest List → Controlled Pilot → Public Applications pode ser avaliado como refinamento possível, não nova OD nem autorização de coleta/lançamento. |

Os 21 IDs e as 63 precedências diretas permanecem; altera-se o estado das predecessoras, sem nova OD. OD-17 deve considerar que comunidade coletiva e perfil público inicial não são entregas necessárias; badge/certificado e controles de admissão são requisitos aprovados que ainda precisam de preparação real no marco apropriado.

## Gates, primeiro baseline e parada

**LEGAL GATE — PENDING FINAL VALIDATION. MARGIN GATE — PENDING.** Mantidos os requisitos anteriores aos atos aplicáveis. Até 35% continua somente MODELING INPUT; percentual final, preços, catálogo nominal e parâmetros operacionais não definidos.

O [Tier 5 Decision Brief](NF-00H4-tier5-decision-brief.md) avalia FIRST HOMOLOGATED BASELINE COMMIT após homologação final das três ODs, validação e autorização humana. Nenhum commit criado neste marco.

**Next Human Action: Review Tier 5 — Positioning & Launch Strategy.**

Parada no NF-00H4: não homologar Tier 5, não iniciar NF-01, não emitir certificado final, implementar badge/comunidade/perfil, definir prazo do HOLD, criar commit ou lançar Founding 100. [Relatório NF-00H4](NF-00H4-execution-report.md).
