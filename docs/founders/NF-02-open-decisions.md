# NF-02 — Open Human Decisions

**7/7 HOMOLOGATED — 0 PENDING**, por instrução humana NF-02H em 2026-09-11. IDs preservados; D01–D07 são apenas rótulos históricos. Alternativas, contextos e recomendações abaixo representam o pacote anterior à homologação; trechos TBD/PENDING nessas análises não são o estado vigente. A seção Human Decision de cada ficha e o [registro vigente](NF-02-decision-register.md) prevalecem. O refinamento A+ de NF02-OD-01 substitui eligible_at por ready_for_admission_at.

## NF02-OD-01 — Selection Priority

### Question

Como oferecer capacidade quando elegíveis excedem posições disponíveis?

### Context

Convite e candidatura pública compartilham elegibilidade; prioridade de seleção não define ordinal.

### Option A

FIFO após elegibilidade: transparente/auditável; tempo de revisão pode afetar ordem.

### Option B

Review priority: flexível, mas depende de critérios explícitos para evitar privilégio opaco.

### Option C

Cohort selection: comparação conjunta por janela, com maior espera/carga.

### Option D

Hybrid: coorte/janela com desempate FIFO; maior complexidade.

### Recommendation

FIFO após elegibilidade, eligible_at backend e desempate estável application_id; fila comum.

### Why

Preserva transparência sem confundir fila com número; review usa mesma régua e mudanças registradas.

### Product Impact

MEDIUM

### Operational Impact

HIGH

### Security / Integrity Impact

MEDIUM

### Reversibility

MODERATE

### Dependencies

NF02-OD-07. Congelar regra antes de selecionar a primeira coorte; mudança futura prospectiva com impacto na fila documentado.

### Human Decision

**HOMOLOGATED — OPTION A+**, 2026-09-11. Ready-for-Admission FIFO. ready_for_admission_at após elegibilidade e requisitos prévios; desempate application_id estável. Não eligible_at/Interest List.

## NF02-OD-02 — HOLD Duration

### Question

Qual prazo de reserva finita deve ser adotado?

### Context

Prazo NF-00 permanece TBD; expiração libera apenas capacidade.

### Option A

24h: liberação rápida e urgência alta; maior risco de abandono/recontato.

### Option B

48h: equilíbrio entre rotina, recuperação e retenção de capacidade.

### Option C

72h: flexibilidade maior, mas bloqueia fila por mais tempo.

### Recommendation

48h desde a criação; horário exibido com timezone. Valor final TBD.

### Why

Equilíbrio qualitativo, não estimativa empírica; contar da abertura de mensagem permitiria prazo indefinido.

### Product Impact

MEDIUM

### Operational Impact

HIGH

### Security / Integrity Impact

MEDIUM

### Reversibility

MODERATE

### Dependencies

NF02-OD-01 e NF02-OD-05. Revisar junto ao orçamento piloto; recomendações acopladas não significam aprovação circular.

### Human Decision

**HOMOLOGATED — OPTION B**, 2026-09-11. 48h HOLD. Prazo desde hold_created_at; retry não reinicia.

## NF02-OD-03 — HOLD Renewal

### Question

Permitir renovação e sob quais limites?

### Context

Replay não renova prazo; terminais não podem ressuscitar.

### Option A

Nenhuma renovação: simples, menos tolerante a incidentes.

### Option B

Uma extensão limitada: permite recuperação com teto controlado.

### Option C

Intervenção administrativa aberta: flexível, mas risco de privilégios e HOLD indefinido.

### Recommendation

Uma extensão administrativa excepcional de até24h, somente ACTIVE antes da expiração, teto absoluto72h desde criação.

### Why

Mantém capacidade finita e permite recuperação auditada; reason e versão obrigatórios. Assume duração48h; se ela mudar, revisar o teto. EXPIRED exige novo hold/seleção/capacidade.

### Product Impact

MEDIUM

### Operational Impact

HIGH

### Security / Integrity Impact

HIGH

### Reversibility

MODERATE

### Dependencies

NF02-OD-02 e NF02-OD-06. Nenhuma extensão ativa antes de homologação.

### Human Decision

**HOMOLOGATED — OPTION B+**, 2026-09-11. Uma extensão administrativa. Até +24h, máximo 72h da criação original; somente antes de expirar, uma vez, com ator/reason/audit.

## NF02-OD-04 — Capacity Display

### Question

Qual informação de capacidade mostrar futuramente ao público?

### Context

Snapshot não reserva vaga; H muda por expiração e consumo.

### Option A

Contador exato: transparência, mas races/volatilidade e confusão entre reserva e número.

### Option B

Faixa: reduz oscilação, perde precisão.

### Option C

Apenas disponibilidade: informa estado operacional sem falsa precisão.

### Option D

Oculto: reduz desatualização aparente, mas informa menos.

### Recommendation

Apenas disponibilidade operacional, com atualização/timestamp e confirmação final no backend.

### Why

Evita prometer ordinal ou criar falsa escassez; considerar geração e janela, não apenas free>0. Nenhuma página implementada.

### Product Impact

MEDIUM

### Operational Impact

MEDIUM

### Security / Integrity Impact

LOW

### Reversibility

EASY

### Dependencies

NF02-OD-05 para refletir janelas. Não bloqueia invariantes; definir antes de publicar.

