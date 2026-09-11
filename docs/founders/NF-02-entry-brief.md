# NF-02 — Entry Brief

**READY FOR AUTHORIZED SPECIFICATION WORK — NOT STARTED**. Preparado pelo NF-01F porque **COMMERCIAL_MODEL_CONDITIONALLY_HOMOLOGATED**. Não é autorização para executar NF-02, implementar ou admitir membros.

## Objetivo do próximo marco

**NF-02 — Founder Membership, Admission & Numbering System** deverá transformar regras humanas existentes em especificação implementável. Este brief define entradas, fronteiras e critérios de revisão, sem desenhar banco/API ou implementar sistema.

Entradas: [NF-00 Consolidated Specification](NF-00-consolidated-specification.md), [NF-00 Decision Register](NF-00-decision-register.md), [NF-01 Commercial Model](NF-01-commercial-model-consolidated.md), [NF-01 Decision Register](NF-01-decision-register.md).

## Regras que a especificação deverá preservar

- Admissão híbrida por candidatura/convite, mesma régua; nenhuma compra de produto exigida para identidade Founder.
- HOLD finito de capacidade, nunca ordinal; prazo TBD a resolver sem inventar neste brief.
- Admission Commit como momento de atribuição formal; ordem efetiva de commits, backend controlado, unicidade, transação, concorrência, idempotência e auditoria.
- Exatamente100 posições possíveis. A+H≤100, A inclui todas as atribuições históricas e RETIRED; A não diminui. Expiração antes de commit libera capacidade, não número.
- Founder Number non-transferable, atribuído não reutilizado; centésima atribuição fecha admissões; geração não reabre.
- Founder Identity histórica separada de membership ACTIVE/SUSPENDED/CLOSED e entitlements. CLOSED+RETIRED terminal, sem reativação informal.
- Recuperação da mesma pessoa não transfere identidade; falha pós-commit requer recuperação idempotente, sem nova atribuição.
- Privacidade/minimização/retensão por finalidade e Legal Gate; não criar diretório público ou retenção ilimitada.
- Universal FD35 condicional não torna compra, pagamento ou gate comercial condição para conceder número. Ativação comercial exige seus próprios gates.

## Conteúdo esperado após autorização

Especificar fluxos/estados, atores/permissões, critérios de transição, fronteiras de identidade/conta, contrato de invariantes, cenários de concorrência/erro/recuperação, trilha de auditoria e critérios de aceitação. Identificar decisões operacionais ainda necessárias (prazo HOLD, evidências, recurso, responsáveis e capacidade). Não inferir valores quantitativos do silêncio.

Revisão futura deverá demonstrar que convite/aprovação/Interest List não emitem número; HOLD expirado não consome ordinal; retry pós-commit não duplica; encerramento não recicla; concorrência não cria posição101; cancelamento de assinatura não apaga automaticamente identidade.

## Gates e exclusões

Custos reais comerciais, Legal Gate, catálogo nominal, PRO3D readiness e autorização de lançamento continuam pendentes. Não bloqueiam preparar uma especificação documental autorizada, mas bloqueiam operações/ofertas conforme aplicabilidade. Antes de dados pessoais reais, coleta ou operação, satisfazer gates pertinentes.

Este brief não inicia backend, checkout, pagamento, Founder Number, dashboard, Interest List, badge ou certificado. **Aguardar autorização humana para NF-02.**
