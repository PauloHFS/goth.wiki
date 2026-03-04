# Development Guide

Guia completo para desenvolvimento com GOTH Stack.

---

## Setup do Ambiente

### 1. Instale Ferramentas

O projeto usa Go 1.25+ tool system. Ferramentas sao gerenciadas via `go.mod`:

```bash
# Instalar ferramentas manualmente (opcional)
go install github.com/a-h/templ/cmd/templ@latest
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
go install github.com/swaggo/swag/cmd/swag@latest
go install github.com/air-verse/air@latest
go install github.com/evilmartians/lefthook@latest
go install github.com/gorilla/websocket@latest
```

### 2. Clone e Setup

```bash
git clone https://github.com/PauloHFS/goth.git
cd goth
go mod download
npm install
go tool lefthook install
```

---

## Code Generation

### Geração Automática

O projeto usa code generation para:
- **Templ**: Componentes UI type-safe
- **SQLC**: Queries SQL type-safe
- **Swag**: Documentação OpenAPI

### Comandos

```bash
# Gerar tudo
make generate

# Individualmente
go tool templ generate    # Templates
go tool sqlc generate     # Queries SQL
go tool swag init         # Swagger docs
```

### Quando Rodar

- Após modificar `.templ` files
- Após modificar `.sql` files
- Após modificar comentários Swagger (`@Summary`, etc.)

**Dica:** O `make dev` roda geração automaticamente.

---

## Git Hooks (Lefthook)

### Configuração

Hooks são configurados em `lefthook.yml`:

```yaml
pre-commit:
  commands:
    format:
      run: gofmt -s -w .
    generate:
      run: make generate
    lint:
      run: go vet ./...
    test:
      run: go test -tags fts5 -short ./internal/...

pre-push:
  commands:
    vuln-check:
      run: go tool govulncheck ./...
    test:
      run: go test -tags fts5 -race ./internal/... ./cmd/...
    build:
      run: go build -o /dev/null ./...
```

### Comandos Manuais

```bash
# Rodar hooks manualmente
go tool lefthook run pre-commit
go tool lefthook run pre-push
```

### Pular Hooks (emergência)

```bash
git commit --no-verify
git push --no-verify
```

**Nota:** Use apenas em emergências. Hooks existem para garantir qualidade.

---

## Desenvolvimento Diário

### Iniciar Servidor

```bash
make dev
```

**O que acontece:**
1. Gera código (templ, sqlc, swag)
2. Compila CSS (Tailwind)
3. Reseta banco com seed data
4. Inicia servidor com hot-reload (Air)

### Hot Reload

O Air detecta mudanças em:
- `.go` files (exceto generated)
- `.templ` files
- `.sql` files

**Exclusões:**
- `vendor/`
- `node_modules/`
- `tmp/`
- `storage/`

---

## Trabalhando com Templates

### Criar Novo Template

`internal/view/pages/hello_templ.gox`:

```gox
package pages

templ Hello(name string) {
    <!DOCTYPE html>
    <html>
    <head>
        <title>Hello { name }</title>
    </head>
    <body>
        <h1>Hello, { name }!</h1>
    </body>
    </html>
}
```

### Usar em Handler

```go
import "github.com/PauloHFS/goth/internal/view/pages"

func (h *Handler) Hello(w http.ResponseWriter, r *http.Request) {
    name := r.URL.Query().Get("name")
    if name == "" {
        name = "World"
    }
    templ.Handler(pages.Hello(name)).ServeHTTP(w, r)
}
```

### Componentes com HTMX

```gox
templ Counter(count int) {
    div() {
        h3() { "Count: { count }" }
        button(
            hx-post="/counter/increment",
            hx-target="closest div",
            hx-swap="outerHTML"
        ) { "Increment" }
    }
}
```

---

## Trabalhando com Database

### Criar Migration

```bash
make migrate-create name=create_users_table
```

Gera: `migrations/20260228120000_create_users_table.sql`

### Escrever Query (SQLC)

`internal/db/query.sql`:

```sql
-- name: GetUserByID :one
SELECT * FROM users
WHERE id = ?
LIMIT 1;

-- name: CreateUser :one
INSERT INTO users (email, password_hash, created_at)
VALUES (?, ?, CURRENT_TIMESTAMP)
RETURNING *;
```

### Gerar Código SQLC

```bash
go tool sqlc generate
```

