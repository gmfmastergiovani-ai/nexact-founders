# NF-00R — Decision Dependency Map

Status atual: **21/21 HOMOLOGATED — 0 OPEN DECISIONS PENDING**. NF-00H5, registro humano em **2026-09-10**. Todos os retratos NF-00H1–H4 são históricos. [Especificação vigente](NF-00-consolidated-specification.md) e [Decision Register](NF-00-decision-register.md). Homologação não libera Legal Gate ou Margin Gate.

Fontes: [Decision Package](NF-00R-decision-package.md), mesmos 21 IDs do [NF-00](NF-00-open-decisions.md), e [homologação humana NF-00H1](NF-00H1-tier1-homologation.md). O mapa registra escolhas humanas recebidas, sem criar escolhas adicionais. A [homologação Tier 2](NF-00H2-tier2-homologation.md) registra as duas novas escolhas humanas. A [homologação Tier 3](NF-00H3-tier3-homologation.md) registra as cinco escolhas econômicas humanas atuais. A [homologação Tier 4](NF-00H4-tier4-homologation.md) registra as quatro escolhas de experiência e admissão. A [homologação Tier 5](NF-00H5-tier5-homologation.md) completa as 21 escolhas.

## Convenção

**OD-XX → OD-YY** significa que a escolha de XX influencia e deve anteceder a homologação de direção de YY. As Dependencies das fichas são exatamente as entradas diretas deste mapa. Ligações transitivas não precisam ser repetidas. A tabela de acoplamentos abaixo identifica retornos de revisão, distintos destas precedências.

O mapa de precedências é acíclico; não presume que todos os parâmetros financeiros já possam ser aprovados. Catálogo nominal, preço, prazo, limites e Termos finais precisam de evidência futura. Para impedir circularidade artificial, OD-18 tem revisão inicial de princípios e fechamento jurídico após condições comerciais: são duas etapas da mesma OD, sem novo ID.

## Recommended Decision Order

**Tiers 1–5 homologados.** A sequência abaixo registra a ordem histórica das 21 decisões; nenhuma OD permanece pendente. A preparação do próximo marco está no [NF-01 Entry Brief](NF-01-entry-brief.md), sem execução autorizada.

OD-08 → OD-11 → OD-09 → OD-18 → OD-10 → OD-19 → OD-01 → OD-07 → OD-06 → OD-02 → OD-03 → OD-04 → OD-05 → OD-21 → OD-20 → OD-12 → OD-13 → OD-14 → OD-15 → OD-16 → OD-17

### Tier 1 — Structural & Operating Prerequisites

**HOMOLOGATED — NF-00H1**, com as ressalvas de OD-18 e OD-10. Não tratar estas sete ODs como PENDING.

OD-08 → OD-11 → OD-09 → OD-18 → OD-10 → OD-19 → OD-01.

Titularidade e permanência histórica primeiro; depois privacidade, saída, responsáveis e elegibilidade. OD-18 nesta etapa aprova desenho de dados e requisitos, não minuta final dos Termos.

### Tier 2 — Product Boundaries

**HOMOLOGATED — NF-00H2**, decisão humana em 2026-09-10: OD-07 A APPROVED_WITH_EARLY_ACCESS_CLARIFICATION → OD-06 A APPROVED.

Processo por inclusão específica e piloto com catálogo restrito/evidências homologados. Commercial Eligibility é separada de Early Access Opportunity. Nenhum catálogo nominal foi definido; custos e prontidão concreta ainda dependem de evidência.

### Tier 3 — Economics Direction

**HOMOLOGATED — NF-00H3:** OD-02 A → OD-03 A → OD-04 A → OD-05 B+ → OD-21 A.

Membership gratuito, desconto percentual sobre tabela vigente, proteção da condição percentual de longa duração sem price lock nominal e NON-CUMULATIVE por padrão. Até 35% é MODELING INPUT, não FINAL COMMERCIAL OFFER. Preço, percentual definitivo, catálogo nominal e limites continuam para modelagem futura autorizada; NF-01 não iniciado.

### Tier 4 — Experience & Admission Mechanics

**HOMOLOGATED — NF-00H4:** OD-20 A → OD-12 B → OD-13 B+ → OD-14 C.

HOLD de capacidade, sem ordinal até Admission Commit; duração TBD. Feedback individual estruturado inicialmente. Badge e certificado digital verificável para cada Founder. Sem perfil público inicial; comunidade e perfil opt-in são candidatos futuros.

### Tier 5 — Positioning & Launch Strategy

**HOMOLOGATED — NF-00H5:** OD-15 A+ → OD-16 C+ → OD-17 B+.

Assinatura oficial com composição compacta subordinada; hierarquia de mensagens; Interest List → Controlled Pilot → Public Applications. Datas, tamanho e gates continuam pendentes; estratégia não autoriza lançamento.

## Decision Dependency Map — predecessoras diretas

