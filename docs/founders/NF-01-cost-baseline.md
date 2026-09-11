# NF-01B — Cost Baseline

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

Cálculos/estados de preços e Vectorizer abaixo pertencem ao baseline anterior. Valores vigentes, cenários e direção atual estão nas referências acima; dados reais continuam pendentes.

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

## Atualização NF-01C

[Política humana vigente](NF-01C-human-commercial-policy.md): margem principal sobre NetRevenue, TARGET60/PASS50/CONDITIONAL40. [Parâmetros controlados](NF-01C-controlled-cost-parameters.md) estabelecem nomes vigentes e sensibilidades. Custos reais continuam UNKNOWN; inventário e Fully Loaded abaixo preservados. Referências a denominador/threshold ilustrativo ou pendente abaixo são históricas.

Data: 2026-09-11. **MARGIN_MODEL_READY_FOR_HUMAN_INPUT**. Inputs do NF-01A e continuação humana das seções 18–31 preservados. Valores mensais BRL são modelagem, nunca oferta. Não foram fornecidos extratos, contratos de cobrança, faturas de infraestrutura ou medições de suporte; nenhum custo real foi estimado como fato.

## Proveniência e unidades

| Classe | Critério | Aplicação |
|---|---|---|
| ACTUAL | Evidência operacional verificável, período e fonte | Nenhum custo monetário real disponível nesta revisão |
| HUMAN-PROVIDED | Input explícito do proprietário | Preços NF-01A; FD20/25/30/35; gates 40/50/60 e shocks solicitados |
| DERIVED | Cálculo com linhagem dos inputs | Preço Founder e limites condicionais; não prova de custo real |
| ILLUSTRATIVE | Hipótese identificada para sensibilidade | Shock unitário de R$1; cenários tributários simbólicos |
| UNKNOWN | Ausência de valor/evidência | Impostos, taxas, consumo, suporte e alocação fixa |

Compatibilidade com registro anterior: FACT só se torna ACTUAL quando houver evidência operacional; HUMAN_DECISION/INPUT pode ser HUMAN-PROVIDED sem homologação comercial; ASSUMPTION é ILLUSTRATIVE; UNKNOWN permanece null, nunca zero. DERIVED mantém fonte e limitações dos inputs.

Cada custo deve registrar cost_id, produto/base/add-on, unidade (usuário, assento, uso ou transação), período, moeda, função de incidência, faixa de capacidade, fonte/data, classe, responsável e regra de compartilhamento. Preço é mensal por unidade comercial candidata; assentos definitivos seguem pendentes.

## Inventário de custo e responsabilidade de coleta

| Categoria | Exemplos / driver | Classe monetária atual | Tratamento |
|---|---|---|---|
| FIXED | Desenvolvimento, ferramentas, domínio, administração e operação-base | UNKNOWN | Separar investimento e despesa recorrente por horizonte |
| FIXED | Infraestrutura-base compartilhada | UNKNOWN | Não repetir integralmente em cada usuário ou módulo |
| VARIABLE | Impostos e cobrança percentual/fixa por transação | UNKNOWN | Deduções D da receita; não repetir em C |
| VARIABLE | ProcessingCostPerUser, StorageCostPerUser | UNKNOWN | Uso medido × tarifa; curvas/limites especialmente Vectorizer |
| VARIABLE | ThirdPartyCostPerUser, API/IA, distribuição | UNKNOWN | Identificar execução local/remota e licença; ausência de evidência não é custo zero |
| VARIABLE | MonthlyInfrastructurePerUser | UNKNOWN | Parcela incremental além da base, por consumo/assento |
| VARIABLE | SupportCostPerUser | UNKNOWN | Frequência × tempo × custo incremental, onboarding separado |
| SEMI-VARIABLE | Degraus de infraestrutura e contratação/capacidade de suporte | UNKNOWN | Custo marginal ao cruzar faixa, com capacidade ociosa e cenário de pico |

Engineering coleta infraestrutura/uso/terceiros; Finance deduções, custos e horizonte; Support demanda/capacidade; proprietário decide critérios. São papéis sugeridos, não designação de pessoas.

C_base + soma(C_addon) + C_shared_incremental + C_support define C_bundle, com cost_id único. Shared não pode ser contado na base e novamente em cada add-on. Nenhuma economia de bundle é presumida. Assentos adicionais podem ampliar uso e suporte; preço adicional não determina custo adicional.

