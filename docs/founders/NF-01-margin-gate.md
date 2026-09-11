# NEXACT Founder Margin Gate

## Decisão humana vigente NF-01F — consolidada

**UNIVERSAL FD35 — CONDITIONALLY APPROVED COMMERCIAL DIRECTION**, para produtos expressamente elegíveis. Oferta real depende de **REAL COST MARGIN VALIDATION**; não há autorização de lançamento. FD35 é PRIMARY FOUNDER DISCOUNT CANDIDATE; FD30/25/20 são CONTINGENCY SCENARIO. [Homologação completa](NF-01F-universal-fd35-homologation.md), [consolidado](NF-01-commercial-model-consolidated.md) e [Real Cost Pack](NF-01-real-cost-validation-pack.md). Política de margem inalterada; afirmações anteriores de ausência de homologação da direção são históricas. TARGET/PASS reais podem avançar financeiramente; CONDITIONAL exige aprovação específica para CONDITIONAL_APPROVED; FAIL não libera oferta sem nova decisão. Vectorizer MARGIN WATCH; Matrix fallback.

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

Cálculos/estados de preços e Vectorizer abaixo pertencem ao baseline anterior. Valores vigentes, cenários e direção atual estão nas referências acima; dados reais continuam pendentes.

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

## NF-01D — aplicação ilustrativa

[Dashboard FD35](NF-01D-decision-dashboard.md) e [192 resultados S1/S2/S3](NF-01D-cost-scenarios.md) aplicam a política NF-01C sem alterá-la. TARGET/PASS/CONDITIONAL/FAIL nesses documentos são gates simulados de ILLUSTRATIVE PLANNING ASSUMPTION. Custos reais continuam necessários; nenhum MARGIN GATE FINAL CLEARED. O estado factual INSUFFICIENT_DATA abaixo não conflita com classificação numérica de hipótese. LEGAL GATE — PENDING FINAL VALIDATION.

## Estado vigente NF-01C

Conclusão documental: **APPROVED FOR NF-01 MODELING**. [Proteção, revisão e Founder Margin Erosion Alert](NF-01C-margin-policy.md) completam o gate; alerta é conceito documental, não automação. [Parâmetros finais](NF-01C-human-commercial-parameters.md) registram pendências reais.

**HUMAN COMMERCIAL POLICY INPUT**: ContributionMargin=Contribution/NetRevenue; TARGET ≥60%, PASS ≥50% e <60%, CONDITIONAL ≥40% e <50%, FAIL <40%. Mínimo ordinário 50%; TARGET também o satisfaz. [Política e precedência completas](NF-01C-human-commercial-policy.md).

Denominador e thresholds deixaram de ser UNKNOWN. Custos reais não: [64 linhas reavaliadas](NF-01C-discount-evaluation.md) permanecem INSUFFICIENT_DATA — COST CEILING KNOWN. CONDITIONAL requer justificativa; não é aprovação automática. TARGET/PASS financeiro tampouco homologa desconto ou lançamento.

**Os blocos NF-01B/NF-01A abaixo são históricos.** Suas afirmações sobre threshold/denominador abertos e regra antiga de CONDITIONAL foram substituídas pela política NF-01C. A métrica sobre FounderPrice é apenas comparação histórica; Fully Loaded é complementar.

## Atualização vigente NF-01B — 2026-09-11

**MARGIN GATE RECOMMENDATION: INSUFFICIENT_DATA**. 40%, 50%, 60% são **MARGIN GATE MODELING SCENARIOS**, não thresholds homologados. Não há evidência de custos/risco/volume/cobertura fixa para recomendar 40/50/60 ou outro valor corporativo.

[Cost Baseline](NF-01-cost-baseline.md) separa D (deduções de receita) de C (servir incremental). F=preço Founder; N=F−D; Contribution=N−C.
- Métrica histórica bruta: Contribution/F; Cmax=N−mF.
- Métrica líquida adicional proposta: Contribution/N, N>0; Cmax=N(1−m).
- Diferença entre tetos = mD. O denominador deve constar da homologação.
- N≤0 impede margem líquida válida para este gate; contribuição negativa é falha demonstrada. Free tem percentual indefinido.
- Tetos antes de deduções em [64 linhas / 192 limites](NF-01-cost-ceiling-matrix.md); suporte e impostos parametrizados no baseline.
- O K histórico abaixo inclui fixos de cobrança e servir; na decomposição nova K=f+o+C se a função linear for válida. Não subtrair f duas vezes.

