# NF-02 — Admission Flow

**OPERATIONAL SPECIFICATION — HOMOLOGATED BY NF-02H**. [Domain](NF-02-membership-domain.md), [invariantes](NF-02-numbering-integrity.md), [decisões](NF-02-decision-register.md).

## Fluxo e experiência

| Momento | Registro / efeito | Mensagem conceitual |
|---|---|---|
| Interest | Interest record separado, sob Legal Gate; sem hold/identidade/número/entitlement | “Tenho interesse.” |
| Application | Candidatura criada/submetida; source PUBLIC_APPLICATION ou INVITATION | “Candidatura recebida.” |
| Invitation | Convite não é admissão; aceite cria/vincula application | “Você foi convidado a se candidatar.” |
| Review | Mesma política versionada para ambos; evidência/decisão | “Sua candidatura está em análise.” |
| Eligible | Elegibilidade aprovada, aguarda seleção/capacidade; sem ordinal | “Candidatura aprovada. A admissão depende de disponibilidade e conclusão dos requisitos.” |
| Ready for Admission | Elegível e requisitos prévios completos; registrar ready_for_admission_at e ordenar FIFO | “Requisitos concluídos; aguardando disponibilidade.” |
| HOLD | Capacidade temporária após seleção FIFO, sem número, expiração clara | “Conclua sua admissão até o prazo informado.” |
| Commit-ready | Prontidão revalidada e hold válido, apto a tentar commit | “Aguardando confirmação da admissão.” |
| Admitted | Commit confirmado e retorno canônico | “Você agora é NEXACT FOUNDER · XXX/100.” |
| Sem capacidade / expirado | Estado coerente, sem promessa de ordem | “Não foi possível concluir nesta tentativa; consulte o status da candidatura.” |

Nenhuma mensagem é publicada aqui. READY_FOR_ADMISSION antecede o HOLD e deriva de elegibilidade e requisitos prévios satisfeitos; não exige capacidade livre. Commit-ready acrescenta HOLD válido e guards atuais. Essa distinção substitui a antiga projeção READY dependente de hold, sem mudar enums de membership. Nenhuma prontidão garante ordinal; revalidar no commit.

## Elegibilidade, seleção e capacidade

Elegibilidade de pessoa separada de prioridade de seleção; capacidade é gate de reserva, não reprovação de aptidão. Sem vaga, candidato pode permanecer ELIGIBLE/aguardando seleção.

NF02-OD-07 A+ HOMOLOGATED: checklist objetivo, documentável e versionado por eligibility_policy_version e data de vigência. Estruturar aderência profissional/produto, possibilidade real de uso, interesse em feedback, requisitos técnicos pertinentes, integridade e aceite. Mesma régua para candidatura e convite; resultados ELIGIBLE / NOT_ELIGIBLE / REVIEW_REQUIRED. Sem quotas profissionais, compra ou exposição pública obrigatórias; sem score secreto ou discricionariedade irrestrita. Evidência e identidade mínimas continuam sujeitas ao Legal Gate. Conteúdo operacional da checklist deve ser registrado antes do uso, sem inventar documentos obrigatórios.

NF02-OD-01 A+ HOMOLOGATED: Eligibility → Ready for Admission → FIFO → HOLD conforme capacidade. Ordenar por (ready_for_admission_at, application_id estável), ambos autoritativos e auditáveis. Timestamp nasce quando todos os requisitos prévios definidos estão satisfeitos; eligible_at e interest_created_at não o substituem. Retry e extensão não mudam prioridade histórica. Interest List, primeiro acesso, convite, profissão, empresa, compra, plano, capacidade financeira, popularidade e contribuição externa não conferem prioridade. FIFO ordena oferta de capacidade, nunca ordinal: número segue commit efetivo. Invalidar prontidão suspende participação na fila e exige revalidação registrada, sem backdating ou apagar eventos históricos.

## createCapacityHold(candidate)

Entrada: application_id, generation_id, actor, idempotency_key, expected_version; identidade obtida da aplicação verificada, nunca aceita como titular arbitrário do cliente.

1. Autenticar/autorizar escopo antes de revelar estado ou resultados.
2. Resolver OperationRecord por chave+escopo; fingerprint divergente → IDEMPOTENCY_CONFLICT; mesmo sucesso → resultado existente, sem novo prazo.
3. Iniciar unidade transacional; obter coordenação exclusiva da geração e locks necessários em ordem fixa.
4. Avaliar tempo autoritativo backend, materializar/reconciliar expiração relevante, validar generation OPEN/janela piloto, aplicação ELIGIBLE e pessoa verificada/não admitida.
5. Validar READY_FOR_ADMISSION e seleção FIFO autorizada sob coordenação da fila/geração, além dos limites piloto. Ordem de chegada da requisição HTTP não substitui FIFO. Se hold válido já existir para pessoa, retornar referência canônica sem criar outro, mesmo com outra chave; proteger privacidade.
6. Se free≤0 → NO_CAPACITY, sem mutação de posição. Caso contrário criar hold ACTIVE sem ordinal, created_at/expires_at/policy_version e eventos/resultados na mesma transação.
7. Commit e resposta com hold_id/prazo/estado; nenhuma identidade Founder ou número.