## Contribution versus Fully Loaded

F = FounderPrice arredondado; D = tributos + taxas + outras deduções de receita; N = F − D; C = custos incrementais de servir, excluídas deduções D.
Contribution = N − C.

FullyLoadedResult = Contribution − AllocatedFixedCost. **FIXED COST ALLOCATION = NOT YET DETERMINED**. Alocar somente após definir horizonte, volume e driver sustentado (capacidade, horas ou unidades); não forçar rateio igual para produzir reprovação artificial. Cobertura global = soma das contribuições das unidades pagas − custos fixos incrementais do programa, sem duplicar rateio. As 100 posições históricas não equivalem a 100 pagantes. Contribuição positiva não demonstra cobertura do investimento ou lucro corporativo.

## Parâmetros e impostos

PaymentFeeRate = q; PaymentFixedFee = f por transação; TaxRate = t; demais deduções = o; taxas reais UNKNOWN. Quando bases forem F e funções lineares, D = F(t+q)+f+o e N = F(1−t−q)−f−o. Não aplicar essa forma se incidência, tributação ou tarifas forem diferentes: substituir por funções documentadas.

| Cenário de sensibilidade | Receita disponível | Uso |
|---|---|---|
| Limite antes de deduções | F | Limite superior, não cenário fiscal real de taxa zero |
| Taxa simbólica tL, cobrança q/f | F(1−tL−q)−f−o | ILLUSTRATIVE; valor tL UNKNOWN |
| Taxa simbólica tT, cobrança q/f | F(1−tT−q)−f−o | ILLUSTRATIVE; tL ≤ tT ≤ tH |
| Taxa simbólica tH, cobrança q/f | F(1−tH−q)−f−o | ILLUSTRATIVE; não representa regime tributário |

Cada aumento de 1 ponto percentual em t ou q reduz N e teto bruto em 0,01F; teto líquido no gate m cai 0,01F(1−m). Não se escolheu regime, provedor ou taxa aplicável.

## Payment Fee Sensitivity

Mensal: taxa anual de 12 cobranças constantes = 12qF + 12f. Futuro anual equivalente, sem desconto: A=12F e taxa de uma cobrança = qA+f, supondo mesma tarifa; diferença analítica 11f. Tarifas reais podem diferir; não há plano anual aprovado. Parcelamento, antecipação, inadimplência e reembolso exigem modelagem própria.

Shock ILLUSTRATIVE de taxa fixa R$1 por cobrança reduz contribuição em R$1: equivale a 7,73% de Vectorizer FD35 (12,94), 1,71% de PRO 2D (58,44) e 0,67% de B11 (149,24). Cobrança agrupada usa f uma vez por transação; não subtrair f por componente e no bundle novamente.

## Support Sensitivity e break-even

S_LOW, S_TYPICAL, S_HIGH são parâmetros UNKNOWN, com 0 ≤ S_LOW ≤ S_TYPICAL ≤ S_HIGH, a preencher por frequência de contatos × tempo × custo incremental. Não são valores reais inventados. Para C0 = custos de servir sem suporte:

| Nível | Contribution | Folga no gate bruto m | Folga no gate líquido m |
|---|---|---|---|
| LOW | N−C0−S_LOW | N−C0−S_LOW−mF | N(1−m)−C0−S_LOW |
| TYPICAL | N−C0−S_TYPICAL | N−C0−S_TYPICAL−mF | N(1−m)−C0−S_TYPICAL |
| HIGH | N−C0−S_HIGH | N−C0−S_HIGH−mF | N(1−m)−C0−S_HIGH |

SupportBreakEvenPerUser = N−C0. Suporte máximo que preserva gate bruto = N−mF−C0; líquido = N(1−m)−C0. Valor negativo significa inviável mesmo sem suporte, não custo permitido zero. Antes de deduções/outros custos, tetos de suporte são apenas os limites da [matriz](NF-01-cost-ceiling-matrix.md). Um real extra de suporte tem mesmo efeito unitário que f, mas recorrência e drivers distintos. Degrau de equipe deve ser testado no cenário que o aciona, sem confundir salário fixo já incorrido com novo custo incremental.
