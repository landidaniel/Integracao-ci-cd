# CI/CD para Machine Learning com GitHub Actions

Esteira de MLOps para uma API de classificação de fraude, construída na Pós-Tech em Machine Learning Engineering da FIAP. O foco do projeto é a **automação**: cada Pull Request passa por validação de ambiente, lint e testes; cada merge gera uma imagem Docker versionada; e o retreinamento pode ser disparado por evento externo, com comparação Champion vs Challenger e Pull Request automático para revisão humana.

> **Escopo:** projeto educacional. O modelo e a API usam lógica simplificada, e as etapas de deploy em Kubernetes e a comparação de métricas são **simuladas** para demonstrar o fluxo. O build e a publicação da imagem no GitHub Container Registry e a autenticação na AWS via OIDC são reais.

## Fluxo

```text
Pull Request ──► CI (validação de ambiente, notebooks limpos, Ruff, ETL, treino de teste, Pytest)
     │            └─ também via workflow reutilizável de landidaniel/Integracao-ci-cd-devops
     ▼
merge na main ──► CD (build + push da imagem no GHCR ─► AWS via OIDC ─► deploy no environment "production")

evento externo (repository_dispatch) ──► Pipeline de treino (ETL ─► artefato ─► Champion vs Challenger ─► PR automático)

agendado (diário) ──► Monitoramento (script de detecção de desvios)
```

## Workflows

| Workflow | Gatilho | O que faz |
|---|---|---|
| [`ci.yaml`](.github/workflows/ci.yaml) | Pull Request | Valida o ambiente, garante notebooks sem output (`nbstripout`), roda Ruff, ETL, treino de teste com governança e Pytest |
| [`ci-workflow-call.yaml`](.github/workflows/ci-workflow-call.yaml) | Pull Request | Reaproveita a CI por meio de um [workflow reutilizável](https://github.com/landidaniel/Integracao-ci-cd-devops) com GitHub Action customizada em Docker |
| [`cd.yaml`](.github/workflows/cd.yaml) | Push na `main` | Build e push da imagem no GHCR com tag do commit, autenticação na AWS via OIDC e atualização do manifesto Kubernetes no environment `production` |
| [`ml-pipeline.yaml`](.github/workflows/ml-pipeline.yaml) | `repository_dispatch` / mudanças em `src/models` | Prepara os dados, publica o dataset como artefato, compara Champion vs Challenger e abre um Pull Request com o relatório |
| [`monitoramento-diario.yaml`](.github/workflows/monitoramento-diario.yaml) | Agendado (03h UTC) / manual | Executa o script de monitoramento do modelo |

## Tecnologias

Python · Poetry · Pandas · Scikit-learn · FastAPI · Pytest · Ruff · Docker · GitHub Actions · GitHub Container Registry · AWS IAM (OIDC) · Kubernetes · Istio (roteamento canário)

## Estrutura

```text
.github/workflows/      # CI, CD, pipeline de treino e monitoramento
k8s/                    # Deployment e VirtualService (canário v1/v2)
scripts/                # Champion vs Challenger, monitoramento e disparo de webhook
src/models/             # preparação de dados
tests/                  # testes da API e dos dados
api.py                  # API FastAPI (/predict)
Dockerfile
pyproject.toml / poetry.lock
```

## Como rodar localmente

```bash
pip install poetry
poetry install
poetry run python src/models/preparar-dados.py   # ETL
poetry run pytest tests/                          # testes
poetry run pip install uvicorn                    # servidor ASGI (fora das dependências do projeto)
poetry run uvicorn api:app --reload               # API em http://127.0.0.1:8000/docs
```

Para disparar o retreinamento por evento externo, exporte um token do GitHub em `GITHUB_PAT` e rode [`scripts/disparar_webhook.py`](scripts/disparar_webhook.py).
