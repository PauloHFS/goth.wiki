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
| **Novos usuários** | [Getting Started](01-Getting-Started) |
| **Desenvolvedores** | [Development Guide](03-Development) |
| **Arquitetos** | [Architecture](02-Architecture) |
| **DevOps** | [Deployment](05-Deployment) |
| **Contribuidores** | [Contributing](09-Contributing) |

---

## Status do Projeto

| Check | Status |
|-------|--------|
| Build | ![Build](https://img.shields.io/github/actions/workflow/status/PauloHFS/goth/ci.yml?label=build) |
| Tests | ![Tests](https://img.shields.io/github/actions/workflow/status/PauloHFS/goth/ci.yml?label=tests) |
| Lint | ![Lint](https://img.shields.io/badge/lint-passing-brightgreen) |
| Production | ![Status](https://img.shields.io/badge/status-production--ready-brightgreen) |

---

## Stack Tecnológico

| Componente | Tecnologia |
|------------|------------|
| Linguagem | Go 1.25+ |
| Banco de Dados | SQLite (WAL, FTS5, Foreign Keys) |
| Frontend | Templ + HTMX |
| Estilos | Tailwind CSS v4 |
| Tempo Real | SSE (Server-Sent Events) |
| Jobs | Custom Worker + Dead Letter Queue |
| Observabilidade | Prometheus + Grafana + Tempo + Loki |

---

## Estrutura da Wiki

### Fundamentos
- [Getting Started](01-Getting-Started) - Instalação e primeiros passos
- [Architecture](02-Architecture) - Arquitetura e filosofia GOTH
- [Configuration](04-Configuration) - Configuração detalhada

### Desenvolvimento
- [Development Guide](03-Development) - Setup, testes, debugging
- [API Reference](08-API-Reference) - Documentação da API
- [Contributing](09-Contributing) - Como contribuir

### Produção
- [Deployment](05-Deployment) - Deploy em produção
- [SQLite Limits](06-SQLite-Limits) - Quando usar SQLite
- [Runbook](07-Runbook) - Operações e incidentes
- [Production Ready](10-Production-Ready) - Implementações completas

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

**Próxima leitura**: [Getting Started](01-Getting-Started)