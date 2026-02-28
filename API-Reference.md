Documentação prática da API GOTH Stack.

---

## Autenticação

### Registro de Usuário

```bash
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "X-CSRF-Token: <CSRF_TOKEN>" \
  -d "email=usuario@exemplo.com" \
  -d "password=SenhaForte123"
```

**Resposta de Sucesso (302 Redirect):**
```
Location: /dashboard
```

---

### Login

```bash
curl -X POST http://localhost:8080/login \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "X-CSRF-Token: <CSRF_TOKEN>" \
  -d "email=usuario@exemplo.com" \
  -d "password=SenhaForte123"
```

**Resposta:** Define cookie de sessão e redireciona para dashboard.

---

### Login com Google OAuth

```bash
# 1. Redirecionar usuário para:
GET http://localhost:8080/auth/google

# 2. Após autorização, Google redireciona para:
GET http://localhost:8080/auth/google/callback?code=<AUTH_CODE>&state=<STATE>
```

---

### Logout

```bash
curl -X POST http://localhost:8080/logout \
  -H "Cookie: session=<SESSION_TOKEN>"
```

---

## Pagamentos (Asaas)

### Criar Cobrança (Pix)

```bash
curl -X POST http://localhost:8080/api/payments \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <SESSION_TOKEN>" \
  -d '{
    "customerId": "cus_123456",
    "amount": 99.90,
    "billingType": "PIX",
    "dueDate": "2026-03-01"
  }'
```

**Resposta:**
```json
{
  "id": "pay_abc123",
  "invoiceUrl": "https://www.asaas.com/c/pay_abc123",
  "pixQrCode": "00020101021226950014br.gov.bcb.pix...",
  "pixCopyPaste": "00020101021226950014br.gov.bcb.pix...",
  "status": "PENDING"
}
```

---

### Webhook Asaas

```bash
curl -X POST http://localhost:8080/webhooks/asaas \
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

---

## Endpoints de Sistema

### Health Check

```bash
curl http://localhost:8080/health
```

**Resposta:**
```json
{
  "status": "ok",
  "database": "connected",
  "timestamp": "2026-02-25T10:30:00Z"
}
```

### Métricas (Prometheus)

```bash
curl http://localhost:8080/metrics
```

---

## Feature Flags API

### Listar Feature Flags

```bash
curl http://localhost:8080/api/feature-flags
```

### Check Feature Flag

```bash
curl http://localhost:8080/api/feature-flags/check/{name}
```

### Toggle Feature Flag

```bash
curl -X POST http://localhost:8080/api/feature-flags/{id}/toggle
```

---

## Logging API

### Get Log Level

```bash
curl http://localhost:8080/api/log-level
```

**Resposta:**
```json
{
  "level": "info"
}
```

### Set Log Level

```bash
curl -X PUT http://localhost:8080/api/log-level \
  -H "Content-Type: application/json" \
  -d '{"level": "debug"}'
```

---

## Secrets API

### Get Status

```bash
curl http://localhost:8080/api/secrets/status
```

### Reload Secrets

```bash
curl -X POST http://localhost:8080/api/secrets/reload
```

### Rotate Secret

```bash
curl -X POST http://localhost:8080/api/secrets/rotate \
  -H "Content-Type: application/json" \
  -d '{"type": "session_secret"}'
```

---

## Exemplos com JavaScript/Fetch

### Registro

```javascript
async function register(email, password) {
  const csrfResponse = await fetch('/register');
  const csrfToken = await extractCSRFToken(csrfResponse);

  const formData = new URLSearchParams();
  formData.append('email', email);
  formData.append('password', password);

  const response = await fetch('/register', {
    method: 'POST',
    headers: {
      'X-CSRF-Token': csrfToken,
      'Content-Type': 'application/x-www-form-urlencoded'
    },
    body: formData
  });

  return response.ok;
}
```

### Criar Cobrança Pix

```javascript
async function createPixCharge(amount, customerId) {
  const response = await fetch('/api/payments', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${getSessionToken()}`
    },
    body: JSON.stringify({
      customerId,
      amount,
      billingType: 'PIX',
      dueDate: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000).toISOString().split('T')[0]
    })
  });

  return response.json();
}
```

---

## Headers Importantes

| Header | Descrição |
|--------|-----------|
| `X-CSRF-Token` | Token CSRF para requisições state-changing |
| `X-Tenant-ID` | ID do tenant (para multi-tenancy) |
| `Authorization` | Bearer token (session) |
| `Cookie` | Session cookie |

---

## Códigos de Status

| Código | Significado |
|--------|--------------|
| 200 | Sucesso |
| 302 | Redirect (login, OAuth) |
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
export DATABASE_URL=./goth.db

# Asaas (obrigatório em produção)
export ASAAS_API_KEY=seu_api_key
export ASAAS_ENVIRONMENT=production
export ASAAS_WEBHOOK_TOKEN=seu_webhook_token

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

**Referências:**
- [Configuration](04-Configuration)
- [Development](03-Development)