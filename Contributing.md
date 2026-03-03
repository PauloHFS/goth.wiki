# Contributing to GOTH

Thank you for your interest in contributing to GOTH! This document provides guidelines and instructions for contributing.

> **Note:** For the complete and up-to-date contributing guidelines, please refer to the [CONTRIBUTING.md](https://github.com/PauloHFS/goth/blob/main/CONTRIBUTING.md) file in the main repository.

---

## Code of Conduct

Please be respectful and constructive in your interactions. We welcome contributions from developers of all experience levels.

---

## Getting Started

### 1. Fork and Clone

```bash
git clone https://github.com/YOUR_USERNAME/goth.git
cd goth
```

### 2. Install Dependencies

```bash
go mod download
npm install
```

### 3. Set Up Git Hooks

```bash
go tool lefthook install
```

### 4. Configure Environment

```bash
cp .env.example .env
# Edit .env with your local configuration
```

### 5. Initialize Development Environment

```bash
make dev
```

This command:
- Generates code (Templ, SQLC, Swagger)
- Compiles Tailwind CSS assets
- Resets the local database with seed data
- Starts the server with hot-reload

---

## Development Workflow

### Git Hooks

This project uses **Lefthook** to enforce code quality:

- **Pre-commit:** Code formatting, linting, code generation
- **Pre-push:** Tests, vulnerability checks, build verification

To manually run hooks:
```bash
go tool lefthook run pre-commit
go tool lefthook run pre-push
```

### Code Generation

Always run before committing:

```bash
make generate
```

This executes:
- `templ generate` - Server-side rendered components
- `sqlc generate` - Type-safe database queries
- `swag init` - OpenAPI documentation
- Tailwind CSS compilation

**Important:** Generated files must be committed to the repository.

---

## Code Style & Conventions

### Go Code

**Formatting:**
- Use `gofmt` for all Go files (enforced by CI)
- Run: `gofmt -s -w .`

**Linting:**
- Project uses `go vet` and `gofmt` for code quality
- Run: `make lint` (executa `go vet` + check de formatação)

**Error handling:**
- Always check errors explicitly
- Wrap errors with context using `fmt.Errorf("%w", err)`

**Example:**
```go
user, err := db.GetUserByID(ctx, id)
if err != nil {
    return fmt.Errorf("get user %d: %w", id, err)
}
```

### Frontend Code

**Templ Components:**
- Keep components small and focused
- Use type-safe parameters
- Avoid inline JavaScript

**HTMX:**
- Prefer `hx-get`, `hx-post` for interactions
- Use `hx-swap` for partial updates
- Keep HTML semantic

**Tailwind CSS:**
- Use utility classes directly in templates
- Follow mobile-first approach
- Avoid custom CSS when possible

---

## Testing Guidelines

GOTH maintains a rigorous testing structure. All contributions must include appropriate tests.

### Unit Tests

**Location:** Alongside source code (`*_test.go`)

**Run:**
```bash
make test
```

### Integration Tests

**Location:** `test/integration/`

**Run:**
```bash
make test-integration
```

### E2E Tests

**Location:** `test/e2e/`

**Requirements:**
- Playwright browsers: `npx playwright install --with-deps chromium`

**Run:**
```bash
make test-e2e
```

### Benchmarks

**Location:** `test/benchmarks/`

**Run:**
```bash
make bench
```

### Test Coverage

```bash
make test-cover
```

**Minimum coverage:** Aim for 80%+ on critical paths

---

## Pull Request Process

### Before Submitting

1. **Create a feature branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes** following the code style guidelines

3. **Run all checks locally:**
   ```bash
   make generate
   make lint
   make test
   make test-integration
   make bench
   ```

4. **Ensure build passes:**
   ```bash
   make build
   ```

5. **Commit with clear messages:**
   - Use present tense ("Add feature" not "Added feature")
   - Reference issues when applicable

### PR Checklist

Before submitting a pull request, ensure:

- [ ] Code follows project style guidelines (`make lint`)
- [ ] All generated files are up to date (`make generate`)
- [ ] Unit tests pass (`make test`)
- [ ] Integration tests pass (`make test-integration`)
- [ ] E2E tests pass (if applicable) (`make test-e2e`)
- [ ] Benchmarks show no regression (if applicable) (`make bench`)
- [ ] Build succeeds (`make build`)
- [ ] No new vulnerabilities (`go tool govulncheck ./...`)
- [ ] Documentation updated

---

## Architecture Overview

### Project Structure

```
goth/
├── cmd/api/                 # Application entry point
├── docs/                    # OpenAPI specification
├── internal/
│   ├── cmd/                 # CLI commands
│   ├── contextkeys/         # Context keys type-safe
│   ├── db/                  # Database layer (SQLC)
│   ├── features/            # Feature modules
│   │   ├── admin/           # Admin dashboard
│   │   ├── auth/            # Authentication
│   │   ├── billing/         # Billing (Asaas)
│   │   ├── jobs/            # Worker queue + DLQ
│   │   ├── sse/             # Real-time SSE
│   │   └── user/            # User management
│   ├── platform/            # Shared infrastructure
│   │   ├── cache/           # Cache layer
│   │   ├── config/          # Configuration
│   │   ├── dbutil/          # Database utilities
│   │   ├── featureflags/    # Feature flags
│   │   ├── http/            # HTTP + middleware
│   │   ├── logging/         # Structured logging
│   │   ├── metrics/         # Prometheus metrics
│   │   └── secrets/         # Secret management
│   └── view/                # UI layer (Templ)
├── migrations/              # Database migrations
├── docker/                  # Docker infrastructure
│   ├── docker-compose.yml   # Main compose file
│   ├── docker-compose.dev.yml  # Development overrides
│   ├── traefik/             # Traefik configuration
│   │   ├── traefik.yml      # Static config
│   │   └── dynamic/         # Dynamic config (middlewares)
│   ├── app/                 # App Dockerfile
│   └── otel/                # Observability stack
├── test/
│   ├── benchmarks/          # Performance benchmarks
│   ├── integration/         # Integration tests
│   └── e2e/                 # End-to-end tests
├── web/static/              # Static assets (CSS, JS, images)
└── storage/                 # File persistence (local)
```

### Infrastructure

**Traefik v3** - Reverse proxy padrão:
- SSL/TLS automático via Let's Encrypt
- HTTP → HTTPS redirect
- Rate limiting
- Security headers
- Health checks
- Compression

**Observability Stack:**
- Prometheus - Metrics
- Grafana - Dashboards
- Loki - Logs aggregation
- Tempo - Distributed tracing
- OpenTelemetry Collector - Telemetry pipeline

### GOTH Philosophy

All contributions should align with the five pillars:

1. **Go as Source of Truth** - Business logic resides in backend
2. **SSR with Templ + HTMX** - Minimal client-side JavaScript
3. **SQLite Hardened** - WAL mode, optimized for vertical scaling
4. **Single Binary** - All assets embedded via `go:embed`
5. **Operational Resilience** - Idempotent jobs, zombie recovery

---

## Common Tasks

| Task | Command |
|------|---------|
| Start development server | `make dev` |
| Run all tests | `make test` |
| Run integration tests | `make test-integration` |
| Run E2E tests | `make test-e2e` |
| Run benchmarks | `make bench` |
| Generate code | `make generate` |
| Build binary | `make build` |
| Run linter | `make lint` (go vet + gofmt) |
| Run migrations | `make migrate` |
| Reset database | `make dev-reset` |
| Check coverage | `make test-cover` |

---

## Questions?

If you have questions, please open an issue for discussion before starting work on major features.

---

**For complete guidelines:** [CONTRIBUTING.md](https://github.com/PauloHFS/goth/blob/main/CONTRIBUTING.md)

---

**Referências:**
- [Getting Started](Getting-Started)
- [Development Guide](Development-Guide)
- [Architecture](Architecture)