Cada linha expõe todas as arestas que chegam à decisão de destino; “—” indica somente dependência do baseline. Total: 63 arestas diretas entre 21 ODs.

| Destino | Arestas de influência / precedência |
|---|---|
| OD-01 | OD-08 → OD-01; OD-18 → OD-01; OD-19 → OD-01 |
| OD-02 | OD-01 → OD-02; OD-06 → OD-02; OD-10 → OD-02 |
| OD-03 | OD-02 → OD-03; OD-06 → OD-03; OD-07 → OD-03 |
| OD-04 | OD-03 → OD-04; OD-06 → OD-04 |
| OD-05 | OD-04 → OD-05; OD-07 → OD-05 |
| OD-06 | OD-07 → OD-06; OD-19 → OD-06 |
| OD-07 | OD-08 → OD-07 |
| OD-08 | — |
| OD-09 | OD-08 → OD-09; OD-11 → OD-09 |
| OD-10 | OD-09 → OD-10; OD-11 → OD-10; OD-18 → OD-10 |
| OD-11 | — |
| OD-12 | OD-18 → OD-12; OD-19 → OD-12 |
| OD-13 | OD-08 → OD-13; OD-11 → OD-13; OD-18 → OD-13 |
| OD-14 | OD-13 → OD-14; OD-18 → OD-14 |
| OD-15 | — |
| OD-16 | OD-15 → OD-16 |
| OD-17 | OD-01 → OD-17; OD-02 → OD-17; OD-03 → OD-17; OD-04 → OD-17; OD-05 → OD-17; OD-06 → OD-17; OD-07 → OD-17; OD-08 → OD-17; OD-09 → OD-17; OD-10 → OD-17; OD-11 → OD-17; OD-12 → OD-17; OD-13 → OD-17; OD-14 → OD-17; OD-15 → OD-17; OD-16 → OD-17; OD-18 → OD-17; OD-19 → OD-17; OD-20 → OD-17; OD-21 → OD-17 |
| OD-18 | OD-08 → OD-18; OD-09 → OD-18; OD-11 → OD-18 |
| OD-19 | — |
| OD-20 | OD-01 → OD-20; OD-02 → OD-20; OD-10 → OD-20; OD-11 → OD-20; OD-18 → OD-20; OD-19 → OD-20 |
| OD-21 | OD-03 → OD-21; OD-04 → OD-21; OD-05 → OD-21; OD-06 → OD-21; OD-08 → OD-21 |

## Por que essas dependências existem

| Relação | Efeito |
|---|---|
| OD-08 / OD-11 → OD-09 | Titular e permanência do número delimitam transferência ou continuidade de representação |
| OD-08 / OD-09 / OD-11 → OD-18 | Dados, provas e retenção dependem de quem é o membro e de como a história é preservada |
| OD-09 / OD-11 / OD-18 → OD-10 | Saída e sucessão devem ser compatíveis com titularidade, aposentadoria e tratamento de dados |
| OD-08 / OD-18 / OD-19 → OD-01 | Elegibilidade depende de sujeito, coleta permitida e capacidade de triagem |
| OD-08 → OD-07 → OD-06 | Escopo de titular e regra de produtos futuros orientam fronteiras do catálogo inicial |
| OD-19 → OD-06 | Um produto não deve entrar sem capacidade de suporte demonstrada |
| OD-01 / OD-06 / OD-10 → OD-02 | Natureza da adesão deve considerar elegibilidade, valor de catálogo e saída |
| OD-02 / OD-06 / OD-07 → OD-03 | Modelo de benefício depende de receita/ingresso e fronteiras de catálogo |
| OD-03 / OD-06 → OD-04 → OD-05 | Família econômica e catálogo orientam preço; proteção exige conhecer a expressão do preço |
| OD-07 → OD-05 | Proteção não deve implicar extensão automática a novos produtos |
| OD-03 / OD-04 / OD-05 / OD-06 / OD-08 → OD-21 | Uso/acumulação precisa considerar mecanismo, preço, prazo, produto e beneficiário |
| OD-01 / OD-02 / OD-10 / OD-11 / OD-18 / OD-19 → OD-20 | HOLD e recuperação dependem de admissão, pagamento aplicável, saída, capacidade e operação |
| OD-18 / OD-19 → OD-12 | Comunidade requer privacidade e responsável |
| OD-08 / OD-11 / OD-18 → OD-13 → OD-14 | Reconhecimento depende de identidade/dados; perfil público deve ser compatível com superfícies |
| OD-18 → OD-14 | Consentimento e remoção precedem qualquer publicação |
| OD-15 → OD-16 | Slogan precisa compor com a assinatura editorial |
| Todas as demais ODs → OD-17 | Estratégia de lançamento deve refletir o pacote completo; liberação real exige marcos posteriores |

## Decisões acopladas — revisar conjuntamente

