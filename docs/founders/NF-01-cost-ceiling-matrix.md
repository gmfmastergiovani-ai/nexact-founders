# NF-01B — Cost Ceiling Matrix

## NF-01D — deduções e limites reversos

[Reverse Cost Test](NF-01D-reverse-cost-test.md) acrescenta tetos após deduções ilustrativas S1/S2/S3, suporte, tributação e cobrança. Valores pré-deduções abaixo permanecem íntegros; não foram convertidos em custos reais.

## Leitura vigente NF-01C

Valores NF-01B preservados. A [política humana NF-01C](NF-01C-human-commercial-policy.md) agora adota margem sobre NetRevenue: Gate60=TARGET, Gate50=mínimo PASS, Gate40=limite CONDITIONAL. [Reavaliação completa](NF-01C-discount-evaluation.md). As declarações abaixo de thresholds não aprovados são históricas; custos/deduções permanecem desconhecidos.

**DERIVED — MARGIN GATE MODELING SCENARIOS**, BRL/mês. 16 configurações pagas × quatro FDs = 64 linhas, 192 tetos. Fonte: [inputs](NF-01-pricing-modeling-inputs.md) e [bundles](NF-01-bundle-analysis.md). Nenhum custo real ou threshold corporativo aprovado.

## Definições e precisão

F = ROUND_HALF_UP(P(1−d),2), após somar preços brutos do bundle. PRO 3D já inclui 2D. Não somar preços Founder de componentes arredondados.
MaximumIncrementalCostBeforeZeroContribution = N = F−D; antes de deduções, limite superior = F (coluna FounderPrice). N<0 significa ausência de custo não negativo viável.

Maximum Allowable Incremental Cost:
- Gate bruto, métrica histórica Contribution/F: Cmax = N−mF.
- Gate líquido, alternativa Contribution/N: Cmax = N(1−m), somente N>0.
- Antes de deduções ambos coincidem em F(1−m), apresentado abaixo. N real permanece UNKNOWN.

Colunas Gate40CostCeiling / Gate50CostCeiling / Gate60CostCeiling são limites superiores antes de impostos/taxas, não orçamentos liberados. Tetos são truncados para baixo em centavos para não permitir exceder a margem; preços usam HALF_UP. Ex.: 58,44 × 40% = 23,376 → teto de custo 23,37 no gate60. Custo negativo calculado não deve ser arredondado para zero nem tratado como viável.

