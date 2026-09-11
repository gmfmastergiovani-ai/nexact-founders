# NF-02 — Admission Flow

**OPERATIONAL SPECIFICATION — HUMAN PARAMETERS PENDING**. [Domain](NF-02-membership-domain.md), [invariantes](NF-02-numbering-integrity.md), [decisões](NF-02-open-decisions.md).

## Fluxo e experiência

| Momento | Registro / efeito | Mensagem conceitual |
|---|---|---|
| Interest | Interest record separado, sob Legal Gate; sem hold/identidade/número/entitlement | “Tenho interesse.” |
| Application | Candidatura criada/submetida; source PUBLIC_APPLICATION ou INVITATION | “Candidatura recebida.” |
| Invitation | Convite não é admissão; aceite cria/vincula application | “Você foi convidado a se candidatar.” |
| Review | Mesma política versionada para ambos; evidência/decisão | “Sua candidatura está em análise.” |
| Eligible | Elegibilidade aprovada, aguarda seleção/capacidade; sem ordinal | “Candidatura aprovada. A admissão depende de disponibilidade e conclusão dos requisitos.” |
| HOLD | Capacidade temporária, sem número, expiração clara | “Conclua sua admissão até o prazo informado.” |
| Ready | Requisitos completos e hold válido, pronto para tentar commit | “Requisitos concluídos; aguardando confirmação da admissão.” |
| Admitted | Commit confirmado e retorno canônico | “Você agora é NEXACT FOUNDER · XXX/100.” |
| Sem capacidade / expirado | Estado coerente, sem promessa de ordem | “Não foi possível concluir nesta tentativa; consulte o status da candidatura.” |

Nenhuma mensagem é publicada aqui. READY_FOR_ADMISSION é projeção de application+requirements+hold, não garantia irrevogável; revalidar no commit. Interesse/convite/compra não conferem prioridade ordinal.

## Elegibilidade, seleção e capacidade

Elegibilidade de pessoa separada de prioridade de seleção; capacidade é gate de reserva, não reprovação de aptidão. Sem vaga, candidato pode permanecer ELIGIBLE/aguardando seleção.

Framework candidato NF02-OD-07: fit profissional/produto relevante (sem profissão obrigatória/compra), interesse/disponibilidade de feedback útil (sem trabalho obrigatório ou promessa futura penalizante), compatibilidade técnica somente quando necessária ao escopo do piloto, integridade/aceite verificável. Critérios objetivos, reason codes, evidências mínimas e mesma régua por origem. Não inventar quotas, score ou lista final. Critérios e verificação de pessoa requerem decisão humana/Legal Gate.

NF02-OD-01 recomenda FIFO após elegibilidade (eligible_at backend+desempate estável application_id), como prioridade de oferta de capacidade, não Founder Number. Elegibilidade deve ser datada ao final de avaliação equivalente, com mudanças registradas; convite não fura fila. Seleção usa política homologada/versão; sem política aprovada, não rodar fila em produção.

## createCapacityHold(candidate)

Entrada: application_id, generation_id, actor, idempotency_key, expected_version; identidade obtida da aplicação verificada, nunca aceita como titular arbitrário do cliente.

1. Autenticar/autorizar escopo antes de revelar estado ou resultados.
2. Resolver OperationRecord por chave+escopo; fingerprint divergente → IDEMPOTENCY_CONFLICT; mesmo sucesso → resultado existente, sem novo prazo.
3. Iniciar unidade transacional; obter coordenação exclusiva da geração e locks necessários em ordem fixa.
4. Avaliar tempo autoritativo backend, materializar/reconciliar expiração relevante, validar generation OPEN/janela piloto, aplicação ELIGIBLE e pessoa verificada/não admitida.
5. Validar seleção autorizada e limites piloto; se hold válido já existir para pessoa, retornar referência canônica sem criar outro, mesmo com outra chave; proteger privacidade.
6. Se free≤0 → NO_CAPACITY, sem mutação de posição. Caso contrário criar hold ACTIVE sem ordinal, created_at/expires_at/policy_version e eventos/resultados na mesma transação.
7. Commit e resposta com hold_id/prazo/estado; nenhuma identidade Founder ou número.

NF02-OD-02 recomenda48h, mas duração final **TBD / PENDING HUMAN DECISION**. Não utilizar48h como default ativo antes de homologação. NF02-OD-03 recomenda uma extensão administrativa excepcional de até24h enquanto ainda ativo, limite absoluto72h desde criação original; valores propostos, não aprovados. Expirado não ressuscita: nova seleção/novo hold/novo operation_id conforme capacidade/política.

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

Participante admitido é Founder real e consome número. NF02-OD-05 recomenda limite por capacidade operacional, não tamanho inventado: orçamento explícito por janela, limitado por capacidade restante, suporte disponível e observabilidade comprovada. Definir admission_budget e holds dentro da mesma janela, sem sobre-reservar orçamento. Piloto encerrado/pausado não renumera nem libera histórico.

Registrar janela, A_pilot acumulado, holds válidos piloto, fila, tempo de review, taxa de abandono, falhas/retries e suporte; não presumir SLA ou meta sem decisão. Sem produção/teste compartilhando geração real: testes futuros usarão dados sintéticos isolados, nunca números “temporários” reais.

Página pública: NF02-OD-04 recomenda apenas disponibilidade, com timestamp/ressalva de confirmação no backend; contador exato/faixa/nenhum comparados no pacote humano. Nenhum display reserva vaga.
