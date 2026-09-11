# NF-00 — Membership Lifecycle

Status: política operacional proposta para homologação. Limite de 100, irrepetibilidade, privacidade e separação identidade/benefícios são requisitos estabelecidos. Admissão, HOLD, titularidade, cancelamento e transferibilidade dependem das [OPEN DECISIONS](NF-00-open-decisions.md).

## 1. Admissão recomendada

Modelo híbrido: candidatura curta e convites com os mesmos critérios, sem compra de prioridade. Critérios propostos: pessoa identificável, contato verificado, interesse concreto em produto/workflow NEXACT, aceite das regras, ausência de duplicidade e disposição para feedback respeitoso. Não exigir fama, número de seguidores ou depoimento positivo. Critérios de elegibilidade, capacidade civil e tratamento de conflitos devem ser homologados antes da abertura.

Visitor → Candidate → Application → Eligibility Check → Offer → Acceptance → Payment (se aplicável) → Founder Number Assignment → Activation → Founder.

Visitor e Candidate são etapas de jornada, não exigem conta ou coleta persistente. Candidatura registra somente informações necessárias. Convite não atribui número; candidatura aprovada ainda não é membro. Oferta contém versão das regras e benefícios, validade e condições; preço e prazo não são preenchidos neste marco. Critérios e decisão de elegibilidade devem ser auditáveis, com justificativa e canal de revisão.

## 2. Estados independentes

| Objeto | Estados e fluxo | Observação |
|---|---|---|
| Application | DRAFT → SUBMITTED → UNDER_REVIEW → ELIGIBLE / REJECTED; ELIGIBLE → OFFERED → ACCEPTED → COMPLETED | WITHDRAWN ou EXPIRED encerram candidatura antes da conclusão; revisão documentada pode reabrir caso sem criar outra identidade |
| AdmissionAttempt | PENDING → HELD → READY → COMMITTED | FAILED / EXPIRED antes do commit; tenta novamente por nova tentativa elegível sem duplicar admissão |
| Membership | PENDING_ACTIVATION → ACTIVE ↔ SUSPENDED → CLOSED | Criado somente na atribuição; ACTIVE também pode ir a CLOSED. CLOSED é terminal nesta proposta |
| Entitlement | PENDING → ACTIVE ↔ SUSPENDED → EXPIRED / REVOKED | Independente do membership; cancelamento segue condições do benefício |
| Generation | DRAFT → OPEN ↔ PAUSED → CLOSED | CLOSED após 100 atribuições históricas é terminal; pausa não libera números |

Inatividade é atributo derivado do uso, não estado que cancela automaticamente a identidade. Histórico de suspensão conserva motivo e revisão, com acesso restrito. PENDING_ACTIVATION já conta como membro admitido: falha de provisionamento não devolve o número. CLOSED preserva o fato histórico, sujeito ao tratamento de dados pessoais.

## 3. Número versus capacidade reservada

Alternativas avaliadas: reservar número específico é simples de explicar, mas gera escolha especulativa, lacunas temporárias e pressão por números especiais. Atribuir ao receber candidatura favorece candidatos que não concluem. Reusar após saída distorce a história. **Recomendação: sequencial por confirmação transacional de admissão, com HOLD apenas de capacidade, e aposentadoria definitiva após atribuição.**

A ordem é a serialização dos commits de admissão elegíveis, não a ordem de formulário, convite, horário bancário ou processamento visível no cliente. Não se promete um número antes do commit. Todos os pré-requisitos, inclusive confirmação financeira quando necessária, devem estar satisfeitos antes dele. Operadores não escolhem números especiais.

| Objeto / estado | Significado | Transições permitidas |
|---|---|---|
| FounderNumber AVAILABLE | Número de 001 a 100 jamais atribuído | ASSIGNED somente por transação autorizada |
| FounderNumber ASSIGNED | Número atribuído a um membership | RETIRED após encerramento homologado |
| FounderNumber RETIRED | Número já atribuído e definitivamente indisponível | Nenhum retorno a AVAILABLE, nenhum novo titular |
| AdmissionHold HELD | Reserva de uma unidade de capacidade sem número | CONSUMED no commit; EXPIRED pelo prazo; RELEASED por desistência/falha elegível |

