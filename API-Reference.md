# API Reference

Documentação prática da API GOTH Stack.

> **Note:** For complete OpenAPI documentation, visit http://localhost:8080/swagger/index.html

---

## Authentication Routes

### Register Form

```bash
GET /register
```

**Response:** HTML registration form

---

### Register User

```bash
POST /register \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "X-CSRF-Token: <CSRF_TOKEN>" \
  -d "email=usuario@exemplo.com" \
  -d "password=SenhaForte123"
```

**Response (Success):** 303 Redirect to `/login?message=Conta criada!`

**Response (Error):** 200 with registration form HTML and error message

---

### Login Form

```bash
GET /login
```

**Response:** HTML login form

---

### Login User

```bash
POST /login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "X-CSRF-Token: <CSRF_TOKEN>" \
  -d "email=usuario@exemplo.com" \
  -d "password=SenhaForte123"
```

**Response (Success):** 303 Redirect to `/dashboard`

**Response (Error):** 200 with login form HTML and error message

---

### Logout

```bash
POST /logout
```

**Response:** 303 Redirect to `/login`

---

### Forgot Password Form

```bash
GET /forgot-password
```

**Response:** HTML forgot password form

---

### Request Password Reset

```bash
POST /forgot-password \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "email=usuario@exemplo.com"
```

**Response:** 200 with confirmation message ("Se o e-mail existir, um link será enviado")

---

### Reset Password Form

```bash
GET /reset-password?token=<RESET_TOKEN>
```

**Response:** HTML reset password form

---

### Reset Password

```bash
POST /reset-password \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "token=<RESET_TOKEN>" \
  -d "password=NovaSenha123"
```

**Response (Success):** 303 Redirect to `/login?message=Senha alterada com sucesso`

---

### Verify Email

```bash
GET /verify-email?token=<VERIFICATION_TOKEN>
```

**Response (Success):** 303 Redirect to `/login?message=E-mail verificado com sucesso`

**Response (Error):** 303 Redirect to `/login?error=token_expirado`

---

## OAuth Routes

### Google Login

```bash
GET /auth/google
```

**Response:** 302 Redirect to Google OAuth consent screen

---

### Google Callback

```bash
GET /auth/google/callback?code=<AUTH_CODE>&state=<STATE>
```

**Response:** 303 Redirect to `/dashboard` (on success)

---

## Payment Routes (Asaas)

### Checkout Subscribe

```bash
GET /checkout/subscribe
```

**Response:** HTML checkout page

---

### Checkout Success

```bash
GET /checkout/success
```

**Response:** HTML success page

---

### Asaas Webhook

```bash
POST /webhooks/asaas \
  -H "Content-Type: application/json" \
  -H "X-Asaas-Signature: <WEBHOOK_SIGNATURE>" \
  -d '{
    "event": "PAYMENT_RECEIVED",
    "payment": {
      "id": "pay_abc123",
      "status": "CONFIRMED",
      "amount": 99.90
    }
  }'
```

**Response:** 200 OK

---

## System Endpoints

### Health Check

```bash
GET /health
```

**Response:**
```json
{
  "status": "ok",
  "database": "connected",
  "timestamp": "2026-02-28T14:00:00Z"
}
```

---

### Metrics (Prometheus)

```bash
GET /metrics
```

**Response:** Prometheus metrics format

---

## Dashboard

### Dashboard

```bash
GET /dashboard
```

**Response:** HTML dashboard (requires authentication)

---

## Headers Importantes

| Header | Descrição |
|--------|-----------|
| `X-CSRF-Token` | Token CSRF para requisições state-changing |
| `X-Tenant-ID` | ID do tenant (para multi-tenancy) |
| `Cookie` | Session cookie |

---

## Códigos de Status

| Código | Significado |
|--------|--------------|
| 200 | Sucesso (form with message) |
| 302 | Redirect (OAuth) |
| 303 | Redirect (form submissions) |
| 400 | Bad Request |
| 401 | Não autenticado |
| 403 | Proibido (CSRF invalid) |
| 429 | Rate limit excedido |
| 500 | Erro interno |

---

## Variáveis de Ambiente

```bash
# Configuração mínima
export APP_ENV=dev
export SESSION_SECRET=sua-chave-secreta-aqui
export DATABASE_URL=./goth.db?_journal_mode=WAL&_busy_timeout=5000

# Asaas (obrigatório em produção)
export ASAAS_API_KEY=seu_api_key
export ASAAS_ENVIRONMENT=production
export ASAAS_WEBHOOK_TOKEN=seu_webhook_token
export ASAAS_HMAC_SECRET=seu_hmac_secret

# OAuth Google
export GOOGLE_CLIENT_ID=seu_client_id
export GOOGLE_CLIENT_SECRET=seu_client_secret

# SMTP (obrigatório em produção)
export SMTP_HOST=smtp.exemplo.com
export SMTP_PORT=587
export SMTP_USER=seu_usuario
export SMTP_PASS=sua_senha
```

---

## Swagger/OpenAPI

A documentação completa está disponível em:

- **Local:** http://localhost:8080/swagger/index.html
- **JSON:** http://localhost:8080/swagger/swagger.json
- **YAML:** http://localhost:8080/swagger/swagger.yaml

---

## Rate Limiting

Endpoints de autenticação possuem rate limiting:

| Endpoint | Limit |
|----------|-------|
| `POST /register` | 0.1 req/s |
| `POST /login` | 0.1 req/s |
| `POST /forgot-password` | 0.1 req/s |
| `POST /reset-password` | 0.1 req/s |

---

**Referências:**
- [Configuration](Configuration)
- [Development Guide](Development-Guide)
