# Workflow Execution Plan: project-setup

**Repository:** `intel-agency/workflow-orchestration-queue-golf71`
**Project:** OS-APOW (workflow-orchestration-queue) — Autonomous AI Orchestration System
**Branch:** `dynamic-workflow-project-setup`
**Created:** 2026-04-20
**Status:** Auto-approved (no human-in-the-loop)

---

## 1. Overview

| Field | Value |
|---|---|
| **Workflow Name** | `project-setup` |
| **Workflow File** | `ai_instruction_modules/ai-workflow-assignments/dynamic-workflows/project-setup.md` |
| **Project Name** | OS-APOW (workflow-orchestration-queue) |
| **Total Main Assignments** | 6 |
| **Total Event Assignments** | 14 (1 pre-script + 2×6 post-assignment + 1 post-script) |
| **Total Assignments** | 21 (6 main + 15 event-related) |

### Summary

The `project-setup` dynamic workflow initializes the `workflow-orchestration-queue-golf71` repository for the OS-APOW project — a headless agentic orchestration platform that transforms GitHub Issues into autonomous Execution Orders fulfilled by AI agents in reproducible DevContainers.

The workflow proceeds through: repository initialization, application planning, project structure scaffolding, AGENTS.md creation for AI agents, debriefing/documentation, and finally PR approval/merge. Each main assignment is followed by validation and progress reporting events.

### Key Directives

- **Action SHA Pinning:** All GitHub Actions workflows created or modified during execution MUST pin actions to specific commit SHAs (no version tags).

---

## 2. Project Context Summary

### Application Overview

OS-APOW (Opencode-Server Agent Workflow Orchestration Queue) is a paradigm shift from interactive AI coding to **headless agentic orchestration**. It replaces the human-in-the-loop dependency with a persistent, event-driven infrastructure that autonomously picks up GitHub Issues and fulfills them via specialized AI agents.

### Technology Stack

| Category | Technology |
|---|---|
| **Language** | Python 3.12+ |
| **Web Framework** | FastAPI + Uvicorn (ASGI) |
| **Data Validation** | Pydantic |
| **HTTP Client** | HTTPX (async) |
| **Package Manager** | uv (Rust-based) |
| **Containerization** | Docker / DevContainers |
| **Shell Scripts** | PowerShell Core (pwsh), Bash |
| **Agent Runtime** | opencode CLI (v1.2.24) |
| **AI Models** | ZhipuAI GLM (zai-coding-plan/glm-5) |
| **CI/CD** | GitHub Actions |
| **State Management** | GitHub Issues + Labels ("Markdown as a Database") |

### Architecture Pillars

1. **The Ear (Notifier)** — FastAPI webhook receiver with HMAC SHA256 validation, event triage, WorkItem manifest generation
2. **The State (Queue)** — Distributed state via GitHub Issues and labels (agent:queued → agent:in-progress → agent:success/error)
3. **The Brain (Sentinel)** — Async Python polling service, task claiming, shell-bridge dispatch, lifecycle management
4. **The Hands (Worker)** — Isolated DevContainer executing LLM-driven agents via shell bridge

### Key Constraints

- **No global.json** — This is a Python/Shell ecosystem, not .NET
- **Python-first** — pyproject.toml + uv.lock for all dependency management
- **Script-First Integration** — Sentinel uses `./scripts/devcontainer-opencode.sh` exclusively (no Python Docker SDK)
- **Polling-First Resiliency** — Webhooks are an optimization; polling is the backbone
- **Provider-Agnostic Interface** — ITaskQueue abstract base class with Strategy Pattern
- **Security** — HMAC signature validation, credential scrubbing, network isolation, ephemeral tokens
- **No .NET tooling** — No dotnet build, dotnet test, dotnet format commands apply

### Plan Documents