O estado HELD foi avaliado para FounderNumber e deliberadamente separado em AdmissionHold, para preservar sequência por confirmação sem prometer número reservado. Não há transição AVAILABLE → RETIRED para eliminar arbitrariamente números nunca atribuídos. Tombstone de privacidade mantém RETIRED indisponível sem exigir identidade pessoal armazenada.

HOLD começa no aceite e início da conclusão de admissão; ofertas ainda não aceitas não consomem capacidade nem garantem disponibilidade. Apenas um HOLD válido por candidato na geração. Usa horário do servidor e prazo finito configurável; duração exata, renovação e meios financeiros compatíveis são OD-20. Renovação automática infinita é vedada; qualquer exceção deve ser limitada e auditada. Enquanto não se aprova um prazo, não se ativa o fluxo.

## 4. Invariantes de capacidade

- Números inteiros de 1 a 100; apresentação com três dígitos não é identificador global.
- Unicidade de (generation_id, number) e de atribuição por membership; um titular canônico por geração conforme OD-08.
- A = quantidade de números alguma vez atribuídos, incluindo aposentados; H = holds válidos; A + H ≤ 100; disponíveis = 100 − A − H.
- A nunca diminui. Aposentadoria não aumenta disponíveis. Holds expirados não entram em H mesmo antes da limpeza assíncrona.
- Ao atribuir o centésimo número, gravar CLOSED e closed_at na mesma transação. Nenhum processo administrativo ou importação reabre essa geração.
- Novas gerações usam outros identificadores e nomes; nunca membros retroativos em Founding 100.

## 5. Protocolo transacional conceitual

1. Criar/recuperar tentativa idempotente ligada ao candidato, oferta aceita e versão das regras. Verificar duplicidade de titular e geração aberta no servidor.
2. Adquirir HOLD com controle de concorrência sobre capacidade. Se não houver, informar indisponibilidade temporária ou encerramento conforme o estado; não iniciar cobrança sem possibilidade de conclusão prevista.
3. Confirmar pré-requisitos. Se houver pagamento, validar evento autenticado de fonte financeira autoritativa, identificador único, valor/moeda/oferta esperados e estado confirmado. Fluxo gratuito registra explicitamente PAYMENT_NOT_REQUIRED aprovado, sem simular pagamento.
4. Em transação serializada ou controle equivalente: revalidar HOLD não expirado, titular, geração e prontidão; obter próximo número nunca atribuído; criar membership PENDING_ACTIVATION; vincular ASSIGNED; consumir HOLD; concluir tentativa/candidatura; gravar auditoria e tarefa durável de ativação. Incrementar A e fechar geração se A = 100.
5. Após commit, ativar direitos previstos na oferta e superfícies futuras de forma idempotente. Uma falha é recuperada pelo mesmo membership; não alocar outro número. Registrar ACTIVE apenas quando a ativação mínima definida tiver concluído.

Banco local e provedor financeiro não compartilham uma transação atômica. A arquitetura futura requer reconciliação, eventos duráveis e ações compensatórias, sem alegação de atomicidade distribuída. Não se escolhe aqui tecnologia, API ou provedor.

## 6. Falhas e casos de verificação futura

| Situação | Resultado esperado |
|---|---|
| Dois candidatos disputam a última capacidade | No máximo um HOLD; rejeição/espera clara para o outro |
| Dois workers processam o mesmo confirmado | Um commit, mesmo membership e número retornados por idempotência |
| Evento duplicado ou fora de ordem | Deduplicar evento; não regredir estado financeiro confirmado por evento antigo; reconciliar com fonte autoritativa |
| HOLD vence durante confirmação | Comparar vencimento dentro da transação; pagamento não prevalece sobre capacidade |
| Pagamento confirmado após expiração | Tentar nova capacidade de modo atômico, se oferta ainda válida e geração aberta; sem capacidade, abrir compensação/reembolso, nunca 101º número |
| Crash antes do commit | Rollback completo; repetir com mesma chave |
| Crash após commit antes de resposta | Consultar resultado persistido; repetir somente ativação pendente |
| Falha de provisionamento | Número continua ASSIGNED; alerta, reprocessamento e suporte; se encerramento final, RETIRED |
| Cancelamento antes de atribuir | Liberar HOLD e resolver obrigação financeira separadamente; nenhum número histórico consumido |
| Reembolso depois de atribuir | Aplicar política comercial; nunca devolver número ao pool |
| Conta duplicada descoberta | Suspender processamento, analisar titular canônico; nunca mover número para outra pessoa ou apagar atribuição silenciosamente |
| Alteração manual indevida | Negar por permissão; registrar tentativa e investigar; correção somente por comando auditado |

