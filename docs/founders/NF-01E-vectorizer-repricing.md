# NF-01E — Vectorizer Repricing

**CURRENT PRICING MODELING INPUT: Vectorizer +R$34,90/mês**, decisão humana2026-09-11. **HUMAN-PROVIDED PRICING MODELING INPUT**, não oferta/preço público final/contratual/lançamento. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**, preservado no histórico.

Motivação humana:19,90 era excessivamente sensível aos custos ilustrativos; estudo intermediário29,90 melhorava mas ficava CONDITIONAL em S2,39,90 alcançava PASS. Escolha34,90 equilibra atratividade, valor percebido, sustentabilidade e papel especializado; não equivale a disposição a pagar demonstrada. Conferência intermediária com fórmulas iguais:29,90 FD35=19,44, M_S2≈44,01%;39,90 FD35=25,94, M_S2≈56,86%. Esses preços são comparadores históricos, não novos inputs vigentes.

## Método preservado

F=ROUND_HALF_UP(P(1−d),2); soma bruta do bundle antes do desconto. D=F(t+q)+f; N=F−D; C=I+eF+S; Contribution=N−C; M=Contribution/N, N>0. TARGET≥60%, PASS≥50% e <60%, CONDITIONAL≥40% e <50%, FAIL<40%. Classificar sem arredondar M.

**ILLUSTRATIVE PLANNING ASSUMPTIONS**: S1 t6/q3/f0/e0/suporte2; S2 t10/q5/f0,50/e5/suporte5; S3 t15/q7/f1/e10/suporte10. Percentuais t/q/e em %. Infra Vectorizer1/3/6 preservada; demais infra e regras aditiva/shared NF-01D inalteradas. Deduções não contam novamente em C. Valores derivados exibidos com cinco casas BRL; preços com duas. Nenhuma hipótese reduzida para obter PASS.

## Vectorizer — 12 resultados atuais

| Product | FD | Scenario | F | D | N | Infra | External | Support | C | Contribution | Margin | Gate |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| V | 20 | S1 | 27,92 | 2,51280 | 25,40720 | 1,00000 | 0,00000 | 2,00000 | 3,00000 | 22,40720 | 88,1923% | TARGET |
| V | 20 | S2 | 27,92 | 4,68800 | 23,23200 | 3,00000 | 1,39600 | 5,00000 | 9,39600 | 13,83600 | 59,5558% | PASS |
| V | 20 | S3 | 27,92 | 7,14240 | 20,77760 | 6,00000 | 2,79200 | 10,00000 | 18,79200 | 1,98560 | 9,5564% | FAIL |
| V | 25 | S1 | 26,18 | 2,35620 | 23,82380 | 1,00000 | 0,00000 | 2,00000 | 3,00000 | 20,82380 | 87,4076% | TARGET |
| V | 25 | S2 | 26,18 | 4,42700 | 21,75300 | 3,00000 | 1,30900 | 5,00000 | 9,30900 | 12,44400 | 57,2059% | PASS |
| V | 25 | S3 | 26,18 | 6,75960 | 19,42040 | 6,00000 | 2,61800 | 10,00000 | 18,61800 | 0,80240 | 4,1317% | FAIL |
| V | 30 | S1 | 24,43 | 2,19870 | 22,23130 | 1,00000 | 0,00000 | 2,00000 | 3,00000 | 19,23130 | 86,5055% | TARGET |
| V | 30 | S2 | 24,43 | 4,16450 | 20,26550 | 3,00000 | 1,22150 | 5,00000 | 9,22150 | 11,04400 | 54,4966% | PASS |
| V | 30 | S3 | 24,43 | 6,37460 | 18,05540 | 6,00000 | 2,44300 | 10,00000 | 18,44300 | -0,38760 | -2,1467% | FAIL |
| V | 35 | S1 | 22,69 | 2,04210 | 20,64790 | 1,00000 | 0,00000 | 2,00000 | 3,00000 | 17,64790 | 85,4707% | TARGET |
| V | 35 | S2 | 22,69 | 3,90350 | 18,78650 | 3,00000 | 1,13450 | 5,00000 | 9,13450 | 9,65200 | 51,3773% | PASS |
| V | 35 | S3 | 22,69 | 5,99180 | 16,69820 | 6,00000 | 2,26900 | 10,00000 | 18,26900 | -1,57080 | -9,4070% | FAIL |

## Reverse Test FD35 atual

