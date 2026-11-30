# Prova 04 - Testes de Performance com k6

> Teste de carga da API pública **[JSONPlaceholder](https://jsonplaceholder.typicode.com/)**, endpoint `GET /posts`, usando **[Grafana k6](https://grafana.com/docs/k6/latest/)**.

## GitHub Actions

[![K6 Performance Testing](https://github.com/CarlosSchefferr/prova04-performance-k6-CarlosSchefferr/actions/workflows/node.js.yml/badge.svg?branch=master)](https://github.com/CarlosSchefferr/prova04-performance-k6-CarlosSchefferr/actions/workflows/node.js.yml)

## Sumário

- [Dados da avaliação](#dados-da-avaliação)
- [Cenário de carga](#cenário-de-carga)
- [Tecnologias](#tecnologias)
- [Como executar](#como-executar)
- [Scripts disponíveis](#scripts-disponíveis)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Pipeline (CI)](#pipeline-ci)
- [Relatórios](#relatórios)

## Dados da avaliação

| Item | Valor |
|------|-------|
| API testada | https://jsonplaceholder.typicode.com/posts (`GET`) |
| Aluno (GitHub) | [CarlosSchefferr](https://github.com/CarlosSchefferr) |
| Ferramenta | [Grafana k6](https://grafana.com/docs/k6/latest/) |
| Projeto base | [ugioni/k6-performance-testing](https://github.com/ugioni/k6-performance-testing) |

## Cenário de carga

O teste fica em `src/tests/Tests.spec.js`. Cada usuário virtual (VU) faz `GET /posts` em loop e o k6 começa com 7 VUs e sobe aos poucos até 92, em 3 minutos e meio no total.

### Stages

| Etapa | Duração | VUs ao final |
|-------|---------|--------------|
| 1 | `30s` | 7 |
| 2 | `1m` | 30 |
| 3 | `1m` | 60 |
| 4 | `1m` | 92 |
| **Total** | **3m30s** | **máximo de 92** |

### Thresholds

| Métrica | Threshold | O que mede |
|---------|-----------|------------|
| `http_req_failed` | `rate<0.25` | Taxa de requisições com falha (erro de rede ou status fora de 2xx/3xx). Precisa ficar abaixo de 25% |
| `get_posts` | `p(90)<6800` | `Trend` com o tempo total de cada `GET /posts`. 90% das requisições precisam responder em menos de 6800 ms |
| `content_OK` | `rate>0.95` | `Rate` que registra se o status foi `200`. Mais de 95% das respostas precisam ser `200` |

Além dos thresholds, o check `GET Posts - Status 200` aparece no resumo com a quantidade de respostas que passaram e falharam.

## Tecnologias

- [Grafana k6](https://grafana.com/docs/k6/latest/)
- [Node.js](https://nodejs.org/) `>= 22` (só para os scripts npm e o Prettier)
- [Prettier](https://prettier.io/) para padronizar o código
- [k6-reporter](https://github.com/benc-uk/k6-reporter) para o relatório HTML
- [GitHub Actions](https://docs.github.com/actions) para o CI

## Como executar

### Pré-requisitos

- [k6](https://grafana.com/docs/k6/latest/set-up/install-k6/) instalado
- Node.js na versão 22 ou superior
- Git

### Passo a passo

```bash
# 1. Clonar o repositório
git clone https://github.com/CarlosSchefferr/prova04-performance-k6-CarlosSchefferr.git
cd prova04-performance-k6-CarlosSchefferr

# 2. Instalar o k6 (macOS)
brew install k6

# 3. Instalar as dependências
npm i --save-dev

# 4. Rodar a suíte completa (prettier + verificação + teste de carga)
npm run ci
```

No Windows, o k6 pode ser instalado com `winget install k6 --source winget` ou pelo [instalador oficial](https://dl.k6.io/msi/k6-latest-amd64.msi).

## Scripts disponíveis

| Script | O que faz |
|--------|-----------|
| `npm run test` | Roda o teste com k6 e exporta o dashboard web |
| `npm run ci` | Formata, confere a formatação e roda o teste |
| `npm run format` | Formata o código com Prettier |
| `npm run verify` | Só confere a formatação |

## Estrutura do projeto

```
.
├── .github/workflows/node.js.yml   # Pipeline: roda o teste k6
├── src
│   ├── tests
│   │   └── Tests.spec.js           # Cenário de carga (GET /posts)
│   └── output
│       ├── index.html              # Relatório HTML (k6-reporter)
│       └── dashboard.html          # Dashboard web exportado pelo k6
├── prettier.config.js
└── package.json
```

## Pipeline (CI)

Arquivo: `.github/workflows/node.js.yml`. Roda em todo `push` e `pull_request` na `master` todo dia às 12h UTC (`schedule`) e manualmente (`workflow_dispatch`).

| Job | Etapas |
|-----|--------|
| **run-test** (`ubuntu-latest`) | Checkout → `grafana/setup-k6-action` → `grafana/run-k6-action` rodando os testes de `src/tests` |

## Relatórios

Depois de rodar `npm run test` ou `npm run ci`:

- `src/output/index.html`: relatório HTML gerado no `handleSummary` com o [k6-reporter](https://github.com/benc-uk/k6-reporter)
- `src/output/dashboard.html`: dashboard web do k6 com os gráficos da execução (`K6_WEB_DASHBOARD_EXPORT`)

O resumo em texto (checks, thresholds e métricas) também aparece no terminal ao final da execução.

## Licença

[MIT](LICENSE)
