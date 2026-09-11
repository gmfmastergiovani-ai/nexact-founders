# NF-01A — Pricing Modeling Matrix

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

| Configuração | P mensal | FD20 | FD25 | FD30 | FD35 |
|---|---:|---:|---:|---:|---:|
| Free | 0,00 | 0,00 | 0,00 | 0,00 | 0,00 |
| P2 — PRO 2D | 89,90 | 71,92 | 67,43 | 62,93 | 58,44 |
| P3 — PRO 3D | 119,90 | 95,92 | 89,93 | 83,93 | 77,94 |
| A — Architecture | 39,90 | 31,92 | 29,93 | 27,93 | 25,94 |
| T — Topography | 49,90 | 39,92 | 37,43 | 34,93 | 32,44 |
| V — Vectorizer | 34,90 | 27,92 | 26,18 | 24,43 | 22,69 |
| B1 — P2+A | 129,80 | 103,84 | 97,35 | 90,86 | 84,37 |
| B2 — P3+A | 159,80 | 127,84 | 119,85 | 111,86 | 103,87 |
| B3 — P2+T | 139,80 | 111,84 | 104,85 | 97,86 | 90,87 |
| B4 — P3+T | 169,80 | 135,84 | 127,35 | 118,86 | 110,37 |
| B5 — P2+V | 124,80 | 99,84 | 93,60 | 87,36 | 81,12 |
| B6 — P3+V | 154,80 | 123,84 | 116,10 | 108,36 | 100,62 |
| B7 — P2+A+V | 164,70 | 131,76 | 123,53 | 115,29 | 107,06 |
| B8 — P3+A+V | 194,70 | 155,76 | 146,03 | 136,29 | 126,56 |
| B9 — P2+T+V | 174,70 | 139,76 | 131,03 | 122,29 | 113,56 |
| B10 — P3+T+V | 204,70 | 163,76 | 153,53 | 143,29 | 133,06 |
| B11 — P3+A+T+V | 244,60 | 195,68 | 183,45 | 171,22 | 158,99 |

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

Status: **MODEL_COMPLETE_DATA_REQUIRED**. Todos os valores são **HUMAN-PROVIDED PRICING MODELING INPUT** ou derivados, em **BRL/mês**. Não são preços públicos/ofertas. Descontos FD20/25/30/35 são cenários, não concessões.

## Produtos e módulos

| ID | Product / Module / Bundle | Public Modeling Price | FD20 | FD25 | FD30 | FD35 |
|---|---|---:|---:|---:|---:|---:|
| FREE | NexactCAD Free | 0,00 | 0,00 | 0,00 | 0,00 | 0,00 |
| P2 | NexactCAD PRO 2D | 89,90 | 71,92 | 67,43 | 62,93 | 58,44 |
| P3 | NexactCAD PRO 3D | 119,90 | 95,92 | 89,93 | 83,93 | 77,94 |
| A | Architecture | 39,90 | 31,92 | 29,93 | 27,93 | 25,94 |
| T | Topography | 49,90 | 39,92 | 37,43 | 34,93 | 32,44 |
| V | Vectorizer | 19,90 | 15,92 | 14,93 | 13,93 | 12,94 |

Os 20 valores pagos foram calculados independentemente e coincidem com a tabela humana. Free recebe zero aritmético em todos os cenários, sem vantagem econômica adicional; margem percentual de receita zero é NOT_APPLICABLE e não libera Margin Gate.

## Regra monetária reproduzível

Para preço não negativo P em centavos e desconto inteiro d:

```text
FounderCents = floor((P_cents × (100 − d) + 50) / 100)
FounderPrice = FounderCents / 100
DiscountGranted = P_cents/100 − FounderPrice
```

Operar com inteiros/decimal exato, não binary floating point + arredondamento bancário. Exemplo: 89,90 × 0,75 = 67,425 → **67,43**; 89,90 × 0,65 = 58,435 → **58,44**, não 59,90. Percentual efetivo após arredondamento pode divergir infinitesimalmente do nominal; documentar sem “corrigir” preço psicológico.

Em bundles, somar componentes brutos elegíveis, aplicar d uma vez e arredondar uma vez no total. Não somar preços individuais já arredondados. Exemplo B1 em FD25: ROUND(129,80 × 0,75)=97,35; somar 67,43+29,93 daria 97,36 e não é a regra escolhida. Caso futuro exija linhas fiscais rateadas, repartir resíduo explicitamente mantendo o total; política de faturamento ainda não escolhida.

## Public × Founder 35% — percepção, não oferta

| Linha | Referência modelada | Founder FD35 | Economia monetária modelada |
|---|---:|---:|---:|
| NexactCAD PRO 2D | 89,90 | 58,44 | 31,46 |
| NexactCAD PRO 3D | 119,90 | 77,94 | 41,96 |
| Architecture | 39,90 | 25,94 | 13,96 |
| Topography | 49,90 | 32,44 | 17,46 |
| Vectorizer | 19,90 | 12,94 | 6,96 |

A economia é material em relação à própria referência; não prova disposição a pagar, exclusividade, conversão ou lucro. Não favorecer 20% automaticamente; FD35 continua candidato preferencial de investigação se custos/margem permitirem. [Bundles](NF-01-bundle-analysis.md) e [comparação externa](NF-01-competitive-positioning.md).

## Preço conhecido não é resultado financeiro

FounderPrice e desconto concedido agora calculáveis para linhas acima e B1–B11. Receita bruta por unidade de preço modelada é esse FounderPrice; receita real/agregada exige unidade, assentos, contratos e volume. NetRevenue, Contribution, Margin, impactos de suporte/infraestrutura e OperationalContribution permanecem **UNKNOWN / DATA REQUIRED**.

Usar FounderPrice arredondado como F nas deduções e no denominador da margem do cenário monetário. Não transportar custos da fixture sintética anterior. O [Margin Gate](NF-01-margin-gate.md) mantém INSUFFICIENT_DATA.

## Estrutura anual futura

| Campo | Estado / fórmula |
|---|---|
| Monthly model | Inputs humanos acima |
| Twelve-month monthly spending comparator | 12 × monthly, somente simulação de gasto sob preço constante |
| Annual contractual price | OPEN; não definido |
| Annual effective monthly | Annual contractual price / 12 quando existir; não modalidade mensal |
| Annual discount | OPEN; nenhum percentual assumido |
| Founder × annual | Política de referência/elegibilidade e não acumulação a definir |

Não anualizar Founder arredondando novamente percentuais em outra base. Comparações de 12 meses neste pacote não aprovam contrato ou desconto anual.