### Human Decision

**HOMOLOGATED — OPTION C**, 2026-09-11. Availability status. Sem contador ordinal exato inicial; exemplos não são copy final.

## NF02-OD-05 — Pilot Sizing / Window

### Question

Como definir orçamento e janela do Controlled Pilot?

### Context

Cada admitido é Founder real; piloto não tem posições descartáveis.

### Option A

Coorte pequena fixa: simples, mas número sem evidência pode superar suporte.

### Option B

Percentual de100: fácil calcular, pouco relacionado à capacidade operacional.

### Option C

Capacidade operacional: liga orçamento a revisão/suporte/observabilidade e exige evidência.

### Recommendation

Capacidade operacional, com admission_budget e orçamento de holds por janela; quantidade/janela TBD.

### Why

Limitar pela capacidade global e evidência de suporte; não inventar primeiros10, quotas profissionais ou janela definitiva.

### Product Impact

HIGH

### Operational Impact

HIGH

### Security / Integrity Impact

MEDIUM

### Reversibility

MODERATE

### Dependencies

NF02-OD-01, NF02-OD-02, NF02-OD-07 e gates de operação. Método/orçamento futuro é ajustável; admissões já feitas são irreversíveis e não se desfazem ao reduzir piloto.

### Human Decision

**HOMOLOGATED — OPTION C+**, 2026-09-11. Operational capacity pilot. Dimensionar antes da execução; pequenos batches e pausas; admitidos são Founders definitivos.

## NF02-OD-06 — Administrative Exceptions / Second Review

### Question

Quais comandos administrativos e revisão independente permitir?

### Context

Exceção de processo não pode violar número/capacidade/identidade homologados.

### Option A

Inexistente: reduz risco de abuso, limita recuperação.

### Option B

Restrito: comandos de recuperação/revisão, reason/audit e segundo revisor para atos sensíveis.

### Option C

Override amplo: flexibilidade com risco alto; nunca pode burlar invariantes.

### Recommendation

Restrito, com reason obrigatório e segunda pessoa para encerramento, identidade/vínculo e exceções sensíveis de seleção/processo.

### Why

Reduz abuso e permite recuperação; equipe pode aguardar revisão, não dispensar controle. Nenhuma escolha de ordinal, transferência, reuso ou ampliação de100.

### Product Impact

MEDIUM

### Operational Impact

HIGH

### Security / Integrity Impact

HIGH

### Reversibility

DIFFICULT

### Dependencies

Legal Gate; NF02-OD-03 para extensão. Regras de controle podem mudar, mas fechamento/decisões já executadas têm efeitos duráveis; avaliar antes de operar.

### Human Decision

**HOMOLOGATED — OPTION B+**, 2026-09-11. Restricted override with hard invariant boundary. Reason/ator/instante/correlação/audit; SECOND REVIEW sensível; nunca violar invariantes.

## NF02-OD-07 — Eligibility Criteria / Person Verification

### Question

Quais critérios objetivos e evidências mínimas validar antes de admissão?

### Context

Framework proposto inclui fit/feedback/compatibilidade quando relevante/integridade; canonical person não é resolvida apenas por constraint.

### Option A

Checklist objetivo versionado, evidência mínima e reason codes.

### Option B

Score ponderado: padroniza ranking, mas exige pesos e justificativa não existentes.

### Option C

Avaliação discricionária ampla: flexível, maior risco de opacidade/desigualdade.

### Recommendation

Checklist versionado sem score/quotas, mesma régua por origem e comprovação proporcional sob Legal Gate.

### Why

Aprovar critérios concretos/método de PF canônica antes da operação, sem inventar documentos obrigatórios ou penalidade por recusar Beta. Capacidade separada de aptidão.

### Product Impact

HIGH

### Operational Impact

HIGH

### Security / Integrity Impact

HIGH

### Reversibility

DIFFICULT

### Dependencies

Legal Gate. NF02-OD-01 usa seu resultado; mudança prospectiva exige revisão de impacto, sem apagar histórico ou renumerar admitidos.

### Human Decision

**HOMOLOGATED — OPTION A+**, 2026-09-11. Versioned eligibility checklist. eligibility_policy_version e vigência; ELIGIBLE / NOT_ELIGIBLE / REVIEW_REQUIRED; mesma régua por origem.

## Ordem e Implementation Readiness

**READY_FOR_ARCHITECTURE**. Sete decisões homologadas e propagadas, zero pendentes. NF02-OD-07 foi tratada como predecessora lógica de NF02-OD-01. Dependências expressam acoplamento, não homologações pendentes. Parâmetros de execução (conteúdo vigente da checklist, janela/orçamento piloto, responsáveis) e gates não reabrem essas escolhas. NF-03 exige autorização separada e não foi iniciado.

## Technical Recommendations — não Human Decisions adicionais

Backend authority, unique constraints, idempotency_key, correlation_id, transaction boundary, coordenação e auditoria decorrem dos invariantes. São requisitos/recomendações técnicos documentados; não criar ODs para que o proprietário escolha nomes de coluna, banco, framework ou provedor neste marco. Estratégia concreta virá no NF-03 autorizado. Legal Gate, responsáveis nomeados, retenção/Termos e prontidão continuam gates, não novas ODs inventadas.
