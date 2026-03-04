Bem-vindo à documentação oficial do **GOTH Stack** - Arquitetura monolítica de alta performance baseada em Go, SQLite, Templ e HTMX.

---

## O Que é GOTH?

GOTH é um boilerplate production-ready para desenvolvimento web moderno com foco em:

- **Simplicidade**: Single binary, zero dependências externas
- **Performance**: SQLite hardened, escalabilidade vertical
- **DX**: Hot reload, type-safe, testes automatizados
- **Resiliência**: Circuit breaker, retry, dead letter queue

---

## Quick Links

| Para Quem | Comece Por |
|-----------|------------|
| **Novos usuários** | [Getting Started](Getting-Started) |
| **Desenvolvedores** | [Development Guide](Development-Guide) |
| **Arquitetos** | [Architecture](Architecture) |
| **DevOps** | [Deployment](Deployment) |
| **Contribuidores** | [Contributing](Contributing) |

---

## Status do Projeto

| Check | Status |
|-------|--------|
| CI Jobs | ![CI](https://img.shields.io/github/actions/workflow/status/PauloHFS/goth/ci.yml?label=CI) |
| Build | ![Build](https://img.shields.io/github/actions/workflow/status/PauloHFS/goth/ci.yml?label=build&logo=github) |
| Tests | ![Tests](https://img.shields.io/github/actions/workflow/status/PauloHFS/goth/ci.yml?label=tests&logo=github) |
| Security | ![Security](https://img.shields.io/github/actions/workflow/status/PauloHFS/goth/ci.yml?label=security&logo=github) |
| Production | ![Status](https://img.shields.io/badge/status-production--ready-brightgreen) |

**CI Jobs:** `test` | `lint` (go vet + gofmt) | `security` (gosec + govulncheck) | `build` | `docker`

---

## Stack Tecnológico

| Componente | Tecnologia |
|------------|------------|
| Linguagem | Go 1.25+ |
| Banco de Dados | SQLite (WAL, FTS5, Foreign Keys) |
| Frontend | Templ + HTMX |
| Estilos | Tailwind CSS v4 |
| Tempo Real | SSE (Server-Sent Events) + WebSockets |
| Jobs | Custom Worker + Dead Letter Queue |
| Observabilidade | Prometheus + Grafana + Loki + Tempo |
| API Versioning | v1 (/api/v1/) |
| Cache | weak.Pointer (Go 1.24+) |

---

## Estrutura da Wiki

### Fundamentos
- [Getting Started](Getting-Started) - Instalação e primeiros passos
- [Architecture](Architecture) - Arquitetura e filosofia GOTH
- [Configuration](Configuration) - Configuração detalhada

### Desenvolvimento
- [Development Guide](Development-Guide) - Setup, testes, debugging
- [API Reference](API-Reference) - Documentação da API
- [Contributing](Contributing) - Como contribuir

### Produção
- [Deployment](Deployment) - Deploy em produção
- [SQLite Limits](SQLite-Limits) - Quando usar SQLite
- [Operations Runbook](Operations-Runbook) - Operações e incidentes
- [Production Ready](Production-Ready) - Implementações completas

---

## Comece Agora

```bash
# Clone o repositório
git clone https://github.com/PauloHFS/goth.git
cd goth

# Instale dependências
go mod download
npm install

# Inicie o servidor de desenvolvimento
make dev
```

Acesse http://localhost:8080

---

## Suporte

- **Issues**: [GitHub Issues](https://github.com/PauloHFS/goth/issues)
- **Discussões**: [GitHub Discussions](https://github.com/PauloHFS/goth/discussions)
- **API Docs**: http://localhost:8080/swagger/index.html

---

## Licença

MIT License - veja [LICENSE](https://github.com/PauloHFS/goth/blob/main/LICENSE) para detalhes.

---

**Próxima leitura**: [Getting Started](Getting-Started)