Tetos C_TARGET=0,40N, C_PASS=0,50N, C_CONDITIONAL=0,60N. MaximumSupportCostForPASS=0,50N−I−E. TaxMax=1−q−(f+2C)/F. Payment frontier qF+f≤F(1−t)−2C. Colunas são cortes dessa fronteira, não máximos simultâneos independentes. Valor negativo significa corte inviável mesmo a zero. Não é recomendação fiscal.

| Cenário | N | TARGET teto | PASS teto | CONDITIONAL limite | MaximumSupportCostForPASS | Folga sobre suporte modelado | TaxMax | Payment qmax com f fixo | Payment fmax com q fixo |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| S1 | 20,64790 | 8,25916 | 10,32395 | 12,38874 | 9,32395 | 7,32395 | 70,5566% | 67,5566% | 14,64790 |
| S2 | 18,78650 | 7,51460 | 9,39325 | 11,27190 | 5,25875 | 0,25875 | 12,2807% | 7,2807% | 1,01750 |
| S3 | 16,69820 | 6,67928 | 8,34910 | 10,01892 | 0,08010 | -9,91990 | -72,4385% | -80,4385% | -18,83980 |

S2 M=51,3773188…% PASS, não TARGET. Folga C_PASS−C=**0,25875 BRL**, cerca de **2,83267% de C**. Pode absorver esse acréscimo mantendo PASS; ultrapassá-lo leva a CONDITIONAL. Suporte máximo5,25875 versus modelado5. Tetos de orçamento monetário devem truncar para baixo no centavo; não arredondar classificação.

SupportCostPerMinute ainda ausente: **COST PER MINUTE REQUIRED**. Sensibilidade f adicional altera N e teto; não confundir com ΔC de servir.

## Delta vs input superseded

| Metric | Vectorizer19,90 histórico | Vectorizer34,90 atual | Delta |
|---|---:|---:|---:|
| Public Modeling Price | 19,90000 | 34,90000 | 15,00000 |
| FD35 Founder Price | 12,94000 | 22,69000 | 9,75000 |
| Expected Margin | 74,5232% | 85,4707% | 10,9475 pp |
| Conservative Margin | 17,6398% | 51,3773% | 33,7375 pp |
| Stress Margin | -90,1861% | -9,4070% | 80,7791 pp |
| S1 PASS Cost Ceiling | 5,88770 | 10,32395 | 4,43625 |
| S1 Support headroom (máximo−modelado) | 2,88770 | 7,32395 | 4,43625 |
| S2 PASS Cost Ceiling | 5,24950 | 9,39325 | 4,14375 |
| S2 Support headroom (máximo−modelado) | -3,39750 | 0,25875 | 3,65625 |
| S3 PASS Cost Ceiling | 4,54660 | 8,34910 | 3,80250 |
| S3 Support headroom (máximo−modelado) | -12,74740 | -9,91990 | 2,82750 |

## Pricing Architecture e bundles atuais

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

B1–B4 e todos os produtos exceto V permanecem matematicamente inalterados. B5–B11 sobem15 no bruto e são recalculados uma única vez. B11=244,60, sem adicionar PRO2D ao PRO3D. Valores candidatos, não tabela comercial final.

## Posicionamento e Founder Value

34,90 permanece hipótese principal de **monthly productivity add-on / ferramenta especializada**. Comparativamente Architecture39,90 e Topography49,90 não mudam; diferença nominal de5 e15 não comprova equivalência de função ou valor. Vectorizer não deve ser artificialmente equiparado a Architecture nem a um CAD completo. Sem benchmark funcional isolado suficiente, posição de mercado continua INSUFFICIENT DATA; aumento de preço não cria evidência externa.

Economia modelada Founder=34,90−22,69=12,21/mês, aproximadamente35% após arredondamento: material em proporção, percepção real depende de uso e disposição a pagar. Não prometer valor universal. Bundle enhancer permanece alternativa, anual e standalone em estudo sem preços novos.

## Low-ticket e erosão

**LOW-TICKET ECONOMICS REVIEW REQUIRED** permanece: f1 agora representa4,4072% de F (antes7,73%); suporte5 representa22,0361% de F. Risco reduzido, não eliminado. S2 tem folga muito pequena e S3 contribuição negativa. Em cada cenário, alertas numéricos usam C=0,40N/0,50N/0,60N da tabela acima; política geral não muda. Preservar revisão humana/LAST RESORT, sem automação ou alteração do percentual protegido.

[Universal vs Matrix](NF-01E-universal-vs-matrix.md); [Dashboard](NF-01E-decision-dashboard.md). Assentos, Best Eligible Price, Legal Gate e PRO3D readiness preservados; custos reais ainda pendentes.
