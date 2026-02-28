Guia de contribuição para o GOTH Stack.

---

## Code of Conduct

Seja respeitoso e construtivo nas interações. Bem-vindos contribuidores de todos os níveis de experiência.

---

## Getting Started

### 1. Fork e Clone

```bash
git clone https://github.com/SEU_USUARIO/goth.git
cd goth
```

### 2. Instale Dependências

```bash
go mod download
npm install
```

### 3. Configure Git Hooks

```bash
go tool lefthook install
```

### 4. Environment

```bash
cp .env.example .env
# Edite com suas configurações
```

### 5. Inicialize

```bash
make dev
```

---

## Development Workflow

### Git Hooks

Hooks são executados automaticamente:

- **Pre-commit:** Formatação, linting, code generation
- **Pre-push:** Testes, build, vulnerability check

Para rodar manualmente:
```bash
go tool lefthook run pre-commit
go tool lefthook run pre-push
```

### Code Generation

Sempre rode antes de commitar:
```bash
make generate
```

Executa:
- `templ generate` - Componentes SSR
- `sqlc generate` - Queries type-safe
- `swag init` - Documentação OpenAPI
- Tailwind CSS compilation

**Importante:** Arquivos gerados devem ser commitados.

---

## Code Style & Conventions

### Go Code

**Formatação:**
```bash
gofmt -s -w .
```

**Linting:**
```bash
make lint
# ou
golangci-lint run --timeout=5m
```

**Linters ativos:**
- `errcheck` - Erros não verificados
- `unused` - Código não utilizado
- `ineffassign` - Atribuições ineficientes
- `staticcheck` - Análise estática avançada
- `govet` - Go vet padrão

**Exemplo:**
```go
user, err := db.GetUserByID(ctx, id)
if err != nil {
    return fmt.Errorf("get user %d: %w", id, err)
}
```

### Frontend Code

**Templ Components:**
- Componentes pequenos e focados
- Parâmetros type-safe
- Sem JavaScript inline

**HTMX:**
- Use `hx-get`, `hx-post` para interações
- Use `hx-swap` para atualizações parciais
- HTML semântico

**Tailwind CSS:**
- Utility classes diretamente nos templates
- Mobile-first
- Evite CSS customizado

---

## Testing Guidelines

### Unit Tests

**Localização:** Junto com código fonte (`*_test.go`)

**Rodar:**
```bash
make test
```

**Exemplo:**
```go
func TestCalculateDiscount(t *testing.T) {
    result := CalculateDiscount(100, 0.2)
    if result != 80 {
        t.Errorf("expected 80, got %d", result)
    }
}
```

---

### Integration Tests

**Localização:** `test/integration/`

**Rodar:**
```bash
make test-integration
```

**Diretrizes:**
- Use bancos de dados de teste
- Limpe após os testes
- Teste interações reais entre componentes

---

### E2E Tests

**Localização:** `test/e2e/`

**Rodar:**
```bash
make test-e2e
```

**Requisitos:**
```bash
npx playwright install --with-deps chromium
```

**Exemplo:**
```go
func TestUserLogin(t *testing.T) {
    page := playwright.Browser.NewPage()
    page.Goto("http://localhost:8080/login")
    page.Fill("#email", "user@example.com")
    page.Fill("#password", "password123")
    page.Click("button[type=submit]")
    page.WaitForURL("/dashboard")
}
```

---

### Benchmarks

**Localização:** `test/benchmarks/`

**Rodar:**
```bash
make bench
```

**Exemplo:**
```go
func BenchmarkGetUser(b *testing.B) {
    for i := 0; i < b.N; i++ {
        _, err := db.GetUserByID(ctx, 1)
        if err != nil {
            b.Fatal(err)
        }
    }
}
```

---

### Test Coverage

```bash
make test-cover
```

**Meta:** 80%+ em caminhos críticos

---

## Pull Request Process

### Antes de Submeter

1. **Crie um branch:**
   ```bash
   git checkout -b feature/seu-nome
   ```

2. **Faça mudanças** seguindo code style

3. **Rode checks localmente:**
   ```bash
   make generate
   make lint
   make test
   make test-integration
   make bench
   ```

4. **Build:**
   ```bash
   make build
   ```

5. **Commit com mensagens claras:**
   - Use presente ("Add feature" não "Added feature")
   - Referencie issues quando aplicável

---

### PR Checklist

Antes de submeter:

- [ ] Code follows style guidelines (`make lint`)
- [ ] Generated files up to date (`make generate`)
- [ ] Unit tests pass (`make test`)
- [ ] Integration tests pass (`make test-integration`)
- [ ] E2E tests pass (if applicable) (`make test-e2e`)
- [ ] No benchmark regressions (`make bench`)
- [ ] Build succeeds (`make build`)
- [ ] No new vulnerabilities (`go tool govulncheck ./...`)
- [ ] Documentation updated

---

### PR Description Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
Describe tests performed and results

## Checklist
- [ ] I have read CONTRIBUTING.md
- [ ] Code follows style guidelines
- [ ] Tests added/updated
- [ ] All tests pass locally
- [ ] Documentation updated
```

---

## Architecture Overview

### Project Structure

```
goth/
├── cmd/api/                 # Entry point
├── docs/                    # OpenAPI spec
├── internal/
│   ├── cmd/                 # CLI commands
│   ├── db/                  # Database (SQLC)
│   ├── features/            # Feature modules
│   │   ├── admin/
│   │   ├── auth/
│   │   ├── billing/
│   │   └── ...
│   └── platform/            # Shared infrastructure
│       ├── config/
│       ├── http/
│       ├── logging/
│       └── ...
├── migrations/              # DB migrations
├── test/                    # Tests
└── web/static/              # Static assets
```

### GOTH Philosophy

1. **Go as Source of Truth** - Backend é fonte da verdade
2. **SSR with Templ + HTMX** - Mínimo JavaScript
3. **SQLite Hardened** - WAL mode, otimizado
4. **Single Binary** - Assets embedados via `go:embed`
5. **Operational Resilience** - Jobs idempotentes, zombie recovery

---

## Common Tasks

| Task | Command |
|------|---------|
| Start dev server | `make dev` |
| Run all tests | `make test` |
| Run integration tests | `make test-integration` |
| Run E2E tests | `make test-e2e` |
| Run benchmarks | `make bench` |
| Generate code | `make generate` |
| Build binary | `make build` |
| Run linter | `make lint` |
| Run migrations | `make migrate` |
| Reset database | `make dev-reset` |
| Check coverage | `make test-cover` |

---

## Questions?

Se tiver dúvidas, abra uma issue para discussão antes de começar a trabalhar em features maiores.

---

**Referências:**
- [Getting Started](01-Getting-Started)
- [Development](03-Development)
- [Architecture](02-Architecture)