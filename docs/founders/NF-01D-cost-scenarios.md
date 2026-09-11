# NF-01D — Cost Scenarios

**ILLUSTRATIVE PLANNING ASSUMPTION** em todos os custos S1/S2/S3. Fonte: parâmetros humanos NF-01D, 2026-09-11. Expected é nome de cenário, não previsão validada. Não são ACTUAL/REAL/OBSERVED/HISTORICAL COST. Nenhum custo real comprovado foi substituído. [Política NF-01C](NF-01C-margin-policy.md) preservada.

## Inputs e método

| Cenário | EffectiveTaxRate | PaymentPercentageFee | PaymentFixedFee BRL/transação | Externos | Suporte BRL/produto/usuário/mês |
|---|---:|---:|---:|---|---:|
| S1 EXPECTED | 6% | 3% | 0,00 | 0,00 ilustrativo | 2,00 |
| S2 CONSERVATIVE | 10% | 5% | 0,50 | 5% de F | 5,00 |
| S3 STRESS | 15% | 7% | 1,00 | 10% de F | 10,00 |

Tributos: **ILLUSTRATIVE TAX SCENARIOS**; cobrança: **ILLUSTRATIVE PAYMENT SCENARIOS**; suporte: **ILLUSTRATIVE SUPPORT SCENARIO**. Nenhum regime/gateway escolhido.

| Produto | Infra S1 | Infra S2 | Infra S3 |
|---|---:|---:|---:|
| P2 — PRO 2D | 2,00 | 5,00 | 10,00 |
| P3 — PRO 3D | 3,00 | 7,00 | 15,00 |
| A — Architecture | 1,00 | 3,00 | 6,00 |
| T — Topography | 1,50 | 4,00 | 8,00 |
| V — Vectorizer | 1,00 | 3,00 | 6,00 |

BRL/mês/unidade candidata. F=ROUND_HALF_UP(P(1−d),2); bundle soma P antes do desconto. PRO3D inclui 2D, sem soma das duas bases. D=F(t+q)+f; N=F−D; E=eF; C=I+E+S; Contribution=N−C; M=Contribution/N quando N>0. Externos entram em C, não D. Taxas usam F como base apenas nesta hipótese.

Preços em centavos; deduções/custos/contribuição mantêm quatro casas BRL, sem arredondamento intermediário; M classificado sem arredondar. Percentuais exibidos com duas casas podem ocultar proximidade da fronteira. Não são lançamentos de cobrança real. TARGET≥60%, PASS≥50% e <60%, CONDITIONAL≥40% e <50%, FAIL<40%.

