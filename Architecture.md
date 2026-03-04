Arquitetura e filosofia do GOTH Stack.

---

## Filosofia GOTH

O GOTH é orientado por cinco pilares fundamentais:

### 1. Go como Fonte da Verdade

Toda a lógica de negócio, roteamento e validação residem exclusivamente no backend. O frontend atua como uma projeção do estado do servidor.

**Por quê?**
- Single source of truth
- Validação consistente
- Segurança por design
- Menos código no client

### 2. SSR Interativo (Templ + HTMX)

Utilização de Templ para componentes type-safe e HTMX para interatividade, minimizando JavaScript no client.

**Benefícios:**
- SEO friendly
- Performance inicial
- Type safety
- Menos complexidade

### 3. SQLite Hardened

Banco de dados local otimizado com:
- WAL Mode (Write-Ahead Logging)
- Busy Timeout (5000ms)
- Foreign Keys habilitadas
- Synchronous NORMAL

**Performance:**
- Leituras: ~100k req/s
- Escritas: ~50-100 req/s (single writer)
- Ideal para: < 500 TPS de escrita

### 4. Single Binary

Assets, migrações, documentação e executável consolidados via `go:embed`.

**Vantagens:**
- Deploy simplificado
- Zero dependências externas
- Versionamento único
- Rollback fácil

### 5. Resiliência Operacional

Background jobs com:
- Idempotency tracking
- Zombie recovery
- Dead Letter Queue
- Circuit breaker

---

## Estrutura de Diretórios

```
goth/
├── cmd/api/                          # Entry point da aplicação
├── docs/                             # Swagger docs
├── internal/
│   ├── cmd/                          # CLI commands (db.go, server.go, user.go)
│   ├── contextkeys/                  # Context keys type-safe
│   ├── db/                           # SQLC generated + migrations
│   ├── features/                     # Feature modules (coesão alta)
│   │   ├── admin/                    # Admin dashboard
│   │   ├── auth/                     # Autenticação (OAuth, email, password)
│   │   ├── billing/                  # Pagamentos (Asaas integration)
│   │   ├── jobs/                     # Worker queue + DLQ
│   │   │   ├── repository.go         # Package: jobs (DB operations)
│   │   │   └── worker/               # Package: worker (processing)
│   │   ├── sse/                      # Real-time (Server-Sent Events)
│   │   ├── user/                     # Gestão de usuários
│   │   └── webhook/                  # Webhook handling
│   ├── platform/                     # Shared infrastructure (transversal)
│   │   ├── cache/                    # Cache layer (LRU)
│   │   ├── config/                   # Configuração multi-ambiente
│   │   ├── dbutil/                   # Database utilities
│   │   ├── featureflags/             # Feature flags management
│   │   ├── http/                     # HTTP handlers + middleware
│   │   │   └── middleware/
│   │   │       ├── auth.go
│   │   │       ├── logger.go
│   │   │       ├── ratelimit.go
│   │   │       └── security.go
│   │   ├── httpclient/               # HTTP client com circuit breaker
│   │   ├── i18n/                     # Internacionalização
│   │   ├── logging/                  # Logging estruturado (slog)
│   │   ├── mailer/                   # SMTP com circuit breaker
│   │   ├── metrics/                  # Prometheus collectors
│   │   ├── observability/            # Observabilidade
│   │   │   ├── audit/                # Audit logging
│   │   │   └── tracing/              # OpenTelemetry
│   │   └── secrets/                  # Secret management com hot reload
│   ├── policies/                     # Business policies
│   ├── routes/                       # Route definitions
│   ├── validator/                    # Validation wrappers
│   └── view/                         # UI layer (Templ templates)
├── migrations/                       # Database migrations
├── docker/                           # Docker infrastructure
├── test/                             # Testes (benchmarks, integration, e2e)
└── web/static/                       # Assets estáticos
```

---

## Platform vs Features

### Platform (`internal/platform/`)

**Propósito:** Infraestrutura shared e transversal

**Características:**
- Cross-cutting concerns
- Sem lógica de negócio
- Reutilizável em todas features
- Baixo acoplamento

**Exemplos:**
- `config/` - Configuração estrutural
- `featureflags/` - Feature flags (transversal)
- `logging/` - Logging estruturado
- `metrics/` - Métricas Prometheus
- `secrets/` - Gestão de segredos

### Features (`internal/features/`)

**Propósito:** Lógica de negócio coesa

**Características:**
- Alta coesão
- Baixo acoplamento
- Domain-driven
- Testável isoladamente

**Exemplos:**
- `auth/` - Autenticação e autorização
- `billing/` - Pagamentos e assinaturas
- `jobs/` - Processamento assíncrono

