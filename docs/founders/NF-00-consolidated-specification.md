# NF-00 — Consolidated Specification

**Referência principal vigente — 21/21 HOMOLOGATED.** Consolidação em **2026-09-10**, por instruções humanas NF-00H1–H5. Nenhuma OD pendente; gates e parâmetros de execução permanecem explícitos.

## Autoridade e leitura

Esta especificação reúne o estado homologado e dispensa reconstruir a cadeia histórica para iniciar a leitura. O [Decision Register](NF-00-decision-register.md) contém as 21 escolhas, datas e ressalvas. O [Decision Package](NF-00R-decision-package.md) mantém opções/recomendações históricas; suas alternativas não prevalecem sobre Human Decision. Uma mudança de direção exige nova decisão humana explícita.

A homologação documental não é Execution Gate Cleared, oferta final ou autorização de lançamento. Detalhes técnicos sugeridos no NF-00 continuam conceituais, sem schema, serviço ou contrato implementado.

## Visão, programa e geração — OD-15/16/17

Reconhecer participantes pioneiros que ajudam a evolução NEXACT por experiência de uso, workflows e feedback. Não representa sociedade, participação societária, investimento, rendimento, licença universal ou obrigação de implementar toda sugestão.

**NEXACT Founders** é o programa permanente. **Founding 100** é a primeira geração histórica, irrepetível, limitada a exatamente **100 posições possíveis**. Não há obrigação de preencher todas. Nenhuma geração futura adiciona membros retroativos ou amplia esta geração.

Ao atingir 100 atribuições formais, **Founding 100 admissions = CLOSED**. Encerramento definitivo não permite reabrir, reiniciar, expandir ou reciclar a geração. Números RETIRED continuam ocupando posições históricas; pausa não devolve capacidade consumida.

## Hierarquia editorial — OD-15/16

| Nível | Conteúdo |
|---|---|
| Program | **NEXACT Founders** |
| Generation | **Founding 100** |
| Institutional Signature | **NEXACT Founders — Founding 100** |
| Individual Identity | **NEXACT FOUNDER · XXX/100** |
| Primary PT-BR Message | **Você não está apenas chegando cedo. Está ajudando a construir o que vem depois.** |
| Secondary International Message | **Built with those who came first.** |
| Generation Descriptor | **The first 100.** |

OD-15 A+: Option B somente COMPOSITION RULE. Em superfície compacta, NEXACT Founders com Founding 100 subordinado visualmente; mesma marca/hierarquia, sem terceira marca. Não traduzir nomes estruturais nas superfícies oficiais sem necessidade. Identidade individual, por exemplo NEXACT FOUNDER · 027/100, não substitui assinatura institucional e não significa emissão real.

OD-16 C+: mensagem PT-BR principal; internacional secundária em usos editorialmente apropriados, sem substituição automática. The first 100. é descriptor da geração, não necessariamente slogan principal; não usar isoladamente se criar impressão de venda de número ou urgência artificial. Pioneirismo e construção conjunta não obrigam implementar toda sugestão. Não publicar 35% como benefício final, vender título, prometer comunidade inicial ou acesso universal.

## Identidade, titularidade e organizações — OD-08/09

Founder é **pessoa física**. Founder Identity identifica a participação histórica; membership registra estado operacional; Commercial Entitlements registram direitos comerciais aplicáveis. São conceitos separados.

Empregador, organização associada, pagador, licença, assento e conta são relações distintas. Empresa não se torna Founder por financiar ou associar-se à PF. Uma condição pessoal não concede benefício ilimitado a toda organização.

Founder Number é **NON-TRANSFERABLE**: não vender, ceder, presentear, negociar ou transferir titularidade. Recuperação de conta ou correção cadastral da mesma pessoa não transfere identidade. Direitos patrimoniais eventualmente existentes e sucessão recebem tratamento próprio, sem herança automática do Founder Number.

Founder Since registra ingresso histórico, não criação/migração de login ou data de emissão do certificado. Futuro NEXACT ID deve permitir vínculo verificado a sujeito interno estável; e-mail, nome e ordinal exibido não substituem identificador canônico. Organização/licenciamento e autenticação continuam arquiteturas futuras separadas, sem implementação neste baseline.

## Admissão e HOLD — OD-01/02/20

Modelo híbrido **candidatura + convite**, com mesma régua de elegibilidade objetiva, documentável e compatível com privacidade. Não há quota profissional arbitrária aprovada. Convite, Interest List e candidatura aprovada não garantem vaga ou número.

Membership **gratuito**, sem taxa para comprar título e sem compra de produto como requisito para adquirir a identidade. Receita de produtos/serviços é separada; gratuidade do ingresso não torna produtos gratuitos.