**FOUNDER DISCOUNT RECOMMENDATION: INSUFFICIENT_DATA**. [FD35](NF-01-fd35-stress-test.md) não foi reprovado por falta de dados nem homologado por preço atrativo. Buscar maior desconto sustentável por escopo após custos reais e [stress](NF-01-long-term-stress.md). Mesma precedência FAIL/INSUFFICIENT_DATA/CONDITIONAL/PASS abaixo preservada; comparar custos com cenários 40/50/60 não libera PASS corporativo.

Estado atual: 64 combinações pagas continuam INSUFFICIENT_DATA. Readiness PRO 3D e Legal Gate independentes. Trecho NF-01A abaixo é histórico quanto à ausência de tetos numéricos: agora há limites superiores pré-deduções, mas nenhum teto efetivo validado sem D e métrica escolhida.

NF-01. Status do framework: **PROPOSED FOR HUMAN REVIEW**. Resultado atual de todas as linhas candidatas: **INSUFFICIENT_DATA**. Não equivale a aprovação corporativa de threshold.

## Atualização NF-01A — preço resolvido, gate não liberado

Os [inputs humanos](NF-01-pricing-modeling-inputs.md) resolvem preço-modelo BRL mensal, não preço comercial final. **64 combinações pagas** (cinco linhas individuais + 11 bundles, quatro descontos) continuam INSUFFICIENT_DATA por custos, tributos, taxas, suporte, consumo, assentos e m ausentes. Quatro cálculos Free são zero; margem percentual NOT_APPLICABLE e viabilidade de servir o Free não demonstrada.

Para valores monetários usar F = ROUND_HALF_UP(P(1−d),2). Então Kmax = F(1−r−m) e Headroom = F(1−r−m)−K, se linearidade válida. dmax contínuo abaixo é fronteira analítica aproximada para preços monetários: revalidar cada cenário discreto após arredondamento, nunca arredondar dmax para aprovar desconto. Em PRO 2D FD35, Kmax = **58,44(1−r−m)**; PRO 3D **77,94(1−r−m)**; B11 **149,24(1−r−m)**. Não são limites numéricos conhecidos sem r e m.

PRO 3D e bundles associados mantêm **PRO 3D COMMERCIAL READINESS GATE — PENDING**, independente de eventual PASS financeiro futuro.

## Objeto e inputs

Avaliar produto/plano/versão/escopo, cada FD20/FD25/FD30/FD35 e condições de uso/suporte/custo. Usar [fórmulas canônicas](NF-01-commercial-model.md). Resultado deve carregar evidências, data, versão, parâmetros, responsável e motivo.

**MINIMUM ACCEPTABLE CONTRIBUTION MARGIN — OPEN PARAMETER**: m. NEXACT ainda deve homologar métrica/denominador (aqui Contribution / FounderPrice), limiar e eventual diferenciação por escopo. Outros parâmetros abertos: horizonte, cenários obrigatórios de stress, reserva de segurança, materialidade e cobertura dos custos fixos do programa. Não são novas ODs NF-00.

## Classificação proposta e precedência

| Estado | Critério objetivo proposto | O que permite |
|---|---|---|
| FAIL | Dados válidos demonstram contribuição negativa, ou violação de mínimo/critério de stress já homologado | Rejeitar a configuração analisada; não rejeitar automaticamente o produto inteiro |
| INSUFFICIENT_DATA | Sem falha comprovada, falta preço/custo/unidade, threshold, evidência ou stress exigido para concluir | Solicitar dados; não tratar como CONDITIONAL/PASS |
| CONDITIONAL | Dados e critérios aprovados permitem demonstrar viabilidade somente em limites mensuráveis/documentados; controle ainda precisa ser comprovado/implantado | Revisar condição específica; não lançar até fechamento das condições |
| PASS | Dados completos/validados, m homologado, contribuição não negativa e margem ≥ m em todos os cenários exigidos para escopo; controles/condições necessários demonstrados | Submeter recomendação comercial à homologação; não libera Legal Gate ou lançamento |