| File | Description |
|---|---|
| `OS-APOW Development Plan v4.md` | Multi-phase roadmap: Phase 0 (Seeding) → Phase 1 (Sentinel MVP) → Phase 2 (Ear/Webhook) → Phase 3 (Deep Orchestration) |
| `OS-APOW Architecture Guide v3.md` | System-level architecture, ADRs (Shell-Bridge, Polling-First, Provider-Agnostic), security model |
| `OS-APOW Implementation Specification v1.md` | Detailed requirements, test cases (TC-01 through TC-06), project structure, deliverables |
| `orchestrator_sentinel.py` | Reference implementation of the Sentinel Orchestrator (Python async service) |
| `notifier_service.py` | Reference implementation of the FastAPI Webhook Notifier |
| `interactive-report.html` | React-based interactive architecture report |

### Risks

| Risk | Impact | Mitigation |
|---|---|---|
| GitHub API Rate Limiting | High | Use GitHub App Installation tokens (5,000 req/hr); implement caching |
| LLM Looping / Hallucination | High | Max steps timeout; cost guardrails; retry counter (max 3 → stalled) |
| Concurrency Collisions | Medium | GitHub Assignees as distributed lock semaphore |
| Container Drift | Medium | Periodic docker-compose down/up between major tasks |
| Security Injection | Medium | Strict HMAC validation; worker container denied access to host .env |

---

## 3. Assignment Execution Plan

### Event: pre-script-begin

#### `create-workflow-plan` (THIS ASSIGNMENT)

| Field | Content |
|---|---|
| **Assignment** | `create-workflow-plan`: Create Workflow Execution Plan |
| **Goal** | Read all plan docs and assignment definitions, produce a structured workflow execution plan, commit to `plan_docs/workflow-plan.md` |
| **Key Acceptance Criteria** | Dynamic workflow fully read; all assignments traced; all plan_docs read; structured plan produced; plan approved; committed and pushed |
| **Project-Specific Notes** | This is a Python/Shell project — no .NET verification commands apply. The plan must reflect uv-based dependency management and FastAPI/Pydantic patterns |
| **Prerequisites** | `plan_docs/` directory exists with plan documents; access to remote `nam20485/agent-instructions` repository |
| **Dependencies** | None (first assignment) |
| **Risks / Challenges** | Large number of plan_docs files (6) requires thorough reading; remote assignment resolution may fail if GitHub is unreachable |
| **Events** | None (pre-script event itself) |

---

### Assignment 1 of 6: `init-existing-repository`

| Field | Content |
|---|---|
| **Assignment** | `init-existing-repository`: Initialize Existing Repository |
| **Goal** | Set up the repository with branch protection, GitHub Project, labels, renamed files, and a setup PR |
| **Key Acceptance Criteria** | (0) New branch `dynamic-workflow-project-setup` created; (1) Branch protection ruleset imported from `.github/protected-branches_ruleset.json`; (2) GitHub Project created with Board template (Not Started, In Progress, In Review, Done); (3) Project linked to repo; (4) Labels imported from `.github/.labels.json`; (5) Workspace and devcontainer files renamed to match repo name; (6) PR created from branch to `main` |
| **Project-Specific Notes** | Repository already exists (template clone). Must rename `ai-new-app-template.code-workspace` → `workflow-orchestration-queue-golf71.code-workspace` and update devcontainer name. Branch protection requires `GH_ORCHESTRATION_AGENT_TOKEN` with `administration: write` scope. Uses `scripts/import-labels.ps1` for label import |
| **Prerequisites** | `gh` CLI authenticated with scopes: `repo`, `project`, `read:project`, `read:user`, `user:email`, `administration: write` |
| **Dependencies** | None (first main assignment) |
| **Risks / Challenges** | Branch protection import may fail if PAT lacks `administration: write` scope; GitHub Project creation requires `project` scope; `gh pr create` fails if no commits pushed |
| **Events** | **post-assignment-complete:** `validate-assignment-completion` → `report-progress` |

**Output:** `#initiate-new-repository.init-existing-repository` — PR number for later merge

---

### Assignment 2 of 6: `create-app-plan`

