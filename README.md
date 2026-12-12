## IA generativa e agentes

- [rag-dotnet-citations](https://github.com/chcm15/rag-dotnet-citations): RAG que cita a fonte e se abstém quando não há evidência, com validação das citações.
- [hybrid-search-rrf](https://github.com/chcm15/hybrid-search-rrf): busca híbrida, BM25 e vetorial, com fusão RRF e reranking, medida com nDCG.
- [mcp-server-dotnet](https://github.com/chcm15/mcp-server-dotnet): servidor MCP com ferramentas seguras para agentes, com erros tratáveis, confirmação e idempotência.
- [mcp-api-parity](https://github.com/chcm15/mcp-api-parity): uma definição de operações gera a API REST, as ferramentas MCP e o OpenAPI, e o CI garante a paridade.
- [hitl-agent-workflow](https://github.com/chcm15/hitl-agent-workflow): fluxo de agentes com aprovação humana nos pontos sensíveis, estado salvo e retomada após reinício.
- [llm-structured-extraction](https://github.com/chcm15/llm-structured-extraction): extração de dados estruturados de texto livre, com esquema, reparo, normalização e deduplicação.
- [n8n-llm-flows](https://github.com/chcm15/n8n-llm-flows): fluxos no n8n para triagem de chamados e extração estruturada com LLM.

## Avaliação, custo e observabilidade de LLMs

- [llm-bakeoff](https://github.com/chcm15/llm-bakeoff): compara LLMs por qualidade, custo e latência, com regra de decisão explícita.
- [rag-eval-harness](https://github.com/chcm15/rag-eval-harness): avalia RAG com recall@k, MRR e fidelidade, comparando estratégias de chunking.
- [prompt-regression-ci](https://github.com/chcm15/prompt-regression-ci): casos de teste de prompt que fazem o pull request falhar se a nota cair.
- [llm-budget-gateway](https://github.com/chcm15/llm-budget-gateway): gateway com orçamento como código, limite por chave, alerta e troca automática de provedor.
- [llm-otel-tracing](https://github.com/chcm15/llm-otel-tracing): rastreamento com OpenTelemetry de tokens, custo e ferramentas por conversa.

## Segurança

- [prompt-injection-lab](https://github.com/chcm15/prompt-injection-lab): defesas em camadas contra injeção de prompt direta e indireta, com suíte de ataques no CI.
- [agent-tool-guardrails](https://github.com/chcm15/agent-tool-guardrails): limites para as ferramentas de agentes, com lista do que é permitido, confirmação humana e teto de passos e de gasto.
- [agent-command-guard](https://github.com/chcm15/agent-command-guard): bloqueia comandos destrutivos de shell e SQL propostos por agentes de IA.
- [pii-masking-lgpd](https://github.com/chcm15/pii-masking-lgpd): mascara CPF, e-mail e telefone antes de logs e de chamadas a LLM.
- [envelope-encryption-blind-index](https://github.com/chcm15/envelope-encryption-blind-index): cifra em envelope por cliente e índice cego para buscar CPF e e-mail cifrados.
- [secure-repo-template](https://github.com/chcm15/secure-repo-template): modelo de repositório com busca de segredos, atualização de dependências e análise de código e de vulnerabilidades no CI.

## Arquitetura e integração

- [hexagonal-orders-api](https://github.com/chcm15/hexagonal-orders-api): API de pedidos com arquitetura hexagonal, DDD tático, testes de arquitetura e ADRs.
- [modular-monolith-guard](https://github.com/chcm15/modular-monolith-guard): monólito modular com fronteiras conferidas no CI e critérios para extrair um módulo.
- [outbox-saga-dotnet](https://github.com/chcm15/outbox-saga-dotnet): outbox transacional, inbox idempotente e saga de pedido com compensação, com PostgreSQL e RabbitMQ.
- [webhook-inbox-idempotent](https://github.com/chcm15/webhook-inbox-idempotent): recebimento de webhooks com assinatura HMAC, proteção contra replay, idempotência e reprocessamento.
- [multitenant-rls-postgres](https://github.com/chcm15/multitenant-rls-postgres): o próprio PostgreSQL isola os dados de cada cliente com Row-Level Security, com matriz de testes no CI.

## Infraestrutura e monitoramento

- [aca-bicep-oidc](https://github.com/chcm15/aca-bicep-oidc): aplicação em container com cofre de segredos e identidade gerenciada, em Bicep, publicada pelo GitHub Actions com OIDC.
- [terraform-azure-modules](https://github.com/chcm15/terraform-azure-modules): a mesma base em módulos Terraform, com testes e lint.
- [monitoring-as-code](https://github.com/chcm15/monitoring-as-code): Prometheus, Grafana e Alertmanager com alertas e painel como código, testados com falha simulada.
