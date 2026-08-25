# Home — Documentação api-community

Ponto de entrada da documentação técnica e de onboarding do repositório `api-community`.

## Índice

### Arquitetura e módulos

- [Arquitetura geral (repo)](https://github.com/ControleOnline/api-community/blob/dev/docs/technical/architecture.md) — topologia, stack, inventário de módulos, Kernel, Docker local
- Módulos sob `modules/controleonline/*` e pacotes `vendor/controleonline/*` (deduplicação no Kernel)

### CI/CD e automação

- [CI/CD e automação (repo)](https://github.com/ControleOnline/api-community/blob/dev/docs/technical/ci-automation.md) — workflows, Manager Worker, technical-documenter, deploy

### Instalação e ambiente local

- Requisitos e `docker-compose` descritos em [Arquitetura → Ambiente local](https://github.com/ControleOnline/api-community/blob/dev/docs/technical/architecture.md#ambiente-local)
- Nota: imagem `nginx:1.12.1` no compose atual; preferir LTS recente em evolução futura

### Segurança e qualidade

- Autenticação/autorização: módulos `users` e `multi-tenancy`
- Qualidade transversal: [agents-mcp code-quality](https://github.com/ControleOnline/agents-mcp/blob/master/skills/shared/code-quality.md)
- Fluxo GitHub (Developer → `dev`, DevOps → staging/master): [github-flow](https://github.com/ControleOnline/agents-mcp/blob/master/agents/skills/shared/github/github-flow.md)
- Fluxos de smoke da API: [Smoke Test Flows](Smoke-Test-Flows)

### Wiki e agents

- [agents-mcp](https://github.com/ControleOnline/agents-mcp) — roles, skills e workers canônicos
- `AGENTS.md` na raiz do repo — ponte curta para fontes oficiais

### Módulos relacionados (produto)

- Frontends e apps: `ControleOnline/app-community`
- WhatsApp: `ControleOnline/api-whatsapp`
- Packages API Platform por domínio: `api-platform-*` na org ControleOnline
