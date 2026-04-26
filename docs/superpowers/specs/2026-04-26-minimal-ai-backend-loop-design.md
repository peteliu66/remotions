# Minimal AI Backend Loop Design

Date: 2026-04-26

## Goal

Build the first minimal, complete engineering loop for the Remotions AI application learning project.

This first loop should prove that the user's local conditions can support a complete backend workflow:

1. Develop a small FastAPI AI backend capability.
2. Verify it with automated tests and curl commands.
3. Package it with Docker Compose.
4. Prepare it for GitHub publication.

The goal is not to finish the full course project. The goal is to prove that the course plan can close end to end under the user's current constraints.

## Confirmed Approach

Use the recommended minimal backend approach:

- Default to a mock LLM provider so the loop is stable without API keys or network access.
- Design the LLM layer so OpenAI-compatible APIs and Ollama can be added by configuration later.
- Containerize only the FastAPI backend in this loop.
- Keep the Geistdocs documentation site as local documentation only for now.
- If the project is not already a Git repository, initialize it and attach the remote `https://github.com/peteliu66/remotions.git`.
- Create a local commit for the completed loop. Do not push to GitHub unless the user explicitly asks for it.

## Scope

### Included

- Keep the existing `GET /health` endpoint.
- Add a `POST /chat` endpoint.
- Add an LLM client abstraction.
- Add a default mock LLM implementation.
- Add configuration fields for later real providers, but implement only the mock provider in this loop.
- Add tests for the health and chat paths.
- Add Dockerfile and Docker Compose support for the backend.
- Update README with local and Docker verification commands.
- Add a verification document recording the exact commands and expected results.
- Initialize git if needed, attach the provided remote if missing, and create a local implementation commit once the loop is verified.

### Excluded

- RAG document ingestion and retrieval.
- Agent tool calling.
- Vector databases.
- Real cloud deployment.
- Dockerizing the Next/Geistdocs documentation site.
- Adding LangChain, LangGraph, or LlamaIndex.
- Requiring a real LLM API key for the first successful run.

## Architecture

The backend should remain small and explicit.

```text
curl /chat
  -> app/api/chat.py
  -> app/llm/factory.py
  -> app/llm/client.py
  -> ChatResponse
```

### Components

- `app/main.py`
  - Creates the FastAPI application.
  - Mounts API routers only.

- `app/api/health.py`
  - Keeps the existing health check.

- `app/api/chat.py`
  - Defines the chat request and response models.
  - Handles `POST /chat`.
  - Calls an LLM client through the factory.

- `app/llm/client.py`
  - Defines the common client interface.
  - Provides `MockLLMClient`.

- `app/llm/factory.py`
  - Creates the configured LLM client from settings.
  - Defaults to `mock`.
  - Raises a clear error for unsupported providers.
  - In this loop, `mock` is the only supported runtime provider.

- `app/core/config.py`
  - Reads environment variables.
  - Keeps provider, model, API, and timeout configuration in one place.

- `tests/test_chat.py`
  - Verifies the mock chat path.
  - Verifies response shape.
  - Verifies invalid input behavior.

- `Dockerfile`
  - Builds a minimal backend image.
  - Runs `uvicorn app.main:app`.

- `docker-compose.yml`
  - Runs the backend service only.
  - Loads environment configuration from `.env` when present.

## API Design

### `POST /chat`

Request:

```json
{
  "message": "hello"
}
```

Response:

```json
{
  "answer": "mock response...",
  "provider": "mock",
  "model": "mock",
  "latency_ms": 1
}
```

The exact mock answer can be simple, but it should include enough information to prove that the request message reached the LLM layer.

## Configuration

Default `.env.example` should allow the application to run without secrets:

```text
APP_NAME=remotions
LLM_PROVIDER=mock
LLM_MODEL=mock
OPENAI_API_KEY=
OPENAI_BASE_URL=
OLLAMA_BASE_URL=http://host.docker.internal:11434
LLM_TIMEOUT_SECONDS=30
```

Real providers are configuration targets for later stages. They do not need to be implemented in this first loop beyond preserving clear settings names.

In this loop:

- `LLM_PROVIDER=mock` is the only implemented provider.
- OpenAI-compatible and Ollama variables are placeholders.
- Setting `LLM_PROVIDER` to `openai`, `ollama`, or any other non-mock value should not trigger network calls or require provider SDKs.
- Non-mock providers should fail clearly until their implementation stage starts.

## Error Handling

- Empty or missing `message` should be rejected by request validation.
- Unsupported `LLM_PROVIDER` should fail with a clear error.
- Mock provider should never perform network access.
- The first loop should not hide errors behind broad fallback logic.

## Verification

The loop is complete when these checks pass:

1. Local tests:

   ```bash
   pytest
   ```

   Expected result:

   - Test process exits successfully.
   - `/health` test returns status `200` and body `{"status":"ok"}`.
   - `/chat` mock test returns status `200`, provider `mock`, model `mock`, a positive `latency_ms`, and an answer derived from the input message.
   - Empty or missing `message` tests return HTTP `422`.
   - Unsupported provider test sets `LLM_PROVIDER=openai` or `LLM_PROVIDER=ollama`, calls `/chat`, and gets a clear failure without network calls or provider SDK imports.

2. Local FastAPI run:

   ```bash
   uvicorn app.main:app --reload
   curl http://127.0.0.1:8000/health
   curl -X POST http://127.0.0.1:8000/chat \
     -H 'Content-Type: application/json' \
     -d '{"message":"hello"}'
   curl -i -X POST http://127.0.0.1:8000/chat \
     -H 'Content-Type: application/json' \
     -d '{"message":""}'
   ```

   Expected result:

   - `/health` returns HTTP `200` and `{"status":"ok"}`.
   - `/chat` returns HTTP `200` and a mock response with provider `mock`.
   - Empty `message` returns HTTP `422`.

   Unsupported provider behavior must also be verified with an isolated run.

   Terminal 1:

   ```bash
   LLM_PROVIDER=openai uvicorn app.main:app --reload
   ```

   Terminal 2:

   ```bash
   curl -i -X POST http://127.0.0.1:8000/chat \
     -H 'Content-Type: application/json' \
     -d '{"message":"hello"}'
   ```

   Expected result:

   - `/chat` fails clearly because `openai` is not implemented in loop 1.
   - The failure does not require an OpenAI SDK, API key, or outbound network call.

3. Docker Compose run:

   ```bash
   docker compose up --build -d
   curl http://127.0.0.1:8000/health
   curl -X POST http://127.0.0.1:8000/chat \
     -H 'Content-Type: application/json' \
     -d '{"message":"hello from docker"}'
   docker compose down
   ```

   Expected result:

   - Backend container starts successfully.
   - `/health` returns HTTP `200` and `{"status":"ok"}`.
   - `/chat` returns HTTP `200` and a mock response with provider `mock`.
   - `docker compose down` stops the backend cleanly.

4. Documentation:

   - README contains local and Docker run commands.
   - A verification document records the commands actually run and their results.
   - The verification document records expected and actual results for health, chat, invalid input, and unsupported provider behavior.

5. Git publication preparation:

   ```bash
   git status
   git remote -v
   git add <verified implementation files>
   git commit -m "feat: AI 后端最小闭环"
   ```

   Conditional setup:

   ```bash
   # Only if this directory is not already a git repository.
   git init

   # Only if origin is missing.
   git remote add origin https://github.com/peteliu66/remotions.git

   git status
   ```

   Do not push unless the user explicitly requests it. The first implementation commit should be organized around the business theme:

   ```text
   feat: AI 后端最小闭环
   ```

## Learning Follow-Up

After this loop is verified, a second learning project should be created separately.

In that second project:

- The user implements each step manually.
- Codex guides one concept, one change, and one verification command at a time.
- The target is understanding, not speed.
- The user should be able to explain each file, endpoint, configuration item, and verification command.

The second project should repeat the same minimal backend chain before moving to RAG or Agent work.

Before starting the second project, Step 1 must produce a short learning handoff checklist that maps:

- Each created or changed backend file to its purpose.
- Each endpoint to its request, response, and validation behavior.
- Each environment variable to the behavior it controls.
- Each test to the behavior it protects.
- Each Docker command to the part of the runtime loop it verifies.
- Each curl command to the exact expected response.

This checklist is the bridge from "Codex completed the loop" to "the user can recreate and explain the loop manually."