## Matriz principal — 60 linhas
| Product | FD | Scenario | Founder Price | Net Revenue | Incremental Cost | Contribution | Margin | Gate |
|---|---:|---|---:|---:|---:|---:|---:|---|
| P2 | 20 | S1 | 71,92 | 65,4472 | 4,0000 | 61,4472 | 93,89% | TARGET |
| P2 | 20 | S2 | 71,92 | 60,6320 | 13,5960 | 47,0360 | 77,58% | TARGET |
| P2 | 20 | S3 | 71,92 | 55,0976 | 27,1920 | 27,9056 | 50,65% | PASS |
| P2 | 25 | S1 | 67,43 | 61,3613 | 4,0000 | 57,3613 | 93,48% | TARGET |
| P2 | 25 | S2 | 67,43 | 56,8155 | 13,3715 | 43,4440 | 76,47% | TARGET |
| P2 | 25 | S3 | 67,43 | 51,5954 | 26,7430 | 24,8524 | 48,17% | CONDITIONAL |
| P2 | 30 | S1 | 62,93 | 57,2663 | 4,0000 | 53,2663 | 93,02% | TARGET |
| P2 | 30 | S2 | 62,93 | 52,9905 | 13,1465 | 39,8440 | 75,19% | TARGET |
| P2 | 30 | S3 | 62,93 | 48,0854 | 26,2930 | 21,7924 | 45,32% | CONDITIONAL |
| P2 | 35 | S1 | 58,44 | 53,1804 | 4,0000 | 49,1804 | 92,48% | TARGET |
| P2 | 35 | S2 | 58,44 | 49,1740 | 12,9220 | 36,2520 | 73,72% | TARGET |
| P2 | 35 | S3 | 58,44 | 44,5832 | 25,8440 | 18,7392 | 42,03% | CONDITIONAL |
| P3 | 20 | S1 | 95,92 | 87,2872 | 5,0000 | 82,2872 | 94,27% | TARGET |
| P3 | 20 | S2 | 95,92 | 81,0320 | 16,7960 | 64,2360 | 79,27% | TARGET |
| P3 | 20 | S3 | 95,92 | 73,8176 | 34,5920 | 39,2256 | 53,14% | PASS |
| P3 | 25 | S1 | 89,93 | 81,8363 | 5,0000 | 76,8363 | 93,89% | TARGET |
| P3 | 25 | S2 | 89,93 | 75,9405 | 16,4965 | 59,4440 | 78,28% | TARGET |
| P3 | 25 | S3 | 89,93 | 69,1454 | 33,9930 | 35,1524 | 50,84% | PASS |
| P3 | 30 | S1 | 83,93 | 76,3763 | 5,0000 | 71,3763 | 93,45% | TARGET |
| P3 | 30 | S2 | 83,93 | 70,8405 | 16,1965 | 54,6440 | 77,14% | TARGET |
| P3 | 30 | S3 | 83,93 | 64,4654 | 33,3930 | 31,0724 | 48,20% | CONDITIONAL |
| P3 | 35 | S1 | 77,94 | 70,9254 | 5,0000 | 65,9254 | 92,95% | TARGET |
| P3 | 35 | S2 | 77,94 | 65,7490 | 15,8970 | 49,8520 | 75,82% | TARGET |
| P3 | 35 | S3 | 77,94 | 59,7932 | 32,7940 | 26,9992 | 45,15% | CONDITIONAL |
| A | 20 | S1 | 31,92 | 29,0472 | 3,0000 | 26,0472 | 89,67% | TARGET |
| A | 20 | S2 | 31,92 | 26,6320 | 9,5960 | 17,0360 | 63,97% | TARGET |
| A | 20 | S3 | 31,92 | 23,8976 | 19,1920 | 4,7056 | 19,69% | FAIL |
| A | 25 | S1 | 29,93 | 27,2363 | 3,0000 | 24,2363 | 88,99% | TARGET |
| A | 25 | S2 | 29,93 | 24,9405 | 9,4965 | 15,4440 | 61,92% | TARGET |
| A | 25 | S3 | 29,93 | 22,3454 | 18,9930 | 3,3524 | 15,00% | FAIL |
| A | 30 | S1 | 27,93 | 25,4163 | 3,0000 | 22,4163 | 88,20% | TARGET |
| A | 30 | S2 | 27,93 | 23,2405 | 9,3965 | 13,8440 | 59,57% | PASS |
| A | 30 | S3 | 27,93 | 20,7854 | 18,7930 | 1,9924 | 9,59% | FAIL |
| A | 35 | S1 | 25,94 | 23,6054 | 3,0000 | 20,6054 | 87,29% | TARGET |
| A | 35 | S2 | 25,94 | 21,5490 | 9,2970 | 12,2520 | 56,86% | PASS |
| A | 35 | S3 | 25,94 | 19,2332 | 18,5940 | 0,6392 | 3,32% | FAIL |
| T | 20 | S1 | 39,92 | 36,3272 | 3,5000 | 32,8272 | 90,37% | TARGET |
| T | 20 | S2 | 39,92 | 33,4320 | 10,9960 | 22,4360 | 67,11% | TARGET |
| T | 20 | S3 | 39,92 | 30,1376 | 21,9920 | 8,1456 | 27,03% | FAIL |
| T | 25 | S1 | 37,43 | 34,0613 | 3,5000 | 30,5613 | 89,72% | TARGET |
| T | 25 | S2 | 37,43 | 31,3155 | 10,8715 | 20,4440 | 65,28% | TARGET |
| T | 25 | S3 | 37,43 | 28,1954 | 21,7430 | 6,4524 | 22,88% | FAIL |
| T | 30 | S1 | 34,93 | 31,7863 | 3,5000 | 28,2863 | 88,99% | TARGET |
| T | 30 | S2 | 34,93 | 29,1905 | 10,7465 | 18,4440 | 63,18% | TARGET |
| T | 30 | S3 | 34,93 | 26,2454 | 21,4930 | 4,7524 | 18,11% | FAIL |
| T | 35 | S1 | 32,44 | 29,5204 | 3,5000 | 26,0204 | 88,14% | TARGET |
| T | 35 | S2 | 32,44 | 27,0740 | 10,6220 | 16,4520 | 60,77% | TARGET |
| T | 35 | S3 | 32,44 | 24,3032 | 21,2440 | 3,0592 | 12,59% | FAIL |
| V | 20 | S1 | 15,92 | 14,4872 | 3,0000 | 11,4872 | 79,29% | TARGET |
| V | 20 | S2 | 15,92 | 13,0320 | 8,7960 | 4,2360 | 32,50% | FAIL |
| V | 20 | S3 | 15,92 | 11,4176 | 17,5920 | -6,1744 | -54,08% | FAIL |
| V | 25 | S1 | 14,93 | 13,5863 | 3,0000 | 10,5863 | 77,92% | TARGET |
| V | 25 | S2 | 14,93 | 12,1905 | 8,7465 | 3,4440 | 28,25% | FAIL |
| V | 25 | S3 | 14,93 | 10,6454 | 17,4930 | -6,8476 | -64,32% | FAIL |
| V | 30 | S1 | 13,93 | 12,6763 | 3,0000 | 9,6763 | 76,33% | TARGET |
| V | 30 | S2 | 13,93 | 11,3405 | 8,6965 | 2,6440 | 23,31% | FAIL |
| V | 30 | S3 | 13,93 | 9,8654 | 17,3930 | -7,5276 | -76,30% | FAIL |
| V | 35 | S1 | 12,94 | 11,7754 | 3,0000 | 8,7754 | 74,52% | TARGET |
| V | 35 | S2 | 12,94 | 10,4990 | 8,6470 | 1,8520 | 17,64% | FAIL |
| V | 35 | S3 | 12,94 | 9,0932 | 17,2940 | -8,2008 | -90,19% | FAIL |