Gera: `internal/db/queries.sql.go`

### Usar em Repository

```go
func (r *repository) GetByID(ctx context.Context, id int64) (db.User, error) {
    return r.q.GetUserByID(ctx, id)
}
```

---

## Testes

### Estrutura

```
test/
├── benchmarks/           # Performance tests
├── integration/          # Integration tests
└── e2e/                 # End-to-end tests
```

### Unit Tests

```bash
# Todos os testes
make test

# Pacote específico
go test ./internal/features/auth/...

# Com coverage
go test -cover ./internal/...
```

### Integration Tests

```bash
make test-integration
```

**Requisitos:**
- Banco de dados teste (criado automaticamente)
- Servidor teste (iniciado automaticamente)

### E2E Tests (Playwright)

```bash
make test-e2e
```

**Requisitos:**
```bash
npx playwright install --with-deps chromium
```

---

## Benchmarks

### Rodar Benchmarks

```bash
make bench
```

**Output:**
```
BenchmarkGetUser-8         100000    12345 ns/op    2345 B/op    12 allocs/op
BenchmarkCreateUser-8       50000    34567 ns/op    5678 B/op    23 allocs/op
```

### Salvar Baseline

```bash
make bench-save
```

Salva em: `test/benchmarks/golden/golden_YYYYMMDD_HHMMSS.json`

### Comparar com Baseline

```bash
make bench-check
```

**Output:**
```
RESULT: PASSED - No regressions detected
```

### Detectar Regressão

```bash
# Se benchmark ficou >10% mais lento
make bench-check
# RESULT: FAILED - Regression detected!
```

---

## Debugging

### Debug com Delve

```bash
# Instalar
go install github.com/go-delve/delve/cmd/dlv@latest

# Debug server
dlv debug ./cmd/api

# Breakpoint
(dlv) break main.go:42
(dlv) continue
```

### Logs em Desenvolvimento

```bash
# Log level debug
export LOG_LEVEL=debug

# Ver logs em tempo real
docker-compose logs -f app
```

### Debug de Queries SQL

```go
// Adicione logging no repository
func (r *repository) GetByID(ctx context.Context, id int64) (db.User, error) {
    r.logger.Debug("getting user by ID", "id", id)
    user, err := r.q.GetUserByID(ctx, id)
    if err != nil {
        r.logger.Error("failed to get user", "id", id, "error", err)
        return db.User{}, err
    }
    r.logger.Debug("user retrieved", "id", id)
    return user, nil
}
```

---

## Comandos Makefile

### Desenvolvimento

| Comando | Descrição |
|---------|-----------|
| `make dev` | Servidor com hot-reload |
| `make generate` | Gera código (templ, sqlc, swag) |
| `make css` | Compila Tailwind CSS |
| `make build` | Build para produção |

### Banco de Dados

| Comando | Descrição |
|---------|-----------|
| `make migrate` | Roda migrações |
| `make db-seed` | Popula banco com seeds |
| `make db-reset` | Reseta banco completamente |

### Testes

| Comando | Descrição |
|---------|-----------|
| `make test` | Testes unitários |
| `make test-integration` | Testes de integração |
| `make test-e2e` | Testes end-to-end |
| `make test-cover` | Cobertura de testes |

### Qualidade

| Comando | Descrição |
|---------|-----------|
| `make lint` | Roda linter |
| `make vet` | Go vet |
| `make sec` | Security scan |

---

## Troubleshooting

### "go tool: command not found"

Use caminhos completos:

```bash
go run github.com/a-h/templ/cmd/templ generate
```

Ou instale globalmente:

```bash
go install github.com/a-h/templ/cmd/templ@latest
```

### "port already in use"

```bash
# Matar processos
pkill -f goth

# Ou mude a porta
export PORT=8081
```

### "database is locked"

```bash
# Remover locks do SQLite
rm -f goth.db-wal goth.db-shm

# Ou force checkpoint
sqlite3 goth.db "PRAGMA wal_checkpoint(TRUNCATE);"
```

### Generated files out of sync

```bash
# Regenerar tudo
make generate

# Se persistir, reset completo
make dev-reset
```

---

## Próximos Passos

1. [Configuration](Configuration) - Configuração detalhada
2. [API Reference](API-Reference) - Documentação da API
3. [Contributing](Contributing) - Como contribuir

---

**Referências:**
- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Deployment](Deployment)
