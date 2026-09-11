# NF-01C — Controlled Cost Parameters

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

Cálculos/estados de preços e Vectorizer abaixo pertencem ao baseline anterior. Valores vigentes, cenários e direção atual estão nas referências acima; dados reais continuam pendentes.

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

**TAX MODEL — TBD / HUMAN INPUT REQUIRED**. **PAYMENT PROVIDER — TBD**. Nenhum enquadramento, município, regime, alíquota ou provedor real presumido.

## Contrato de parâmetros

| Parâmetro | Unidade / incidência candidata | Valor real | Evidência necessária |
|---|---|---|---|
| EffectiveTaxRate | Fração da base fiscal aplicável; linear em F somente se validado | UNKNOWN | Base, função, incidência, período e fonte humana competente |
| PaymentPercentageFee | Fração do valor cobrado, se essa for a tarifa | UNKNOWN | Condições de cobrança |
| PaymentFixedFee | BRL por transação | UNKNOWN | Tarifa, frequência e agrupamento |
| SettlementCost | BRL por período ou função de liquidação | UNKNOWN | Condições e base, sem inventar antecipação |
| RefundCost | BRL incremental por período/coorte | UNKNOWN | Eventos, frequência e tarifas; estorno de receita separado |
| ChargebackCost | BRL incremental por período/coorte | UNKNOWN | Perdas/tarifas e frequência sem duplicar receita revertida |
| Infra / storage / processing / third-party | BRL por usuário/assento/uso e período | UNKNOWN | Driver, curva de uso, cost_id e evidência |
| SupportCostPerUser | BRL mensal incremental, LOW/TYPICAL/HIGH | UNKNOWN | Demanda/tempo/custo e degraus |

Cada input registra classe, fonte/data, unidade/período, intervalo válido, responsável e condição de revisão. UNKNOWN=null, nunca zero. ACTUAL exige evidência; ILLUSTRATIVE não vira custo real. EffectiveTaxRate corresponde ao t anterior; PaymentPercentageFee ao q; PaymentFixedFee ao f.

## Sensibilidade paramétrica

Caso linear validado: D=F(t+q)+f+s+r+b+o; N=F−D; C exclui todos esses itens já deduzidos. s/r/b são custos normalizados para mesma unidade/período, não percentuais arbitrários. Reembolsos/chargebacks que revertem receita reduzem a receita uma vez; taxas incrementais são itens distintos. Fora desse caso usar funções reais.

Cmax_TARGET=0,40N; Cmax_PASS=0,50N; Cmax_CONDITIONAL=0,60N.
Aumento de t ou q em Δ reduz cada teto em F×Δ×(1−m). Aumento de R$1 em f ou outro custo deduzido reduz tetos em R$0,40/0,50/0,60, respectivamente. Para C fixo e N>0, M=1−C/N diminui quando N cai; se C=0, M permanece 100% enquanto N>0. Isso não significa ausência de necessidade de cobertura fixa.

## ILLUSTRATIVE TAX SCENARIO

Exemplo exclusivamente matemático: F=100, C=40, q=f=s=r=b=o=0 ilustrativos para isolar imposto. NÃO representa produto/preço/custo/tributação NEXACT.

| EffectiveTaxRate ilustrativa | N | Contribution | M exata aproximada | Classe da simulação | TARGET ceiling | PASS ceiling | CONDITIONAL ceiling |
|---|---:|---:|---:|---|---:|---:|---:|
| 0% | 100 | 60 | 60% | TARGET | 40 | 50 | 60 |
| 10% | 90 | 50 | 55,5556% | PASS | 36 | 45 | 54 |
| 20% | 80 | 40 | 50% | PASS | 32 | 40 | 48 |
| 25% | 75 | 35 | 46,6667% | CONDITIONAL | 30 | 37,50 | 45 |
| 40% | 60 | 20 | 33,3333% | FAIL | 24 | 30 | 36 |

Os percentuais apenas exercitam fronteiras matemáticas; não representam regime plausível/recomendado. Nenhum gate de produto real é alterado por essa fixture.

## Ticket baixo e cobrança

Vectorizer FD35 F=12,94. Shock isolado ILLUSTRATIVE f=1 e demais deduções=0: N=11,94; PASS ceiling=5,97, contra limite pré-deduções 6,47. A taxa representa 7,73% de F, mas não se deve confundir isso com queda fixa de 7,73 pontos na margem líquida: efeito em M depende de C/N. Processing/raster, storage, terceiros, eventual IA e suporte disputam o custo permitido.

