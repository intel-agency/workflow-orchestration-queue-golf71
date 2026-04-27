# OS-APOW Technology Stack

## Primary Language

- **Python 3.12+** — Core language for all orchestrator, webhook, and system logic. Leverages async/await, improved error messages, and performance enhancements.

## Web Framework & API Layer

- **FastAPI** — High-performance async web framework for the Work Event Notifier ("The Ear"). Provides native Pydantic integration, automatic OpenAPI/Swagger documentation, and ASGI compatibility.
- **Uvicorn** — ASGI server for serving the FastAPI application in production. Lightning-fast, standards-compliant.

## Data Validation & Settings

- **Pydantic v2** — Strict data validation, settings management, and schema definitions for cross-component communication (WorkItem, TaskType, WorkItemStatus, GitHub event payloads).

## HTTP Client

- **HTTPX** — Fully asynchronous HTTP client used by the Sentinel for GitHub REST API calls. Non-blocking, supports HTTP/2, and provides both sync and async interfaces.

## Dependency Management

- **uv** — Rust-based Python package installer and resolver. Orders of magnitude faster than pip/poetry. Manages dependencies via `pyproject.toml` and produces deterministic `uv.lock` lockfiles.

## Containerization & Infrastructure

- **Docker** — Core execution engine for worker DevContainers. Provides sandboxing, environment consistency, and lifecycle hooks for LLM agents.
- **Docker Compose** — Multi-container orchestration for complex scenarios (e.g., web app + database testing). Used to forcibly reset environments between tasks.
- **DevContainers** — High-fidelity development environments ensuring bit-for-bit parity between agent and human developer environments.

## Shell Bridge & Scripting

- **PowerShell Core (pwsh)** — Auth synchronization scripts (`gh-auth.ps1`, `common-auth.ps1`), label management, and cross-platform CLI interactions.
- **Bash** — Shell bridge script (`devcontainer-opencode.sh`) for container lifecycle management.

## AI Agent Runtime

- **opencode CLI** — Agent runtime that executes AI-driven workflows defined in `.opencode/agents/` with MCP server support.
- **LLM Core** — GLM-5 or Claude 3.5 Sonnet for code generation and task execution.

## Version Control & State Management

- **Git** — Distributed version control for source code and branch management.
- **GitHub REST API** — Primary interface for work queue management. Issues serve as the distributed state database ("Markdown as a Database").
- **GitHub GraphQL API** — Used for advanced queries, PR review thread management, and issue linking.
- **GitHub App Webhooks** — Event-driven notifications for sub-second task ingestion.

## Security & Authentication

- **HMAC SHA256** — Cryptographic verification of incoming webhook payloads via `X-Hub-Signature-256` header validation.
- **GitHub App Installation Tokens** — Scoped, temporary authentication tokens with 5,000 requests/hr rate limits. Injected as ephemeral environment variables.

## Code Quality & Linting

- **Ruff** — Fast Python linter and formatter (replaces flake8, isort, black). Enforces PEP 8 compliance.
- **pytest** — Testing framework for unit, integration, and functional tests with async support (`pytest-asyncio`).

## Observability & Logging

- **Python `logging` module** — Structured logging with `StreamHandler` (console) and rotating `FileHandler` (disk). All log lines stamped with unique `SENTINEL_ID`.
- **JSONL Log Files** — Machine-readable, structured worker output logs (`worker_run_ID_TIMESTAMP.jsonl`).
- **Credential Scrubber** — Regex-based sanitizer that strips tokens, IPs, and secrets from public-facing log output.

## CI/CD & Automation

- **GitHub Actions** — Workflow automation for CI (build, lint, test), Docker image publishing, and devcontainer prebuilding.
- **Action SHA Pinning** — All GitHub Actions pinned to specific commit SHAs for supply-chain security.

## Documentation

- **Sphinx/Google-style Docstrings** — Inline code documentation for all classes, methods, and parameters.
- **Markdown Instruction Modules** — LLM behavior logic stored in `/local_ai_instruction_modules/` as decoupled, PR-reviewable markdown files.
- **OpenAPI/Swagger** — Auto-generated API documentation at `/docs` endpoint.

## Dependency Summary (pyproject.toml)

| Package | Version | Purpose |
|---------|---------|---------|
| fastapi | >=0.110 | Webhook receiver / API framework |
| uvicorn[standard] | >=0.29 | ASGI server |
| pydantic | >=2.0 | Data validation & settings |
| httpx | >=0.27 | Async HTTP client for GitHub API |
| pytest | >=8.0 | Testing framework |
| pytest-asyncio | >=0.23 | Async test support |
| ruff | >=0.4 | Linting and formatting |

## Development Tools

| Tool | Purpose |
|------|---------|
| `uv sync` | Install all dependencies |
| `uv run pytest` | Run test suite |
| `uv run ruff check .` | Lint code |
| `uv run ruff format --check .` | Check formatting |
| `uv run python -m compileall src/` | Verify compilation |
