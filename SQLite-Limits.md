Limitações e considerações do SQLite em produção.

---

## Quando Usar SQLite

### ✅ Ideal Para

- MVPs e validação de ideias
- < 100 usuários ativos simultâneos
- Predominância de leituras (>90% reads)
- Aplicações single-instance
- Time-to-market < 4 semanas

### ❌ Não Recomendado Para

- SaaS multi-tenant de alto volume
- > 500 TPS de escrita sustentados
- Necessidade de HA (high availability)
- Dados financeiros críticos
- Geo-distribuição necessária

---

## Limitações Técnicas

### Concorrência de Escrita

**Single-writer:** Apenas uma transação de escrita por vez.

| TPS de Escrita | Performance |
|----------------|-------------|
| < 100 | ✅ Excelente |
| 100-500 | ⚠️ Aceitável |
| > 500 | ❌ Considere PostgreSQL |

### Armazenamento

| Tamanho | Performance |
|---------|-------------|
| < 10 GB | ✅ Excelente |
| 10-50 GB | ⚠️ Monitorar |
| > 50 GB | ❌ Considere migração |

### Concorrência de Leitura

| Leituras Simultâneas | Performance |
|----------------------|-------------|
| < 1000 | ✅ Excelente |
| 1000-5000 | ⚠️ Requer tuning |
| > 5000 | ⚠️ Connection pool |

---

## Configuração Otimizada

### Pragmas de Produção

```sql
PRAGMA journal_mode=WAL;           -- Write-Ahead Logging
PRAGMA synchronous=NORMAL;         -- Balance segurança/performance
PRAGMA cache_size=-2000;           -- 2MB cache
PRAGMA temp_store=MEMORY;          -- Temp tables em memória
PRAGMA mmap_size=268435456;        -- 256MB memory-mapped I/O
PRAGMA wal_autocheckpoint=1000;    -- Checkpoint a cada 1000 páginas
PRAGMA foreign_keys=ON;            -- Integridade referencial
```

### Connection Pool

```yaml
database:
  max_open_conns: 50      # I/O bound workers
  max_idle_conns: 20
  conn_max_lifetime: 600
```

---

## Migração para PostgreSQL

### Sinais de que é Hora

- [ ] WAL file > 100MB consistentemente
- [ ] Lock contention > 10%
- [ ] Write TPS > 500
- [ ] Necessidade de read replicas
- [ ] HA requirement

### Estratégia

1. **Fase 1:** Read replicas SQLite (limiado)
2. **Fase 2:** PostgreSQL + SQLite (híbrido)
3. **Fase 3:** PostgreSQL completo

### Ferramentas

```bash
# Converter SQLite para PostgreSQL
sqlite3 goth.db .dump | psql -h localhost -U user gothdb
```

---

## Monitoramento

### Métricas Críticas

```sql
-- WAL size
SELECT page_count * page_size as wal_size
FROM pragma_page_count(), pragma_page_size();

-- Lock contention
PRAGMA locking_mode;

-- Database size
SELECT page_count * page_size as db_size
FROM pragma_page_count(), pragma_page_size();
```

### Alertas

| Métrica | Threshold | Ação |
|---------|-----------|------|
| WAL Size | > 100MB | Checkpoint manual |
| DB Size | > 10GB | Planejar migração |
| Lock Wait | > 1s | Investigar queries |

---

**Referências:** [Architecture](02-Architecture), [Deployment](05-Deployment)