Estas relações são influências de retorno, não novas arestas obrigatórias da sequência acima. Não se pode homologar um preço isolado e ignorar o restante do bloco.

| Bloco | Influência de retorno | Como resolver sem retrabalho |
|---|---|---|
| Economics / Product | OD-21 → OD-03 e OD-06; OD-05 → OD-04; OD-04 → OD-02 | Custos/limites podem invalidar benefício, catálogo ou ingresso; revisar OD-02/03/04/05/06/07/21 como conjunto antes da oferta |
| Identity / Lifecycle | OD-10 → OD-09 e OD-11 | Se escolher reativação OD-10 C, revisar semântica de encerramento/aposentadoria; nunca reciclar para outro titular |
| Privacy / Terms | OD-02/05/10/14/20/21 → OD-18 | Após desenho inicial, revisar Termos/retenção com condições e superfícies concretas antes de coleta/oferta/publicação aplicável |
| Operations / Community | OD-12 e OD-20 → OD-19 | Capacidade insuficiente exige reduzir experiência, ajustar operação ou submeter nova alternativa à homologação |
| Product / Operations | OD-06 → OD-19 | Catálogo pode exigir mais suporte; não manter inclusão sem capacidade |
| Positioning / Launch | OD-17 → OD-15 e OD-16 | Ajustar comunicação à fase real, sem reescrever identidade ou promessa aprovada |

Se uma alteração afetar um predecessor já homologado, reabrir explicitamente sua revisão com versão e justificativa. Não fazer ajuste silencioso nos documentos NF-00 nem interpretar retorno de revisão como aprovação.

## Estado após homologação humana NF-00H1 — registro histórico

Esta seção preserva o retrato do NF-00H1: sete escolhas e 14 pendências naquele marco. As referências a OD-07/06 PENDING e à próxima revisão de Tier 2 abaixo são históricas, superadas pelo estado NF-00H2 apresentado em seguida. As sete escolhas do Tier 1 permanecem vigentes.

Data humana: **2026-09-10**. Decisão registrada não é inferência do Codex.

| OD | Opção humana | Estado |
|---|---|---|
| OD-08 | A | **APPROVED** |
| OD-11 | A | **APPROVED** |
| OD-09 | A | **APPROVED** |
| OD-18 | A | **APPROVED_CONCEPTUALLY_WITH_LEGAL_GATE** |
| OD-10 | A+ | **APPROVED_OPTION_A_WITH_REFINEMENT** |
| OD-19 | A | **APPROVED** |
| OD-01 | C | **APPROVED** |

**LEGAL GATE — PENDING FINAL VALIDATION**. A OD-18 atende a precedência conceitual para revisão documental, mas não libera coleta, oferta, publicação ou lançamento aplicável. A OD-10 está homologada com refinamento; recurso, evidências e prazos ainda dependem do gate. Responsáveis e critérios operacionais pendentes não reabrem OD-19 ou OD-01.

### Propagação às 14 ODs PENDING

