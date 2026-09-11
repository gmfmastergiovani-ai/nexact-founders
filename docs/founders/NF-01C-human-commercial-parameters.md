# NF-01C — Human Commercial Parameters

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

| Product | Modeling Price | FD35 | Expected | Conservative | Stress | Direction |
|---|---:|---:|---|---|---|---|
| P2 — PRO 2D | 89,90 | 58,44 | TARGET 92,4784% | TARGET 73,7219% | CONDITIONAL 42,0320% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| P3 — PRO 3D | 119,90 | 77,94 | TARGET 92,9503% | TARGET 75,8217% | CONDITIONAL 45,1543% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| A — Architecture | 39,90 | 25,94 | TARGET 87,2910% | PASS 56,8565% | FAIL 3,3234% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| T — Topography | 49,90 | 32,44 | TARGET 88,1438% | TARGET 60,7668% | FAIL 12,5876% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| V — Vectorizer | 34,90 | 22,69 | TARGET 85,4707% | PASS 51,3773% | FAIL -9,4070% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B1 — P2+A | 129,80 | 84,37 | TARGET 90,8827% | TARGET 68,8006% | FAIL 31,4335% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B2 — P3+A | 159,80 | 103,87 | TARGET 91,5363% | TARGET 71,3024% | FAIL 35,7812% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B3 — P2+T | 139,80 | 90,87 | TARGET 90,9302% | TARGET 69,3202% | FAIL 32,6160% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B4 — P3+T | 169,80 | 110,37 | TARGET 91,5370% | TARGET 71,5816% | FAIL 36,4933% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B5 — P2+V | 124,80 | 81,12 | TARGET 90,5174% | TARGET 67,7789% | FAIL 29,1642% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B6 — P3+V | 154,80 | 100,62 | TARGET 91,2630% | TARGET 70,5611% | FAIL 34,0996% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B7 — P2+A+V | 164,70 | 107,06 | TARGET 89,7357% | TARGET 65,3562% | FAIL 23,9990% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B8 — P3+A+V | 194,70 | 126,56 | TARGET 90,4489% | TARGET 67,9405% | FAIL 28,7165% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B9 — P2+T+V | 174,70 | 113,56 | TARGET 89,8393% | TARGET 65,9696% | FAIL 25,3729% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B10 — P3+T+V | 204,70 | 133,06 | TARGET 90,5025% | TARGET 68,3369% | FAIL 29,6544% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |
| B11 — P3+A+T+V | 244,60 | 158,99 | TARGET 89,9779% | TARGET 66,6154% | FAIL 26,1057% | UNIVERSAL_FD35_CANDIDATE; REAL_COST_VALIDATION_REQUIRED |

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

**COMMERCIAL_POLICY_DEFINED_COST_DATA_REQUIRED** — 2026-09-11. Escopo humano 1–37 completo. Este é o índice final de parâmetros, pendências e Market × Margin; o [registro humano já criado](NF-01C-human-commercial-policy.md) preserva decisões e fórmula, sem duplicação de sua análise.

## Estados finais

| Item | Estado |
|---|---|
| Margin Policy | **APPROVED FOR NF-01 MODELING**: TARGET≥60%; PASS≥50%; CONDITIONAL≥40% e <50%; FAIL<40%, sobre receita líquida |
| Primary Seat | **APPROVED COMMERCIAL DIRECTION** |
| Additional Seats | **SEPARATE RULE — PENDING** |
| Best Eligible Price | **APPROVED**, mínimo final legitimamente elegível, sem stacking |
| FD20/FD25/FD30 | Cenários de modelagem, não homologados |
| FD35 | **PRIORITY SCENARIO — NOT YET APPROVED** |
| Vectorizer | **LOW-TICKET ECONOMICS REVIEW — REQUIRED**, avaliação documental preparada, validação de custos pendente |
| PRO 3D | **COMMERCIAL READINESS GATE — PENDING** |

Inputs BRL mensais permanecem humanos de modelagem: Free0; PRO2D89,90; PRO3D119,90; Architecture+39,90; Topography+49,90; Vectorizer+19,90. [64 reavaliações / 192 tetos](NF-01C-discount-evaluation.md) preservados; nenhum PASS de produto real.

## Remaining Human Inputs

Lista consolidada substitui pedidos históricos já resolvidos. Não pedir novamente denominador, thresholds, direção do principal ou aprovação de Best Eligible Price.

