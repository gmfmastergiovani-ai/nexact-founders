# NF-01B — Can We Sustain 35%?

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

Cálculos/estados de preços e Vectorizer abaixo pertencem ao baseline anterior. Valores vigentes, cenários e direção atual estão nas referências acima; dados reais continuam pendentes.

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

## Atualização NF-01C

Todas as 16 configurações FD35: **FD35 — COST VALIDATION REQUIRED**. [Reavaliação](NF-01C-discount-evaluation.md) aplica política humana TARGET60/PASS50/CONDITIONAL40 sobre receita líquida. Critérios PROMISING/TIGHT/UNLIKELY abaixo são interpretação histórica complementar, não substituem o gate vigente. Nenhuma troca automática para FD30.

**FD35: INSUFFICIENT_DATA**. Maior benefício razoavelmente sustentável é o objetivo; dados ausentes não autorizam FD20 por conservadorismo nem FD35 por entusiasmo.

Na tabela, receita disponível antes de deduções = F; receita efetivamente disponível = F−D_i (UNKNOWN). Tetos de custo antes de deduções em BRL/mês, truncados em centavos.

| Produto / bundle | F / limite receita antes de D | Gate40 | Gate50 | Gate60 | Classificação |
|---|---:|---:|---:|---:|---|
| P2 — PRO 2D | 58,44 | 35,06 | 29,22 | 23,37 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| P3 — PRO 3D | 77,94 | 46,76 | 38,97 | 31,17 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| A — Architecture | 25,94 | 15,56 | 12,97 | 10,37 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| T — Topography | 32,44 | 19,46 | 16,22 | 12,97 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| V — Vectorizer | 12,94 | 7,76 | 6,47 | 5,17 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| B1 — PRO 2D + Architecture | 84,37 | 50,62 | 42,18 | 33,74 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| B2 — PRO 3D + Architecture | 103,87 | 62,32 | 51,93 | 41,54 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| B3 — PRO 2D + Topography | 90,87 | 54,52 | 45,43 | 36,34 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| B4 — PRO 3D + Topography | 110,37 | 66,22 | 55,18 | 44,14 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| B5 — PRO 2D + Vectorizer | 71,37 | 42,82 | 35,68 | 28,54 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| B6 — PRO 3D + Vectorizer | 90,87 | 54,52 | 45,43 | 36,34 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| B7 — PRO 2D + Architecture + Vectorizer | 97,31 | 58,38 | 48,65 | 38,92 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| B8 — PRO 3D + Architecture + Vectorizer | 116,81 | 70,08 | 58,40 | 46,72 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| B9 — PRO 2D + Topography + Vectorizer | 103,81 | 62,28 | 51,90 | 41,52 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| B10 — PRO 3D + Topography + Vectorizer | 123,31 | 73,98 | 61,65 | 49,32 | INSUFFICIENT_DATA — COST CEILING KNOWN |
| B11 — PRO 3D + Architecture + Topography + Vectorizer | 149,24 | 89,54 | 74,62 | 59,69 | INSUFFICIENT_DATA — COST CEILING KNOWN |

## Critérios de interpretação, não homologação

PROMISING: custos/deduções medidos e cenários exigidos abaixo do teto escolhido, com folga evidenciada. TIGHT: aproximação do teto ou stress o ultrapassa; reserva/materialidade ainda precisa critério humano. UNLIKELY: custos comprovados excedem teto em escopo viável estudado. INSUFFICIENT_DATA prevalece sem dados; não atribuir os demais rótulos com base só em preço.

B1, B3, B5 e B11 merecem coleta prioritária para representar Architecture, Topography, Vectorizer e combinação ampla. C_bundle inclui custos compartilhados uma vez. B5 FD35 só dispõe de 71,37 antes de deduções, não soma de margens de produtos como prova de viabilidade.

## Vectorizer

FD35 = 12,94; teto gate50 antes de deduções = 6,47, gate60 = 5,17. Processing, armazenamento/raster, terceiros, eventual IA e suporte competem pelo mesmo teto. Execução local não prova ausência de distribuição, licenciamento ou suporte. Uso alto, imagens grandes, repetição de jobs e eventual processamento remoto devem ter curvas e controles comprovados. Não homologar cotas arbitrárias nem prometer uso ilimitado. Preço addon 19,90 preservado; não inventar standalone.

## PRO 3D

**PRO 3D COMMERCIAL READINESS GATE — PENDING**, inclusive B2/B4/B6/B8/B10/B11. Viabilidade econômica futura não libera prontidão funcional. Topography tampouco tem maturidade comercial demonstrada.

## Stress e escolha entre descontos

Aplicar [long-term stress](NF-01-long-term-stress.md), suporte LOW/TYPICAL/HIGH e curvas de uso aos quatro FDs. Escolher maior d entre 20/25/30/35 que satisfaça dados, métrica, stress e controles homologados; se nenhum passar, revisar escopo/modelo, não declarar 20 sustentável automaticamente. Matriz por escopo é alternativa se dados divergirem. Ausência de custos impede **FD35_SUPPORTED** ou outro FD_SUPPORTED.

[Market gap](NF-01B-market-gap.md) mostra atratividade nominal de FD35 em comparações selecionadas, com paridade não demonstrada. **FD35_COMMERCIALLY_ATTRACTIVE_COST_VALIDATION_REQUIRED** aplica-se somente a esse sinal de preço, não ao catálogo inteiro, Architecture ou Vectorizer sem benchmark direto.