| Destino | Consequência atual, sem homologação |
|---|---|
| OD-02 — **PENDING** | A/B/C continuam alternativas de natureza da adesão. Qualquer cobrança, gratuidade ou compra vinculada terá como Founder uma PF; pagador pode ser separado. É incompatível interpretar compra/cancelamento de produto como transferência ou apagamento automático da identidade. Nenhuma opção foi escolhida. |
| OD-03 — **PENDING** | A/B/C continuam válidas para estudo econômico. Benefício não transfere identidade e deve distinguir membro PF de escopo comercial eventualmente organizacional. Suspensão/encerramento afeta apenas direitos pertinentes; não aprova benefício, crédito ou valor. |
| OD-04 — **PENDING** | A/B/C permanecem válidas como expressão de preço. A condição comercial não cria titularidade de Founder para empresa pagadora nem número transferível. Valores, base e percentual seguem em aberto. |
| OD-05 — **PENDING** | A/B/C permanecem alternativas de duração, sujeitas à sustentabilidade e Legal Gate. Duração/proteção não define duração da identidade; cancelamento não aposenta automaticamente o número. C continua dependente de demonstração econômica, não foi aprovada. |
| OD-06 — **PENDING** | A/B/C continuam válidas: catálogo restrito, pacote ou catálogos por perfil. Elegibilidade comercial precisa separar PF Founder, organização/pagador e licenças. C não autoriza quotas de admissão por profissão. Prontidão de produtos e OD-07 continuam pendentes; equipe enxuta não comprova capacidade de suporte. |
| OD-07 — **PENDING** | A/B/C continuam válidas: adesão por produto, política por categoria delimitada ou somente convites a testes. Benefícios futuros destinam-se a membro PF e/ou escopo comercial separado aprovado, sem transformar organização em Founder. Nenhum direito universal ou transferência pode resultar da opção escolhida. |
| OD-12 — **PENDING** | A/B/C mantidas para revisão. Equipe enxuta aprovada não implica piloto autorizado, moderador designado ou SLA. C fica condicionada à capacidade compatível com OD-19; uma estrutura superdimensionada seria incompatível. Coleta/exposição depende do Legal Gate. |
| OD-13 — **PENDING** | A/B/C permanecem formatos de reconhecimento da PF original, número e ingresso histórico. Certificado/badge em nome de PJ como Founder é incompatível com OD-08; documentos comerciais da empresa são distintos. Nenhuma emissão autorizada; exposição depende do Legal Gate/opt-in. |
| OD-14 — **PENDING** | A/B/C continuam opções de superfície/fase; opt-in e separação de dados já são obrigatórios. A/B não podem ser implementadas antes da validação jurídica aplicável. Nenhum perfil público ou diretório foi aprovado. |
| OD-15 — **PENDING** | A/B/C continuam alternativas editoriais. A apresentação não pode sugerir Founder corporativo, número negociável ou identidade dependente de assinatura. Os dois nomes estruturais permanecem preservados. |
| OD-16 — **PENDING** | A/B/C continuam frases candidatas. Mensagem deve refletir pessoas participantes; não pode prometer licenças universais, quotas profissionais ou transferência. Nenhum slogan foi homologado. |
| OD-17 — **PENDING** | A/B/C permanecem estratégias, sem autorização ou data. Piloto por convite respeita a mesma régua da candidatura. C, embora pré-admissão, também depende do Legal Gate antes da coleta. Homologação Tier 1 não libera campanha ou lançamento. |
| OD-20 — **PENDING** | OD-01/10/11/19 homologadas; OD-18 somente conceitual, Legal Gate pendente; OD-02 ainda PENDING. AVAILABLE/HELD/ASSIGNED/RETIRED é o vocabulário conceitual humano vigente. A (capacidade sem ordinal) e C (ordinal provisório) seguem alternativas de mecânica, sem aprovação. B (sem reserva) fica NÃO ADERENTE ao fluxo mínimo com HELD para adoção direta; preservada como histórico, exigiria revisão humana explícita do refinamento OD-10. Expiração antes da atribuição não consome número; atribuição impede reuso/transferência. Não foram definidos duração, ordem, provedor ou alocação. |
| OD-21 — **PENDING** | A/B/C seguem em aberto; C depende de créditos em OD-03. Titular histórico é PF, organização/assentos são escopos comerciais separados e não geram novos Founders. Consumo, créditos ou licenças não transferem número. Quantidades, acumulação, validade e preços não foram decididos. |

### Dependências resolvidas conceitualmente e limites

| Caminho | Estado / consequência |
|---|---|
| OD-08 → OD-07, OD-13, OD-21 | PF é titular; organizações/licenças permanecem relações separadas |
| OD-08 + OD-11 → OD-09 | Escolhas humanas registradas; não transferência e não reuso vigentes |
| OD-08 + OD-09 + OD-11 → OD-18 | Desenho conceitual aprovado, validação jurídica final pendente |
| OD-09 + OD-11 + OD-18 → OD-10 | A+ com SUSPENDED reversível e CLOSED/RETIRED terminal; gate de detalhamento permanece |
| OD-08 + OD-18 + OD-19 → OD-01 | Modelo híbrido aprovado; não autoriza coleta ou atribuição |
| OD-01 + OD-02 + OD-10 + OD-11 + OD-18 + OD-19 → OD-20 | OD-02 PENDING; OD-18 conceitual com gate; outras quatro registradas, incluindo OD-10 com refinamento; reserva ainda não homologada |
| OD-07 + OD-19 → OD-06 | Equipe enxuta definida; OD-07 PENDING e prontidão/capacidade por produto ainda não comprovadas |

Mantidas as **63 arestas diretas** e os mesmos 21 IDs; nenhuma recomendação foi promovida a decisão. O retorno histórico “se escolher reativação OD-10 C” abaixo está **superado/incompatível** com A+ humana. Não é escolha futura disponível sem nova revisão humana expressa. Da mesma forma, alternativa corporativa não pode transferir titularidade pessoal homologada.

HELD permanece no ciclo conceitual humano de Founder Number. OD-20 decide sua mecânica; a Option B histórica sem reserva não adere diretamente ao fluxo aprovado e foi marcada na ficha. A/C não foram homologadas. Ordem e prazo não foram inventados.

**Próxima decisão humana:** OD-07 → OD-06, conforme [Tier 2 Decision Brief](NF-00H1-tier2-decision-brief.md). Restante da sequência conserva sua ordem; nenhum passo de implementação está liberado.


## Estado após homologação humana NF-00H2 — registro histórico

Retrato preservado do NF-00H2: nove escolhas e 12 pendências naquele marco. Referências a revisão econômica futura, OD-02/03/04/05/21 PENDING e recomendação de Scenario B nesta seção foram superadas pelo NF-00H3 abaixo. A direção humana percentual e a proteção B+ prevalecem; as duas escolhas Tier 2 continuam vigentes.

