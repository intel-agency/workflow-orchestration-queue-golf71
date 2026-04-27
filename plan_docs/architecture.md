# OS-APOW System Architecture

## 1. Executive Summary

**workflow-orchestration-queue (OS-APOW)** is a headless agentic orchestration platform that transforms GitHub Issues into autonomous Execution Orders fulfilled by AI agents. It replaces the traditional "human-in-the-loop" AI coding paradigm with a persistent, event-driven infrastructure where AI operates as a background production service.

The system follows a **self-bootstrapping** design: it is manually seeded from a template repository, then progressively builds its own capabilities using its own orchestration workflows.

## 2. Architectural Pillars (The Four-Pillar Model)

### Pillar 1: The Ear — Work Event Notifier

| Attribute | Detail |
|-----------|--------|
| **Technology** | Python 3.12, FastAPI, Uvicorn, Pydantic |
| **Role** | Sensory input gateway for external stimuli |
| **Port** | 8000 (configurable) |

**Responsibilities:**
- **Secure Webhook Ingestion** — Hardened `/webhooks/github` endpoint receives `issues`, `issue_comment`, and `pull_request` events
- **Cryptographic Verification** — HMAC SHA256 validation of `X-Hub-Signature-256` header against `WEBHOOK_SECRET`
- **Intelligent Event Triage** — Parses issue titles/bodies to detect templates (`[Application Plan]`, `[Bugfix]`, `[Feature]`) and map to `WorkItemType` enums
- **WorkItem Manifest Generation** — Creates structured JSON manifests from raw GitHub payloads for downstream consumption
- **Queue Initialization** — Applies `agent:queued` label via GitHub REST API to signal the Sentinel

**ADR: FastAPI over Flask**
FastAPI was chosen for native async support, automatic OpenAPI/Swagger generation at `/docs`, and deep Pydantic integration for request/response validation.

### Pillar 2: The State — Work Queue

| Attribute | Detail |
|-----------|--------|
| **Technology** | GitHub Issues, Labels, Milestones, Assignees |
| **Philosophy** | "Markdown as a Database" |
| **Interface** | `ITaskQueue` (abstract base class) |

**State Machine (Label Transitions):**

```
                    ┌──────────────┐
                    │ agent:queued │ ◄─── Initial state (Notifier or manual)
                    └──────┬───────┘
                           │ Sentinel claims + assigns
                           ▼
                ┌─────────────────────┐
                │ agent:in-progress   │ ◄─── Sentinel working
                └─────────┬───────────┘
                    ┌──────┴──────┐
                    │             │
                    ▼             ▼
          ┌────────────┐  ┌─────────────────┐
          │agent:success│  │  agent:error    │
          └────────────┘  └─────────────────┘
                    │             │
                    │     ┌───────┴────────┐
                    │     ▼                ▼
                    │  agent:infra-    agent:stalled-
                    │  failure         budget
                    │
                    ▼
            (PR created, tests passed)
```

**Special States:**
- `agent:reconciling` — Stale task recovery (no heartbeat for 15 min, configurable via `TASK_TIMEOUT_MINUTES`)
- `agent:infra-failure` — Container/build failures during `up` or `start` phases
- `agent:impl-error` — Agent execution failures during `prompt` phase

**Concurrency Control:** GitHub "Assignees" serve as a distributed lock semaphore. A Sentinel must successfully assign itself to an issue before transitioning to `in-progress`, preventing race conditions.

**ADR: Provider-Agnostic Interface (ADR-09)**
All queue interactions are abstracted behind `ITaskQueue` with methods: `fetch_queued()`, `claim_task(id, sentinel_id)`, `update_progress(id, log_line)`, `finish_task(id, artifacts)`. The concrete `GitHubIssueQueue` implements this, but the interface allows swapping to Linear, Notion, or SQL queues without rewriting the Sentinel.

### Pillar 3: The Brain — Sentinel Orchestrator

| Attribute | Detail |
|-----------|--------|
| **Technology** | Python 3.12 (async), PowerShell Core, Docker CLI |
| **Role** | Persistent supervisor managing worker lifecycles |
| **Runtime** | Background daemon (systemd or `uv run`) |

**Lifecycle:**
1. **Polling Discovery** — Every 60 seconds (configurable via `SENTINEL_POLL_INTERVAL`), scans for `agent:queued` issues
2. **Auth Synchronization** — Runs `scripts/gh-auth.ps1` and `scripts/common-auth.ps1` to maintain valid GitHub App installation tokens
3. **Shell-Bridge Protocol** — Manages Worker via three commands with formalized return codes:
   - `devcontainer-opencode.sh up` → Exit 0 = ready, Exit 1-10 = infra error
   - `devcontainer-opencode.sh start` → Launches opencode-server
   - `devcontainer-opencode.sh prompt "{instruction}"` → Exit 0 = success, Exit 11+ = agent/logic error
4. **Workflow Mapping** — Translates issue type to prompt string (e.g., `PLAN` → `create-app-plan.md`, `IMPLEMENT` → `perform-task.md`)
5. **Telemetry** — Captures stdout/stderr, posts heartbeat comments every 5 minutes for long-running tasks

**ADR: Polling-First Resiliency (ADR-08)**
Polling is the primary discovery mechanism; webhooks are treated as an optimization. Upon restart, the Sentinel performs state reconciliation by looking at persistent GitHub labels, making the system self-healing against server downtime.

**ADR: Shell-Bridge Execution (ADR-07)**
The Sentinel interacts with the agentic environment exclusively via `devcontainer-opencode.sh`. This ensures environment parity with human developers and avoids "Configuration Drift" from re-implementing Docker logic in Python.

