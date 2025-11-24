# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-live-commerce-ops.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-live-commerce-ops.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-live-commerce-ops.state.mcp.create` - Criação de novo MCP
- `mcp-live-commerce-ops.state.mcp.update` - Atualização de MCP existente
- `mcp-live-commerce-ops.state.mcp.delete` - Exclusão de MCP
- `mcp-live-commerce-ops.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-live-commerce-ops.state.events.>` - Todos os eventos de estado
- `mcp-live-commerce-ops.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-live-commerce-ops.state.events.template` - Eventos relacionados a templates
- `mcp-live-commerce-ops.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-live-commerce-ops.state.cache.invalidate` - Invalidação de cache
- `mcp-live-commerce-ops.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-live-commerce-ops.mcp.generate` - Geração de projeto MCP
- `mcp-live-commerce-ops.mcp.validate` - Validação de projeto MCP
- `mcp-live-commerce-ops.mcp.deploy` - Deploy de projeto MCP
- `mcp-live-commerce-ops.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-live-commerce-ops.mcp.handlers.>` - Todos os handlers MCP
- `mcp-live-commerce-ops.mcp.handlers.tools` - Handlers de tools
- `mcp-live-commerce-ops.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-live-commerce-ops.ai.chat` - Requisições de chat
- `mcp-live-commerce-ops.ai.rag` - Operações de RAG
- `mcp-live-commerce-ops.ai.memory` - Operações de memória
- `mcp-live-commerce-ops.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-live-commerce-ops.ai.models.>` - Operações com modelos
- `mcp-live-commerce-ops.ai.models.load` - Carregamento de modelo
- `mcp-live-commerce-ops.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-live-commerce-ops.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-live-commerce-ops.infrastructure.storage.>` - Operações de storage
- `mcp-live-commerce-ops.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-live-commerce-ops.services.orchestration.>` - Operações de orquestração
- `mcp-live-commerce-ops.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-live-commerce-ops.monitoring.metrics.>` - Publicação de métricas
- `mcp-live-commerce-ops.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-live-commerce-ops.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-live-commerce-ops.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-live-commerce-ops.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-live-commerce-ops.<componente>.<evento>` ou `mcp-live-commerce-ops.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-live-commerce-ops-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-live-commerce-ops.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-live-commerce-ops.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-live-commerce-ops.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-live-commerce-ops.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

