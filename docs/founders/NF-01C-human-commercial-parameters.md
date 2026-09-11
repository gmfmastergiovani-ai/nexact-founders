# NF-01C — Human Commercial Parameters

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