**Unique Instance Identification:**
Each Sentinel generates or accepts a `SENTINEL_ID` (default: `sentinel-{uuid8}`) for attributing actions in logs and GitHub UI.

### Pillar 4: The Hands — Opencode Worker

| Attribute | Detail |
|-----------|--------|
| **Technology** | opencode CLI, LLM Core (GLM-5 / Claude 3.5 Sonnet) |
| **Environment** | Isolated Docker DevContainer |
| **Constraints** | 2 CPUs, 4GB RAM per container |

**Worker Capabilities:**
- **Contextual Awareness** — Accesses project structure and runs `scripts/update-remote-indices.ps1` for vector-indexed codebase views
- **Instructional Logic** — Reads markdown workflow modules from `/local_ai_instruction_modules/`
- **Verification** — Runs local test suites before submitting PRs to ensure zero-regression

**Security Boundaries:**
- **Network Isolation** — Workers run in a dedicated Docker bridge network; cannot access host subnet
- **Ephemeral Credentials** — Tokens injected as in-memory env vars, destroyed on container exit
- **Credential Scrubbing** — All public log output passes through a regex scrubber

## 3. Component Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                         GitHub (State Layer)                         │
│  ┌──────────┐  ┌───────────┐  ┌────────────┐  ┌──────────────────┐  │
│  │  Issues   │  │  Labels   │  │ Milestones  │  │  Assignees      │  │
│  │ (Tasks)   │  │ (States)  │  │ (Phases)   │  │  (Locks)        │  │
│  └─────┬────┘  └─────┬─────┘  └─────┬──────┘  └────────┬─────────┘  │
│        │              │              │                   │            │
└────────┼──────────────┼──────────────┼───────────────────┼────────────┘
         │              │              │                   │
    ┌────┴──────────────┴──────────────┴───────────────────┴────┐
    │                  GitHub REST/GraphQL API                    │
    └────┬──────────────────────────────────────┬────────────────┘
         │                                      │
    ┌────┴─────────────┐              ┌─────────┴──────────┐
    │   Sentinel       │              │    Notifier         │
    │   (Polling)      │              │    (Webhooks)       │
    │                  │              │                     │
    │  • fetch_queued  │              │  • HMAC verify      │
    │  • claim_task    │              │  • Event triage     │
    │  • process_task  │              │  • add_to_queue     │
    │  • update_status │              │  • Manifest gen     │
    └────────┬─────────┘              └─────────────────────┘
             │
    ┌────────┴─────────┐
    │  Shell Bridge     │
    │  (devcontainer-   │
    │   opencode.sh)    │
    │                   │
    │  • up             │
    │  • start          │
    │  • prompt         │
    └────────┬─────────┘
             │
    ┌────────┴─────────┐
    │  Worker           │
    │  (DevContainer)   │
    │                   │
    │  • Code gen       │
    │  • Test execution │
    │  • PR creation    │
    └──────────────────┘
```

## 4. Data Flow — Happy Path

1. **Stimulus** — User opens a GitHub Issue using the `application-plan.md` template
2. **Notification** — GitHub Webhook hits the Notifier (FastAPI) at `/webhooks/github`
3. **Triage** — Notifier verifies HMAC signature, confirms title pattern, applies `agent:queued` label
4. **Claim** — Sentinel poller detects the label, assigns issue to itself, transitions to `agent:in-progress`
5. **Sync** — Sentinel runs `git clone`/`git pull` on the target repo
6. **Environment** — Sentinel executes `devcontainer-opencode.sh up`
7. **Dispatch** — Sentinel sends `devcontainer-opencode.sh prompt "Execute workflow {module} for context: {issue_url}"`
8. **Execution** — Worker (opencode) reads the issue, generates code, runs tests, creates PR
9. **Finalize** — Worker posts completion comment; Sentinel detects exit code 0, labels `agent:success`

## 5. Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Shell-Bridge over Docker SDK (ADR-07) | Environment parity, avoids re-implementing complex Docker logic |
| Polling-first (ADR-08) | Self-healing on restart; no lost events from server downtime |
| Provider-agnostic interface (ADR-09) | Prevents vendor lock-in; allows queue provider swapping |
| "Markdown as a Database" | Transparent state, world-class audit trail, human-supervisable |
| Logic-as-Markdown | AI behavior updated via PRs to markdown files, no Python redeploy |
| Sequential task processing (Phase 1) | Prevents resource exhaustion; parallel execution in future phases |

## 6. Security Model

| Layer | Mechanism |
|-------|-----------|
| Webhook Validation | HMAC SHA256 signature verification on all incoming payloads |
| Network Isolation | Workers in dedicated Docker bridge network, no host access |
| Credential Scoping | GitHub App Installation Tokens with minimal required scopes |
| Ephemeral Credentials | Tokens as in-memory env vars, destroyed on container exit |
| Credential Scrubbing | Regex-based sanitizer strips tokens/IPs from public logs |
| Resource Constraints | Worker containers capped at 2 CPUs, 4GB RAM |
| Container Reset | `docker-compose down -v && up --build` between major tasks |

## 7. Logging Architecture

| Log Type | Storage | Audience |
|----------|---------|----------|
| Raw Worker Output | Encrypted local `worker_run_ID_TIMESTAMP.jsonl` | System administrators (forensic) |
| Sanitized Telemetry | GitHub Issue heartbeat comments | Users / stakeholders (public) |
| Sentinel/Notifier Logs | Structured Python logging → console + rotating file | Developers (debug) |

All log entries are stamped with `SENTINEL_ID` for multi-node traceability.
