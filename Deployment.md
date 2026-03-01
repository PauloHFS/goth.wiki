Guia de deploy em produção.

---

## Checklist Pré-Deploy

### Segurança

- [ ] `SESSION_SECRET` gerado (32+ chars)
- [ ] `PASSWORD_PEPPER` gerado (16+ chars)
- [ ] `.env` no `.gitignore`
- [ ] SMTP configurado
- [ ] HTTPS configurado (Traefik/Let's Encrypt)

### Banco de Dados

- [ ] Migrações rodadas (`make migrate`)
- [ ] Backup inicial realizado
- [ ] WAL mode ativada
- [ ] Foreign keys habilitadas

### Monitoramento

- [ ] Health check configurado
- [ ] Métricas Prometheus acessíveis
- [ ] Logs centralizados (Loki)
- [ ] Alertas configurados

---

## Deploy Manual (Binary)

### 1. Compilar

```bash
# No seu computador
GOOS=linux GOARCH=amd64 go build -tags fts5 -ldflags="-s -w" -o goth ./cmd/api
```

### 2. Enviar para Servidor

```bash
scp goth user@server:/opt/goth/
scp config.yaml user@server:/opt/goth/
scp -r migrations user@server:/opt/goth/
```

### 3. Configurar Serviço

```bash
# Criar diretórios
sudo mkdir -p /opt/goth/{data,storage}
sudo chown -R goth:goth /opt/goth

# Criar .env
sudo nano /opt/goth/.env

# Criar systemd service
sudo nano /etc/systemd/system/goth.service
```

**goth.service:**
```ini
[Unit]
Description=GOTH Stack Application
After=network.target

[Service]
Type=simple
User=goth
WorkingDirectory=/opt/goth
EnvironmentFile=/opt/goth/.env
ExecStart=/opt/goth/goth server
Restart=always

[Install]
WantedBy=multi-user.target
```

### 4. Iniciar

```bash
sudo systemctl daemon-reload
sudo systemctl enable goth
sudo systemctl start goth
sudo systemctl status goth
```

### 5. Verificar

```bash
curl -f http://localhost:8080/health
```

---

## Deploy com Docker

### 1. Build

```bash
docker build -t goth:latest .
```

### 2. Docker Compose

```yaml
version: '3.8'
services:
  app:
    image: goth:latest
    environment:
      - APP_ENV=prod
      - SESSION_SECRET=${SESSION_SECRET}
    volumes:
      - ./data:/data
      - ./storage:/root/storage
    ports:
      - "8080:8080"
    restart: unless-stopped
```

### 3. Deploy

```bash
docker-compose up -d
docker-compose logs -f app
```

---

## Traefik Reverse Proxy (Recomendado)

O GOTH utiliza Traefik v3 como reverse proxy padrão, com SSL automático via Let's Encrypt.

### Estrutura de Arquivos

```
docker/
├── docker-compose.yml          # Main compose file
├── traefik/
│   ├── traefik.yml             # Traefik static configuration
│   ├── dynamic/
│   │   └── middlewares.yml     # Dynamic configuration (middlewares)
│   └── acme.json               # Let's Encrypt certificates (auto-generated)
└── otel/                       # Observability stack
```

### Configuração Traefik

**docker/traefik/traefik.yml:**

```yaml
api:
  dashboard:
    enabled: true
    insecure: true  # Apenas em desenvolvimento!

entryPoints:
  web:
    address: ":80"
    http:
      redirections:
        entryPoint:
          to: websecure
          scheme: https

  websecure:
    address: ":443"
    http:
      tls:
        certResolver: letsencrypt

certificatesResolvers:
  letsencrypt:
    acme:
      email: seu@email.com
      storage: /acme.json
      httpChallenge:
        entryPoint: web

providers:
  docker:
    endpoint: "unix:///var/run/docker.sock"
    exposedByDefault: false
    network: goth-network
  file:
    directory: /etc/traefik/dynamic
    watch: true

log:
  level: INFO

accessLog:
  filePath: /var/log/traefik/access.log

metrics:
  prometheus:
    addEntryPointsLabels: true
    addServicesLabels: true
    entryPoint: metrics
```

### Middlewares de Segurança

**docker/traefik/dynamic/middlewares.yml:**

```yaml
http:
  middlewares:
    # Security headers
    security-headers:
      headers:
        frameDeny: true
        browserXssFilter: true
        contentTypeNosniff: true
        referrerPolicy: "strict-origin-when-cross-origin"
        stsIncludeSubdomains: true
        stsPreload: true
        stsSeconds: 31536000

    # Compression
    compress:
      compress: {}

    # Rate limiting
    rate-limit:
      rateLimit:
        average: 100
        burst: 50
```

### Docker Compose com Traefik

**docker-compose.yml:**

```yaml
services:
  traefik:
    image: traefik:v3.1
    container_name: goth-traefik
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "8080:8080"  # Dashboard (apenas dev!)
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./traefik/traefik.yml:/etc/traefik/traefik.yml:ro
      - ./traefik/dynamic:/etc/traefik/dynamic:ro
      - ./traefik/acme.json:/acme.json
    environment:
      - TRAEFIK_DASHBOARD_AUTH=${TRAEFIK_DASHBOARD_AUTH}
    networks:
      - goth-network
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dashboard.rule=Host(`traefik.seudominio.com`)"
      - "traefik.http.routers.dashboard.service=api@internal"
      - "traefik.http.routers.dashboard.entrypoints=websecure"
      - "traefik.http.routers.dashboard.tls=true"

  app:
    image: goth:latest
    restart: unless-stopped
    environment:
      - APP_ENV=prod
      - SESSION_SECRET=${SESSION_SECRET}
    volumes:
      - ./data:/data
      - ./storage:/root/storage
    networks:
      - goth-network
    labels:
      - "traefik.enable=true"

      # HTTP Router
      - "traefik.http.routers.goth-http.rule=Host(`seudominio.com`)"
      - "traefik.http.routers.goth-http.entrypoints=web"
      - "traefik.http.routers.goth-http.middlewares=goth-redirecthttps"

      # HTTPS Router
      - "traefik.http.routers.goth.rule=Host(`seudominio.com`)"
      - "traefik.http.routers.goth.entrypoints=websecure"
      - "traefik.http.routers.goth.tls=true"
      - "traefik.http.routers.goth.tls.certresolver=letsencrypt"
      - "traefik.http.routers.goth.middlewares=goth-security,goth-compress"

      # Backend service
      - "traefik.http.services.goth.loadbalancer.server.port=8080"
      - "traefik.http.services.goth.loadbalancer.healthcheck.path=/health"
      - "traefik.http.services.goth.loadbalancer.healthcheck.interval=30s"
      - "traefik.http.services.goth.loadbalancer.healthcheck.timeout=10s"

networks:
  goth-network:
    driver: bridge
```

### Variáveis de Ambiente Traefik

**.env:**

```bash
# Traefik Dashboard
TRAEFIK_DASHBOARD_HOST=traefik.seudominio.com
TRAEFIK_DASHBOARD_AUTH=usuario:senha-hash  # gerado com htpasswd

# Domínio da aplicação
APP_DOMAIN=seudominio.com

# Let's Encrypt
LETSENCRYPT_EMAIL=seu@email.com
```

### SSL com Let's Encrypt

O Traefik gerencia automaticamente certificados Let's Encrypt:

1. **HTTP Challenge** (padrão): Requer porta 80 aberta
2. **TLS Challenge**: Alternativa sem porta 80

Para usar TLS Challenge, altere `docker/traefik/traefik.yml`:

```yaml
certificatesResolvers:
  letsencrypt:
    acme:
      email: seu@email.com
      storage: /acme.json
      tlsChallenge: true  # Ao invés de httpChallenge
```

### Dashboard do Traefik

Acesse: https://traefik.seudominio.com

**⚠️ Importante:** Desabilite o dashboard em produção ou proteja com autenticação:

```bash
# Gerar hash de senha
htpasswd -nb usuario senha | base64

# Adicionar ao .env
TRAEFIK_DASHBOARD_AUTH=dXN1YXJpbzokYXByMSR...
```

---

## Rollback

### Binary

```bash
# Parar serviço
sudo systemctl stop goth

# Restaurar backup
sudo cp /opt/goth/goth.backup /opt/goth/goth

# Reiniciar
sudo systemctl start goth
```

### Docker

```bash
docker-compose stop
docker tag goth:latest goth:broken
docker tag goth:previous goth:latest
docker-compose up -d
```

### Traefik

Para rollback de configuração do Traefik:

```bash
# Restaurar configuração anterior
cp docker/traefik/traefik.yml.backup docker/traefik/traefik.yml

# Reload dinâmico (Traefik detecta mudanças automaticamente)
# Ou restart se necessário:
docker-compose restart traefik
```

---

**Referências:** [Operations Runbook](Operations-Runbook), [Configuration](Configuration)