Precedência: falha demonstrada pode coexistir com lacunas (registrar ambas); ausência de parâmetro crítico jamais produz PASS. Contribuição negativa é perda incremental demonstrada, não threshold positivo inventado; eventual subsídio estratégico seria decisão separada e não PASS silencioso. Se nada puder ser calculado, **INSUFFICIENT_DATA**, não FAIL.

CONDITIONAL não é rótulo para “faltam todos os dados”. Exemplo sem valores: cenário ilimitado falha, limite de uso validado passa m mas medição/enforcement ainda não estão comprovados. Documentar configuração limitada e risco residual, sem homologar o limite por inferência.

## Sensibilidade ao threshold — sem escolher m

Para margem observada M, com demais critérios satisfeitos:

| Relação | Resultado financeiro isolado |
|---|---|
| m < M | Passa teste de margem; folga M − m |
| m = M | Passa no limite, sem folga para custo adicional |
| m > M | Falha |
| m UNKNOWN | INSUFFICIENT_DATA, mesmo com M calculável |

Com custos fixos por unidade K e deduções proporcionais r, **somente quando sua linearidade for comprovada**:
FounderPrice = P(1−d); Contribution = P(1−d)(1−r)−K; M = 1−r−K/[P(1−d)].

r contém apenas custos comprovadamente proporcionais ao FounderPrice; K reúne deduções fixas por unidade e custos incrementais restantes, sem dupla contagem. Não aplicar essa simplificação a tarifas progressivas, impostos não lineares ou consumo dependente de preço sem remodelar.

```text
Kmax(d,m) = P × (1−d) × (1−r−m)
Headroom = Contribution − m × FounderPrice
dmax = 1 − K / [P × (1−r−m)]
```

dmax vale apenas com P>0, K≥0 e 1−r−m>0. Se 1−r−m<0, não há viabilidade com K≥0 e receita positiva; se igual a zero, somente K=0 atinge o limite, sem folga. dmax<0 indica que nem desconto zero passa; dmax≥1 não autoriza receita zero (margem indefinida), oferta gratuita ou desconto acima dos cenários por inferência.

| Cenário | Custo K máximo compatível com m |
|---|---|
| FD20 | 0,80P(1−r−m) |
| FD25 | 0,75P(1−r−m) |
| FD30 | 0,70P(1−r−m) |
| FD35 | 0,65P(1−r−m) |

Isto mostra como qualquer threshold altera o resultado sem atribuir valor corporativo a m. Cada aumento Δm reduz Kmax em FounderPrice × Δm.

Sob os mesmos P,r,K e m, com 1−r−m>0, FD35 falha e FD30 passa exatamente quando:
**0,65P(1−r−m) < K ≤ 0,70P(1−r−m)**.
Se K ≤ 0,65P(1−r−m), os quatro passam apenas esse teste estático; stress e gate completo ainda necessários. Se K > 0,80P(1−r−m), nenhum dos quatro passa esse teste. Estes são resultados algébricos, não diagnóstico de produto real.

## Registro de aplicação por linha

Campos obrigatórios: product/plan/version, evidence_refs, scope, currency, period, P, d, deductions, incremental costs, m, Contribution, M, Headroom, stress_required, stress_results, operational controls, status, reason, unresolved_data, reviewer, reviewed_at.

Aplicação atual: preços-modelo NF-01A disponíveis para escopos informados, mas custos e m ausentes → todas as linhas da [Matrix](NF-01-founder-discount-matrix.md) **INSUFFICIENT_DATA** nos quatro cenários. Nenhum threshold foi aprovado.

## Gate por produto versus programa

Contribuição unitária positiva não basta para sustentabilidade global. Calcular OperationalContribution e cobertura dos custos fixos incrementais do programa, considerando volume real/cenários sustentados, sem presumir 100 assinantes. Não usar CAC/churn/LTV fictícios como compensação para prejuízo. Horizonte, adoção, recorrência e investimento seguem DATA REQUIRED.

Legal Gate continua independente. Produtos com IA, armazenamento, processamento, terceiros ou uso variável exigem curvas/cotas e stress próprios; produto local ainda pode ter suporte, distribuição e custos de identidade/licenciamento.
