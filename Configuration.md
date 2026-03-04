Guia completo de configuração do GOTH Stack.

---

## Arquitetura de Configuração

O GOTH utiliza separação clara entre **segredos** e **configuração estrutural**:

```
┌─────────────────────────────────────────┐
│           .env (Segredos)               │
│  - SESSION_SECRET                       │
│  - SMTP_USER / SMTP_PASS                │
│  - API Keys (Asaas, Google OAuth)       │
│  ⚠️ NUNCA commitar no git               │
└─────────────────┬───────────────────────┘
                  │ (injeta via env var)
                  ▼
┌─────────────────────────────────────────┐
│       config.yaml (Estrutura)           │
│  - environments: { dev, staging, prod } │
│  - server, database, logging, smtp      │
│  - Interpola: ${SESSION_SECRET}         │
└─────────────────────────────────────────┘
```

---

## .env - Segredos

### Setup Inicial

```bash
# Copiar arquivo de exemplo
cp .env.example .env

# Editar com suas configurações
nano .env
```

### Variáveis Obrigatórias (Produção)

| Variável | Descrição | Como Gerar |
|----------|-----------|------------|
| `SESSION_SECRET` | Chave de sessão (mínimo 32 chars) | `openssl rand -hex 32` |
| `PASSWORD_PEPPER` | Pepper para hashing (mínimo 16 chars) | `openssl rand -hex 16` |
| `SMTP_USER` | Usuário do SMTP | Provedor de email |
| `SMTP_PASS` | Senha do SMTP | Provedor de email |
| `ASAAS_API_KEY` | API Key do Asaas | Dashboard Asaas |
| `ASAAS_WEBHOOK_TOKEN` | Token para webhooks | Dashboard Asaas |

### Variáveis Opcionais

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `GOOGLE_CLIENT_ID` | OAuth Google Client ID | - |
| `GOOGLE_CLIENT_SECRET` | OAuth Google Client Secret | - |
| `APP_ENV` | Ambiente (dev/staging/prod) | `dev` |
| `PORT` | Porta do servidor | `8080` |
| `TRAEFIK_DASHBOARD_HOST` | Host do dashboard Traefik | `traefik.localhost` |
| `TRAEFIK_DASHBOARD_AUTH` | Auth do dashboard (htpasswd) | - |
| `APP_DOMAIN` | Domínio da aplicação | `localhost` |

### Exemplo .env (Desenvolvimento)

```bash
# Ambiente
APP_ENV=dev
PORT=8080

# Segredos (apenas para dev!)
SESSION_SECRET=dev-secret-change-in-production
PASSWORD_PEPPER=dev-pepper-change-in-production

# SMTP (Mailhog em dev)
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_USER=
SMTP_PASS=

# Asaas (sandbox)
ASAAS_API_KEY=
ASAAS_ENVIRONMENT=sandbox
ASAAS_WEBHOOK_TOKEN=
ASAAS_HMAC_SECRET=

# OAuth Google (opcional)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Traefik (desenvolvimento)
TRAEFIK_DASHBOARD_HOST=traefik.localhost
TRAEFIK_DASHBOARD_AUTH=
APP_DOMAIN=localhost
```

### Exemplo .env (Produção)

```bash
# Ambiente
APP_ENV=prod
PORT=8080

# Segredos (GERE NOVOS!)
SESSION_SECRET=$(openssl rand -hex 32)
PASSWORD_PEPPER=$(openssl rand -hex 16)

# SMTP (produção)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=seu@email.com
SMTP_PASS=sua-senha-app

# Asaas (produção)
ASAAS_API_KEY=sua_api_key_production
ASAAS_ENVIRONMENT=production
ASAAS_WEBHOOK_TOKEN=seu_webhook_token
ASAAS_HMAC_SECRET=$(openssl rand -hex 32)

# OAuth Google
GOOGLE_CLIENT_ID=seu_client_id
GOOGLE_CLIENT_SECRET=seu_client_secret

# Traefik (produção)
TRAEFIK_DASHBOARD_HOST=traefik.seudominio.com
TRAEFIK_DASHBOARD_AUTH=$(htpasswd -nb usuario senha | base64)
APP_DOMAIN=seudominio.com
LETSENCRYPT_EMAIL=seu@email.com
```

---

## config.yaml - Estrutura

### Visão Geral

