# NF-02 — Open Human Decisions

**7 decisões operacionais PENDING**. Não reabrem as21 ODs NF-00 nem políticas NF-01. Recomendação não é homologação. Infra transacional/constraints são requisitos técnicos propostos, não escolha de tecnologia.

## D01 — Selection Priority

Question: como oferecer capacidade quando elegíveis excedem vagas?
- FIFO após elegibilidade: transparente e auditável; revisão mais lenta pode afetar posição.
- Review priority: agiliza casos úteis, mas exige critérios explícitos e risco de opacidade.
- Cohort selection: compara conjunto na mesma janela, com espera e maior carga.
- Hybrid: janela/coorte com desempate FIFO, flexível mas mais complexo.

**Recommendation: FIFO após elegibilidade**, eligible_at backend e desempate estável application_id, com fila comum convite/público. Review deve usar mesma régua e prazo operacional posteriormente definido; registrar revisões. Define prioridade de HOLD, nunca ordinal; número segue commit. Dependência D07. **Human Decision: PENDING**.

## D02 — HOLD Duration

| Opção | Experiência / urgência | Abandono / recuperação / capacidade / suporte |
|---|---|---|
| 24h | Rápido, urgência alta | Libera cedo mas aumenta expiração/recontato, limita fusos/rotina |
| 48h | Equilíbrio proposto para concluir requisitos | Capacidade retida moderadamente, suporta recuperação sem longa espera |
| 72h | Mais flexível | Menos pressão, porém bloqueia fila por mais tempo e pode postergar abandono |

**Recommendation:48h**, contado da criação, horário exibido com timezone; motivação qualitativa, sem dados empíricos de abandono. Valor final **TBD** até homologação. Não contar da abertura do e-mail porque poderia virar hold infinito. Dependências D01/D05. **Human Decision: PENDING**.

## D03 — HOLD Renewal

Alternativas: sem renovação (simples, menos tolerante a incidentes); uma extensão limitada (recupera casos justificados); intervenção administrativa aberta (flexível, risco de privilégio/hold infinito).

**Recommendation: uma extensão administrativa excepcional de até24h, somente ACTIVE antes da expiração, teto absoluto72h desde criação**, reason e versão, sem reset por replay. Assume D02=48h; se duração aprovada diferir, reavaliar teto em conjunto. Sem ressurreição de EXPIRED; novo hold depende de fila/capacidade. Dependências D02/D06. **Human Decision: PENDING**.

## D04 — Capacity Display

Exato: transparência, mas snapshots/races e H volátil podem confundir reserva com número.
Faixa: menos volatilidade, mas menos precisão.
Apenas disponibilidade: informa possibilidade de candidatura sem falsa precisão.
Nenhum contador: mínimo risco de desatualização, menos transparência.

**Recommendation: apenas disponibilidade operacional**, com atualização/timestamp e aviso de confirmação final no backend. Não prometer número/vaga nem criar falsa escassez. Não mostrar ordinal futuro. Disponibilidade deve considerar geração/janela, não apenas free>0; candidatura pode existir sem capacidade imediata conforme política. **Human Decision: PENDING**.

## D05 — Pilot Sizing / Window

Fixed small cohort: simples, número sem base pode exceder suporte.
Percentage of100: fácil calcular, fraca ligação com operação.
Operational capacity based: liga orçamento a suporte/revisão/observabilidade, exige evidência.

**Recommendation: operational capacity based**, admission_budget por janela e orçamento de holds, limitado pela capacidade global. Quantidade e janela **TBD**; justificar com capacidade de atendimento e prontidão, não inventar “primeiros10”. Admitidos são reais, ordem contínua, sem posições descartáveis. Dependências D01/D02/D07 e gates de operação. **Human Decision: PENDING**.

## D06 — Administrative Exceptions / Second Review

Alternativas: nenhum override; comandos limitados com auditoria; override amplo.
**Recommendation: comandos limitados de recuperação/revisão, reason obrigatório e segunda pessoa para atos sensíveis** (encerramento, vínculo/identidade, exceção de seleção/processo). Sem permissão de violar invariantes, escolher número, transferir/reutilizar ou ampliar geração. Equipe pequena pode aguardar revisor, não pular controle. Definir quais papéis reais aprovam antes de operar. Dependência Legal Gate; não substitui regras estruturais. **Human Decision: PENDING**.

## D07 — Eligibility Criteria / Person Verification

Framework candidato: fit profissional/produto, interesse de feedback, compatibilidade quando relevante ao piloto e integridade/aceites. Alternativas: checklist objetivo versionado com evidência mínima; score ponderado; avaliação discricionária ampla.
**Recommendation: checklist versionado, sem score/quotas**, reviewer e reason codes; comprovação proporcional sob Legal Gate. Aprovar critérios concretos e método mínimo de resolver PF canônica/aliases antes da operação. Convites usam mesma régua; capacidade separada de aptidão. Não inventar profissão obrigatória, dado pessoal exigido ou penalidade por recusar teste. Dependência Legal Gate. **Human Decision: PENDING**.

## Ordem e gates

Homologar D07→D01→D02+D03→D05→D06→D04; D06 deve estar operacional antes de aplicar qualquer extensão/exceção. Ordem é revisão, não execução. Critérios D07 e duração D02 bloqueiam operações reais respectivas; não bloqueiam documentar o domínio.

Legal Gate, responsáveis nomeados, política de evidência/recurso e prontidão operacional continuam requisitos de implantação. Datas, quotas de rate limit e tecnologia são detalhamento posterior, não decisões humanas inventadas neste pacote. Nenhum valor recomendado está ativo.
