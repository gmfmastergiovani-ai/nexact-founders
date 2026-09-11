# NF-01A — Feature / Price Positioning Matrix

## Atualização vigente NF-01E — 2026-09-11

**R$34,90 — CURRENT PRICING MODELING INPUT** para Vectorizer; somente esse preço mudou. **R$19,90 — SUPERSEDED PRICING MODELING INPUT**. Histórico preservado abaixo; decisões de margem, assentos, proteção e Best Eligible Price continuam vigentes conforme NF-01C. Sem oferta ou homologação FD35.
[Referência atual de repricing](NF-01E-vectorizer-repricing.md) · [Dashboard](NF-01E-decision-dashboard.md) · [Universal × Matrix](NF-01E-universal-vs-matrix.md).

Cálculos/estados de preços e Vectorizer abaixo pertencem ao baseline anterior. Valores vigentes, cenários e direção atual estão nas referências acima; dados reais continuam pendentes.

## HISTORICAL — PRESERVE — baseline anterior ao NF-01E

O conteúdo abaixo é preservado para rastreabilidade. Ocorrências de19,90,12,94 e resultados derivados antigos são históricos/superseded, não CURRENT MODEL. Políticas humanas não relacionadas ao preço não são revogadas por esta marcação.

Pesquisa: **2026-09-10**. Status: **EVIDENCE-LIMITED COMPARISON**. AVAILABLE = capacidade comprovada na fonte no escopo indicado, não homologação de venda. PARTIAL = limitações expressas; PLANNED = intenção sem entrega; NOT AVAILABLE = ausência explícita no escopo; UNKNOWN = evidência insuficiente. Roadmap nunca conta como AVAILABLE.

## Fontes locais e fronteiras

- N1: [NexactCAD README](<C:/Users/giova/OneDrive/Documentos/NextCAD/README.md>) — runtime 2D/Beta, não catálogo oficial.
- N2: [Commercial Readiness Baseline](<C:/Users/giova/OneDrive/Documentos/NextCAD/docs/commercial-readiness/NEXACTCAD_COMMERCIAL_READINESS_BASELINE.md>) — DXF e bridge DWG; estados comerciais históricos.
- N3: [Architecture interoperability](<C:/Users/giova/OneDrive/Documentos/NextCAD/docs/NCA-13_ARCHITECTURE_INTEROPERABILITY.md>) — semântica DNX e degradação visual DXF/PDF.
- N4: [Vectorizer consolidated](<C:/Users/giova/OneDrive/Documentos/NextCAD/docs/NCV_VECTORIZER_CONSOLIDATED.md>) — conversão local 2D, escopo e limitações.
- N5: [N3D-12B readiness](<C:/Users/giova/OneDrive/Documentos/NextCAD/docs/N3D-12B_PROFESSIONAL_SPATIAL_INTEGRATION_READINESS.md>) — Architecture espacial parcial; Topography/Terrain/Survey NOT_PRESENT.
- N6: [N3D-13A stress](<C:/Users/giova/OneDrive/Documentos/NextCAD/docs/N3D-13A_PERFORMANCE_SCALE_STRESS_VALIDATION.md>) — registro BLOCKED antes dos benchmarks, não resultado de performance aprovado.
- N7: [Architecture entitlement boundary](<C:/Users/giova/OneDrive/Documentos/NextCAD/docs/ADR-070-ARCHITECTURE-ENTITLEMENT-BOUNDARY.md>) — capacidades separadas de planos/preços.

São fotografias documentais consultadas, não nova execução de testes dos produtos. A alocação exata de capacidades em Free/PRO 2D/PRO 3D e dependências de add-on é OPEN.

## NEXACT — funcionalidade comprovada versus plano-modelo

| Feature | Estado observado / fonte | Relação com preço-modelo |
|---|---|---|
| CAD 2D | AVAILABLE em runtime documentado N1 | PRO 2D 89,90 é input; fronteira Free/PRO não comprovada por preço |
| CAD 3D profissional | PARTIAL N5/N6; integração espacial não prova modelador comercial completo | PRO 3D 119,90: readiness PENDING |
| DWG / DXF | PARTIAL no conjunto: DXF implementado; DWG assistido externo, sem DWG nativo N2 | Não prometer paridade DWG plena em qualquer plano |
| Layers | AVAILABLE no escopo N1 | Alocação por SKU OPEN |
| Blocks | UNKNOWN nesta seleção de evidências | Não inferir pela marca CAD |
| Annotations | PARTIAL: cotas/textos documentados, sem paridade total comprovada N1/N4 | Escopo profissional a delimitar |
| Plotting | PARTIAL: publicação PDF/imagem/DXF documentada N2 | Não inferir todas as rotinas de impressão em lote |
| APIs / automation | PARTIAL: contratos/commands internos N7 | Não prova API pública compatível AutoLISP/SDK de concorrente |
| Architecture tools | PARTIAL N3/N5; Roof limitado e Room sem volume | Add-on 39,90; 2D/3D comercial OPEN |
| COGO | UNKNOWN; Survey não presente em N5 | Topography 49,90 não comprova função |
| Terrain | NOT AVAILABLE no inventário N5 | Integração futura não é algoritmo TIN entregue |
| Topography | NOT AVAILABLE no inventário N5 | Candidato comercial; plano-base definitivo OPEN |
| Raster / vectorization | AVAILABLE no escopo local 2D N4; sem OCR externo entregue | Vectorizer 19,90 add-on, não CAD completo |
| Interoperability | PARTIAL N2/N3; DNX canônico, DXF/PDF com limites | Requer workflow/corpus comparável |
| Early Access / maturity | PARTIAL: Beta e gates não concluídos N1/N6 | Nenhuma capacidade rotulada prova COMMERCIAL READY |
| Licensing model | PLANNED como nova arquitetura de preços; contratos técnicos parciais N7 | Monthly BRL input; anual/assentos/entitlements finais OPEN |