Com q/f iguais por hipótese, 12 cobranças mensais custam 12qF+12f; uma cobrança futura anual equivalente custa q(12F)+f. Diferença 11f, sem criar preço anual ou acumular desconto. Parcelamento e contratos podem mudar taxas, liquidação, risco e devoluções. Não assumir cobrança anual por ser mais eficiente na hipótese. Cobrança agrupada de bundle conta f uma vez, não por add-on.

As seções 22–24 recebidas estabelecem [LOW-TICKET ECONOMICS REVIEW](NF-01C-vectorizer-low-ticket-review.md), sem criar exclusão, piso de preço, cota ou exceção comercial.

## Infrastructure Costs — seção 26 completa

**DATA REQUIRED**. Estrutura de coleta por componente, sem afirmar que todos são usados na arquitetura atual:

| Componente | Driver a verificar | Valor real |
|---|---|---|
| Hosting | Instância/capacidade, tempo e consumo incremental | UNKNOWN |
| Storage | Volume, retenção, operações e transferência | UNKNOWN |
| Database | Capacidade, operações e armazenamento | UNKNOWN |
| Authentication | Usuários ativos, eventos e tarifa aplicável | UNKNOWN |
| CDN | Transferência, requisições e cache | UNKNOWN |
| Telemetry | Eventos, ingestão e retenção | UNKNOWN |
| APIs | Chamadas, unidades e contrato externo | UNKNOWN |
| AI | Uso/tokens/jobs e modelo, caso exista | UNKNOWN |
| Processing | Tempo, recursos e frequência de jobs | UNKNOWN |
| Update distribution | Downloads, tamanho e frequência de atualização | UNKNOWN |
| Licensing infrastructure | Eventos, usuários/assentos e capacidade | UNKNOWN |

Para cada componente: cost_id, produto/escopo, fonte/data, moeda/período, unidade, valor/intervalo, driver, função de incidência e responsável. Preservar separação FIXED/VARIABLE/SEMI-VARIABLE do NF-01B, sem dupla contagem.

**Shared / Fixed Infrastructure:** custo que existe independentemente de um Founder adicional. **Incremental Infrastructure:** custo associado ao aumento de usuários, assentos, armazenamento, processamento, chamadas, tráfego, autenticação, telemetria, distribuição ou outro recurso mensurável. Um mesmo serviço pode ter parcela fixa e incremental: separar itens e drivers, sem atribuir toda a fatura ao usuário adicional. Degraus de capacidade devem aparecer no cenário que os aciona.

Margin Gate prioriza a parcela incremental; Fully Loaded inclui alocação fundamentada como análise complementar. Registro sem valor real fica UNKNOWN; não presumir custo zero nem rateio arbitrário.

## Support Cost — DATA REQUIRED

Por produto, escopo e período: SupportCostPerUser = soma por categoria de (SupportMinutesPerUser × SupportCostPerMinute). Registrar minutos observados, amostra, período, número de usuários, custo incremental por minuto e fonte; estimativas sustentadas precisam intervalo/classe, não rótulo ACTUAL automático. LOW/TYPICAL/HIGH continuam sem valores inventados.

| Categoria | Medição e separação |
|---|---|
| Onboarding | Minutos por entrada; separar evento inicial da recorrência |
| Suporte técnico | Tickets/tempo por assunto técnico; não repetir em suporte de produto |
| Suporte comercial | Dúvidas de cobrança, oferta e elegibilidade |
| Recuperação de conta | Eventos e duração; separar custo de autenticação já registrado |
| Atendimento Founder | Atendimento específico, sem supor serviço ilimitado |
| Triagem de feedback | Tempo efetivo de triagem; desenvolvimento posterior separado |
| Incidentes | Tempo incremental e usuários afetados; medir concentração/pico |
| Suporte de produto | Categoria residual de uso do produto, sem dupla contagem de tickets técnicos |

Categorias mutuamente exclusivas por apontamento de tempo, ou frações que somem ao total do evento. Não dividir onboarding por horizonte arbitrário: registrar fluxo de entradas ou horizonte explícito. Não presumir mesmo suporte em todos os produtos. Salário/base já incorrido pertence à visão fixa; trabalho incremental/degrau de contratação exige evidência. Para N e C0 sem suporte, teto de suporte no PASS=0,50N−C0; TARGET=0,40N−C0; limite CONDITIONAL=0,60N−C0. Resultado negativo significa ausência de espaço para custo não negativo nessa faixa.