Reconciliação deve detectar confirmado sem admissão/compensação, membership sem evidência exigida, ativação pendente, contadores divergentes e holds órfãos. Prazos operacionais e alertas são OD-19/20. Estes são critérios para testes do backend futuro; nenhum backend é implementado no NF-00.

## 7. Cancelamento, fraude e dados

| Evento | Identidade / membership | Benefícios comerciais | Número |
|---|---|---|---|
| Cancelamento de produto | Identidade permanece; membership não depende da assinatura | Cessar/expirar somente direitos afetados conforme oferta | ASSIGNED |
| Inadimplência de produto | Não apaga participação | Suspender somente concessões dependentes, com processo definido | ASSIGNED |
| Inatividade | Sem perda automática | Apenas condições já previstas podem vencer | ASSIGNED |
| Saída voluntária do programa | CLOSED após confirmação do pedido | Encerrar conforme termos e direitos aplicáveis | RETIRED, sem reuso |
| Conta encerrada / exclusão | CLOSED; remover exposição e processar dados; história técnica mínima quando cabível | Revogar acesso e tratar contratos/retenções separadamente | RETIRED, sem reuso |
| Suspeita de fraude | Análise restrita; suspensão proporcional, recurso | Suspender direitos em risco quando justificado | ASSIGNED durante análise |
| Fraude comprovada / violação grave | Encerramento motivado após procedimento aplicável; não exibir acusação pública | Revogação conforme condições e revisão | RETIRED |
| Chargeback | Disputa financeira não prova fraude; analisar origem e produto | Apenas direitos vinculados ao valor disputado podem ser afetados | ASSIGNED; RETIRED só se houver encerramento fundamentado |
| Falecimento | Encerrar operacionalmente após verificação adequada | Tratar obrigações com representantes conforme processo aplicável | RETIRED; sem herança da identidade |

Direitos de cancelamento/reembolso aplicáveis não são afastados por número histórico. A política proposta não exige manter dados pessoais para preservar um lugar indisponível. [Privacidade e retenção](NF-00-product-foundation.md) regem pedidos do titular. CLOSED/RETIRED são terminais na proposta: eventual reingresso após encerramento definitivo fica fora do Founding 100; recuperação de conta ainda ativa é outro caso. A comunicação de saída deve explicar isso antes da confirmação, sem dificultar exercício de direitos.

## 8. PF, empresa e transferência

Recomendação: identidade pessoal (PF) com subject_id interno estável; empresa pode ser pagadora, organização vinculada ou titular de uma licença comercial delimitada. Profissional, escritório ou empresa de engenharia pode contratar assentos sem transformar cada colaborador em Founder. Mudança de empregador não move o Founder Number; acesso comercial da organização segue sua contratação. NEXACT ID é vínculo posterior, não e-mail usado como chave histórica.

Avaliação: indivíduos preservam autoria; empresas exigem sucessão, mudança de controle e representação; contas isoladas confundem login com pessoa; combinação controlada PF + organização separada atende ambos sem mercado secundário. Alternativas e aprovação: OD-08.

Proposta de transferibilidade: vedar venda, transferência, presente e herança do Founder Number. Não há ativo negociável. Recuperação de acesso, alteração de nome, correção comprovada de dados e fusão de contas da mesma pessoa não são transferência, exigem evidência e auditoria. Nunca fundir duas pessoas distintas para liberar posição. Se houver atribuição incorreta irreversível, aposentar a posição; eventual admissão correta exige nova posição disponível e análise, nunca reciclagem.

Oferta corporativa, se escolhida em OD-08, exigirá política específica de troca de representante, fusão empresarial e continuidade da pessoa jurídica antes da primeira admissão. Não adotar exceção corporativa informal no modelo PF.
