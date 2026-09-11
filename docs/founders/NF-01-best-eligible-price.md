# NF-01C — Best Eligible Price

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

Cálculos/estados de preços e Vectorizer abaixo pertencem ao baseline anterior. Valores vigentes, cenários e direção atual estão nas referências acima; dados reais continuam pendentes.

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

**HUMAN COMMERCIAL POLICY — APPROVED**, conforme seções 18–19 recebidas do NF-01C: melhor preço não cumulativo ao qual o Founder seja legitimamente elegível. **MINIMUM ELIGIBLE FINAL PRICE** entre Founder Price, promoção aplicável e outra condição expressamente autorizada, respeitando escopo e validade.

Exemplo humano vigente: Standard Price=100; Founder Price=65; Public Promotion=60; elegível paga **60, não 39**. Não aplicar novamente Founder Discount à promoção. Recalcular contribuição pelo preço vencedor na política líquida vigente; promoção precisa análise antes da oferta, não recusa improvisada de benefício já prometido.

## Continuação humana — seções 20–21

Comparar Founder Price, promoção pública aplicável, preço promocional elegível e outra condição expressamente autorizada. Aplicar **MINIMUM ELIGIBLE FINAL PRICE**, sem stacking automático. Excluir condições para as quais o usuário não seja elegível antes de calcular o mínimo.

Promoção temporariamente melhor não reduz nem extingue **Founder Benefit Protection**. Quando terminar, a condição Founder volta a determinar o preço aplicável, respeitada a avaliação de outras condições que continuem legitimamente elegíveis. Não registrar perda do desconto Founder por ter aplicado promoção temporária.

Exemplo com preços constantes da instrução: Founder 65 e promoção elegível 60 → paga 60 durante a promoção; após seu término, sem outra condição elegível melhor, volta a 65. Não aplicar 35% sobre 60 e não remover a condição Founder subjacente. Nenhum código ou oferta implementado.

## Histórico NF-01B

O estado de recomendação não homologada abaixo é histórico e foi substituído pela aprovação humana acima.

**RECOMMENDED FOR HUMAN REVIEW — NOT HOMOLOGATED**. Compatível conceitualmente com NON-CUMULATIVE; não cria nova promessa.

Para mesma configuração, período, região, moeda, impostos, assentos e condições comparáveis:
EligiblePrices={FounderPrice, preços de promoções públicas válidas às quais o Founder é elegível}.
PayableCandidate=min(EligiblePrices). Guardar fonte/regra e validade da oferta vencedora. Não aplicar desconto Founder ao resultado de promoção.

Exemplo HUMAN-PROVIDED: FounderPrice R$70; promoção pública elegível R$65 → candidato R$65, nunca R$65 menos Founder Discount. Desconto não acumula, identidade e condição Founder subjacente permanecem; ao expirar promoção aplicar regra válida para próxima cobrança, sujeita a termos claros, sem surpresa ou retroatividade presumida.

| Dimensão | Avaliação |
|---|---|
| Clareza | Evita Founder pagar mais por oferta realmente comparável; comunicar preço, prazo e renovação |
| Sustentabilidade | Recalcular N/C/m usando preço vencedor; promoção menor pode falhar mesmo se FD passa |
| Elegibilidade | Promoção para novos clientes, anual ou outro SKU não é automaticamente comparável ao mensal vigente |
| Implementação futura | Avaliação determinística de regras, versão/auditoria, desempate, arredondamento e vencimento; nenhuma implementação neste marco |
| Limites | Não promete menor preço universal, retroativo, de revendedor ou de contratos negociados |

Não anunciar promoção incompatível com proteção/margem esperando recusar apenas no checkout. Resolver regras e gates antes da oferta; subsídio promocional requer decisão humana explícita. Economia nominal não garante sustentabilidade; decisão final inclui termos de renovação/cancelamento e escopo.