Free: preço0 em FD20/25/30/35; N≤0, margem NOT_APPLICABLE. Não atribuir custos específicos Free não fornecidos; não inferir viabilidade.

## Additive Cost View — 132 linhas de bundles

I=sum(I_componentes), S=n_componentes×S_unitário, E=eF_bundle. Uma transação, f uma vez. É hipótese aditiva de custos incrementais distintos por componente, não repetição de uma fatura compartilhada conhecida. Sem evidência de compartilhamento, não assumir que soma é custo observado.
| Product | FD | Scenario | Founder Price | Net Revenue | Incremental Cost | Contribution | Margin | Gate |
|---|---:|---|---:|---:|---:|---:|---:|---|
| B1 | 20 | S1 | 103,84 | 94,4944 | 7,0000 | 87,4944 | 92,59% | TARGET |
| B1 | 20 | S2 | 103,84 | 87,7640 | 23,1920 | 64,5720 | 73,57% | TARGET |
| B1 | 20 | S3 | 103,84 | 79,9952 | 46,3840 | 33,6112 | 42,02% | CONDITIONAL |
| B1 | 25 | S1 | 97,35 | 88,5885 | 7,0000 | 81,5885 | 92,10% | TARGET |
| B1 | 25 | S2 | 97,35 | 82,2475 | 22,8675 | 59,3800 | 72,20% | TARGET |
| B1 | 25 | S3 | 97,35 | 74,9330 | 45,7350 | 29,1980 | 38,97% | FAIL |
| B1 | 30 | S1 | 90,86 | 82,6826 | 7,0000 | 75,6826 | 91,53% | TARGET |
| B1 | 30 | S2 | 90,86 | 76,7310 | 22,5430 | 54,1880 | 70,62% | TARGET |
| B1 | 30 | S3 | 90,86 | 69,8708 | 45,0860 | 24,7848 | 35,47% | FAIL |
| B1 | 35 | S1 | 84,37 | 76,7767 | 7,0000 | 69,7767 | 90,88% | TARGET |
| B1 | 35 | S2 | 84,37 | 71,2145 | 22,2185 | 48,9960 | 68,80% | TARGET |
| B1 | 35 | S3 | 84,37 | 64,8086 | 44,4370 | 20,3716 | 31,43% | FAIL |
| B2 | 20 | S1 | 127,84 | 116,3344 | 8,0000 | 108,3344 | 93,12% | TARGET |
| B2 | 20 | S2 | 127,84 | 108,1640 | 26,3920 | 81,7720 | 75,60% | TARGET |
| B2 | 20 | S3 | 127,84 | 98,7152 | 53,7840 | 44,9312 | 45,52% | CONDITIONAL |
| B2 | 25 | S1 | 119,85 | 109,0635 | 8,0000 | 101,0635 | 92,66% | TARGET |
| B2 | 25 | S2 | 119,85 | 101,3725 | 25,9925 | 75,3800 | 74,36% | TARGET |
| B2 | 25 | S3 | 119,85 | 92,4830 | 52,9850 | 39,4980 | 42,71% | CONDITIONAL |
| B2 | 30 | S1 | 111,86 | 101,7926 | 8,0000 | 93,7926 | 92,14% | TARGET |
| B2 | 30 | S2 | 111,86 | 94,5810 | 25,5930 | 68,9880 | 72,94% | TARGET |
| B2 | 30 | S3 | 111,86 | 86,2508 | 52,1860 | 34,0648 | 39,50% | FAIL |
| B2 | 35 | S1 | 103,87 | 94,5217 | 8,0000 | 86,5217 | 91,54% | TARGET |
| B2 | 35 | S2 | 103,87 | 87,7895 | 25,1935 | 62,5960 | 71,30% | TARGET |
| B2 | 35 | S3 | 103,87 | 80,0186 | 51,3870 | 28,6316 | 35,78% | FAIL |
| B3 | 20 | S1 | 111,84 | 101,7744 | 7,5000 | 94,2744 | 92,63% | TARGET |
| B3 | 20 | S2 | 111,84 | 94,5640 | 24,5920 | 69,9720 | 73,99% | TARGET |
| B3 | 20 | S3 | 111,84 | 86,2352 | 49,1840 | 37,0512 | 42,97% | CONDITIONAL |
| B3 | 25 | S1 | 104,85 | 95,4135 | 7,5000 | 87,9135 | 92,14% | TARGET |
| B3 | 25 | S2 | 104,85 | 88,6225 | 24,2425 | 64,3800 | 72,65% | TARGET |
| B3 | 25 | S3 | 104,85 | 80,7830 | 48,4850 | 32,2980 | 39,98% | FAIL |
| B3 | 30 | S1 | 97,86 | 89,0526 | 7,5000 | 81,5526 | 91,58% | TARGET |
| B3 | 30 | S2 | 97,86 | 82,6810 | 23,8930 | 58,7880 | 71,10% | TARGET |
| B3 | 30 | S3 | 97,86 | 75,3308 | 47,7860 | 27,5448 | 36,57% | FAIL |
| B3 | 35 | S1 | 90,87 | 82,6917 | 7,5000 | 75,1917 | 90,93% | TARGET |
| B3 | 35 | S2 | 90,87 | 76,7395 | 23,5435 | 53,1960 | 69,32% | TARGET |
| B3 | 35 | S3 | 90,87 | 69,8786 | 47,0870 | 22,7916 | 32,62% | FAIL |
| B4 | 20 | S1 | 135,84 | 123,6144 | 8,5000 | 115,1144 | 93,12% | TARGET |
| B4 | 20 | S2 | 135,84 | 114,9640 | 27,7920 | 87,1720 | 75,83% | TARGET |
| B4 | 20 | S3 | 135,84 | 104,9552 | 56,5840 | 48,3712 | 46,09% | CONDITIONAL |
| B4 | 25 | S1 | 127,35 | 115,8885 | 8,5000 | 107,3885 | 92,67% | TARGET |
| B4 | 25 | S2 | 127,35 | 107,7475 | 27,3675 | 80,3800 | 74,60% | TARGET |
| B4 | 25 | S3 | 127,35 | 98,3330 | 55,7350 | 42,5980 | 43,32% | CONDITIONAL |
| B4 | 30 | S1 | 118,86 | 108,1626 | 8,5000 | 99,6626 | 92,14% | TARGET |
| B4 | 30 | S2 | 118,86 | 100,5310 | 26,9430 | 73,5880 | 73,20% | TARGET |
| B4 | 30 | S3 | 118,86 | 91,7108 | 54,8860 | 36,8248 | 40,15% | CONDITIONAL |
| B4 | 35 | S1 | 110,37 | 100,4367 | 8,5000 | 91,9367 | 91,54% | TARGET |
| B4 | 35 | S2 | 110,37 | 93,3145 | 26,5185 | 66,7960 | 71,58% | TARGET |
| B4 | 35 | S3 | 110,37 | 85,0886 | 54,0370 | 31,0516 | 36,49% | FAIL |
| B5 | 20 | S1 | 87,84 | 79,9344 | 7,0000 | 72,9344 | 91,24% | TARGET |
| B5 | 20 | S2 | 87,84 | 74,1640 | 22,3920 | 51,7720 | 69,81% | TARGET |
| B5 | 20 | S3 | 87,84 | 67,5152 | 44,7840 | 22,7312 | 33,67% | FAIL |
| B5 | 25 | S1 | 82,35 | 74,9385 | 7,0000 | 67,9385 | 90,66% | TARGET |
| B5 | 25 | S2 | 82,35 | 69,4975 | 22,1175 | 47,3800 | 68,18% | TARGET |
| B5 | 25 | S3 | 82,35 | 63,2330 | 44,2350 | 18,9980 | 30,04% | FAIL |
| B5 | 30 | S1 | 76,86 | 69,9426 | 7,0000 | 62,9426 | 89,99% | TARGET |
| B5 | 30 | S2 | 76,86 | 64,8310 | 21,8430 | 42,9880 | 66,31% | TARGET |
| B5 | 30 | S3 | 76,86 | 58,9508 | 43,6860 | 15,2648 | 25,89% | FAIL |
| B5 | 35 | S1 | 71,37 | 64,9467 | 7,0000 | 57,9467 | 89,22% | TARGET |
| B5 | 35 | S2 | 71,37 | 60,1645 | 21,5685 | 38,5960 | 64,15% | TARGET |
| B5 | 35 | S3 | 71,37 | 54,6686 | 43,1370 | 11,5316 | 21,09% | FAIL |
| B6 | 20 | S1 | 111,84 | 101,7744 | 8,0000 | 93,7744 | 92,14% | TARGET |
| B6 | 20 | S2 | 111,84 | 94,5640 | 25,5920 | 68,9720 | 72,94% | TARGET |
| B6 | 20 | S3 | 111,84 | 86,2352 | 52,1840 | 34,0512 | 39,49% | FAIL |
| B6 | 25 | S1 | 104,85 | 95,4135 | 8,0000 | 87,4135 | 91,62% | TARGET |
| B6 | 25 | S2 | 104,85 | 88,6225 | 25,2425 | 63,3800 | 71,52% | TARGET |
| B6 | 25 | S3 | 104,85 | 80,7830 | 51,4850 | 29,2980 | 36,27% | FAIL |
| B6 | 30 | S1 | 97,86 | 89,0526 | 8,0000 | 81,0526 | 91,02% | TARGET |
| B6 | 30 | S2 | 97,86 | 82,6810 | 24,8930 | 57,7880 | 69,89% | TARGET |
| B6 | 30 | S3 | 97,86 | 75,3308 | 50,7860 | 24,5448 | 32,58% | FAIL |
| B6 | 35 | S1 | 90,87 | 82,6917 | 8,0000 | 74,6917 | 90,33% | TARGET |
| B6 | 35 | S2 | 90,87 | 76,7395 | 24,5435 | 52,1960 | 68,02% | TARGET |
| B6 | 35 | S3 | 90,87 | 69,8786 | 50,0870 | 19,7916 | 28,32% | FAIL |
| B7 | 20 | S1 | 119,76 | 108,9816 | 10,0000 | 98,9816 | 90,82% | TARGET |
| B7 | 20 | S2 | 119,76 | 101,2960 | 31,9880 | 69,3080 | 68,42% | TARGET |
| B7 | 20 | S3 | 119,76 | 92,4128 | 63,9760 | 28,4368 | 30,77% | FAIL |
| B7 | 25 | S1 | 112,28 | 102,1748 | 10,0000 | 92,1748 | 90,21% | TARGET |
| B7 | 25 | S2 | 112,28 | 94,9380 | 31,6140 | 63,3240 | 66,70% | TARGET |
| B7 | 25 | S3 | 112,28 | 86,5784 | 63,2280 | 23,3504 | 26,97% | FAIL |
| B7 | 30 | S1 | 104,79 | 95,3589 | 10,0000 | 85,3589 | 89,51% | TARGET |
| B7 | 30 | S2 | 104,79 | 88,5715 | 31,2395 | 57,3320 | 64,73% | TARGET |
| B7 | 30 | S3 | 104,79 | 80,7362 | 62,4790 | 18,2572 | 22,61% | FAIL |
| B7 | 35 | S1 | 97,31 | 88,5521 | 10,0000 | 78,5521 | 88,71% | TARGET |
| B7 | 35 | S2 | 97,31 | 82,2135 | 30,8655 | 51,3480 | 62,46% | TARGET |
| B7 | 35 | S3 | 97,31 | 74,9018 | 61,7310 | 13,1708 | 17,58% | FAIL |
| B8 | 20 | S1 | 143,76 | 130,8216 | 11,0000 | 119,8216 | 91,59% | TARGET |
| B8 | 20 | S2 | 143,76 | 121,6960 | 35,1880 | 86,5080 | 71,09% | TARGET |
| B8 | 20 | S3 | 143,76 | 111,1328 | 71,3760 | 39,7568 | 35,77% | FAIL |
| B8 | 25 | S1 | 134,78 | 122,6498 | 11,0000 | 111,6498 | 91,03% | TARGET |
| B8 | 25 | S2 | 134,78 | 114,0630 | 34,7390 | 79,3240 | 69,54% | TARGET |
| B8 | 25 | S3 | 134,78 | 104,1284 | 70,4780 | 33,6504 | 32,32% | FAIL |
| B8 | 30 | S1 | 125,79 | 114,4689 | 11,0000 | 103,4689 | 90,39% | TARGET |
| B8 | 30 | S2 | 125,79 | 106,4215 | 34,2895 | 72,1320 | 67,78% | TARGET |
| B8 | 30 | S3 | 125,79 | 97,1162 | 69,5790 | 27,5372 | 28,35% | FAIL |
| B8 | 35 | S1 | 116,81 | 106,2971 | 11,0000 | 95,2971 | 89,65% | TARGET |
| B8 | 35 | S2 | 116,81 | 98,7885 | 33,8405 | 64,9480 | 65,74% | TARGET |
| B8 | 35 | S3 | 116,81 | 90,1118 | 68,6810 | 21,4308 | 23,78% | FAIL |
| B9 | 20 | S1 | 127,76 | 116,2616 | 10,5000 | 105,7616 | 90,97% | TARGET |
| B9 | 20 | S2 | 127,76 | 108,0960 | 33,3880 | 74,7080 | 69,11% | TARGET |
| B9 | 20 | S3 | 127,76 | 98,6528 | 66,7760 | 31,8768 | 32,31% | FAIL |
| B9 | 25 | S1 | 119,78 | 108,9998 | 10,5000 | 98,4998 | 90,37% | TARGET |
| B9 | 25 | S2 | 119,78 | 101,3130 | 32,9890 | 68,3240 | 67,44% | TARGET |
| B9 | 25 | S3 | 119,78 | 92,4284 | 65,9780 | 26,4504 | 28,62% | FAIL |
| B9 | 30 | S1 | 111,79 | 101,7289 | 10,5000 | 91,2289 | 89,68% | TARGET |
| B9 | 30 | S2 | 111,79 | 94,5215 | 32,5895 | 61,9320 | 65,52% | TARGET |
| B9 | 30 | S3 | 111,79 | 86,1962 | 65,1790 | 21,0172 | 24,38% | FAIL |
| B9 | 35 | S1 | 103,81 | 94,4671 | 10,5000 | 83,9671 | 88,89% | TARGET |
| B9 | 35 | S2 | 103,81 | 87,7385 | 32,1905 | 55,5480 | 63,31% | TARGET |
| B9 | 35 | S3 | 103,81 | 79,9718 | 64,3810 | 15,5908 | 19,50% | FAIL |
| B10 | 20 | S1 | 151,76 | 138,1016 | 11,5000 | 126,6016 | 91,67% | TARGET |
| B10 | 20 | S2 | 151,76 | 128,4960 | 36,5880 | 91,9080 | 71,53% | TARGET |
| B10 | 20 | S3 | 151,76 | 117,3728 | 74,1760 | 43,1968 | 36,80% | FAIL |
| B10 | 25 | S1 | 142,28 | 129,4748 | 11,5000 | 117,9748 | 91,12% | TARGET |
| B10 | 25 | S2 | 142,28 | 120,4380 | 36,1140 | 84,3240 | 70,01% | TARGET |
| B10 | 25 | S3 | 142,28 | 109,9784 | 73,2280 | 36,7504 | 33,42% | FAIL |
| B10 | 30 | S1 | 132,79 | 120,8389 | 11,5000 | 109,3389 | 90,48% | TARGET |
| B10 | 30 | S2 | 132,79 | 112,3715 | 35,6395 | 76,7320 | 68,28% | TARGET |
| B10 | 30 | S3 | 132,79 | 102,5762 | 72,2790 | 30,2972 | 29,54% | FAIL |
| B10 | 35 | S1 | 123,31 | 112,2121 | 11,5000 | 100,7121 | 89,75% | TARGET |
| B10 | 35 | S2 | 123,31 | 104,3135 | 35,1655 | 69,1480 | 66,29% | TARGET |
| B10 | 35 | S3 | 123,31 | 95,1818 | 71,3310 | 23,8508 | 25,06% | FAIL |
| B11 | 20 | S1 | 183,68 | 167,1488 | 14,5000 | 152,6488 | 91,33% | TARGET |
| B11 | 20 | S2 | 183,68 | 155,6280 | 46,1840 | 109,4440 | 70,32% | TARGET |
| B11 | 20 | S3 | 183,68 | 142,2704 | 93,3680 | 48,9024 | 34,37% | FAIL |
| B11 | 25 | S1 | 172,20 | 156,7020 | 14,5000 | 142,2020 | 90,75% | TARGET |
| B11 | 25 | S2 | 172,20 | 145,8700 | 45,6100 | 100,2600 | 68,73% | TARGET |
| B11 | 25 | S3 | 172,20 | 133,3160 | 92,2200 | 41,0960 | 30,83% | FAIL |
| B11 | 30 | S1 | 160,72 | 146,2552 | 14,5000 | 131,7552 | 90,09% | TARGET |
| B11 | 30 | S2 | 160,72 | 136,1120 | 45,0360 | 91,0760 | 66,91% | TARGET |
| B11 | 30 | S3 | 160,72 | 124,3616 | 91,0720 | 33,2896 | 26,77% | FAIL |
| B11 | 35 | S1 | 149,24 | 135,8084 | 14,5000 | 121,3084 | 89,32% | TARGET |
| B11 | 35 | S2 | 149,24 | 126,3540 | 44,4620 | 81,8920 | 64,81% | TARGET |
| B11 | 35 | S3 | 149,24 | 115,4072 | 89,9240 | 25,4832 | 22,08% | FAIL |

