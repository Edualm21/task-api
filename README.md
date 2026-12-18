# task-api

API REST de tarefas em **Java 21 + Spring Boot** com pipeline de **CI/CD no GitHub Actions** que testa a aplicação e publica a imagem Docker no **GitHub Container Registry (GHCR)**.

> Projeto acadêmico da SPTech. A aplicação Spring Boot foi fornecida como base da atividade; **minha contribuição foi o pipeline de CI/CD** (GitHub Actions + publicação da imagem no GHCR), descrito abaixo.

![CI/CD](https://github.com/Edualm21/task-api/actions/workflows/ci-cd.yml/badge.svg)

---

## Pipeline de CI/CD

Arquivo: [`.github/workflows/ci-cd.yml`](.github/workflows/ci-cd.yml)

```
push / pull request na main
        │
        ▼
┌──────────────────────────┐
│ Job 1 · Build and Test   │  Java 21 (Temurin) + cache do Maven
│ ./mvnw -B clean verify   │  compila e roda os testes
└────────────┬─────────────┘
             │ só em push na main, se os testes passarem
             ▼
┌──────────────────────────┐
│ Job 2 · Publish image    │  Docker Buildx + cache do GitHub Actions
│ build & push → ghcr.io   │  tags: branch, branch-<sha>, latest
└──────────────────────────┘
```

Decisões do pipeline:

- **Testes como portão:** a imagem só é publicada se o job de build e testes passar (`needs: test`).
- **Pull requests não publicam imagem:** em PR o pipeline só valida; a publicação acontece apenas em push na `main`.
- **Sem segredos extras:** a autenticação no GHCR usa o `GITHUB_TOKEN` do próprio workflow, com permissão mínima (`packages: write`).
- **Tags rastreáveis:** cada imagem recebe a tag com o SHA do commit, além de `latest`, para saber exatamente qual código está em cada imagem.
- **Builds mais rápidos:** cache do Maven no job de testes e cache de camadas Docker (`type=gha`) no job de publicação.

## Como rodar

**Com a imagem publicada:**

```bash
docker run -p 8080:8080 ghcr.io/edualm21/task-api:latest
```

**A partir do código:**

```bash
docker compose up --build
# ou
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080`.

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/health` | Verifica se a aplicação está no ar |
| POST | `/api/tasks` | Cria uma tarefa |
| GET | `/api/tasks` | Lista as tarefas |
| GET | `/api/tasks/{id}` | Busca uma tarefa |
| PUT | `/api/tasks/{id}` | Atualiza uma tarefa |
| DELETE | `/api/tasks/{id}` | Remove uma tarefa |

Exemplo:

```bash
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Estudar GitHub Actions", "description": "Montar pipeline", "completed": false}'
```

## Stack

Java 21 · Spring Boot · Maven · Docker (build multi-stage) · Docker Compose · GitHub Actions · GHCR

## Autor

Eduardo Almeida Mendes · [LinkedIn](https://www.linkedin.com/in/eduardoalmeidamendes) · [GitHub](https://github.com/Edualm21)