| ID | Opção humana | Human Decision | Data |
|---|---|---|---|
| OD-07 | A | **APPROVED_WITH_EARLY_ACCESS_CLARIFICATION** | 2026-09-10 |
| OD-06 | A | **APPROVED** | 2026-09-10 |

Sete escolhas Tier 1 inalteradas + duas Tier 2 = **9 homologadas**; **12 PENDING**. A direção conceitual OD-18 não conclui o **LEGAL GATE — PENDING FINAL VALIDATION**.

### Propagação atual às 12 ODs PENDING

| Destino | Consequência após Tier 2 |
|---|---|
| OD-02 — **PENDING** | A/B/C continuam alternativas de ingresso, sem escolha econômica. Cobrança própria ou contratação vinculada não pode prometer catálogo universal nem se justificar por Early Access como licença/benefício automático. Gratuidade de ingresso também não concede produtos; o catálogo ainda não tem nomes aprovados. |
| OD-03 — **PENDING** | A/B/C continuam mecanismos em análise; desconto/condição, créditos e combinação limitam-se a inclusões comerciais expressas. Early Access Opportunity não é moeda de concessão nem benefício econômico automático. Nenhum benefício concreto foi definido. |
| OD-04 — **PENDING** | A/B/C continuam formas de preço, apenas em produtos/planos/modalidades expressamente elegíveis. Preço Founder não é price lock nem se estende a módulos futuros por associação de marca. Valores, base e percentual permanecem PENDING. |
| OD-05 — **PENDING** | A/B/C mantidas para análise histórica com sustentabilidade; proteção deve identificar escopo comercial e não incorporar produtos futuros automaticamente. A vigência do benefício não é a duração da identidade, do teste ou de uma licença permanente. Nenhum prazo foi fixado; C continua desaconselhada sem evidência suficiente. |
| OD-12 — **PENDING** | Comunidade permanece PENDING. Participação coletiva ou em testes não gera crédito/desconto automático nem acesso incondicional; recusa de Early Access não encerra identidade/membership. Equipe enxuta e Legal Gate continuam aplicáveis. |
| OD-13 — **PENDING** | Certificado/badge permanece PENDING; reconhecimento da PF original não pode aparentar licença universal, catálogo incluso ou direito ao produto final. Nada foi emitido. |
| OD-14 — **PENDING** | Perfil público permanece PENDING e opt-in. Exibir Founder não autoriza divulgar participação em teste nem ampliar direitos comerciais. Publicação continua sujeita ao Legal Gate. |
| OD-15 — **PENDING** | Alternativas editoriais permanecem PENDING; NEXACT Founder/Founding 100 não pode comunicar direito automático ao ecossistema. Nenhum nome/apresentação final foi escolhido neste marco. |
| OD-16 — **PENDING** | Slogans permanecem PENDING; evitar mensagem que prometa acesso a qualquer lançamento ou benefício econômico por participar de Beta. Nenhuma frase foi homologada. |
| OD-17 — **PENDING** | Estratégia de lançamento permanece PENDING. Catálogo restrito é critério aprovado, não autorização de piloto público/convites reais. Nenhum produto, oferta, data, capacidade ou validação jurídica foi confirmado; launch depende dos gates aplicáveis. |
| OD-20 — **PENDING** | Mecânica de HOLD permanece PENDING, inclusive dependência de OD-02. Convite de Early Access não atribui número, não reserva vaga e não confirma condição financeira de adesão. HELD, terminalidade e não reuso do Tier 1 permanecem sem implementação. |
| OD-21 — **PENDING** | A/B/C continuam limites de uso/acumulação em análise, C somente se créditos forem escolhidos. Cada crédito, assento e unidade de uso precisa de escopo comercial explícito, sem incluir futuros módulos ou tornar organização Founder. Prioridade de teste não produz saldo nem desconto automático. |

### Precedências atendidas e revisões conjuntas

| Relação | Situação atual |
|---|---|
| OD-08 → OD-07 → OD-06 | Titular PF, decisão comercial específica e catálogo inicial controlado homologados; evidência e oferta nominal não aprovadas |
| OD-06 → OD-02, OD-03, OD-04, OD-21 | Fronteira de catálogo atendida como direção; nenhuma entrada em catálogo ou custo foi presumido |
| OD-07 → OD-03, OD-05 | Benefício/proteção não se estende automaticamente a produto, módulo, edição ou modalidade futura |
| OD-02 → OD-03 → OD-04 → OD-05 → OD-21 | Cinco decisões PENDING a revisar como conjunto, com retornos de custo/limites |
| OD-07/06 → OD-17 | A estratégia de produto não libera lançamento; outras decisões, oferta, evidência e gates permanecem |
| Tier 2 → OD-12/13/14/15/16/20 | Consequências transversais registradas acima, sem novas arestas obrigatórias de precedência |