```yaml
# Configurações globais (todos ambientes)
defaults:
  app_url: "http://localhost:8080"
  asaas:
    environment: "sandbox"
    webhook_token: "${ASAAS_WEBHOOK_TOKEN}"
  oauth:
    google:
      client_id: "${GOOGLE_CLIENT_ID}"
      client_secret: "${GOOGLE_CLIENT_SECRET}"

# Configurações por ambiente
environments:
  dev:
    server:
      port: "8080"
      read_timeout: 30
      write_timeout: 30
    database:
      url: "./goth.db?_journal_mode=WAL&_busy_timeout=5000"
    logging:
      level: "debug"
      format: "json"

  staging:
    server:
      port: "8080"
      read_timeout: 60
      write_timeout: 60
    database:
      url: "/data/goth.db?_journal_mode=WAL&_busy_timeout=5000"
    logging:
      level: "info"

  prod:
    server:
      port: "8080"
      read_timeout: 60
      write_timeout: 60
    database:
      url: "/data/goth.db?_journal_mode=WAL&_busy_timeout=5000"
    logging:
      level: "warn"
```

### Seções Disponíveis

#### defaults

Configurações aplicadas a todos os ambientes:

```yaml
defaults:
  app_url: "http://localhost:8080"
  
  asaas:
    environment: "sandbox"
    webhook_token: "${ASAAS_WEBHOOK_TOKEN}"
    hmac_secret: "${ASAAS_HMAC_SECRET}"
  
  oauth:
    google:
      client_id: "${GOOGLE_CLIENT_ID}"
      client_secret: "${GOOGLE_CLIENT_SECRET}"
  
  monitoring:
    health_check_interval: 30
    metrics_interval: 15
```

#### environments.dev

Desenvolvimento local:

```yaml
environments:
  dev:
    server:
      port: "8080"
      read_timeout: 30
      write_timeout: 30
      read_header_timeout: 10
      idle_timeout: 120

    database:
      url: "./goth.db?_journal_mode=WAL&_busy_timeout=5000"
      max_open_conns: 50
      max_idle_conns: 10
      conn_max_lifetime: 300

    logging:
      level: "debug"
      format: "json"

    session:
      secret: "${SESSION_SECRET}"
      lifetime_hours: 24

    smtp:
      host: "${SMTP_HOST:-localhost}"
      port: "${SMTP_PORT:-1025}"
      from: "noreply@localhost"

    workers:
      count: 3
      cpu_multiplier: 4.0
      min_workers: 2
      max_workers: 0

    features:
      swagger: true
      metrics: true
      profiling: false

    cors:
      allowed_origins: "${CORS_ALLOWED_ORIGINS:http://localhost:8080,http://localhost:3000}"
      allowed_methods: "GET,POST,PUT,DELETE,OPTIONS,PATCH"
      allowed_headers: "Content-Type,Authorization,X-Requested-With,X-CSRF-Token"
      exposed_headers: "Content-Length,X-CSRF-Token"
      allow_credentials: true
      max_age: 3600
```

#### environments.prod

Produção:

```yaml
environments:
  prod:
    server:
      port: "8080"
      read_timeout: 60
      write_timeout: 60
      read_header_timeout: 15
      idle_timeout: 120

    database:
      url: "/data/goth.db?_journal_mode=WAL&_busy_timeout=5000"
      max_open_conns: 50
      max_idle_conns: 20
      conn_max_lifetime: 600

    logging:
      level: "warn"
      format: "json"

    session:
      secret: "${SESSION_SECRET}"
      lifetime_hours: 720

    smtp:
      host: "${SMTP_HOST}"
      port: "${SMTP_PORT}"
      from: "noreply@goth.com"

    workers:
      count: 0  # auto baseado em vCPUs
      cpu_multiplier: 4.0
      min_workers: 2
      max_workers: 0

    features:
      swagger: false
      metrics: true
      profiling: false

    cors:
      allowed_origins: "${CORS_ALLOWED_ORIGINS:https://seudominio.com}"
      allowed_methods: "GET,POST,PUT,DELETE,OPTIONS,PATCH"
      allowed_headers: "Content-Type,Authorization,X-Requested-With,X-CSRF-Token"
      exposed_headers: "Content-Length,X-CSRF-Token"
      allow_credentials: true
      max_age: 3600
```

---

## Selecao de Ambiente

### Via Variável de Ambiente

```bash
# Desenvolvimento (default)
./goth server

# Produção
APP_ENV=prod ./goth server

# Staging
APP_ENV=staging ./goth server
```

### Via Docker

```bash
docker run -e APP_ENV=prod -e SESSION_SECRET=xxx goth:latest
```

### Via Docker Compose

```yaml
# docker-compose.yml
services:
  app:
    environment:
      - APP_ENV=prod
      - SESSION_SECRET=${SESSION_SECRET}
```

---

## Configuração por Tópico

### HTTP Server Timeouts

**Proteção contra Slowloris e resource exhaustion:**

```yaml
server:
  read_timeout: 60        # Tempo máximo para ler request completo
  write_timeout: 60       # Tempo máximo para escrever resposta
  read_header_timeout: 15 # Tempo máximo para ler headers
  idle_timeout: 120       # Tempo máximo para keep-alive
```