| Field | Content |
|---|---|
| **Assignment** | `create-app-plan`: Create Application Plan |
| **Goal** | Analyze plan_docs and create a comprehensive application plan issue using the application-plan issue template |
| **Key Acceptance Criteria** | (1) Application template thoroughly analyzed; (2) Project structure documented; (3) Plan follows Appendix A template; (4) Detailed phase breakdown; (5) All phases list steps; (6) Components/dependencies planned; (7) Tech stack followed; (8) Mandatory requirements addressed (testing, docs, containerization); (9) Acceptance criteria addressed; (10) Risks/mitigations identified; (11) Code quality standards; (12) Plan ready for development; (13) Plan documented as GitHub Issue; (14) Milestones created; (15) Issue added to GitHub Project; (16) Issue assigned to milestone; (17) Labels applied |
| **Project-Specific Notes** | This is PLANNING ONLY — no code. The plan should reflect the 4-phase roadmap from Development Plan v4: Phase 0 (Seeding), Phase 1 (Sentinel MVP), Phase 2 (Ear/Webhook), Phase 3 (Deep Orchestration). Must create `plan_docs/tech-stack.md` and `plan_docs/architecture.md`. Must use `.github/ISSUE_TEMPLATE/application-plan.md` template. Reference implementations in `orchestrator_sentinel.py` and `notifier_service.py` should inform the plan |
| **Prerequisites** | Repository initialized (Assignment 1 complete); `plan_docs/` directory with app spec |
| **Dependencies** | Output from `init-existing-repository` (GitHub Project exists, labels available, milestones can be created) |
| **Risks / Challenges** | Large volume of planning documents to synthesize; issue template must be followed exactly; 17 acceptance criteria is substantial |
| **Events** | **pre-assignment-begin:** `gather-context` (before starting) · **post-assignment-complete:** `validate-assignment-completion` → `report-progress` · **on-assignment-failure:** `recover-from-error` |

**Output:** `#initiate-new-repository.create-app-plan` — Application plan issue number/URL (needed for post-script-complete label application)

---

### Assignment 3 of 6: `create-project-structure`

| Field | Content |
|---|---|
| **Assignment** | `create-project-structure`: Create Project Structure |
| **Goal** | Create the actual project scaffolding: solution structure, project files, Docker configs, CI/CD foundation, documentation structure |
| **Key Acceptance Criteria** | (1) Solution/project structure created per tech stack; (2) All project files/directories established; (3) Config files created (version pinning, Docker); (4) Basic CI/CD pipeline; (5) Documentation structure (README, docs/); (6) Dev environment configured/validated; (7) Initial commit with complete scaffolding; (8) Stakeholder approval; (9) Repository summary created (`.ai-repository-summary.md`); (10) All GH Actions pinned to SHA |
| **Project-Specific Notes** | This is a **Python project using uv** — use `pyproject.toml` + `uv.lock`, NOT .sln/.csproj. Target structure per Implementation Spec: `src/` (notifier_service.py, orchestrator_sentinel.py, models/, interfaces/), `scripts/` (shell bridge), `local_ai_instruction_modules/`, `docs/`, `tests/`. Dockerfile must use `uv pip install` with source COPY before install command. Healthchecks must use Python stdlib (no curl). Docker resource constraints: 2 CPU, 4GB RAM |
| **Prerequisites** | Application plan exists (Assignment 2 complete) |
| **Dependencies** | Application plan issue (Assignment 2 output) for tech stack and structure guidance |
| **Risks / Challenges** | Python project structure differs significantly from .NET defaults in assignment; must adapt all build/test/lint commands to Python equivalents (pytest, ruff/black, mypy). Dockerfile ordering is critical (COPY src before pip install) |
| **Events** | **post-assignment-complete:** `validate-assignment-completion` → `report-progress` |

**Output:** `#initiate-new-repository.create-project-structure` — Complete project scaffolding committed to branch

---

### Assignment 4 of 6: `create-agents-md-file`