Mantidas as **63 arestas diretas** e os 21 IDs; a tabela anterior de precedências é idêntica à versão NF-00H1. Os efeitos transversais não são novas decisões. Revisão econômica pode exigir mudar um candidato a catálogo ainda não aprovado; não reabre automaticamente a política humana de catálogo restrito ou inclusão específica.

As análises de retorno históricas envolvendo OD-06/07 passam a avaliar **escopos, custos e futuros candidatos**, respeitando as opções A homologadas. Alternativas B/C anteriores não foram escolhidas. Early Access complementa OD-07 A e não a substitui por somente convites.

Recomendação econômica do Codex: Scenario B do brief (ingresso gratuito + preço Founder explícito), com delimitação temporal e limites a decidir. Não é homologação de nenhuma OD econômica nem proteção automática de preço em renovação.

**Next Human Action: Review Tier 3 — Economics Direction.**

## Estado histórico após homologação humana NF-00H3

Retrato anterior: as sete pendências e recomendações abaixo eram vigentes no NF-00H3. NF-00H4 homologou OD-20/12/13/14; somente OD-15/16/17 permanecem PENDING. As 14 escolhas anteriores foram preservadas.

Origem humana, **2026-09-10**. Nenhuma recomendação foi homologada por inferência.

| ID | Opção humana | Human Decision |
|---|---|---|
| OD-02 | A | **APPROVED** |
| OD-03 | A | **APPROVED** |
| OD-04 | A | **APPROVED** |
| OD-05 | B+ | **APPROVED_WITH_REFINEMENT** |
| OD-21 | A | **APPROVED** |

Nove escolhas anteriores intactas + cinco econômicas = **14 homologadas**, **7 PENDING**. Legal Gate de OD-18 preservado. A decisão OD-04 A diverge da recomendação histórica B do Codex; OD-05 B+ refina proteção da condição percentual, sem preço nominal congelado.

### Propagação vigente às sete pendências

| OD | Human Decision | Consequência |
|---|---|---|
| OD-20 | **PENDING** | OD-02 A remove pagamento de adesão do fluxo: não existe taxa para adquirir Founder. HOLD serve à conclusão da admissão gratuita e às suas condições formais, não a checkout de título. Compra/pagamento de produto tem ciclo separado e não deve liberar número por si só. A/C continuam alternativas de reserva; B sem HOLD segue não aderente para adoção direta ao ciclo humano com HELD. Prazo, ordinal, idempotência e ativação mínima permanecem PENDING, com Legal Gate e terminalidade preservados. |
| OD-12 | **PENDING** | Comunidade continua PENDING. Adesão gratuita exige custear moderação/feedback sem taxa de título; equipe enxuta não autoriza plataforma própria ou SLA. Participar de comunidade ou teste não gera desconto extra, crédito nem acumulação automática. Opções A/B/C continuam para revisão de capacidade; C não pode pressupor estrutura superdimensionada. |
| OD-13 | **PENDING** | Formato de certificado/badge continua PENDING. Reconhecimento da PF original não é produto vendido nem prova de preço congelado, licença universal ou percentual definitivo. Não inscrever 35% como direito do Founder; verificação visual de badge não concede desconto por si só. A/B/C preservadas, sem emissão. |
| OD-14 | **PENDING** | Superfície pública continua PENDING e opt-in. Publicar perfil não pode ser condição para manter a vantagem percentual; não expor contratos/percentuais por inferência. A/B dependem de consentimento/remoção e Legal Gate; C adia exposição, sem retirar identidade ou benefício por esse motivo. |
| OD-15 | **PENDING** | Nomenclatura permanece PENDING. Comunicação deve separar membership gratuito, Founder Discount e preço efetivo variável. Não apresentar a marca como compra de título, Founder Price Lock nominal, licença universal ou promoção simbólica. Nenhuma escolha editorial final foi feita. |
| OD-16 | **PENDING** | Slogans permanecem PENDING. Vantagem deve ser materialmente relevante, mas até 35% não é alegação comercial autorizada; não publicar percentual, economia universal, preço vitalício ou acumulação implícita. Frases históricas continuam candidatas. |
| OD-17 | **PENDING** | Lançamento continua PENDING. Direção econômica está homologada, mas percentual, preços, catálogo nominal, limites organizacionais, exceções objetivas e validação final ainda faltam. Margin Gate e Legal Gate precedem qualquer condição comercial lançada. Nenhum piloto, campanha ou publicação foi autorizado. |

### Dependências e próximos limites