HOLD é **reserva finita de capacidade, nunca de ordinal**. Coordena elegibilidade, aceite, confirmação, criação/vinculação de identidade, Termos quando aplicável, conclusão formal da admissão, concorrência e recuperação. **Prazo TBD**, sem duração ou renovação quantitativa inventada.

| Momento | Resultado |
|---|---|
| Candidatura/convite/Interest List | Não cria Founder Identity nem número; não garante posição |
| HOLD válido | Retém capacidade temporária; nenhum número específico ou provisório |
| Expiração antes de commit | Libera capacidade; não cria identidade, não consome número, não gera RETIRED |
| Admission Commit | Requisitos obrigatórios satisfeitos; atribui número real e consome posição histórica |
| Falha depois do commit | Recuperação idempotente/auditável da mesma admissão; sem duplicar número ou devolver posição |
| Encerramento definitivo | CLOSED + RETIRED terminal; posição continua consumida |

Não escolher, vender, reservar, prometer ou exibir número específico antes do Admission Commit. Criar conta antes desse evento não cria Founder Identity. Pagamento de produto não atribui número por si só.

## Numeração e integridade — OD-11/20

Números de 001 a 100 em apresentação; atribuição controlada pelo backend conforme **ordem efetiva dos Admission Commits** formalmente concluídos. Ordem de formulário, lista de interesse, convite, compra ou aprovação não define ordinal.

Consistência transacional, unicidade, auditoria, controle de concorrência, idempotência e histórico de alterações são requisitos. Nenhum operador escolhe ordinal especial. A atribuição centésima fecha admissões; encerramento e recuperação não podem permitir posição 101.

**A + H ≤ 100**: A é total alguma vez atribuído, inclusive RETIRED; H é quantidade de HOLDs válidos. Capacidade livre = 100 − A − H. A nunca diminui; expiração de HOLD sem atribuição apenas reduz H.

AVAILABLE/HELD/ASSIGNED/RETIRED é o vocabulário conceitual histórico. O esclarecimento OD-20 A do Tier 4 resolve HELD como capacidade sem ordinal, compatível com AdmissionHold separado. Número atribuído segue ASSIGNED → RETIRED quando encerrado definitivamente; nunca retorna ao pool. Não há alocador ou banco implementado.

## Lifecycle e cancelamento — OD-10/11/18

Membership: **ACTIVE ↔ SUSPENDED**; **ACTIVE → CLOSED** ou **SUSPENDED → CLOSED**. SUSPENDED é administrativo e reversível quando resolvido. **CLOSED + RETIRED é terminal**, sem reativação informal. PENDING_ACTIVATION do modelo inicial é detalhe conceitual de provisionamento, não nova política humana de reativação.

| Cenário | Founder Identity | Founder Number | Commercial Entitlements / procedimento |
|---|---|---|---|
| Assinatura de produto cancelada | História preservada | Não aposenta automaticamente | Encerrar/suspender somente direitos aplicáveis |
| Falha de pagamento de produto | Não apaga automaticamente | Não devolve nem transfere | Tratar ciclo comercial, condições e regularização conforme regras futuras |
| Chargeback | Não equivale automaticamente a fraude | Sem reciclagem | Análise de evidências; eventual suspensão/encerramento conforme processo validado |
| Fraude ou violação dos Termos | Tratamento conforme evidências, revisão e Legal Gate | Se encerramento definitivo: RETIRED | Suspensão administrativa ou encerramento conforme regras; sem automatismo arbitrário |
| Exclusão de conta/dados | Exclusão/desvinculação e marcador mínimo quando juridicamente cabível | Sem reutilização; se membership encerrado, RETIRED | Não presumir apagar história nem reter dados pessoais para sempre |
| Morte/sucessão | Titular histórico não é substituído por herdeiro | Não transferir; encerramento definitivo implica RETIRED | Direitos patrimoniais separados, procedimentos sujeitos ao Legal Gate |
| Inatividade ou recusa de Beta/Early Access | Não encerra automaticamente identidade/membership | Sem aposentadoria automática | Não presumir penalidade econômica ou perda geral de direitos |

Os efeitos não definidos (prazos, recurso, evidências, motivos concretos e condições contratuais) permanecem para execução juridicamente validada, sem reabrir as direções. Fato histórico persistente não significa todos os benefícios ativos em qualquer situação.

## Privacidade — OD-18/14

**LEGAL GATE — PENDING FINAL VALIDATION.** Desenho conceitual aprovado: dados segregados, minimização, retenção por finalidade, registro interno separado de exposição pública e consentimentos específicos quando necessários.

Antes de coleta, oferta, publicação ou lançamento aplicável, validar bases legais, finalidades, períodos de retenção, direitos do titular, operadores, consentimentos, Aviso de Privacidade, Termos e exclusão/desvinculação. Marcador histórico mínimo somente quando juridicamente cabível. Integridade histórica não autoriza armazenamento eterno de dados pessoais.

