# Operations Runbook

Operational procedures for deployment, monitoring, and incident resolution.

---

## Table of Contents

1. [Deploy](#deploy)
2. [Rollback](#rollback)
3. [Monitoring](#monitoring)
4. [Common Incidents](#common-incidents)
5. [Escalation](#escalation)

---

## Deploy

### Prerequisites

- Access to production server
- Environment variables configured (`.env`)
- Compiled binary or Docker image

### Manual Deploy (Binary)

```bash
# 1. Compile binary
GOOS=linux GOARCH=amd64 go build -tags fts5 -ldflags="-s -w" -o goth ./cmd/api

# 2. Upload to server
scp goth user@server:/opt/goth/

# 3. Stop current service
sudo systemctl stop goth

# 4. Backup previous binary
sudo cp /opt/goth/goth /opt/goth/goth.backup

# 5. Replace binary
sudo mv goth /opt/goth/
sudo chmod +x /opt/goth/goth

# 6. Run migrations
sudo -u goth /opt/goth/goth migrate

# 7. Start service
sudo systemctl start goth

# 8. Verify health
curl -f http://localhost:8080/health
```

### Deploy with Docker

```bash
# 1. Build image
docker build -t goth:latest .

# 2. Tag and push
docker tag goth:latest registry.example.com/goth:latest
docker push registry.example.com/goth:latest

# 3. Deploy on server
ssh user@server
docker pull registry.example.com/goth:latest
docker-compose up -d

# 4. Verify
docker-compose ps
curl -f http://localhost:8080/health
```

### Deploy Checklist

- [ ] Database backup completed
- [ ] Environment variables verified
- [ ] Health check passing
- [ ] Logs without critical errors
- [ ] Metrics within normal range
- [ ] Team notification sent

---

## Rollback

### Quick Rollback (Binary)

```bash
# 1. Stop service
sudo systemctl stop goth

# 2. Restore backup
sudo cp /opt/goth/goth.backup /opt/goth/goth

# 3. Restart
sudo systemctl start goth

# 4. Verify
curl -f http://localhost:8080/health
```

### Migration Rollback

```bash
# 1. Identify problematic migration
./goth migrate-status

# 2. Rollback one migration
./goth migrate-down

# 3. Or full rollback
./goth migrate-reset
```

---

## Monitoring

### Health Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /health` | Basic health check |
| `GET /ready` | Readiness with details |
| `GET /metrics` | Prometheus metrics |

### Dashboards

- **Grafana**: http://grafana:3001
- **Prometheus**: http://prometheus:9090
- **Tempo (Traces)**: http://tempo:3200
- **Loki (Logs)**: http://loki:3100

### Critical Alerts

| Alert | Threshold | Action |
|-------|-----------|--------|
| Error Rate | > 5% (5min) | Investigate logs |
| Latency p99 | > 1s (5min) | Check DB and worker |
| Worker Queue | > 1000 (10min) | Scale workers |
| Disk Space | < 10% (1h) | Clean logs/backup |
| DB WAL Size | > 100MB (30min) | Manual checkpoint |

---

## Common Incidents

### 1. Server Not Responding

**Symptoms:**
- Health check failing
- 502/503 errors

**Diagnosis:**
```bash
# Check app container
docker-compose ps

# Check Traefik logs
docker logs goth-traefik

# Check app logs
docker logs goth-app

# Inspect Traefik dynamic config
docker exec goth-traefik cat /etc/traefik/dynamic/*.yml
```

**Resolution:**
```bash
# Restart app
docker-compose restart app

# If persists, check Traefik routing
docker exec goth-traefik traefik healthcheck

# Verify SSL certificates
docker exec goth-traefik cat /acme.json | jq
```

---

### 10. SSL Certificate Issues

**Symptoms:**
- Browser showing SSL warnings
- Traefik logs with ACME errors
- Certificate expiration alerts

**Diagnosis:**
```bash
# Check certificate status
docker exec goth-traefik cat /acme.json | jq '.letsencrypt.Certificates[] | .domain, .certificate, .key'

# Check Traefik logs for ACME errors
docker logs goth-traefik | grep -i "acme\|certificate\|letsencrypt"

# Verify domain DNS
dig seudominio.com
```

**Resolution:**
```bash
# Force certificate renewal
docker-compose restart traefik

# If persists, delete acme.json and restart (will regenerate)
docker-compose stop traefik
rm docker/traefik/acme.json
docker-compose up -d traefik

# Check rate limits: https://letsencrypt.org/docs/rate-limits/
```

---

### 11. Traefik Configuration Issues

**Symptoms:**
- Routes not working
- 404 errors
- Middlewares not applied

**Diagnosis:**
```bash
# Check Traefik dashboard
curl -H "Host: traefik.localhost" http://localhost:8080/api/http/routers

# Validate configuration
docker exec goth-traefik traefik healthcheck

# Check dynamic config files
docker exec goth-traefik ls -la /etc/traefik/dynamic/
docker exec goth-traefik cat /etc/traefik/dynamic/*.yml
```

**Resolution:**
```bash
# Reload Traefik configuration
docker-compose restart traefik

# Rollback configuration change
git checkout docker/traefik/traefik.yml
docker-compose restart traefik
```

---

### 2. Database Locked

**Symptoms:**
- Query timeouts
- Jobs stuck in "processing"
- WAL file growing

**Diagnosis:**
```bash
ls -lh /data/goth.db*
sqlite3 /data/goth.db "SELECT * FROM jobs WHERE status='processing' AND started_at < datetime('now', '-10 minutes');"
```

**Resolution:**
```bash
sqlite3 /data/goth.db "PRAGMA wal_checkpoint(TRUNCATE);"
sqlite3 /data/goth.db "UPDATE jobs SET status='pending', started_at=NULL WHERE status='processing' AND started_at < datetime('now', '-10 minutes');"
sudo systemctl restart goth
```

---

### 3. Worker Queue Backlog

**Symptoms:**
- Jobs pending > 1000
- High processing latency

**Diagnosis:**
```bash
sqlite3 /data/goth.db "SELECT status, COUNT(*) FROM jobs GROUP BY status;"
curl -s http://localhost:8080/metrics | grep worker
```

**Resolution:**
```bash
# Increase workers (config.yaml)
# workers.count: 10
sudo systemctl restart goth
```

---

### 4. Disk Full

**Symptoms:**
- Disk space alert
- Write errors

**Diagnosis:**
```bash
df -h
du -sh /data/* | sort -h
```

**Resolution:**
```bash
find /var/log -name "*.log" -mtime +7 -delete
sqlite3 /data/goth.db "PRAGMA wal_checkpoint(TRUNCATE);"
rm -f /data/*.backup
```

---

### 5. Circuit Breaker Open

**Symptoms:**
- "circuit breaker open" errors
- Payment failures
- Metric `circuit_breaker_state{state="open"} == 1`

**Diagnosis:**
```bash
curl -s http://localhost:8080/metrics | grep circuit_breaker
journalctl -u goth -n 100 | grep -i "circuit breaker"
```

**Resolution:**
```bash
# Wait for automatic timeout (30s default)
# Or restart for immediate reset
sudo systemctl restart goth
```

---

### 6. Dead Letter Queue Growing

**Symptoms:**
- DLQ growing alert
- Metric `worker_jobs_dead_letter_total` increasing

**Diagnosis:**
```bash
sqlite3 /data/goth.db "SELECT COUNT(*) FROM dead_letter_jobs;"
sqlite3 /data/goth.db "SELECT original_type, error_message, failed_at FROM dead_letter_jobs ORDER BY failed_at DESC LIMIT 10;"
```

**Resolution:**
```bash
# 1. Identify error pattern
sqlite3 /data/goth.db "
  SELECT original_type, error_message, COUNT(*) as count
  FROM dead_letter_jobs
  WHERE failed_at > datetime('now', '-24 hours')
  GROUP BY original_type, error_message
  ORDER BY count DESC;
"

# 2. If error is temporary, manual retry
sqlite3 /data/goth.db "
  INSERT INTO jobs (type, payload, tenant_id)
  SELECT original_type, original_payload, tenant_id
  FROM dead_letter_jobs
  WHERE failed_at > datetime('now', '-1 hour')
  AND error_message NOT LIKE '%invalid%';
"

# 3. Clean DLQ after resolution
sqlite3 /data/goth.db "
  DELETE FROM dead_letter_jobs
  WHERE failed_at < datetime('now', '-7 days');
"
```

---

### 7. Problematic Feature Flags

**Symptoms:**
- Feature flag enabled causing errors
- Error metrics increasing after enable

**Diagnosis:**
```bash
curl -s http://localhost:8080/api/v1/feature-flags | jq .
sqlite3 /data/goth.db "SELECT name, enabled, updated_at FROM feature_flags WHERE updated_at > datetime('now', '-24 hours') ORDER BY updated_at DESC;"
```

**Resolution:**
```bash
# 1. Disable problematic flag immediately
curl -localhost:8080X POST http:///api/v1/feature-flags/{id}/toggle

# 2. Via SQL
sqlite3 /data/goth.db "
  UPDATE feature_flags
  SET enabled = 0, updated_at = CURRENT_TIMESTAMP
  WHERE name = 'feature_name';
"
```

---

### 8. Backup Corruption

**Symptoms:**
- Backup verification failing alert
- Litestream reporting errors

**Diagnosis:**
```bash
./scripts/backup-verify.sh
systemctl status litestream
journalctl -u litestream -n 100
```

**Resolution:**
```bash
# 1. List available backups
aws s3 ls s3://bucket-name/goth.db --recursive

# 2. Try manual restore
litestream restore s3://bucket-name/goth.db/path/to/backup /data/goth.db

# 3. Verify integrity
sqlite3 /data/goth.db "PRAGMA integrity_check;"
```

---

### 9. Secret Rotation Failure

**Symptoms:**
- Authentication errors after rotation
- Invalid sessions

**Diagnosis:**
```bash
curl -s http://localhost:8080/api/secrets/status | jq .
journalctl -u goth -n 100 | grep -i "secret\|auth"
```

**Resolution:**
```bash
# 1. Manual restart
sudo systemctl restart goth

# 2. Restore .env backup
cp /opt/goth/.env.backup /opt/goth/.env
sudo systemctl restart goth
```

---

## Escalation

### Escalation Levels

| Level | Contact | SLA |
|-------|---------|-----|
| L1 | On-call | 15 min |
| L2 | Tech Lead | 30 min |
| L3 | Engineering Manager | 1h |

### Incident Template

```
INCIDENT: [Brief description]

Status: Investigating / Identified / Monitoring

Impact:
- Affected users: X%
- Functionalities: [list]
- Duration: X minutes

Timeline:
- HH:MM - Incident detected
- HH:MM - Team notified
- HH:MM - Investigating
- HH:MM - [Update]

Next steps:
- [ ] Action 1
- [ ] Action 2

Owner: @name
```

---

## Post-Mortem

After resolving critical incidents (P0/P1):

1. Schedule post-mortem within 48h
2. Document complete timeline
3. Identify root cause (5 Whys)
4. Define preventive actions
5. Update runbook if necessary

### Template

```markdown
# Post-Mortem: [Incident Title]

**Date:** YYYY-MM-DD
**Duration:** X hours Y minutes
**Severity:** P0/P1/P2

## Executive Summary
[Brief description in 2-3 sentences]

## Impact
- Affected users: X%
- Functionalities: [list]
- Revenue loss: R$ X

## Timeline (UTC)
| Time | Event |
|------|-------|
| HH:MM | Incident occurs |
| HH:MM | Alert triggered |
| HH:MM | Investigation started |
| HH:MM | Fix implemented |
| HH:MM | Service restored |

## Root Cause (5 Whys)
1. Why did the service fail? [Answer]
2. Why did [cause 1] occur? [Answer]
3. Why did [cause 2] occur? [Answer]
4. Why did [cause 3] occur? [Answer]
5. Why did [cause 4] occur? [Answer - Root Cause]

## Preventive Actions
| Action | Owner | Deadline |
|--------|-------|----------|
| [Description] | @name | YYYY-MM-DD |
```

---

**Referências:**
- [Deployment](Deployment)
- [Configuration](Configuration)
- [Production Ready](Production-Ready)
