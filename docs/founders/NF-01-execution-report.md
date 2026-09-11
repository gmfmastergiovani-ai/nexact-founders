# NF-01 — Execution Report

## Status

**MODEL_COMPLETE_DATA_REQUIRED**. Marco documental e modelo concluídos; recomendação comercial quantitativa ainda não está pronta. Data: **2026-09-10**.

## Baseline

Commit **62fb438225f44b45bee77288cb00c4f5b75cb09c**; tag **nf-00-homologated**. Leituras obrigatórias realizadas. 21/21 decisões preservadas; nenhuma contradição material identificada. Artefatos NF-00 e entry brief não modificados.

## Branch

**codex/nf-01-commercial-model**, criada a partir da tag homologada. Prefixo codex/ segue convenção do ambiente; não houve trabalho direto no master.

## Commit

Entrega preparada para commit **docs(founders): model NF-01 discounts and evidence gates**. O hash real é entregue na resposta final após o commit e pode ser obtido por `git log -1 --format=%H -- docs/founders/NF-01-execution-report.md`. Este relatório integra o próprio commit; não contém hash autorreferente. Nenhuma tag adicional prevista.

## Data Quality

Fontes locais de produto e prontidão identificadas em [Open Data Requirements](NF-01-open-data-requirements.md), com proveniência e limites. Beta, capability, disponibilidade editorial e planos visuais não comprovam preço/licença comercial. Nenhum preço/custo real suficiente para completar uma linha; threshold também ausente. FACT, HUMAN DECISION, INPUT, ASSUMPTION e UNKNOWN segregados.

## Discount Scenarios

**FD20 / FD25 / FD30 / FD35 — 20% / 25% / 30% / 35%**: fórmulas, frações exatas do preço-base e fronteiras de custo calculadas. Resultados financeiros reais UNKNOWN. Fixture sintética separada usada exclusivamente para validar aritmética; não representa produto, receita ou margem NEXACT.

## Founder Discount Architecture

**Matrix — recomendação provisória para análise**, confiança LOW; permite tratar produtos/planos com fronteiras distintas. Universal ou Bands continuam alternativas de simplificação conforme evidências; nenhuma arquitetura comercial final homologada.

## Margin Gate

**INSUFFICIENT_DATA** em todas as **56 linhas candidatas × cenário**. Framework PASS/CONDITIONAL/FAIL/INSUFFICIENT_DATA proposto. **MINIMUM ACCEPTABLE CONTRIBUTION MARGIN — OPEN PARAMETER**. Threshold variável, Kmax, Headroom e fronteira entre FD35/FD30 formalizados sem limiar arbitrário.

## Long-Term Protection

Stress parametrizado para preço-base, inflação, infraestrutura, terceiros, suporte, evolução de produto, mudança de plano e arquitetura comercial. Nenhum resultado real sustentável demonstrado por falta de dados; proteção percentual de longa duração preservada. Grade potencial de 324 combinações por produto/plano/escopo, não execução fictícia de testes econômicos.

## Personal / Organizational Scope

A — Personal Seat, B — Limited Team, C — Organization Offer comparados. A recomendado como referência inicial de estudo, sem fixar limite contratual. Quantidades de equipe UNKNOWN. PF permanece Founder; organizações não recebem identidade ou licença ilimitada.

## Product Candidates

14 candidatos individualizados. Nenhum COMMERCIAL READY comprovado. NexactCAD Desktop e FÁCIL Apps/Agenda têm evidência Beta/teste para EARLY ACCESS; Architecture, Vectorizer e Mobile têm evidência de desenvolvimento; Topography e demais casos insuficientes continuam qualificados na matriz. Menção nominal não é inclusão comercial; Família Fácil não é pacote automaticamente elegível.

## Recommended Commercial Direction

Buscar maior desconto razoavelmente sustentável por escopo. Não recomendar percentual final sem custos/preços/margem mínima e stress. Best Eligible Price recomendado conceitualmente para revisão humana, com elegibilidade/comparabilidade e sem stacking; não homologado.

## Confidence

Arquitetura provisória: **LOW**. Percentual e sustentabilidade reais: **INSUFFICIENT_DATA**.

## Missing Data

SKU/licença/prontidão; tabela e unidade/moeda/período; tributos/taxas; custos variáveis/infra/terceiros; suporte; margem mínima; uso/assentos; evolução de custos; volume e custos fixos do programa; regras promocionais e validação jurídica.

## Risks

Confundir Beta/planos visuais com oferta, presumir custo zero em software local, dupla contagem, ignorar suporte e cauda de uso, extrapolar desconto entre módulos, conceder equipe ilimitada, reduzir proteção arbitrariamente ou presumir 100 assinantes. Nenhum risco é compensado por receita/CAC/conversão/churn inventados.

## Files Created

- [NF-01-commercial-model.md](NF-01-commercial-model.md)
- [NF-01-founder-discount-matrix.md](NF-01-founder-discount-matrix.md)
- [NF-01-margin-gate.md](NF-01-margin-gate.md)
- [NF-01-sensitivity-analysis.md](NF-01-sensitivity-analysis.md)
- [NF-01-benefit-scope.md](NF-01-benefit-scope.md)
- [NF-01-open-data-requirements.md](NF-01-open-data-requirements.md)
- [NF-01-execution-report.md](NF-01-execution-report.md)

README atualizado somente para índice/status do NF-01. Nenhum código/produto alterado.

## Validation

**PASS do modelo documental:** 23 verificações aritméticas/de classificação com inputs sintéticos isolados, sem dados NEXACT inventados. Cobrem os quatro descontos, deduções/infraestrutura sem dupla contagem, fronteira de threshold, inversão dmax, FD35 versus FD30, UNKNOWN, receita zero, sensibilidade de suporte, agregação ponderada e estados do gate. Matrix com 14 candidatos × quatro descontos e gate INSUFFICIENT_DATA consistente. Referências locais e escopo Git conferidos antes do commit; documentação do baseline sem alterações.

Checklist para recomendação comercial pronta: fórmulas e cobertura conceitual PASS; disponibilidade de dados e resultados reais por produto **DATA REQUIRED**. Legal Gate **PENDING FINAL VALIDATION**; Margin Gate não liberado. Não declarar COMMERCIAL_MODEL_APPROVED_FOR_HUMAN_REVIEW só porque a documentação está completa.

## Git Status

Baseline inicialmente limpo. Mudanças autorizadas: sete novos documentos NF-01 e README. Commit local requerido pelo usuário; conferir árvore limpa após criação. Tag nf-00-homologated não movida/alterada; nenhum push ou remote criado.

## Next Human Decision

Fornecer/priorizar dados de um produto/plano e homologar mínimo de margem, horizonte/stress e escopo. Revisar arquitetura Matrix provisória e Best Eligible Price. Somente após resultados reais escolher percentuais e condições comerciais.

Parada: não publicar percentual, abrir Interest List/piloto, implementar checkout, alterar preço de produto ou transformar recomendação em oferta. Aguardar homologação humana do NF-01.