---

## Arquitetura de Request

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │ HTTPS Request
       ▼
┌─────────────────────────────────┐
│      Traefik (Reverse Proxy)    │
│  - SSL/TLS Termination          │
│  - Rate Limiting                │
│  - Health Checks                │
│  - HTTP → HTTPS Redirect        │
│  - Security Headers             │
│  - Compression                  │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│   Middleware Chain (Goth)       │
│  1. Recovery (panic handler)    │
│  2. RequestID (correlation)     │
│  3. Logger (structured)         │
│  4. Locale (i18n)               │
│  5. CORS (configurable)         │
│  6. CSRF Protection             │
│  7. Session Manager             │
│  8. Tenant Extractor            │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│         Handler                 │
│  - Input Validation             │
│  - Business Logic               │
│  - Database Operations          │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│      Platform Services          │
│  - Repository (DB)              │
│  - Mailer (SMTP)                │
│  - HTTP Client (external APIs)  │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│        SQLite Database          │
│  - WAL Mode                     │
│  - Foreign Keys                 │
│  - FTS5 (full-text search)      │
└─────────────────────────────────┘
```

---

## Stack Tecnológico

| Camada | Tecnologia | Justificativa |
|--------|------------|---------------|
| **Linguagem** | Go 1.25+ | Performance, type safety, biblioteca padrão |
| **Banco de Dados** | SQLite | Simplicidade, performance, zero infra |
| **ORM/Queries** | SQLC | Type-safe SQL, zero runtime overhead |
| **Frontend** | Templ | SSR type-safe, componentes Go |
| **Interatividade** | HTMX | HTML-over-the-wire, menos JS |
| **Estilos** | Tailwind CSS v4 | Utility-first, JIT compilation |
| **Tempo Real** | SSE Broker + WebSockets | Server-Sent Events + WebSocket bidirecional |
| **Jobs** | Custom Worker | Persistência transacional + DLQ |
| **Metrics** | Prometheus | Standard de mercado |
| **Logs** | Loki | Agregação eficiente |
| **Traces** | Tempo | Distributed tracing |
| **Dashboards** | Grafana | Visualização unificada |
| **Cache** | weak.Pointer (Go 1.24+) | GC automático, sem memory leaks |

---

## Padrões de Design

### Repository Pattern

```go
type UserRepository interface {
    GetByID(ctx context.Context, id int64) (db.User, error)
    GetByEmail(ctx context.Context, tenantID, email string) (db.User, error)
    Create(ctx context.Context, params CreateUserParams) (db.User, error)
}
```

### Dependency Injection

```go
// Construtor com dependências explícitas
func NewService(deps ServiceDeps) *Service {
    return &Service{deps: deps}
}

type ServiceDeps struct {
    UserRepo UserRepository
    JobQueue JobQueue
}
```

### Command-Query Segregation (CQS)

```go
// Leituras (Queries)
type UserReader interface {
    GetByID(ctx context.Context, id int64) (db.User, error)
    GetByEmail(ctx context.Context, tenantID, email string) (db.User, error)
}

// Escritas (Commands)
type UserWriter interface {
    Create(ctx context.Context, params CreateUserParams) (db.User, error)
    Update(ctx context.Context, params UpdateUserParams) error
}

// Combinação
type UserRepository interface {
    UserReader
    UserWriter
}
```

---

## Fluxo de Dados

### Request Síncrono

```
Client → Handler → Service → Repository → Database
                ↓
            Response
```

### Job Assíncrono

```
Client → Handler → JobQueue → Worker → Service → Repository → Database
                                     ↓
                                 Dead Letter Queue (se falhar)
```

### Evento em Tempo Real

```
Service → SSE Broker → Client (via EventSource)
```

---

## Segurança

### Headers

- `Content-Security-Policy` - Com nonce (Level 3)
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Strict-Transport-Security` (produção)

### CSRF

- Token por sessão
- Validação em mutations
- Double-submit cookie

### Rate Limiting

- Traefik: Global (100 req/s)
- App: Auth endpoints (0.1 req/s)

### Circuit Breaker

- Google OAuth: 5 falhas = 30s open
- SMTP: 5 falhas = 60s open
- Retry com backoff exponencial

---

## Próximos Passos

1. [Development Guide](Development-Guide) - Guia de desenvolvimento
2. [Configuration](Configuration) - Configuração detalhada
3. [Deployment](Deployment) - Deploy em produção

---

**Referências:**
- [Getting Started](Getting-Started)
- [SQLite Limits](SQLite-Limits)
- [Production Ready](Production-Ready)