# Architecture Document Sections Template

The architecture subagent must generate these sections:

## Required Sections

1. **Architecture Overview**
   - Component diagram (ASCII/mermaid)
   - Data flow (request lifecycle)
   - Design principles (5-8 principles)
   - ADRs (Architecture Decision Records) with trade-offs for key decisions

2. **Component Architecture**
   - **Backend API**: module structure, routers, services, repositories, dependency injection, lifespan/startup
   - **Worker/Queue**: task definitions, scheduling config, retry policies, routing by priority
   - **External Gateway**: adapter interface (abstract), concrete implementation, webhook handler, message send/receive
   - **Core Engine**: state machine implementation, processing pipeline, caching strategy
   - **Notification System**: WebSocket connection manager, pub/sub events, notification service

3. **Data Architecture**
   - ER diagram (ASCII/mermaid)
   - Index strategy (composite, partial, full-text) with DDL
   - Multi-tenancy enforcement (middleware, repository, tests)
   - Cache layer: key patterns table (key format, TTL, type, purpose)
   - Migration strategy and conventions

4. **Communication Architecture**
   - Inbound message flow (external service → webhook → queue → processor)
   - Outbound message flow (trigger → queue → adapter → external service)
   - Inter-service communication (API ↔ Worker ↔ External)
   - WebSocket: lifecycle, event types, reconnection
   - Webhook: validation, async processing, idempotency

5. **Security**
   - Auth flow (login, token refresh, logout) with diagram
   - Authorization matrix (roles × resources × actions)
   - Rate limiting rules per endpoint/scope
   - Data protection / privacy compliance (technical implementation)
   - Webhook security (origin validation, signing)

6. **Infrastructure and Deploy**
   - Container orchestration config (all services with healthchecks)
   - Networking (isolated networks, port mapping)
   - Reverse proxy config (SSL, WebSocket proxy)
   - Health checks (per service, shallow + deep)
   - Backup strategy (components, frequency, retention, destination)
   - Observability (structured logging middleware, metrics, correlation IDs)

7. **Scalability and Resilience**
   - Scaling scenarios table (user count → infrastructure changes)
   - Circuit breaker implementation for external services
   - Retry policies table (task, max retries, backoff, DLQ)
   - Dead letter queue handling
   - Failover table (component, detection, auto action, manual action)

8. **Project Structure**
   - Full directory tree (monorepo)
   - Layer separation (Router → Service → Repository → Model)
   - Naming conventions (files, classes, tables, endpoints, cache keys)
   - Code quality tools (linter, type checker, formatter, pre-commit)
