# NF-01B — Best Eligible Price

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
