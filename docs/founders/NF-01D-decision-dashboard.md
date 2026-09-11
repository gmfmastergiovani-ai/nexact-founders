# NF-01D — Decision Dashboard

**FD35_SCENARIO_MODEL_READY_FOR_HUMAN_REVIEW**. Todos os resultados financeiros são **ILLUSTRATIVE PLANNING ASSUMPTION**, não custos reais. Recomendação condicionada aos inputs. [Cálculos completos](NF-01D-cost-scenarios.md) e [classificação FD35](NF-01D-fd35-validation.md).

| Product | Public Modeling Price | FD35 Price | Expected Gate | Conservative Gate | Stress Gate | Market Position | Recommendation |
|---|---:|---:|---|---|---|---|---|
| P2 — PRO 2D | 89,90 | 58,44 | TARGET | TARGET | CONDITIONAL | Atratividade nominal histórica; paridade não comprovada | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| P3 — PRO 3D | 119,90 | 77,94 | TARGET | TARGET | CONDITIONAL | Atratividade nominal histórica; paridade não comprovada | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| A — Architecture | 39,90 | 25,94 | TARGET | PASS | FAIL | Comparador suficiente não validado | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| T — Topography | 49,90 | 32,44 | TARGET | TARGET | FAIL | Comparador suficiente não validado | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| V — Vectorizer | 19,90 | 12,94 | TARGET | FAIL | FAIL | Comparador suficiente não validado | FD35_FRAGILE; REAL_COST_VALIDATION_REQUIRED |
| B1 — P2+A | 129,80 | 84,37 | TARGET | TARGET | FAIL | Comparador suficiente não validado | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B2 — P3+A | 159,80 | 103,87 | TARGET | TARGET | FAIL | Comparador suficiente não validado | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B3 — P2+T | 139,80 | 90,87 | TARGET | TARGET | FAIL | Atratividade nominal histórica; paridade não comprovada | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B4 — P3+T | 169,80 | 110,37 | TARGET | TARGET | FAIL | Atratividade nominal histórica; paridade não comprovada | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B5 — P2+V | 109,80 | 71,37 | TARGET | TARGET | FAIL | Comparador suficiente não validado | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B6 — P3+V | 139,80 | 90,87 | TARGET | TARGET | FAIL | Comparador suficiente não validado | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B7 — P2+A+V | 149,70 | 97,31 | TARGET | TARGET | FAIL | Comparador suficiente não validado | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B8 — P3+A+V | 179,70 | 116,81 | TARGET | TARGET | FAIL | Comparador suficiente não validado | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B9 — P2+T+V | 159,70 | 103,81 | TARGET | TARGET | FAIL | Comparador suficiente não validado | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B10 — P3+T+V | 189,70 | 123,31 | TARGET | TARGET | FAIL | Comparador suficiente não validado | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B11 — P3+A+T+V | 229,60 | 149,24 | TARGET | TARGET | FAIL | Comparador suficiente não validado | FD35_STRONG_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |

Free: público/FD35=0; margem NOT_APPLICABLE, custo de servir não fornecido.

Quatro de cinco produtos individuais fortes em S1/S2; Vectorizer frágil. Todos os bundles aditivos fortes pela definição S1/S2, mas FAIL em S3; compartilhamento muda sensibilidade, não prova economia. **MATRIX RECOMMENDED** para revisão. Nenhuma linha classificada Viable/Not Supported pela regra humana nestes inputs, embora falhas S3 sejam materiais.

**Market Price não muda entre S1/S2/S3**: FounderPrice por linha é o mesmo; mudam custos/gates. [Benchmarks NF-01A preservados via Market Gap](NF-01B-market-gap.md), pesquisa histórica2026-09-10, sem nova cotação. Atratividade nominal não vira ATTRACTIVE AND SUSTAINABLE porque uma hipótese produz TARGET.

Próximos dados mínimos: tributação aplicável, cobrança, infra/externos por uso e suporte por produto; confirmar compartilhamento dos bundles. Política de margem definida, não pedir novamente. Readiness PRO3D e Legal Gate pendentes. Sem MARGIN GATE FINAL CLEARED ou homologação FD35.