| Product | FD | FounderPrice / ZeroContribution ceiling antes de D | Gate40CostCeiling | Gate50CostCeiling | Gate60CostCeiling |
|---|---|---:|---:|---:|---:|
| P2 — PRO 2D | FD20 | 71,92 | 43,15 | 35,96 | 28,76 |
| P2 — PRO 2D | FD25 | 67,43 | 40,45 | 33,71 | 26,97 |
| P2 — PRO 2D | FD30 | 62,93 | 37,75 | 31,46 | 25,17 |
| P2 — PRO 2D | FD35 | 58,44 | 35,06 | 29,22 | 23,37 |
| P3 — PRO 3D | FD20 | 95,92 | 57,55 | 47,96 | 38,36 |
| P3 — PRO 3D | FD25 | 89,93 | 53,95 | 44,96 | 35,97 |
| P3 — PRO 3D | FD30 | 83,93 | 50,35 | 41,96 | 33,57 |
| P3 — PRO 3D | FD35 | 77,94 | 46,76 | 38,97 | 31,17 |
| A — Architecture | FD20 | 31,92 | 19,15 | 15,96 | 12,76 |
| A — Architecture | FD25 | 29,93 | 17,95 | 14,96 | 11,97 |
| A — Architecture | FD30 | 27,93 | 16,75 | 13,96 | 11,17 |
| A — Architecture | FD35 | 25,94 | 15,56 | 12,97 | 10,37 |
| T — Topography | FD20 | 39,92 | 23,95 | 19,96 | 15,96 |
| T — Topography | FD25 | 37,43 | 22,45 | 18,71 | 14,97 |
| T — Topography | FD30 | 34,93 | 20,95 | 17,46 | 13,97 |
| T — Topography | FD35 | 32,44 | 19,46 | 16,22 | 12,97 |
| V — Vectorizer | FD20 | 15,92 | 9,55 | 7,96 | 6,36 |
| V — Vectorizer | FD25 | 14,93 | 8,95 | 7,46 | 5,97 |
| V — Vectorizer | FD30 | 13,93 | 8,35 | 6,96 | 5,57 |
| V — Vectorizer | FD35 | 12,94 | 7,76 | 6,47 | 5,17 |
| B1 — PRO 2D + Architecture | FD20 | 103,84 | 62,30 | 51,92 | 41,53 |
| B1 — PRO 2D + Architecture | FD25 | 97,35 | 58,41 | 48,67 | 38,94 |
| B1 — PRO 2D + Architecture | FD30 | 90,86 | 54,51 | 45,43 | 36,34 |
| B1 — PRO 2D + Architecture | FD35 | 84,37 | 50,62 | 42,18 | 33,74 |
| B2 — PRO 3D + Architecture | FD20 | 127,84 | 76,70 | 63,92 | 51,13 |
| B2 — PRO 3D + Architecture | FD25 | 119,85 | 71,91 | 59,92 | 47,94 |
| B2 — PRO 3D + Architecture | FD30 | 111,86 | 67,11 | 55,93 | 44,74 |
| B2 — PRO 3D + Architecture | FD35 | 103,87 | 62,32 | 51,93 | 41,54 |
| B3 — PRO 2D + Topography | FD20 | 111,84 | 67,10 | 55,92 | 44,73 |
| B3 — PRO 2D + Topography | FD25 | 104,85 | 62,91 | 52,42 | 41,94 |
| B3 — PRO 2D + Topography | FD30 | 97,86 | 58,71 | 48,93 | 39,14 |
| B3 — PRO 2D + Topography | FD35 | 90,87 | 54,52 | 45,43 | 36,34 |
| B4 — PRO 3D + Topography | FD20 | 135,84 | 81,50 | 67,92 | 54,33 |
| B4 — PRO 3D + Topography | FD25 | 127,35 | 76,41 | 63,67 | 50,94 |
| B4 — PRO 3D + Topography | FD30 | 118,86 | 71,31 | 59,43 | 47,54 |
| B4 — PRO 3D + Topography | FD35 | 110,37 | 66,22 | 55,18 | 44,14 |
| B5 — PRO 2D + Vectorizer | FD20 | 87,84 | 52,70 | 43,92 | 35,13 |
| B5 — PRO 2D + Vectorizer | FD25 | 82,35 | 49,41 | 41,17 | 32,94 |
| B5 — PRO 2D + Vectorizer | FD30 | 76,86 | 46,11 | 38,43 | 30,74 |
| B5 — PRO 2D + Vectorizer | FD35 | 71,37 | 42,82 | 35,68 | 28,54 |
| B6 — PRO 3D + Vectorizer | FD20 | 111,84 | 67,10 | 55,92 | 44,73 |
| B6 — PRO 3D + Vectorizer | FD25 | 104,85 | 62,91 | 52,42 | 41,94 |
| B6 — PRO 3D + Vectorizer | FD30 | 97,86 | 58,71 | 48,93 | 39,14 |
| B6 — PRO 3D + Vectorizer | FD35 | 90,87 | 54,52 | 45,43 | 36,34 |
| B7 — PRO 2D + Architecture + Vectorizer | FD20 | 119,76 | 71,85 | 59,88 | 47,90 |
| B7 — PRO 2D + Architecture + Vectorizer | FD25 | 112,28 | 67,36 | 56,14 | 44,91 |
| B7 — PRO 2D + Architecture + Vectorizer | FD30 | 104,79 | 62,87 | 52,39 | 41,91 |
| B7 — PRO 2D + Architecture + Vectorizer | FD35 | 97,31 | 58,38 | 48,65 | 38,92 |
| B8 — PRO 3D + Architecture + Vectorizer | FD20 | 143,76 | 86,25 | 71,88 | 57,50 |
| B8 — PRO 3D + Architecture + Vectorizer | FD25 | 134,78 | 80,86 | 67,39 | 53,91 |
| B8 — PRO 3D + Architecture + Vectorizer | FD30 | 125,79 | 75,47 | 62,89 | 50,31 |
| B8 — PRO 3D + Architecture + Vectorizer | FD35 | 116,81 | 70,08 | 58,40 | 46,72 |
| B9 — PRO 2D + Topography + Vectorizer | FD20 | 127,76 | 76,65 | 63,88 | 51,10 |
| B9 — PRO 2D + Topography + Vectorizer | FD25 | 119,78 | 71,86 | 59,89 | 47,91 |
| B9 — PRO 2D + Topography + Vectorizer | FD30 | 111,79 | 67,07 | 55,89 | 44,71 |
| B9 — PRO 2D + Topography + Vectorizer | FD35 | 103,81 | 62,28 | 51,90 | 41,52 |
| B10 — PRO 3D + Topography + Vectorizer | FD20 | 151,76 | 91,05 | 75,88 | 60,70 |
| B10 — PRO 3D + Topography + Vectorizer | FD25 | 142,28 | 85,36 | 71,14 | 56,91 |
| B10 — PRO 3D + Topography + Vectorizer | FD30 | 132,79 | 79,67 | 66,39 | 53,11 |
| B10 — PRO 3D + Topography + Vectorizer | FD35 | 123,31 | 73,98 | 61,65 | 49,32 |
| B11 — PRO 3D + Architecture + Topography + Vectorizer | FD20 | 183,68 | 110,20 | 91,84 | 73,47 |
| B11 — PRO 3D + Architecture + Topography + Vectorizer | FD25 | 172,20 | 103,32 | 86,10 | 68,88 |
| B11 — PRO 3D + Architecture + Topography + Vectorizer | FD30 | 160,72 | 96,43 | 80,36 | 64,28 |
| B11 — PRO 3D + Architecture + Topography + Vectorizer | FD35 | 149,24 | 89,54 | 74,62 | 59,69 |

Free: F=0 em todos os FDs, teto antes de deduções 0; margem percentual indefinida. Custos positivos exigem orçamento/subsídio explicitado, não PASS.

## Aplicação após deduções

Para cada linha substituir D pela função comprovada:
Cmax_bruto = F(1−t−q−m)−f−o;
`Cmax_líquido = [F(1−t−q)−f−o] × (1−m)`.
Calcular com precisão integral e só então truncar teto; não usar teto já truncado como input intermediário. Diferença entre métricas = mD: o gate líquido admite custo maior quando D>0. Mesmo número percentual em denominadores distintos não representa exigência igual.

Aprovar somente após comparar C real e stress com teto da métrica homologada. Na ausência de C/D, todas as 64 linhas: **INSUFFICIENT_DATA — COST CEILING KNOWN** (teto antes de deduções conhecido; teto líquido efetivo parametrizado).