**PRO 3D COMMERCIAL READINESS GATE — PENDING.** Nenhum escopo N3D foi alterado. Topography antes INSUFFICIENT EVIDENCE na matriz NF-01 recebe agora evidência específica de ausência no inventário consultado; não alterar roadmap ou criar implementação fictícia.

## Concorrentes — evidência suficiente e lacunas

A matriz é comparação de categorias, não certificação de substituição. UNKNOWN não significa que o concorrente não possua o recurso.

| Feature | AutoCAD LT | AutoCAD | ZWCAD Standard | ZWCAD Pro | Métrica TOPO |
|---|---|---|---|---|---|
| CAD 2D | AVAILABLE | AVAILABLE | AVAILABLE | AVAILABLE | AVAILABLE (CAD próprio) |
| CAD 3D profissional | NOT AVAILABLE | AVAILABLE | PARTIAL (visualização) | AVAILABLE | UNKNOWN |
| DWG/DXF | UNKNOWN nesta coleta específica | UNKNOWN nesta coleta específica | UNKNOWN nesta coleta específica | UNKNOWN nesta coleta específica | UNKNOWN |
| Layers | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN |
| Blocks | AVAILABLE | AVAILABLE | AVAILABLE (limites paramétricos) | AVAILABLE | UNKNOWN |
| Annotations | AVAILABLE | AVAILABLE | AVAILABLE | AVAILABLE | UNKNOWN |
| Plotting | AVAILABLE | AVAILABLE | AVAILABLE | AVAILABLE | UNKNOWN |
| APIs/automation | UNKNOWN nesta coleta | UNKNOWN nesta coleta | PARTIAL versus Pro | AVAILABLE (escopo fabricante) | UNKNOWN |
| Architecture tools | UNKNOWN | AVAILABLE (toolsets; não equivalência BIM) | UNKNOWN | UNKNOWN | UNKNOWN |
| COGO | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN na fonte comercial |
| Terrain | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | PARTIAL (volumetria anunciada; algoritmos não verificados) |
| Topography | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | AVAILABLE no escopo anunciado |
| Raster/vectorization | UNKNOWN | PARTIAL (ferramentas raster/vetor anunciadas) | NOT AVAILABLE raster-to-vector na comparação fabricante | AVAILABLE | PARTIAL (RASTER; vetorização específica UNKNOWN) |
| Interoperability | PARTIAL, formatos específicos não auditados | PARTIAL, formatos específicos não auditados | PARTIAL conforme edição | PARTIAL conforme edição | UNKNOWN |
| Maturity | AVAILABLE comercialmente nas fontes; não teste próprio | AVAILABLE comercialmente nas fontes | AVAILABLE comercialmente nas fontes | AVAILABLE comercialmente nas fontes | AVAILABLE comercialmente nas fontes |
| Licensing | AVAILABLE: assinatura anual/mensal observada | AVAILABLE: assinatura anual/mensal observada | AVAILABLE: oferta anual observada | AVAILABLE: oferta anual observada | AVAILABLE: um ano/um computador na oferta |

Fonte por coluna: [Autodesk comparação](https://www.autodesk.com/br/products/autocad/compare), [ZWSOFT comparação](https://www.zwsoft.com/br/product/zwcad/pricing), [Métrica oferta](https://adquirir.metricatopo.com.br/home/ConhecaMetricaTOPO). AVAILABLE reflete alegação/documentação do fornecedor, não teste independente.

## Ligação com preço e recomendação

[Competitive Positioning](NF-01-competitive-positioning.md) registra LT 1.950/ano, AutoCAD 7.480/ano, Standard 1.661/ano, Pro 2.117/ano, Métrica 1.788/ano como benchmarks datados. Comparar funcionalidade que o usuário realmente necessita, licença, modalidade, suporte e maturidade; não contar todos os checks como valor equivalente.

Preços-modelo PRO 2D/3D são nominalmente competitivos; julgamento de valor total é limitado pela ausência de equivalência funcional e pelo readiness 3D. Base + Topography não deve ser divulgada como alternativa pronta ao Métrica enquanto domínio não estiver comprovado. Vectorizer pede benchmark funcional especializado ou workflow composto, sem preço standalone inventado.

Próximo trabalho necessário: validar matriz por versão/plataforma e workflow, suporte e licença, junto aos responsáveis dos produtos. Não reabrir arquitetura técnica nem publicar alegações comparativas.