Sem perfil ou diretório público inicial. Evolução: **Public Founder Profile — OPT-IN CANDIDATE**, com consentimento apropriado, preview, controle de campos, retirada e minimização. Nome, número, Founder Since, organização opcional, profissão e contribuições são campos candidatos, não autorização de publicação. Badge/certificado não são consentimento público.

## Produtos e Early Access — OD-06/07

Inicialmente **piloto com catálogo restrito**, com evidências de prontidão e custo. Nenhum produto nominal homologado. Avaliar produto/plano/edição/módulo/modalidade, versão, plataforma, licenciamento, assentos, unidade de uso, custos variáveis, suporte, capacidade e dependências antes de inclusão específica.

| Categoria conceitual | Fronteira vigente |
|---|---|
| Eligible at Launch | Somente escopo comercial expressamente incluído, com evidências e oferta aprovada; nomes TBD |
| Early Access Eligible | Oportunidades de teste condicionadas; não concessão econômica automática |
| Future Eligibility | Cada produto/módulo/edição/modalidade futura exige anúncio e decisão específicos |
| Excluded by Default | Tudo que não foi expressamente incluído; nenhum serviço, bundle, produto futuro ou catálogo universal automático |

Founders podem receber prioridade em convites Beta, Early Access, previews e testes controlados. Depende de elegibilidade, disponibilidade, plataforma, compatibilidade, capacidade, objetivo, região e requisitos técnicos. Não é acesso incondicional, SLA, licença gratuita/permanente, desconto, crédito, direito ao produto final ou garantia de lançamento. Recusa/não participação não encerra membership. Commercial Eligibility e Early Access Opportunity permanecem distintos.

## Economia e Founder Discount — OD-02/03/04/05/21

**Membership gratuito + Founder Discount percentual sobre tabela vigente elegível + Founder Benefit Protection de longa duração + NON-CUMULATIVE por padrão.**

A vantagem deve ser materialmente relevante e sustentável. Créditos não são o mecanismo econômico principal inicial. Nenhum preço nominal, percentual definitivo ou produto foi escolhido.

Founder Effective Price = Standard Price vigente × (1 − Founder Discount), com desconto expresso como fração. Exibir referência identificada e preço efetivo claramente. Tributos, taxas, arredondamento, unidade e tabela/versionamento ficam para definição futura. Essa fórmula conceitual não executa modelagem comercial.

**Founder Benefit Protection** protege a condição percentual de longa duração enquanto Founder Identity permanecer válida e segundo regras dos produtos elegíveis; não congela preço nominal. Base pode evoluir. Exceções objetivas e sustentabilidade deverão preservar valor sem descaracterização retroativa arbitrária.

Não significa gratuidade vitalícia, acesso universal, inclusão automática de futuros produtos, proteção contra impostos/custos externos inevitáveis, direito a produto descontinuado ou obrigação impossível. Identidade histórica não equivale a entitlement ativo após suspensão/encerramento.

**NON-CUMULATIVE:** sem acumulação automática com cupons, descontos, créditos, campanhas, promoções ou condições especiais. NEXACT pode autorizar combinação específica expressamente; nenhuma exceção está concedida aqui. Limites por titular, produto/plano, organização, assento, quantidade e unidade de uso são TBD; PF continua titular, sem benefício ilimitado para equipe inteira.

**Até 35%: MODELING INPUT ONLY. Percentual final: TBD. MARGIN GATE — PENDING.** Cenários 20%, 25%, 30% e 35% são estudos futuros, não ofertas, padrão ou desconto universal. Margem mínima e resultados não foram definidos. O [NF-01 Entry Brief](NF-01-entry-brief.md) prepara a avaliação com evidências.

## Reconhecimento, badge e certificado — OD-13

Cada Founder terá **Founder Badge + Digital Founder Certificate verificável**, associados à PF original. Badge conceitual: NEXACT FOUNDER · XXX/100, para superfícies futuras compatíveis e autorizadas. Nenhum layout final, emissão ou implementação neste baseline.

Certificado mínimo: NEXACT; NEXACT Founders; Founding 100; nome; Founder Number; Founder Since; identificador verificável; data de emissão; mecanismo de verificação. Founder Since e emissão são datas distintas.

Verification ID, signed identifier, QR Code, página/status de verificação e dados públicos mínimos são alternativas técnicas para estudo posterior. **Verificação ≠ perfil público**. Autenticidade histórica deve ser distinguível de estado operacional/comercial atual; certificado não comprova licença ou desconto ativo. Após encerramento, originalidade histórica permanece e número RETIRED não se reatribui; retenção/divulgação continuam sujeitas ao Legal Gate.

