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

## Nginx Reverse Proxy

### Configuração

```nginx
server {
    listen 80;
    server_name seudominio.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### SSL com Let's Encrypt

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d seudominio.com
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

---

**Referências:** [Operations Runbook](Operations-Runbook), [Configuration](Configuration)