| Grupo / item | WHY NEEDED | WHAT IT UNLOCKS | CURRENT STATUS |
|---|---|---|---|
| Critical 1 — Tributação efetiva | Determina deduções/bases | NetRevenue com tributação aplicável | TAX MODEL — TBD / HUMAN INPUT REQUIRED |
| Critical 2 — Cobrança | Percentual, fixo e custos de eventos alteram N | NetRevenue e sensibilidade de baixo ticket | DATA REQUIRED; PAYMENT PROVIDER — TBD |
| Critical 3 — Infra incremental | Separa custo de servir de base compartilhada | C por uso/usuário/assento e stress | DATA REQUIRED |
| Critical 4 — Externos específicos | APIs/IA/licenças/processamento podem variar por produto | C por produto/bundle sem dupla contagem | DATA REQUIRED |
| Critical 5 — Suporte | Tempo/demanda variam por produto e nível de uso | C por usuário e stress de suporte | DATA REQUIRED |
| Commercial / Operational 6 — Adicionais | Evita extensão ilimitada e define unidade comercial | Regra A/B/C e limites | SEPARATE RULE — PENDING |
| Commercial / Operational 7 — Dependências add-ons | Define bases, assentos e compatibilidade elegíveis | Escopo comercial real dos bundles | PENDING |
| Commercial / Operational 8 — Anual | Equivalência ×12 não define contrato ou desconto | Oferta anual futura e cobrança correspondente | TBD |
| Commercial / Operational 9 — Vectorizer standalone | Exige preço/operação próprios | Avaliação V4 | TBD |
| Commercial / Operational 10 — PRO 3D | Margem não demonstra capacidades/prontidão | Revisão do Commercial Readiness Gate | PENDING |

Próximo conjunto mínimo: preencher Critical 1–5 para uma configuração mensal candidata prioritária (PRO 2D/assento principal, sem declarar catálogo), com fonte, período, unidade e intervalo/nível de uso. Recalcular FD35 e os demais FDs com a política já definida. Para expandir para add-ons/equipes, resolver 6–7; anual/standalone podem permanecer fora do escopo até 8–9. Nenhuma oferta 3D antes de 10. Critérios de stress e cobertura fixa continuam na análise econômica, sem fragmentar esta lista em novas perguntas.

## Margin Gate × Market Position

Base de mercado: [comparações históricas NF-01B](NF-01B-market-gap.md), derivadas da pesquisa NF-01A de 2026-09-10; não nova cotação ou paridade funcional comprovada. Cada célula FD20/25/30/35 abaixo aplica-se separadamente aos quatro cenários.

| Product | Market Position | FD | Margin Status | Recommendation |
|---|---|---|---|---|
| PRO 2D | Atratividade nominal frente a LT/Standard; paridade não comprovada | 20/25/30/35 | INSUFFICIENT_DATA | ATTRACTIVE BUT UNPROVEN; validar custos |
| PRO 3D | Atratividade nominal frente a AutoCAD/Pro; readiness pendente | 20/25/30/35 | INSUFFICIENT_DATA | ATTRACTIVE BUT UNPROVEN; custos e readiness |
| Architecture | Benchmark modular insuficiente | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA |
| Topography add-on | Comparação requer base; sem paridade modular | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA |
| Vectorizer add-on | Benchmark isolado insuficiente | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA; LOW-TICKET REVIEW |
| B1 | Sem comparador de bundle validado | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA |
| B2 | Sem comparador de bundle validado | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA |
| B3 | Inferior nominalmente a Métrica na comparação anual equivalente | 20/25/30/35 | INSUFFICIENT_DATA | ATTRACTIVE BUT UNPROVEN |
| B4 | FDs inferiores nominalmente a Métrica; público-modelo era superior | 20/25/30/35 | INSUFFICIENT_DATA | ATTRACTIVE BUT UNPROVEN; readiness |
| B5 | Sem comparador do conjunto validado | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA |
| B6 | Sem comparador do conjunto validado | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA |
| B7 | Sem comparador do conjunto validado | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA |
| B8 | Sem comparador do conjunto validado | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA |
| B9 | Sem comparador do conjunto validado | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA |
| B10 | Sem comparador do conjunto validado | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA |
| B11 | Sem comparador do conjunto validado | 20/25/30/35 | INSUFFICIENT_DATA | INSUFFICIENT DATA |

Free: mercado/escopo insuficientes; margem percentual NOT_APPLICABLE e custos de servir desconhecidos. Não extrapolar atratividade da base para bundle com módulos adicionais.

**ATTRACTIVE AND SUSTAINABLE** exigirá atratividade demonstrada e dados financeiros/stress satisfatórios; nenhuma linha assim classificada. **SUSTAINABLE BUT NOT COMPETITIVELY ATTRACTIVE** exigirá sustentabilidade demonstrada e evidência de desvantagem competitiva; nenhuma linha assim classificada. **ATTRACTIVE BUT UNPROVEN** aqui é sinal nominal limitado, nunca prova de equivalência ou aprovação. Preço inferior ao concorrente não basta.

## Documentos de aplicação

- [Margin Policy, proteção e Margin Erosion](NF-01C-margin-policy.md)
- [Seat Policy](NF-01C-seat-policy.md)
- [Best Eligible Price](NF-01-best-eligible-price.md)
- [Vectorizer V1–V4](NF-01C-vectorizer-low-ticket-review.md)
- [Custos, infraestrutura e suporte](NF-01C-controlled-cost-parameters.md)
- [Execution Report](NF-01-execution-report.md)

Parada: nenhuma oferta, FD35, regime, gateway, anual, standalone ou desconto adicional homologado; nenhuma alteração de percentual protegido, produto, automação ou lançamento. Próxima etapa depende de dados humanos.