## Feedback, comunidade e operação — OD-12/19

Fase inicial: relacionamento e **feedback individual estruturado**, com classificação, histórico, rastreabilidade e retorno de status. Categorias: bugs, workflows, melhorias, feature requests, UX/UI, compatibilidade, performance e documentação. Não há obrigação de implementar sugestões nem SLA definido.

**Founder Community — FUTURE CANDIDATE.** Comunidade coletiva não é requisito inicial de lançamento. Evolução depende de capacidade, moderação, privacidade, volume suficiente e aprendizado do canal individual. Foco em produto, desenvolvimento, workflows, feedback e evolução NEXACT; não rede social genérica.

Equipe enxuta com papéis: Program Owner; Membership / Admission; Commercial; Product; Feedback; Support; Privacy/Data; Sensitive Exception Review. Uma pessoa pode acumular funções; revisão independente de exceções sensíveis quando aplicável. Nomes, capacidade e procedimentos precisam ser definidos antes da operação.

## Lançamento em etapas — OD-17

**Interest List → Controlled Pilot → Public Applications.** Estratégia homologada, execução não autorizada.

| Etapa | Objetivo / condições |
|---|---|
| Interest List | Medir interesse/perfis/demanda e preparar comunicação; Legal Gate aplicável satisfeito antes da coleta e dados mínimos |
| Controlled Pilot | Após gates necessários, admitir Founders reais e validar admissão, HOLD, identidade, desconto, suporte, feedback, badge e certificado |
| Public Applications | Após validação do piloto, candidaturas públicas conforme capacidade; convite/candidatura sob mesma régua e sequência histórica contínua |

Interest List não cria Founder Identity, Founder Number, HOLD, prioridade ordinal, benefício econômico, vaga garantida ou admissão automática. Sua ordem não define número.

Cada admitido no piloto consome uma das 100 posições reais, com número no Admission Commit; nenhum número temporário/descartável. Tamanho do piloto TBD. A abertura pública não reinicia contagem, não garante vaga e não permite reuso. Data de lançamento TBD. Nenhuma coleta, lista, piloto ou candidatura aberta.

## Gates e parâmetros que não são novas ODs

| Item | Estado |
|---|---|
| Legal Gate | **PENDING FINAL VALIDATION** |
| Margin Gate | **PENDING** |
| Founder Discount final / preços finais | **TBD** |
| Faixa até 35% | **MODELING INPUT ONLY** |
| Catálogo nominal | **TBD** |
| Prazo de HOLD | **TBD** |
| Tamanho do piloto | **TBD** |
| Data de lançamento | **TBD** |
| Badge | Implementação **PENDING** |
| Certificado | Implementação/verificação **PENDING** |
| Canal de feedback | Implementação **PENDING** |
| Limites pessoais/organizacionais, assentos e acumulação específica | **TBD**, padrão NON-CUMULATIVE vigente |
| Critérios operacionais, responsáveis e capacidade | Detalhamento e evidências ainda necessários |

A homologação das 21 direções não elimina esses requisitos. Não reabrir as ODs automaticamente ao modelar parâmetros. Mudança incompatível exige decisão humana. NF-01 ainda requer autorização para iniciar; oferta/lançamento precisam de gates e autorização próprios.

## Histórico e rastreabilidade

- [NF-00 Product Foundation](NF-00-product-foundation.md), [Benefit Framework](NF-00-benefit-framework.md), [Membership Lifecycle](NF-00-membership-lifecycle.md), [Data Model](NF-00-data-model.md), [Open Decisions originais](NF-00-open-decisions.md), [relatório NF-00](NF-00-execution-report.md).
- [ADR estrutural histórico](../adr/NF-00-001-founders-structural-principles.md).
- [NF-00R Package](NF-00R-decision-package.md), [Dependency Map](NF-00R-dependency-map.md), [relatório NF-00R](NF-00R-execution-report.md).
- [NF-00H1](NF-00H1-tier1-homologation.md), [NF-00H2](NF-00H2-tier2-homologation.md), [NF-00H3](NF-00H3-tier3-homologation.md), [NF-00H4](NF-00H4-tier4-homologation.md), [NF-00H5](NF-00H5-tier5-homologation.md).
- [Decision Register](NF-00-decision-register.md), [Final Audit](NF-00H5-final-audit.md), [Execution Report](NF-00H5-execution-report.md).

Os status PENDING e as regras de parada dos marcos anteriores são retratos históricos. A instrução NF-00H5 autoriza este baseline local; não autoriza NF-01 ou publicação. As interpretações antigas de pagamento para ingresso, ordinal durante HOLD, alternativas comerciais ou perfis iniciais cedem às decisões humanas consolidadas acima.