| Relação | Situação atual |
|---|---|
| OD-02 → OD-20 | Gratuidade definida; HOLD não serve a pagamento para comprar título. Admissão e produto têm ciclos distintos |
| OD-01/02/10/11/18/19 → OD-20 | Direções de todas as seis predecessoras registradas; OD-18 mantém gate e OD-10 refinamento. Mecânica da reserva continua PENDING |
| OD-02/03/04/05/21 → OD-12/13/14 | Efeitos sobre custeio, reconhecimento e privacidade; nenhuma comunidade, certificado ou superfície pública escolhida |
| OD-04/05/21 → OD-15/16 | Comunicação futura deve refletir percentual sobre tabela, proteção não nominal e ausência de acumulação automática |
| Conjunto homologado → OD-17 | Direção não é oferta pronta: percentual final, catálogo, Margin Gate e Legal Gate continuam necessários |
| OD-05/21 ↔ parâmetros econômicos futuros | Refinar sustentabilidade, limites e exceções objetivas sem trocar o modelo humano nem retirar arbitrariamente valor |

Mantidas as **63 arestas diretas** e os 21 IDs. A tabela anterior de predecessoras continua idêntica; efeitos transversais não criam ODs ou aprovações adicionais. A ordem restante é OD-20, OD-12, OD-13, OD-14, OD-15, OD-16, OD-17.

Os retornos econômicos históricos deixam de representar escolha aberta entre taxa de título, créditos principais, preço nominal e percentual. Agora tratam de **parâmetros**: magnitude do desconto, diferenciação por escopo, limites, sustentabilidade e exceções objetivas. Reabrir a direção humana exigiria nova instrução expressa; não fazê-lo pela modelagem.

### Inputs NF-01, sem execução

- Founder Discount: até 35% somente MODELING INPUT; nenhum padrão de 20%, nenhum 35% universal e nenhum percentual definitivo.
- Founder Discount Matrix: estrutura com preços/descontos/preço efetivo TBD e Margin Gate PENDING; linhas nominais não escolhidas.
- Testes futuros: uso baixo/típico/intenso, múltiplos assentos, maior produto elegível, infraestrutura, suporte, taxas, impostos, cancelamento, reajuste e evolução de custos.
- Long-term Founder Benefit: condição percentual protegida, base evolutiva, sustentabilidade e exceções objetivas sem descaracterização retroativa arbitrária.
- Aplicação organizacional limitada e acumulação específica apenas expressamente autorizada.

**LEGAL GATE — PENDING FINAL VALIDATION. MARGIN GATE — PENDING.** Essas condições não impedem continuar revisão documental, mas não autorizam oferta ou lançamento.

**Next Human Action: Review Tier 4 — Experience & Admission Mechanics.** O [brief](NF-00H3-tier4-decision-brief.md) recomenda A para OD-20, B inicialmente para OD-12 por falta de capacidade demonstrada, A para OD-13 e C para OD-14; todas PENDING. Recomendações anteriores continuam históricas.

## Estado histórico após homologação humana NF-00H4

Retrato anterior: OD-15/16/17 estavam pendentes no NF-00H4. NF-00H5 abaixo registra suas escolhas humanas; as 18 anteriores permanecem preservadas.

Origem: instrução humana em **2026-09-10**. **18 homologadas, 3 PENDING**.

| ID | Opção humana | Human Decision |
|---|---|---|
| OD-20 | A | **APPROVED_WITH_FREE_ADMISSION_CLARIFICATION** |
| OD-12 | B | **APPROVED_FOR_INITIAL_PHASE** |
| OD-13 | B+ | **APPROVED_WITH_REFINEMENT** |
| OD-14 | C | **APPROVED_FOR_INITIAL_PHASE** |

### Propagação às três pendências

| OD | Human Decision | Consequência |
|---|---|---|
| OD-15 | **PENDING** | A/B/C permanecem opções editoriais. Nome/apresentação deve distinguir programa NEXACT Founders, geração Founding 100 e identidade pessoal. Badge/certificado materializam reconhecimento, sem título vendido, licença universal ou perfil público obrigatório. Exatamente 100 posições históricas possíveis não significa promessa de preenchimento, números provisórios ou disponibilidade fabricada. A nomenclatura final continua PENDING. |
| OD-16 | **PENDING** | A/B/C permanecem slogans candidatos. Mensagem deve destacar participação, feedback individual e reconhecimento, sem prometer comunidade coletiva no lançamento, acesso incondicional, número durante HOLD ou percentual final. Até 35% continua MODELING INPUT, não chamada comercial autorizada. Nenhuma frase foi homologada. |
| OD-17 | **PENDING** | A/B/C continuam estratégias pendentes. Piloto pode operar com feedback individual, sem comunidade coletiva nem diretório público como requisitos. Deve respeitar admissão gratuita, HOLD de capacidade, número somente no Admission Commit, badge/certificado previstos e verificação mínima sem exposição automática. Prazo de HOLD, oferta, percentual final, catálogo, controles e gates ainda faltam. Interest List → Controlled Pilot → Public Applications pode ser avaliado como refinamento possível, não nova OD nem autorização de coleta/lançamento. |

### Dependências atualizadas