| Field | Content |
|---|---|
| **Assignment** | `create-agents-md-file`: Create AGENTS.md File |
| **Goal** | Create a comprehensive `AGENTS.md` at repository root providing AI coding agents with context and instructions for working on the project |
| **Key Acceptance Criteria** | (1) AGENTS.md exists at repo root; (2) Project overview section; (3) Setup/build/test commands verified to work; (4) Code style/conventions section; (5) Project structure/directory layout; (6) Testing instructions; (7) PR/commit guidelines; (8) Standard Markdown; (9) Commands validated by running; (10) Committed and pushed; (11) Stakeholder approval |
| **Project-Specific Notes** | Must include Python-specific commands: `uv sync`, `uv run pytest`, `uv run ruff check`, `uv run mypy`. Must document the Sentinel/Notifier/Worker architecture. Must cross-reference with existing README.md and `.ai-repository-summary.md`. Must note that this is a uv-managed project (not pip/poetry). The project has PowerShell scripts and shell scripts that agents should know about |
| **Prerequisites** | Repository initialized (Assignment 1); application plan exists (Assignment 2); project structure created (Assignment 3) |
| **Dependencies** | Assignment 3 output (project structure must exist to document it and verify commands) |
| **Risks / Challenges** | Build/test commands must be verified — if Assignment 3 scaffolding has issues, commands may fail. AGENTS.md must complement, not duplicate, README.md |
| **Events** | **post-assignment-complete:** `validate-assignment-completion` → `report-progress` |

**Output:** `#initiate-new-repository.create-agents-md-file` — AGENTS.md committed to branch

---

### Assignment 5 of 6: `debrief-and-document`

| Field | Content |
|---|---|
| **Assignment** | `debrief-and-document`: Debrief and Document Learnings |
| **Goal** | Capture learnings, deviations, challenges, and recommendations from the entire project-setup workflow in a structured debriefing report |
| **Key Acceptance Criteria** | (1) Detailed report following 12-section template; (2) Documented in .md format; (3) All sections complete; (4) All deviations documented; (5) Reviewed and approved; (6) Committed and pushed; (7) Execution trace saved |
| **Project-Specific Notes** | Must include execution trace in `debrief-and-document/trace.md`. Must flag plan-impacting findings as ACTION ITEMS. Should review whether Phase 1 (Sentinel MVP) plan still makes sense given what was learned during scaffolding. Should recommend filing issues for any discovered gaps |
| **Prerequisites** | All prior assignments completed |
| **Dependencies** | All prior assignment outputs (to document what happened) |
| **Risks / Challenges** | 12-section template is comprehensive and time-consuming. Must capture ALL deviations from assignments. Execution trace must be thorough |
| **Events** | **post-assignment-complete:** `validate-assignment-completion` → `report-progress` |

**Output:** `#initiate-new-repository.debrief-and-document` — Debriefing report committed

---

### Assignment 6 of 6: `pr-approval-and-merge`

| Field | Content |
|---|---|
| **Assignment** | `pr-approval-and-merge`: PR Approval and Merge |
| **Goal** | Complete the full PR approval and merge process for the setup PR created in Assignment 1 |
| **Key Acceptance Criteria** | **CI:** All checks pass; CI remediation loop (max 3 attempts). **Code Review:** Delegated to `code-reviewer` subagent (NOT self-review). **Comment Resolution:** `pr-review-comments` executed; all threads resolved via GraphQL. **Approval:** Stakeholder approval obtained. **Merge:** PR merged to main. **Post-Merge:** Source branch deleted; related issues closed |
| **Project-Specific Notes** | `$pr_num` comes from Assignment 1 output. This is an automated setup PR — self-approval by orchestrator is acceptable per workflow spec, BUT the CI remediation loop (Phase 0.5) MUST still be executed. After merge, delete `dynamic-workflow-project-setup` branch and close setup issues |
| **Prerequisites** | PR created (Assignment 1); all commits pushed (Assignments 1–5) |
| **Dependencies** | PR number from `init-existing-repository` (Assignment 1). All work from Assignments 2–5 must be committed and pushed to the PR branch |
| **Risks / Challenges** | CI may fail if project scaffolding has issues; must attempt up to 3 fix cycles. Code review delegation requires separate agent. Must follow `ai-pr-comment-protocol.md` exactly. GraphQL thread resolution is mandatory |
| **Events** | **post-assignment-complete:** `validate-assignment-completion` → `report-progress` |

