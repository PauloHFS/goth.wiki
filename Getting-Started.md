Guia rápido para começar com GOTH Stack.

---

## Pré-requisitos

Antes de começar, certifique-se de ter instalado:

| Dependência | Versão | Link |
|-------------|--------|------|
| Go | 1.25+ | [Download](https://go.dev/doc/install) |
| Node.js | 20+ | [Download](https://nodejs.org/) |
| Git | Latest | [Download](https://git-scm.com/) |

### Verifique as versões

```bash
go version    # deve ser 1.25 ou superior
node --version # deve ser v20 ou superior
npm --version  # deve ser 10 ou superior
```

---

## Instalação

### 1. Clone o Repositório

```bash
git clone https://github.com/PauloHFS/goth.git
cd goth
```

### 2. Instale Dependências

```bash
# Dependências Go
go mod download

# Dependências NPM
npm install
```

### 3. Configure Variáveis de Ambiente

```bash
# Copie o arquivo de exemplo
cp .env.example .env

# Edite com suas configurações (opcional para desenvolvimento)
nano .env
```

**Mínimo para desenvolvimento:**

```bash
APP_ENV=dev
SESSION_SECRET=dev-secret-change-in-production
PASSWORD_PEPPER=dev-pepper-change-in-production
```

### 4. Ative Git Hooks

```bash
go tool lefthook install
```

---

## Primeiro Projeto

### Inicie o Servidor

```bash
make dev
```

Este comando:
1. Gera código (Templ, SQLC, Swagger)
2. Compila assets Tailwind CSS
3. Reseta o banco de dados com seed data
4. Inicia servidor com hot-reload

### Acesse a Aplicação

Abra seu browser em:
- **App**: http://localhost:8080
- **Swagger**: http://localhost:8080/swagger/index.html
- **Metrics**: http://localhost:8080/metrics
- **Health**: http://localhost:8080/health
- **WebSocket**: ws://localhost:8080/ws

### Docker Compose (Opcional)

Para rodar com a stack completa de observabilidade e Traefik:

```bash
# Desenvolvimento
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Produção
docker-compose up -d
```

**Serviços disponíveis:**
- **App**: http://localhost:8080
- **Traefik Dashboard**: http://localhost:8080 (apenas dev)
- **Grafana**: http://localhost:3001
- **Prometheus**: http://localhost:9090
- **Tempo (Traces)**: http://localhost:3200
- **Loki (Logs)**: http://localhost:3100
- **Mailhog**: http://localhost:1025 (SMTP), http://localhost:8025 (UI)

---

## Comandos Essenciais

### Desenvolvimento

```bash
make dev          # Inicia servidor com hot-reload
make generate     # Gera código (templ, sqlc, swag)
make css          # Compila Tailwind CSS
make build        # Build para produção
```

### Banco de Dados

```bash
make migrate      # Roda migrações
make db-seed      # Popula banco com dados de teste
make db-reset     # Reseta banco completamente
```

### Testes

```bash
make test              # Testes unitários
make test-integration  # Testes de integração
make test-e2e          # Testes end-to-end
make test-cover        # Cobertura de testes
```

### Benchmarks

```bash
make bench        # Roda benchmarks
make bench-save   # Salva como baseline
make bench-check  # Compara com baseline
```

### Qualidade

```bash
make lint         # Roda linter
make sec          # Security scan
make vet          # Go vet
```

---

## Estrutura de Diretórios

```
goth/
├── cmd/                      # Entry point da aplicacao
├── docs/                     # Swagger docs
├── internal/
│   ├── cmd/                  # Comandos CLI
│   ├── contextkeys/          # Context keys type-safe
│   ├── db/                   # SQLC generated
│   ├── features/             # Feature modules
│   │   ├── auth/            # Autenticacao
│   │   ├── billing/         # Pagamentos (Asaas)
│   │   ├── jobs/            # Worker + DLQ
│   │   └── sse/             # Real-time
│   ├── platform/             # Shared infrastructure
│   │   ├── config/          # Configuracao
│   │   ├── featureflags/     # Feature flags
│   │   ├── http/            # HTTP + middleware
│   │   │   └── middleware/
│   │   │       ├── cors.go
│   │   │       └── ...
│   │   ├── logging/         # Logging estruturado
│   │   ├── metrics/         # Prometheus
│   │   ├── secrets/         # Secret management
│   │   └── websocket/       # WebSocket hub
│   └── view/                # Templates Templ
├── migrations/               # Database migrations
├── docker/                  # Docker infrastructure
├── test/                    # Testes
└── web/                    # Assets estaticos
```

---

## Seu Primeiro Handler

### 1. Crie um Template

`internal/view/pages/hello_templ.gox`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Hello</title>
</head>
<body>
    <h1>Hello, { .Name }!</h1>
</body>
</html>
```

### 2. Crie um Handler

`internal/features/hello/handler.go`:

```go
package hello

import (
    "net/http"
    "github.com/PauloHFS/goth/internal/view/pages"
    "github.com/a-h/templ"
)

type Handler struct{}

func NewHandler() *Handler {
    return &Handler{}
}

func (h *Handler) SayHello(w http.ResponseWriter, r *http.Request) {
    name := r.URL.Query().Get("name")
    if name == "" {
        name = "World"
    }
    templ.Handler(pages.Hello(name)).ServeHTTP(w, r)
}
```

### 3. Registre a Rota

`internal/cmd/server.go`:

```go
helloHandler := hello.NewHandler()
mux.HandleFunc("GET /hello", helloHandler.SayHello)
```

### 4. Teste

Acesse: http://localhost:8080/hello?name=SeuNome

---

## Próximos Passos

1. [Architecture](Architecture) - Entenda a arquitetura GOTH
2. [Development Guide](Development-Guide) - Guia completo de desenvolvimento
3. [Configuration](Configuration) - Configuração detalhada
4. [API Reference](API-Reference) - Documentação da API

---

## Problemas Comuns

### Erro: "go tool: command not found"

Instale as ferramentas manualmente:

```bash
go install github.com/a-h/templ/cmd/templ@latest
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
go install github.com/swaggo/swag/cmd/swag@latest
```

### Erro: "port already in use"

Mude a porta no `.env`:

```bash
PORT=8081
```

### Erro: "database is locked"

SQLite está em uso. Aguarde ou mate processos:

```bash
pkill -f goth
rm -f goth.db*
make dev
```

---

**Precisa de ajuda?** Abra uma [issue](https://github.com/PauloHFS/goth/issues) ou inicie uma [discussão](https://github.com/PauloHFS/goth/discussions).