NF02-OD-02 B e NF02-OD-03 B+ HOMOLOGATED: hold_expires_at = hold_created_at + 48h. Os campos created_at/expires_at do hold representam esses instantes autoritativos. Uma única extensão administrativa de até +24h é permitida, com teto absoluto hold_created_at + 72h, somente ACTIVE e antes da expiração. Exige reason, ator autorizado, auditoria e controle transacional de renewal_count=0; segunda extensão INVALID. Retry não reinicia nem estende prazo. Extensão não muda ready_for_admission_at e não reserva número. Expirado não ressuscita: novo HOLD depende de capacidade e nova avaliação operacional aplicável, sem apagar prioridade histórica.

Expiração: active quando state=ACTIVE e expires_at>decision_time; igualdade é expirado. Job é otimização: operações devem detectar expiração mesmo se job atrasar. EXPIRATION transição libera somente capacidade ainda contabilizada, não identidade/número/RETIRED. RELEASED (abandono voluntário), CANCELLED (ação administrativa autorizada) e EXPIRED terminalizam hold. Renovação não revive terminais nem renova por replay.

## Admission Commit — contrato atômico

Entrada: application_id, hold_id, generation_id, idempotency_key, expected_versions. Não recebe ordinal escolhido, pagamento como condição, ou horário do cliente como Founder Since.

Pré-requisitos: pessoa canônica verificada/vínculo preparado; critérios/seleção aprovados; aceite e requisitos de admissão aplicáveis versionados; fluxo/janela autorizados; Legal Gate aplicável; hold válido da mesma pessoa/application/generation. Real Cost Gate de produto não é cobrança nem compra exigida para identidade; oferta comercial separada.

Dentro de uma única transação:
1. Resolver replay/fingerprint/autoridade; coordenar geração, pessoa, aplicação e hold em ordem consistente.
2. Ler tempo autoritativo imediatamente no ponto de decisão serializado; validar ACTIVE e não expirado; validar A/H, A<100 e limite piloto. Guardar decision_time.
3. Revalidar elegibilidade, identity reference/link preparado, requisitos e versões; mudanças concorrentes invalidadas por controle de versão/lock.
4. Determinar ordinal=high_watermark+1 sobre confirmados, nunca reservas. Preparar a nova posição histórica.
5. Criar membership ACTIVE, número ASSIGNED e vínculo FounderIdentityLink para a mesma PF; founder_since=instante autoritativo da admissão, ordenação dada pela serialização, não apenas timestamp.
6. Marcar application ADMITTED, hold CONSUMED, associar referências entre eles; incrementar A/high_watermark e decrementar H validamente; fechar geração se A=100.
7. Gravar ADMISSION_COMMITTED, outros eventos de transição e resultado OperationRecord/outbox na mesma unidade durável.
8. Commit durável; só então retornar identidade/número confirmados.

O ponto lógico de validação de expiração é a decisão transacional sob lock; hold que expira enquanto o commit já validado está concluindo não pode ser simultaneamente liberado. Transações devem ser curtas, sem chamada externa ou interação humana dentro delas. Se rollback, nenhuma posição foi atribuída; nova tentativa revalida hora/condições. Não exigir novo free>0 para consumir reserva própria.

Conta/provedor externo: verificar vínculo antes e persistir evidência local; não prometer transação distribuída com NEXACT ID. Se vínculo local obrigatório não pode ser escrito, rollback integral. Confirmação externa/notificação só depois via outbox; falha não desfaz membership.

## Controlled Pilot

Participante admitido é Founder real e consome uma posição definitiva. NF02-OD-05 C+ HOMOLOGATED: dimensionar por capacidade operacional, sem quantidade arbitrária. Antes do piloto, definir orçamento/janela/batches considerando suporte, maturidade do fluxo, produtos disponíveis, feedback, badge/certificado, observabilidade, atendimento, Legal Gate, Real Cost Margin Gate e readiness dos produtos. Definir admission_budget e holds dentro da mesma janela sem sobre-reservar. Gates comerciais avaliam eventual oferta, nunca tornam compra requisito da identidade.

Pequenos batches estão autorizados conceitualmente: observar e corrigir entre batches; tamanho permanece parâmetro de execução. PAUSE NEW ADMISSIONS bloqueia novos holds/commits, não fecha definitivamente a geração, não altera memberships nem libera histórico. Holds existentes continuam com prazo original; pausa não estende silenciosamente. Piloto não admite Founder beta descartável, número temporário ou reset posterior.

Registrar janela, A_pilot acumulado, holds válidos piloto, fila, tempo de review, taxa de abandono, falhas/retries e suporte; não presumir SLA ou meta sem decisão. Sem produção/teste compartilhando geração real: testes futuros usarão dados sintéticos isolados, nunca números “temporários” reais.

Página pública: NF02-OD-04 C HOMOLOGATED — AVAILABILITY STATUS, sem contador ordinal exato inicial. Exemplos conceituais, não copy final: Applications available; Limited availability; Applications temporarily paused; Founding 100 closed. Backend conhece capacidade exata; display não reserva vaga. Contador exato futuro exige avaliação específica, fonte autoritativa, atualização confiável, justificativa de experiência e ausência de promessa ordinal.