**Output:** `#initiate-new-repository.pr-approval-and-merge` — Merge result (`merged`/`pending`/`failed`)

---

### Event: post-script-complete

After all assignments and post-assignment events complete:

- Locate the application plan issue from `create-app-plan` (Assignment 2)
- Apply label `orchestration:plan-approved` to that issue
- Record as `#events.post-script-complete.plan-approved`
- This triggers the next orchestration pipeline phase

---

## 4. Sequencing Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PRE-SCRIPT-BEGIN EVENT                           │
│  ┌──────────────────────┐                                           │
│  │ create-workflow-plan │  ← Read all plan_docs, produce this plan  │
│  └──────────┬───────────┘                                           │
└─────────────┼───────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    MAIN ASSIGNMENTS (×6)                             │
│                                                                     │
│  ┌─────────────────────────┐                                        │
│  │ 1. init-existing-repo   │──▶ [validate] ──▶ [report-progress]    │
│  └──────────┬──────────────┘                                        │
│             │ (PR number)                                           │
│             ▼                                                       │
│  ┌─────────────────────────┐                                        │
│  │ 2. create-app-plan      │──▶ [validate] ──▶ [report-progress]    │
│  └──────────┬──────────────┘     ▲ [gather-context pre-event]       │
│             │ (plan issue #)                                        │
│             ▼                                                       │
│  ┌─────────────────────────┐                                        │
│  │ 3. create-project-str.  │──▶ [validate] ──▶ [report-progress]    │
│  └──────────┬──────────────┘                                        │
│             │ (project files)                                       │
│             ▼                                                       │
│  ┌─────────────────────────┐                                        │
│  │ 4. create-agents-md     │──▶ [validate] ──▶ [report-progress]    │
│  └──────────┬──────────────┘                                        │
│             │ (AGENTS.md)                                           │
│             ▼                                                       │
│  ┌─────────────────────────┐                                        │
│  │ 5. debrief-and-document │──▶ [validate] ──▶ [report-progress]    │
│  └──────────┬──────────────┘                                        │
│             │ (debrief report)                                      │
│             ▼                                                       │
│  ┌─────────────────────────┐                                        │
│  │ 6. pr-approval-and-merge│──▶ [validate] ──▶ [report-progress]    │
│  └──────────┬──────────────┘     uses PR# from step 1               │
│             │ (merged to main)                                      │
└─────────────┼───────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    POST-SCRIPT-COMPLETE EVENT                        │
│  Apply `orchestration:plan-approved` label to plan issue from #2    │
└─────────────────────────────────────────────────────────────────────┘
```

**Key data flows between assignments:**

```
init-existing-repository
  └──▶ PR number (→ pr-approval-and-merge)
  └──▶ Branch `dynamic-workflow-project-setup` (all work commits here)
  └──▶ GitHub Project (→ create-app-plan uses for issue tracking)
  └──▶ Labels imported (→ create-app-plan applies to issue)

create-app-plan
  └──▶ Plan issue number (→ post-script-complete applies label)
  └──▶ Milestones created (→ subsequent phases)
  └──▶ plan_docs/tech-stack.md + architecture.md (→ create-project-structure)

create-project-structure
  └──▶ Project scaffolding (→ create-agents-md-file documents it)
  └──▶ .ai-repository-summary.md (→ AGENTS.md cross-references)

create-agents-md-file
  └──▶ AGENTS.md (→ validates commands against scaffolding)
```

---

## 5. Open Questions

| # | Question | Impact | Recommendation |
|---|---|---|---|
| 1 | **Primary app spec file name?** The `create-app-plan` assignment expects `ai-new-app-template.md` but the plan_docs directory contains `OS-APOW Implementation Specification v1.md` as the closest equivalent. Should we treat the Implementation Specification as the primary app spec? | Affects `create-app-plan` execution — determines which file is the "source of truth" for requirements | Treat `OS-APOW Implementation Specification v1.md` as the primary app spec; all other files are supporting docs |
| 2 | **GitHub Project permissions?** Does the `GITHUB_TOKEN` have the `project` and `read:project` scopes needed for GitHub Project creation? | Could block `init-existing-repository` at step 3 | Run `scripts/test-github-permissions.ps1` before starting; escalate if project scopes missing |
| 3 | **Branch protection PAT scope?** Importing branch protection rulesets requires `GH_ORCHESTRATION_AGENT_TOKEN` with `administration: write`. Is this secret available? | Could block `init-existing-repository` at step 2 | Check for `GH_ORCHESTRATION_AGENT_TOKEN` env var; fall back to `GITHUB_TOKEN` with documented limitation |
| 4 | **Existing .NET tooling removal?** The template repo has .NET SDK and Avalonia templates installed in the Dockerfile. The OS-APOW project is Python-only. Should we remove .NET references from the Dockerfile and devcontainer? | Affects `create-project-structure` — Dockerfile and devcontainer configuration | Keep existing Dockerfile/devcontainer as-is for Phase 0; plan .NET cleanup as a separate issue for Phase 1 |
| 5 | **Test framework for OS-APOW?** The Implementation Spec mentions test cases (TC-01 through TC-06) but doesn't specify a test framework. Should we use `pytest` + `pytest-asyncio`? | Affects `create-project-structure` — test infrastructure setup | Default to `pytest` + `pytest-asyncio` + `httpx` for async test support, consistent with the FastAPI/HTTPX stack |
| 6 | **`orchestration:plan-approved` label exists?** The post-script-complete event applies this label. Does it exist in `.github/.labels.json` or must it be created? | Could block post-script-complete event | Verify in `.github/.labels.json`; create the label if missing during label import in Assignment 1 |

---

## Appendix: Full Assignment and Event Inventory

| # | Type | Short ID | Fires When |
|---|---|---|---|
| 0 | Event (pre-script) | `create-workflow-plan` | Before main assignments begin |
| 1 | Main | `init-existing-repository` | — |
| 1a | Event (post-assignment) | `validate-assignment-completion` | After #1 completes |
| 1b | Event (post-assignment) | `report-progress` | After #1a completes |
| 2 | Main | `create-app-plan` | — |
| 2-pre | Event (pre-assignment) | `gather-context` | Before #2 begins |
| 2a | Event (post-assignment) | `validate-assignment-completion` | After #2 completes |
| 2b | Event (post-assignment) | `report-progress` | After #2a completes |
| 3 | Main | `create-project-structure` | — |
| 3a | Event (post-assignment) | `validate-assignment-completion` | After #3 completes |
| 3b | Event (post-assignment) | `report-progress` | After #3a completes |
| 4 | Main | `create-agents-md-file` | — |
| 4a | Event (post-assignment) | `validate-assignment-completion` | After #4 completes |
| 4b | Event (post-assignment) | `report-progress` | After #4a completes |
| 5 | Main | `debrief-and-document` | — |
| 5a | Event (post-assignment) | `validate-assignment-completion` | After #5 completes |
| 5b | Event (post-assignment) | `report-progress` | After #5a completes |
| 6 | Main | `pr-approval-and-merge` | — |
| 6a | Event (post-assignment) | `validate-assignment-completion` | After #6 completes |
| 6b | Event (post-assignment) | `report-progress` | After #6a completes |
| 7 | Event (post-script) | Apply `orchestration:plan-approved` label | After all above complete |

**Total execution steps: 21** (6 main + 1 pre-script + 12 post-assignment validations/reports + 1 post-script + 1 pre-assignment gather-context for create-app-plan)