- OD-01/02/10/11/18/19 → OD-20: direções registradas; HOLD finito reserva somente capacidade para admissão gratuita. Ordinal no Admission Commit, requisitos cumpridos e recuperação idempotente/auditável. Duração TBD e Legal Gate pendente.
- OD-18/19 → OD-12: feedback individual estruturado inicialmente; comunidade coletiva FUTURE CANDIDATE, sujeita a capacidade, moderação e privacidade.
- OD-08/11/18 → OD-13 → OD-14: badge e certificado verificável associados à PF original; verificação histórica distinta de membership ativo e de perfil público. Nenhuma publicação automática.
- OD-13/14 → comunicação e OD-17: reconhecer participação sem prometer diretório público, comunidade inicial ou licença universal.
- Todas as demais ODs → OD-17: 18 direções registradas; OD-15/16 ainda antecedem OD-17. Gates e prontidão continuam requisitos para futura execução.

Mantidas as **63 arestas diretas**, os 21 IDs e as 14 homologações anteriores. Propagação não cria OD nem autoriza lançamento.

**LEGAL GATE — PENDING FINAL VALIDATION. MARGIN GATE — PENDING.** Até 35% permanece MODELING INPUT, não FINAL COMMERCIAL OFFER.

O [Tier 5 Decision Brief](NF-00H4-tier5-decision-brief.md) prepara OD-15 → OD-16 → OD-17 e avalia Interest List → Controlled Pilot → Public Applications como refinamento possível, sem homologação automática. Recomenda FIRST HOMOLOGATED BASELINE COMMIT somente após homologação das 21 decisões, validação documental e autorização humana específica; nenhum commit neste marco. Gates pendentes devem continuar explícitos no eventual baseline documental.

**Next Human Action: Review Tier 5 — Positioning & Launch Strategy.**

## Estado atual após homologação humana NF-00H5

**21/21 HOMOLOGATED — zero ODs PENDING.** As 63 arestas diretas e as 18 escolhas anteriores foram preservadas.

| OD | Opção humana | Human Decision |
|---|---|---|
| OD-15 | A+ | **APPROVED_WITH_COMPOSITION_RULE** |
| OD-16 | C+ | **APPROVED_WITH_MESSAGE_HIERARCHY** |
| OD-17 | B+ | **APPROVED_WITH_STAGED_LAUNCH** |

- OD-15 → OD-16: assinatura oficial distingue programa, geração e indivíduo; mensagens principal, secundária e descriptor têm funções próprias.
- OD-15/16 → OD-17: apresentação de etapas não pode sugerir venda de número, prioridade da lista ou urgência artificial.
- Todas as demais ODs → OD-17: direções homologadas; catálogo nominal, desconto final, prontidão, capacidade, Legal Gate e Margin Gate ainda condicionam execução.
- OD-20/11 → OD-17: HOLD só de capacidade, ordinal real no Admission Commit, piloto consome posições, abertura pública não reinicia sequência e RETIRED não devolve vaga.
- OD-12/13/14 → OD-17: feedback individual, badge/certificado verificável e ausência de perfil público inicial são requisitos de preparação; nenhuma implementação foi concluída.

As relações transversais acima explicam consequências; não alteram a tabela canônica de 63 precedências. Não há ciclo de homologação pendente. Retornos de modelagem refinam parâmetros e exceções, sem trocar silenciosamente decisões humanas.

**LEGAL GATE — PENDING FINAL VALIDATION. MARGIN GATE — PENDING.** Desconto final, catálogo nominal, prazo HOLD, tamanho piloto e data de lançamento TBD; até 35% MODELING INPUT ONLY. Badge/certificado/feedback com implementação PENDING.

O NF-00H5 autoriza primeiro commit e tag local após auditoria PASS, superando a restrição de commit dos marcos anteriores para este baseline. Não autoriza push, coleta, oferta, piloto ou NF-01. [Auditoria](NF-00H5-final-audit.md); [registro vigente](NF-00-decision-register.md).

## Gates de homologação versus execução

| Momento | Pode ser decidido | Ainda não autoriza |
|---|---|---|
| NF-00R | Direções estruturais e opções preferidas para modelagem, com ressalvas explícitas | Implementar, coletar candidatos, cobrar, publicar ou distribuir números |
| NF-01, somente após homologação | Modelo comercial e parâmetros com evidência, em seu escopo autorizado | Inferir lançamento automático ou alterar fatos históricos |
| Marco futuro de operação/lançamento | Verificação dos controles, capacidade e oferta final antes de liberação específica | Ignorar dependências, privacidade ou decisões pendentes |

**21/21 HOMOLOGATED; zero ODs PENDING.** Gates jurídicos/econômicos e parâmetros continuam pendentes, sem novas ODs. Próximo marco: **NF-01 — Founder Benefits & Commercial Model**, aguardando autorização humana. Não executado neste baseline.