## Shared Cost Sensitivity View

Hipótese extrema de compartilhamento: I_shared=max(I_componentes), suporte uma vez por usuário, E=eF_bundle preservado. Não prova economia de escala: custos exclusivos não podem ser removidos na aplicação real. Família paramétrica:
C(α)=E+Imax+S_unit+α×[(Isum−Imax)+(n−1)S_unit], α∈[0,1].
α=1 aditivo; α=0 extremo compartilhado; testar também ponto médio α=0,5. N não muda. Nenhum α escolhido como realidade.

Tabela cobre todos os FDs; colunas apresentam Gate em α=0 / α=0,5 / α=1.
| Bundle | FD | S1 shared / médio / aditivo | S2 shared / médio / aditivo | S3 shared / médio / aditivo |
|---|---:|---|---|---|
| B1 | 20 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / PASS / CONDITIONAL |
| B1 | 25 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B1 | 30 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B1 | 35 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B2 | 20 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / PASS / CONDITIONAL |
| B2 | 25 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / PASS / CONDITIONAL |
| B2 | 30 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B2 | 35 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B3 | 20 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / PASS / CONDITIONAL |
| B3 | 25 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / PASS / FAIL |
| B3 | 30 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B3 | 35 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B4 | 20 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / PASS / CONDITIONAL |
| B4 | 25 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / PASS / CONDITIONAL |
| B4 | 30 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / CONDITIONAL |
| B4 | 35 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B5 | 20 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B5 | 25 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B5 | 30 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / FAIL / FAIL |
| B5 | 35 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / FAIL / FAIL |
| B6 | 20 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B6 | 25 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B6 | 30 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B6 | 35 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / FAIL / FAIL |
| B7 | 20 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B7 | 25 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B7 | 30 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B7 | 35 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / FAIL / FAIL |
| B8 | 20 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / PASS / FAIL |
| B8 | 25 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B8 | 30 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B8 | 35 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | PASS / CONDITIONAL / FAIL |
| B9 | 20 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B9 | 25 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B9 | 30 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B9 | 35 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B10 | 20 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / PASS / FAIL |
| B10 | 25 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B10 | 30 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B10 | 35 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B11 | 20 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / PASS / FAIL |
| B11 | 25 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B11 | 30 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |
| B11 | 35 | TARGET / TARGET / TARGET | TARGET / TARGET / TARGET | TARGET / CONDITIONAL / FAIL |

Referências: [Dashboard](NF-01D-decision-dashboard.md), [FD35 e assentos/promoções](NF-01D-fd35-validation.md), [Reverse Test](NF-01D-reverse-cost-test.md). Resultados são gates simulados, nunca MARGIN GATE FINAL CLEARED.
