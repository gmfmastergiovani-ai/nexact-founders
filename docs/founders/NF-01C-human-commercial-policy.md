# NF-01C — Human Commercial Parameters & Margin Policy

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

Cálculos/estados de preços e Vectorizer abaixo pertencem ao baseline anterior. Valores vigentes, cenários e direção atual estão nas referências acima; dados reais continuam pendentes.

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

Data: 2026-09-11. **HUMAN COMMERCIAL POLICY INPUT — APPROVED FOR NF-01 MODELING**. Fontes: instrução humana NF-01C, seções 1–19, continuação 20–25 e continuação final 26–37. Decisões anteriores preservadas. Escopo documental completo; **COMMERCIAL_POLICY_DEFINED_COST_DATA_REQUIRED**. [Índice de parâmetros e pendências](NF-01C-human-commercial-parameters.md), [proteção e revisão de margem](NF-01C-margin-policy.md) e [assentos](NF-01C-seat-policy.md) complementam este registro sem substituir suas decisões.

## Registro de decisões e limites

| Parâmetro | Estado vigente | Escopo |
|---|---|---|
| Denominador | APPROVED: Contribution / NetRevenue | Gate principal incremental |
| TARGET | ≥60% | Desejável |
| MINIMUM STANDARD MARGIN GATE | ≥50% | Aprovação comercial ordinária sujeita aos demais critérios |
| CONDITIONAL | ≥40% e <50% | Justificativa econômica e aprovação humana específica |
| FAIL | <40% | Não recomendar; exceção somente por nova decisão humana expressa |
| FD20/25/30/35 | MODELING INPUT ONLY | Preferir maior desconto razoavelmente sustentável; nenhum homologado |
| Principal Founder | HUMAN COMMERCIAL DIRECTION — APPROVED FOR MODELING | Desconto integral prioritariamente no assento principal |
| Adicionais | SEPARATE COMMERCIAL RULE REQUIRED | Sem herança automática de desconto integral |
| Best Eligible Price | HUMAN COMMERCIAL POLICY — APPROVED | Melhor preço final legitimamente elegível, não cumulativo |
| TAX MODEL | TBD / HUMAN INPUT REQUIRED | Regime, alíquota, incidência e enquadramento não informados |
| PAYMENT PROVIDER | TBD | Nenhum provedor selecionado |
| Custos incrementais reais | UNKNOWN | Necessários para classificar cada condição financeira |
| Promoções temporárias | Founder Benefit Protection preservada | Ao término, condição Founder volta a determinar preço aplicável |
| Vectorizer | LOW-TICKET ECONOMICS REVIEW | Comparar V1/V2/V3/V4 sem rejeição automática por ticket |
| Infraestrutura | DATA REQUIRED | Inventário compartilhado/fixo versus incremental preparado |
| Fully Loaded | Complementar; alocação NOT YET DETERMINED | Não substituir contribuição por rateio arbitrário |

Preços humanos BRL/mês preservados: Free 0; PRO 2D 89,90; PRO 3D 119,90; Architecture +39,90; Topography +49,90; Vectorizer +19,90. Não são preços públicos finais.

## Fórmula e classificação exata

F=FounderPrice; D=deduções de receita; N=NetRevenue=F−D; C=IncrementalCosts de servir, sem repetir D; Contribution=N−C; M=(N−C)/N, somente N>0.

| Contribution Margin M | Status | Commercial Meaning |
|---|---|---|
| M ≥ 0,60 | TARGET | Desejável; também satisfaz mínimo ordinário |
| 0,50 ≤ M < 0,60 | PASS | Aprovável pelos critérios financeiros ordinários |
| 0,40 ≤ M < 0,50 | CONDITIONAL | Exige justificativa e decisão humana |
| M < 0,40 | FAIL | Não recomendar por padrão |

Não classificar por percentual arredondado: 49,999% continua CONDITIONAL, 59,999% continua PASS. TARGET tem precedência visual sobre PASS. Custos ou deduções críticos desconhecidos → INSUFFICIENT_DATA — COST CEILING KNOWN; não usar CONDITIONAL para falta de dados. N≤0 torna a razão inadequada: registrar margem NOT_APPLICABLE e contribuição; contribuição negativa é falha, receita zero não recebe PASS por divisão indefinida. Free exige avaliação de orçamento/custo de servir independente.

## Tetos efetivos e intervalos

Para N>0, C≥0:
- TARGET: C ≤ 0,40N.
- PASS (faixa exclusiva): 0,40N < C ≤ 0,50N; mínimo ordinário também inclui TARGET.
- CONDITIONAL: 0,50N < C ≤ 0,60N.
- FAIL: C > 0,60N.

Teto não significa aprovação e não garante lucro total. Truncar tetos para centavos somente ao apresentar orçamento monetário; preservar precisão no cálculo/classificação. A [reavaliação](NF-01C-discount-evaluation.md) mantém os 192 limites pré-deduções do NF-01B; agora 60/50/40 são política humana e o denominador líquido é principal. Fórmulas históricas sobre F ficam apenas para comparação, sem substituir M vigente.

## Aprovação futura do desconto

Priorizar FD35 por produto/bundle. Classificar dados reais com a política e stress/horizonte pertinente; verificar suporte, uso, assentos, custos compartilhados e preço elegível vencedor. TARGET/PASS financeiro não equivale a lançamento ou homologação automática do percentual. CONDITIONAL requer justificativa demonstrável (bundle, complementaridade, retenção, aquisição ou outra), responsável, evidências, limites e decisão expressa; não aceitar benefício estratégico inventado. FAIL exige nova exceção humana documentada.

Se FD35 não alcançar PASS, analisar causas e alternativas, incluindo condições/bundle e FD30/25/20. Não trocar automaticamente para FD30 nem presumir FD20 sustentável. Fully Loaded, volume e cobertura do programa são avaliações complementares. PRO 3D COMMERCIAL READINESS GATE — PENDING e Legal Gate permanecem independentes.