**Valores por ambiente:**

| Ambiente | Read | Write | Header | Idle |
|----------|------|-------|--------|------|
| Dev | 30s | 30s | 10s | 120s |
| Staging | 60s | 60s | 15s | 120s |
| Prod | 60s | 60s | 15s | 120s |

### Database Connection Pool

**SQLite é single-writer, ajuste conforme carga:**

```yaml
database:
  max_open_conns: 50      # Máximo de conexões abertas
  max_idle_conns: 20      # Conexões ociosas máximas
  conn_max_lifetime: 600  # Tempo de vida da conexão (segundos)
```

**Recomendações:**

| vCPUs | max_open_conns | max_idle_conns |
|-------|----------------|----------------|
| 1-2   | 25             | 10             |
| 2-4   | 50             | 20             |
| 4-8   | 100            | 40             |

### Worker Pool

**Processamento assíncrono de jobs:**

```yaml
workers:
  count: 0              # 0 = auto baseado em vCPUs
  cpu_multiplier: 4.0   # vCPUs * multiplier
  min_workers: 2        # Mínimo absoluto
  max_workers: 0        # 0 = ilimitado
```

**Cálculo automático:**
```
workers = vCPUs * cpu_multiplier
```

**Exemplo:** 4 vCPUs * 4.0 = 16 workers

### Logging

**Níveis disponíveis:**

| Nível | Descrição | Quando Usar |
|-------|-----------|-------------|
| `debug` | Logs detalhados | Desenvolvimento |
| `info` | Informações gerais | Staging |
| `warn` | Apenas warnings e erros | Produção |
| `error` | Apenas erros | Produção (alto volume) |

**Formato:**
```yaml
logging:
  level: "warn"    # debug, info, warn, error
  format: "json"   # json ou text
```

---

## Segredos com Hot Reload

### Secret Manager

O GOTH suporta hot reload de segredos sem restart:

```bash
# Ver status
curl http://localhost:8080/api/v1/secrets/status

# Forçar reload
curl -X POST http://localhost:8080/api/v1/secrets/reload

# Rotacionar secret
make secret-rotate SECRET=session_secret
```

### Segredos Gerenciados

- `SESSION_SECRET`
- `PASSWORD_PEPPER`
- `SMTP_USER` / `SMTP_PASS`
- `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`
- `ASAAS_API_KEY` / `ASAAS_WEBHOOK_TOKEN` / `ASAAS_HMAC_SECRET`

### Fluxo de Rotação

1. Script gera novo valor seguro
2. Atualiza `.env` (backup automático)
3. File watcher detecta mudança
4. Secret manager recarrega
5. Novas requests usam novo segredo

**⚠️ Importante:** Sessions existentes podem requerer re-login.

---

## Validação de Configuração

### Em Desenvolvimento

```bash
# Iniciar e validar
make dev

# Se tudo OK:
# ✅ Server started on port 8080
# ✅ Database connected
# ✅ Migrations applied
```

### Em Produção

```bash
# Checklist pré-deploy
- [ ] SESSION_SECRET definido (32+ chars)
- [ ] PASSWORD_PEPPER definido (16+ chars)
- [ ] SMTP_USER/SMTP_PASS definidos
- [ ] ASAAS_API_KEY definido
- [ ] ASAAS_WEBHOOK_TOKEN definido
- [ ] APP_ENV=prod
- [ ] .env não commitado no git
```

### Health Check

```bash
# Verificar saúde da aplicação
curl -f http://localhost:8080/health

# Response esperada:
{
  "status": "ok",
  "database": "connected",
  "timestamp": "2026-02-28T14:00:00Z"
}
```

---

## Troubleshooting

### "SESSION_SECRET is required in production"

```bash
# Gere um novo secret
export SESSION_SECRET=$(openssl rand -hex 32)

# Ou adicione ao .env
echo "SESSION_SECRET=$(openssl rand -hex 32)" >> .env
```

### "SMTP_PASS is required in production"

```bash
# Para Gmail, use App Password
# https://myaccount.google.com/apppasswords
export SMTP_PASS="sua-app-password"
```

### Configuração não aplicada

Verifique se o ambiente está correto:

```bash
echo $APP_ENV  # deve ser 'prod' ou 'staging'

# Se vazio, o default é 'dev'
```

### WAL Mode não ativada

Verifique a DSN do database:

```yaml
database:
  url: "/data/goth.db?_journal_mode=WAL&_busy_timeout=5000"
```

---

## Próximos Passos

1. [Deployment](Deployment) - Deploy em produção
2. [Operations Runbook](Operations-Runbook) - Operações e incidentes
3. [Production Ready](Production-Ready) - Implementações completas

---

**Referências:**
- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [SQLite Limits](SQLite-Limits)