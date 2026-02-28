Procedimentos operacionais para deploy, monitoramento e resolução de incidentes.

---

## Índice

1. [Deploy](#deploy)
2. [Rollback](#rollback)
3. [Monitoramento](#monitoramento)
4. [Incidentes Comuns](#incidentes-comuns)
5. [Escalar Time](#escalar-time)

---

## Deploy

### Pré-requisitos

- Acesso ao servidor de produção
- Variáveis de ambiente configuradas (`.env`)
- Binary compilado ou Docker image

### Deploy Manual (Binary)

```bash
# 1. Compilar binary
GOOS=linux GOARCH=amd64 go build -tags fts5 -ldflags="-s -w" -o goth ./cmd/api

# 2. Upload para servidor
scp goth user@server:/opt/goth/

# 3. Parar serviço atual
sudo systemctl stop goth

# 4. Backup do binary anterior
sudo cp /opt/goth/goth /opt/goth/goth.backup

# 5. Substituir binary
sudo mv goth /opt/goth/
sudo chmod +x /opt/goth/goth

# 6. Executar migrações
sudo -u goth /opt/goth/goth migrate

# 7. Iniciar serviço
sudo systemctl start goth

# 8. Verificar saúde
curl -f http://localhost:8080/health
```

### Deploy com Docker

```bash
# 1. Build da imagem
docker build -t goth:latest .

# 2. Tag e push
docker tag goth:latest registry.example.com/goth:latest
docker push registry.example.com/goth:latest

# 3. Deploy no servidor
ssh user@server
docker pull registry.example.com/goth:latest
docker-compose up -d

# 4. Verificar
docker-compose ps
curl -f http://localhost:8080/health
```

### Checklist de Deploy

- [ ] Backup do banco de dados realizado
- [ ] Variáveis de ambiente verificadas
- [ ] Health check passando
- [ ] Logs sem erros críticos
- [ ] Métricas dentro do normal
- [ ] Notificação enviada ao time

---

## Rollback

### Rollback Rápido (Binary)

```bash
# 1. Parar serviço
sudo systemctl stop goth

# 2. Restaurar backup
sudo cp /opt/goth/goth.backup /opt/goth/goth

# 3. Reiniciar
sudo systemctl start goth

# 4. Verificar
curl -f http://localhost:8080/health
```

### Rollback de Migração

```bash
# 1. Identificar migração problemática
./goth migrate-status

# 2. Rollback de uma migração
./goth migrate-down

# 3. Ou rollback completo
./goth migrate-reset
```

---

## Monitoramento

### Endpoints de Saúde

| Endpoint | Descrição |
|----------|-----------|
| `GET /health` | Health check básico |
| `GET /ready` | Readiness com detalhes |
| `GET /metrics` | Métricas Prometheus |

### Dashboards

- **Grafana**: http://grafana:3001
- **Prometheus**: http://prometheus:9090
- **Tempo (Traces)**: http://tempo:3200
- **Loki (Logs)**: http://loki:3100

### Alertas Críticos

| Alerta | Threshold | Ação |
|--------|-----------|------|
| Error Rate | > 5% (5min) | Investigar logs |
| Latência p99 | > 1s (5min) | Check DB e worker |
| Worker Queue | > 1000 (10min) | Scale workers |
| Disk Space | < 10% (1h) | Limpar logs/backup |
| DB WAL Size | > 100MB (30min) | Checkpoint manual |

---

## Incidentes Comuns

### 1. Server Não Responde

**Sintomas:**
- Health check falhando
- 502/503 errors

**Diagnóstico:**
```bash
ps aux | grep goth
netstat -tlnp | grep 8080
journalctl -u goth -n 100
```

**Resolução:**
```bash
sudo systemctl restart goth
# Se persistir:
sudo cp /opt/goth/goth.backup /opt/goth/goth
sudo systemctl restart goth
```

---

### 2. Banco de Dados Travado

**Sintomas:**
- Timeouts em queries
- Jobs travados em "processing"
- WAL file crescendo

**Diagnóstico:**
```bash
ls -lh /data/goth.db*
sqlite3 /data/goth.db "SELECT * FROM jobs WHERE status='processing' AND started_at < datetime('now', '-10 minutes');"
```

**Resolução:**
```bash
sqlite3 /data/goth.db "PRAGMA wal_checkpoint(TRUNCATE);"
sqlite3 /data/goth.db "UPDATE jobs SET status='pending', started_at=NULL WHERE status='processing' AND started_at < datetime('now', '-10 minutes');"
sudo systemctl restart goth
```

---

### 3. Worker Queue Acumulando

**Sintomas:**
- Jobs pending > 1000
- Latência de processamento alta

**Diagnóstico:**
```bash
sqlite3 /data/goth.db "SELECT status, COUNT(*) FROM jobs GROUP BY status;"
curl -s http://localhost:8080/metrics | grep worker
```

**Resolução:**
```bash
# Aumentar workers (config.yaml)
# workers.count: 10
sudo systemctl restart goth
```

---

### 4. Disco Cheio

**Sintomas:**
- Alerta de disk space
- Erros de escrita

**Diagnóstico:**
```bash
df -h
du -sh /data/* | sort -h
```

**Resolução:**
```bash
find /var/log -name "*.log" -mtime +7 -delete
sqlite3 /data/goth.db "PRAGMA wal_checkpoint(TRUNCATE);"
rm -f /data/*.backup
```

---

### 5. Circuit Breaker Aberto

**Sintomas:**
- Erros de "circuit breaker open"
- Pagamentos falhando
- Métrica `circuit_breaker_state{state="open"} == 1`

**Diagnóstico:**
```bash
curl -s http://localhost:8080/metrics | grep circuit_breaker
journalctl -u goth -n 100 | grep -i "circuit breaker"
```

**Resolução:**
```bash
# Aguardar timeout automático (30s padrão)
# Ou restart para reset imediato
sudo systemctl restart goth
```

---

### 6. Dead Letter Queue Crescendo

**Sintomas:**
- Alerta DLQ crescendo
- Métrica `worker_jobs_dead_letter_total` aumentando

**Diagnóstico:**
```bash
sqlite3 /data/goth.db "SELECT COUNT(*) FROM dead_letter_jobs;"
sqlite3 /data/goth.db "SELECT original_type, error_message, failed_at FROM dead_letter_jobs ORDER BY failed_at DESC LIMIT 10;"
```

**Resolução:**
```bash
# 1. Identificar padrão de erros
sqlite3 /data/goth.db "
  SELECT original_type, error_message, COUNT(*) as count
  FROM dead_letter_jobs
  WHERE failed_at > datetime('now', '-24 hours')
  GROUP BY original_type, error_message
  ORDER BY count DESC;
"

# 2. Se erro for temporário, retry manual
sqlite3 /data/goth.db "
  INSERT INTO jobs (type, payload, tenant_id)
  SELECT original_type, original_payload, tenant_id
  FROM dead_letter_jobs
  WHERE failed_at > datetime('now', '-1 hour')
  AND error_message NOT LIKE '%invalid%';
"

# 3. Limpar DLQ após resolução
sqlite3 /data/goth.db "
  DELETE FROM dead_letter_jobs
  WHERE failed_at < datetime('now', '-7 days');
"
```

---

### 7. Feature Flags Problemáticas

**Sintomas:**
- Feature flag habilitada causando erros
- Métricas de erro aumentando após enable

**Diagnóstico:**
```bash
curl -s http://localhost:8080/api/feature-flags | jq .
sqlite3 /data/goth.db "SELECT name, enabled, updated_at FROM feature_flags WHERE updated_at > datetime('now', '-24 hours') ORDER BY updated_at DESC;"
```

**Resolução:**
```bash
# 1. Desabilitar flag problemática imediatamente
curl -X POST http://localhost:8080/api/feature-flags/{id}/toggle

# 2. Via SQL
sqlite3 /data/goth.db "
  UPDATE feature_flags
  SET enabled = 0, updated_at = CURRENT_TIMESTAMP
  WHERE name = 'feature_name';
"
```

---

### 8. Backup Corruption

**Sintomas:**
- Alerta de backup verification falhando
- Litestream reportando erros

**Diagnóstico:**
```bash
./scripts/backup-verify.sh
systemctl status litestream
journalctl -u litestream -n 100
```

**Resolução:**
```bash
# 1. Listar backups disponíveis
aws s3 ls s3://bucket-name/goth.db --recursive

# 2. Tentar restore manual
litestream restore s3://bucket-name/goth.db/path/to/backup /data/goth.db

# 3. Verificar integridade
sqlite3 /data/goth.db "PRAGMA integrity_check;"
```

---

### 9. Secret Rotation Failure

**Sintomas:**
- Erros de autenticação após rotation
- Sessions inválidas

**Diagnóstico:**
```bash
curl -s http://localhost:8080/api/secrets/status | jq .
journalctl -u goth -n 100 | grep -i "secret\|auth"
```

**Resolução:**
```bash
# 1. Restart manual
sudo systemctl restart goth

# 2. Restaurar backup do .env
cp /opt/goth/.env.backup /opt/goth/.env
sudo systemctl restart goth
```

---

## Escalar Time

### Níveis de Escalação

| Nível | Contato | SLA |
|-------|---------|-----|
| L1 | On-call | 15 min |
| L2 | Tech Lead | 30 min |
| L3 | Engineering Manager | 1h |

### Template de Incidente

```
INCIDENTE: [Breve descrição]

Status: Investigando / Identificado / Monitorando

Impacto:
- Usuários afetados: X%
- Funcionalidades: [lista]
- Duração: X minutos

Timeline:
- HH:MM - Incidente detectado
- HH:MM - Time notificado
- HH:MM - Investigando
- HH:MM - [Atualização]

Próximos passos:
- [ ] Ação 1
- [ ] Ação 2

Responsável: @nome
```

---

## Post-Mortem

Após resolução de incidente crítico (P0/P1):

1. Agendar post-mortem em 48h
2. Documentar timeline completa
3. Identificar causa raiz (5 Whys)
4. Definir ações preventivas
5. Atualizar runbook se necessário

### Template

```markdown
# Post-Mortem: [Título do Incidente]

**Data:** YYYY-MM-DD
**Duração:** X horas Y minutos
**Severidade:** P0/P1/P2

## Resumo Executivo
[Descrição breve em 2-3 frases]

## Impacto
- Usuários afetados: X%
- Funcionalidades: [lista]
- Perda de receita: R$ X

## Timeline (UTC)
| Hora | Evento |
|------|--------|
| HH:MM | Incidente ocorre |
| HH:MM | Alerta disparado |
| HH:MM | Investigação iniciada |
| HH:MM | Fix implementado |
| HH:MM | Serviço restaurado |

## Causa Raiz (5 Whys)
1. Por que o serviço falhou? [Resposta]
2. Por que [causa 1] ocorreu? [Resposta]
3. Por que [causa 2] ocorreu? [Resposta]
4. Por que [causa 3] ocorreu? [Resposta]
5. Por que [causa 4] ocorreu? [Resposta - Causa Raiz]

## Ações Preventivas
| Ação | Owner | Prazo |
|------|-------|-------|
| [Descrição] | @nome | YYYY-MM-DD |
```

---

**Referências:**
- [Deployment](05-Deployment)
- [Configuration](04-Configuration)
- [Production Ready](10-Production-Ready)