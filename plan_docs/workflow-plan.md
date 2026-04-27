# Workflow Execution Plan: `project-setup`

**Workflow File:** `ai_instruction_modules/ai-workflow-assignments/dynamic-workflows/project-setup.md`
**Project:** OS-APOW (workflow-orchestration-queue)
**Repository:** `intel-agency/workflow-orchestration-queue-golf71`
**Plan Created:** 2026-04-27
**Status:** Approved

---

## 1. Overview

### Workflow Name

`project-setup` — Dynamic workflow for initiating a new repository and establishing the foundational project infrastructure.

### Project Description

**workflow-orchestration-queue (OS-APOW)** is a headless agentic orchestration platform that transforms GitHub Issues into autonomous Execution Orders fulfilled by AI agents in reproducible DevContainer environments. It eliminates the human-in-the-loop dependency of traditional AI coding tools by providing a persistent Sentinel orchestrator, a FastAPI webhook Notifier, and a shell-bridge execution model.

### Total Assignments

- **6 main assignments** (executed sequentially)
- **1 pre-script event** (`create-workflow-plan`)
- **2 post-assignment events** (`validate-assignment-completion`, `report-progress`) — run after each main assignment
- **1 post-script event** (apply `orchestration:plan-approved` label)

### High-Level Summary

This workflow transforms the bare template repository into a fully initialized Python project with:

1. GitHub project board, labels, branch protection, and PR set up
2. A comprehensive application plan documented as a GitHub Issue with milestones
3. Complete Python project scaffolding (pyproject.toml, src/, tests/, Docker, CI/CD)
4. An `AGENTS.md` file for AI agent context
5. A debrief report capturing learnings
6. All changes merged to `main` via a reviewed PR

---

## 2. Project Context Summary

### Key Facts from plan_docs

| Attribute | Value |
|---|---|
| **Project Name** | workflow-orchestration-queue (OS-APOW) |
| **Primary Language** | Python 3.12+ |
| **Framework** | FastAPI + Uvicorn |
| **Data Validation** | Pydantic |
| **HTTP Client** | HTTPX (async) |
| **Package Manager** | uv (Rust-based) |
| **Lockfile** | uv.lock |
| **Containerization** | Docker / DevContainers |
| **Shell Scripts** | PowerShell Core (pwsh) / Bash |
| **AI Runtime** | opencode CLI (GLM-5 / Claude 3.5 Sonnet) |
| **State Model** | GitHub Issues + Labels ("Markdown as a Database") |
| **Repo URL** | `https://github.com/intel-agency/workflow-orchestration-queue-golf71` |
| **Branch Strategy** | `main` (stable), `develop` (integration) |

### System Architecture (Four Pillars)

1. **The Ear (Notifier):** FastAPI webhook receiver — HMAC SHA256 validation, event triage, WorkItem manifest generation
2. **The State (Queue):** GitHub Issues with label-based state machine (`agent:queued` → `agent:in-progress` → `agent:success` / `agent:error`)
3. **The Brain (Sentinel):** Async Python polling service — claims tasks, manages worker lifecycle via shell bridge
4. **The Hands (Worker):** Isolated DevContainer executing LLM-driven task workflows

### Planned Project Structure

```
workflow-orchestration-queue/
├── pyproject.toml               # Core definition for uv dependencies and metadata
├── uv.lock                      # Deterministic lockfile
├── src/
│   ├── notifier_service.py      # FastAPI webhook ingestion and event routing
│   ├── orchestrator_sentinel.py # Background polling, locking, and dispatch
│   ├── models/
│   │   ├── work_item.py         # WorkItem, Status, and Type definitions
│   │   └── github_events.py     # GitHub webhook payload schemas
│   └── interfaces/
│       └── i_task_queue.py      # Abstract queue operations (add, claim, update)
├── scripts/
│   ├── devcontainer-opencode.sh # Core orchestrator shell bridge
│   ├── gh-auth.ps1              # GitHub App auth synchronization
│   └── update-remote-indices.ps1
├── local_ai_instruction_modules/
│   ├── create-app-plan.md
│   ├── perform-task.md
│   └── analyze-bug.md
└── docs/
```

### Reference Implementation Files (in plan_docs)

- `orchestrator_sentinel.py` — Phase 1 skeleton with `Sentinel`, `GitHubQueue`, `WorkItem` models
- `notifier_service.py` — Phase 2 skeleton with FastAPI app, HMAC validation, `ITaskQueue` interface
- `interactive-report.html` — React-based architecture visualization dashboard

### Critical Adaptation Notes

> **This is a Python project, NOT a .NET/C# project.** All assignments that reference .NET concepts (`.sln`, `.csproj`, `dotnet build`, `dotnet test`, `global.json`, `dotnet format`) must be adapted to Python equivalents:

| .NET Concept | Python Equivalent |
|---|---|
| `.sln` / `.csproj` | `pyproject.toml` |
| `dotnet build` | `uv run python -m compileall src/` or `uv run pytest --collect-only` |
| `dotnet test` | `uv run pytest` |
| `dotnet format` | `uv run ruff check .` / `uv run ruff format --check .` |
| `global.json` | `.python-version` + `pyproject.toml` |
| `NuGet` | PyPI via `uv` |
| `namespace` | Python package (`__init__.py`) |

### Repository Infrastructure Already in Place

The template repository already provides:

- `.github/.devcontainer/Dockerfile` — DevContainer base image
- `.github/.devcontainer/devcontainer.json` — Build-time devcontainer config
- `.devcontainer/devcontainer.json` — Consumer devcontainer (pulls prebuilt GHCR image)
- `.github/workflows/orchestrator-agent.yml` — Primary workflow
- `.github/workflows/publish-docker.yml` — Docker image publishing
- `.github/workflows/prebuild-devcontainer.yml` — Devcontainer prebuild
- `.github/.labels.json` — Label definitions
- `.github/protected-branches_ruleset.json` — Branch protection ruleset
- `scripts/` — Auth, label import, permissions test, PR management scripts
- `.opencode/` — Agent definitions and commands
- `test/` — Shell-based tests for devcontainer and prompt assembly

### Special Directives

- **Action SHA Pinning:** Any GitHub Actions workflows created or modified during this workflow MUST pin all actions to specific commit SHAs (not version tags like `@v3`).

---

## 3. Assignment Execution Plan

### Assignment 1: `init-existing-repository`

#### Title: Initiate Existing Repository

#### Goal

Configure the existing template repository with GitHub project board, labels, branch protection, renamed workspace files, and an open PR — establishing the administrative foundation for all subsequent work.

#### Key Acceptance Criteria

- New branch `dynamic-workflow-project-setup` created (all work commits here)
- Branch protection ruleset imported from `.github/protected-branches_ruleset.json`
- GitHub Project (Board) created and linked to the repository
- Project columns created: Not Started, In Progress, In Review, Done
- Labels imported from `.github/.labels.json` via `scripts/import-labels.ps1`
- `ai-new-app-template.code-workspace` renamed to `workflow-orchestration-queue.code-workspace`
- `.devcontainer/devcontainer.json` `name` property renamed to `workflow-orchestration-queue-devcontainer`
- PR created from `dynamic-workflow-project-setup` to `main`

#### Project-Specific Notes

- The repository already has template infrastructure (Dockerfile, devcontainer, workflows, scripts). This assignment configures the GitHub-side project management layer, not the code itself.
- The `.github/.labels.json` file contains orchestration labels (e.g., `agent:queued`, `agent:in-progress`) critical to the OS-APOW state machine.
- Branch protection ruleset requires `GH_ORCHESTRATION_AGENT_TOKEN` (PAT with `administration: write` scope) — NOT `GITHUB_TOKEN`.
- The `.devcontainer/devcontainer.json` currently references the prebuilt GHCR image. The `name` property update is cosmetic.

#### Prerequisites

- GitHub authentication with scopes: `repo`, `project`, `read:project`, `read:user`, `user:email`
- `administration: write` scope on the target repository for ruleset import
- `scripts/test-github-permissions.ps1` should pass before starting
- `scripts/gh-auth.ps1` must successfully authenticate

#### Dependencies

- None — this is the first assignment.

#### Risks / Challenges

| Risk | Impact | Mitigation |
|---|---|---|
| PAT token lacks `administration: write` scope | Branch protection ruleset import fails | Pre-verify with `test-github-permissions.ps1`; stop and report if import fails |
| GitHub Project creation fails due to org permissions | No project board for issue tracking | Verify `project` scope; escalate if org-level restrictions block project creation |
| PR creation fails ("No commits between main and branch") | Workflow stalls | Ensure at least one commit (from label import or file rename) is pushed before PR creation |
| Labels JSON has orchestration-specific labels that conflict with existing | Duplicate labels | `import-labels.ps1` should handle idempotently |

#### Events

- **Pre:** None
- **Post:** `validate-assignment-completion`, `report-progress`

---

### Assignment 2: `create-app-plan`

#### Title: Create Application Plan

#### Goal

Analyze the plan_docs and create a comprehensive, phased application plan documented as a GitHub Issue with milestones, covering all implementation phases for the OS-APOW system.

#### Key Acceptance Criteria

- Application template (`plan_docs/` files) thoroughly analyzed and understood
- Plan documented as a GitHub Issue using the `application-plan.md` issue template
- Plan covers all 4 phases: Seeding, Sentinel MVP, Ear (Webhooks), Deep Orchestration
- All components planned: Sentinel, Notifier, Shell Bridge, WorkItem models, ITaskQueue interface
- Technology stack documented: Python 3.12, FastAPI, Pydantic, HTTPX, uv
- Milestones created for each phase and linked to the plan issue
- Issue added to the GitHub Project board
- Labels applied: `planning`, `documentation`
- **NO implementation code written** — planning only

#### Project-Specific Notes

- The `plan_docs/` directory already contains rich planning documents:
  - `OS-APOW Development Plan v4.md` — 4-phase roadmap with user stories and acceptance criteria
  - `OS-APOW Architecture Guide v3.md` — System-level diagrams, ADRs, data flow
  - `OS-APOW Implementation Specification v1.md` — Full spec with tech stack, structure, test cases
  - `orchestrator_sentinel.py` — Reference implementation skeleton (309 lines)
  - `notifier_service.py` — Reference implementation skeleton (147 lines)
  - `interactive-report.html` — React-based architecture dashboard
- The agent should also create `plan_docs/tech-stack.md` and `plan_docs/architecture.md` as supplementary documents.
- The plan phases should map to the Development Plan v4 structure:
  - Phase 0: Seeding & Bootstrapping (already done — template cloned, plan_docs seeded)
  - Phase 1: The Sentinel (MVP) — Polling engine, shell bridge, status feedback
  - Phase 2: The Ear — FastAPI webhook receiver, template triaging
  - Phase 3: Deep Orchestration — Architect sub-agent, PR review loop, workspace indexing

#### Prerequisites

- `init-existing-repository` completed (project board and labels exist)
- GitHub Issue template `application-plan.md` available at `.github/ISSUE_TEMPLATE/`

#### Dependencies

- Output from `init-existing-repository`: project board URL, labels available, PR number

#### Risks / Challenges

| Risk | Impact | Mitigation |
|---|---|---|
| Agent attempts to write implementation code instead of planning | Violates "planning only" constraint | Enforce strict planning-only guardrails; review output before approving |
| Plan issue template not found at `.github/ISSUE_TEMPLATE/application-plan.md` | Issue formatting inconsistent | Check for template existence; use Appendix A from assignment as fallback |
| Agent creates .NET-oriented plan instead of Python | Wrong tech stack guidance | Explicitly state Python 3.12 stack in the assignment context |
| Plan too generic — not specific to OS-APOW architecture | Plan lacks actionable detail | Reference specific plan_docs content; require component-by-component breakdown |

#### Events

- **Pre-assignment-begin:** `gather-context` (internal to this assignment)
- **Post:** `validate-assignment-completion`, `report-progress`

---

### Assignment 3: `create-project-structure`

#### Title: Create Project Structure

#### Goal

Create the actual Python project scaffolding — directories, `pyproject.toml`, Dockerfile, docker-compose, CI/CD workflows, tests, documentation, and the `.ai-repository-summary.md` — based on the application plan from Assignment 2.

#### Key Acceptance Criteria

- `pyproject.toml` created with dependencies: FastAPI, Uvicorn, Pydantic, HTTPX, httpx
- `.python-version` file pinning Python 3.12
- `src/` directory with package structure:
  - `src/models/work_item.py`, `src/models/github_events.py`
  - `src/interfaces/i_task_queue.py`
  - `src/notifier_service.py`, `src/orchestrator_sentinel.py` (skeletons from plan_docs)
- `tests/` directory with initial test files
- `Dockerfile` and `docker-compose.yml` for local development
- `.github/workflows/` CI pipeline (build, lint, test) with SHA-pinned actions
- `README.md`, `docs/` directory, ADR templates
- `.ai-repository-summary.md` at repository root
- Build and lint commands pass
- All GitHub Actions workflows have SHA-pinned actions

#### Project-Specific Notes

- **Use Python (uv) structure**, NOT .NET. The example structure should follow:
  ```
  /
  ├── src/
  │   └── workflow_orchestration_queue/
  │       ├── __init__.py
  │       ├── main.py
  │       ├── models/
  │       ├── interfaces/
  │       ├── notifier_service.py
  │       └── orchestrator_sentinel.py
  ├── tests/
  │   └── test_main.py
  ├── pyproject.toml
  ├── Dockerfile
  └── docker-compose.yml
  ```
- The reference implementations in `plan_docs/orchestrator_sentinel.py` and `plan_docs/notifier_service.py` should be adapted into `src/` (not copied verbatim — they're skeletons).
- Dockerfile should use `uv` for dependency installation with `COPY src/ ./src/` before editable install.
- Healthcheck commands must NOT use `curl` (not in base image) — use Python stdlib:
  ```yaml
  healthcheck:
    test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"]
  ```
- CI workflow must use `uv run pytest`, `uv run ruff check .`, not `dotnet` commands.
- The existing `.github/workflows/` directory already has orchestrator-related workflows — do NOT overwrite them. Add new CI/CD workflows alongside.

#### Prerequisites

- `init-existing-repository` completed (branch, PR exist)
- `create-app-plan` completed (plan issue with tech stack and structure documented)

#### Dependencies

- Output from `create-app-plan`: plan issue URL, milestone references, tech-stack.md, architecture.md
- PR number from `init-existing-repository` (all changes go to same PR)

#### Risks / Challenges

| Risk | Impact | Mitigation |
|---|---|---|
| Agent creates .NET structure (.sln, .csproj) instead of Python | Wrong project structure | Explicitly state Python/uv stack in assignment context; verify structure during validation |
| Dockerfile uses `curl` in healthcheck | Healthcheck fails in container | Enforce Python stdlib healthcheck pattern |
| `uv pip install -e .` fails because source not copied first | Docker build fails | Ensure `COPY src/ ./src/` before install command |
| Overwrites existing `.github/workflows/` files | Breaks orchestrator-agent workflow | Explicitly instruct to create NEW files only, not modify existing |
| SHA-pinned actions become stale over time | Security/deprecation risk | Pin to latest release SHAs at time of creation |

#### Events

- **Post:** `validate-assignment-completion`, `report-progress`

---

### Assignment 4: `create-agents-md-file`

#### Title: Create AGENTS.md File

#### Goal

Create a comprehensive `AGENTS.md` file at the repository root that provides AI coding agents with precise, actionable context about the OS-APOW project — build commands, test instructions, code conventions, and architecture notes.

#### Key Acceptance Criteria

- `AGENTS.md` exists at repository root
- Contains project overview (OS-APOW, headless agentic orchestration, Python 3.12)
- Contains verified build/test/lint commands:
  - Install: `uv sync`
  - Build: `uv run python -m compileall src/`
  - Test: `uv run pytest`
  - Lint: `uv run ruff check .`
  - Format: `uv run ruff format --check .`
- Contains project structure / directory layout
- Contains code style conventions (Python: PEP 8, Pydantic patterns, async/await)
- Contains testing instructions
- Contains PR / commit guidelines
- All commands listed have been validated by running them
- File committed and pushed to working branch

#### Project-Specific Notes

- The `AGENTS.md` complements `README.md` (human-facing) and `.ai-repository-summary.md` (AI summary). It should NOT duplicate entire sections but provide agent-optimized, actionable guidance.
- Cross-reference with existing `AGENTS.md` at repository root (the template one) — it contains template-repo instructions that should be replaced with project-specific content.
- Key commands to document:
  - `uv run uvicorn src.workflow_orchestration_queue.notifier_service:app --reload` (dev mode)
  - `uv run python -m src.workflow_orchestration_queue.orchestrator_sentinel` (sentinel)
  - Shell tests: `bash test/test-devcontainer-build.sh`
- Architecture notes should mention the four-pillar model and the shell-bridge pattern.

#### Prerequisites

- `init-existing-repository` completed
- `create-project-structure` completed (actual project files exist, commands can be validated)

#### Dependencies

- Output from `create-project-structure`: file paths, build configuration, test structure
- The AGENTS.md commands must be verified against the actual project structure

#### Risks / Challenges

| Risk | Impact | Mitigation |
|---|---|---|
| Commands listed in AGENTS.md don't actually work | Agents fail when following instructions | Must validate every command before documenting |
| Agent copies entire README into AGENTS.md | Redundant, unfocused documentation | Instruct to complement, not duplicate |
| Package/module naming doesn't match actual structure | Commands reference wrong paths | Verify actual `src/` layout matches documentation |

#### Events

- **Post:** `validate-assignment-completion`, `report-progress`

---

### Assignment 5: `debrief-and-document`

#### Title: Debrief and Document Learnings

#### Goal

Perform a comprehensive debrief capturing key learnings, deviations, errors, and improvement recommendations from the project-setup workflow execution, documented as a structured report.

#### Key Acceptance Criteria

- Detailed report created following the 12-section template:
  1. Executive Summary
  2. Workflow Overview (table of all assignments with status/duration)
  3. Key Deliverables
  4. Lessons Learned
  5. What Worked Well
  6. What Could Be Improved
  7. Errors Encountered and Resolutions
  8. Complex Steps and Challenges
  9. Suggested Changes (workflow, agent, prompt, script)
  10. Metrics and Statistics
  11. Future Recommendations
  12. Conclusion
- All deviations from assignments documented
- Execution trace saved as `debrief-and-document/trace.md`
- Plan-impacting findings flagged as ACTION ITEMS with recommended follow-up
- Report reviewed and approved by stakeholder
- Committed and pushed to working branch

#### Project-Specific Notes

- The debrief should specifically call out:
  - Any Python-vs-.NET adaptation issues encountered
  - Whether the reference implementations (orchestrator_sentinel.py, notifier_service.py) needed significant changes
  - Whether the existing template infrastructure (workflows, devcontainer) worked as-is or needed modification
  - Any issues with the `uv` package manager during setup
- ACTION ITEMS should be filed as GitHub Issues (mandatory per `report-progress` assignment).

#### Prerequisites

- All prior assignments completed

#### Dependencies

- Complete execution history of assignments 1–4
- All validation reports from `validate-assignment-completion` events

#### Risks / Challenges

| Risk | Impact | Mitigation |
|---|---|---|
| Agent produces vague, generic debrief | Low-value report | Require specific examples, command outputs, and error messages |
| Execution trace missing or incomplete | Loses audit trail | Capture trace incrementally during each assignment |
| Plan-impacting findings not filed as issues | Discoveries lost | Enforce mandatory issue filing per `report-progress` |

#### Events

- **Post:** `validate-assignment-completion`, `report-progress`

---

### Assignment 6: `pr-approval-and-merge`

#### Title: PR Approval and Merge

#### Goal

Complete the full PR lifecycle — CI verification, code review, comment resolution, approval, merge, branch cleanup, and issue closure — for the `dynamic-workflow-project-setup` PR.

#### Key Acceptance Criteria

- All CI/CD status checks pass (CI remediation loop up to 3 attempts if failures)
- Code review delegated to `code-reviewer` subagent (NOT self-review)
- Auto-reviewer comments (Copilot, CodeQL, etc.) waited for
- PR comment protocol (`ai-pr-comment-protocol.md`) executed
- All review threads resolved via GraphQL with evidence
- Stakeholder/Delegating Agent approval obtained
- PR merged to `main`
- Source branch `dynamic-workflow-project-setup` deleted after merge
- Related setup issues closed
- Output `result` set to `"merged"`, `"pending"`, or `"failed"`

#### Project-Specific Notes

- This is an **automated setup PR** — self-approval by the orchestrator is acceptable per the dynamic workflow directive. No human stakeholder approval is required.
- However, the CI remediation loop (Phase 0.5) MUST still be executed: if CI checks fail, attempt up to 3 fix cycles before escalating.
- The PR input `$pr_num` comes from `#initiate-new-repository.init-existing-repository` output.
- CI checks to expect:
  - `validate` workflow: lint, scan, tests, devcontainer build
  - Potentially `publish-docker` workflow
- After merge:
  - Delete `dynamic-workflow-project-setup` branch
  - Close any setup-related issues
  - The `post-script-complete` event will apply `orchestration:plan-approved` label to the plan issue

#### Prerequisites

- All prior assignments (1–5) completed and validated
- All changes committed and pushed to the PR branch

#### Dependencies

- PR number from `init-existing-repository`
- All code changes from assignments 1–5 on the PR branch
- Debrief report from assignment 5

#### Risks / Challenges

| Risk | Impact | Mitigation |
|---|---| ---|
| CI fails on Python project (e.g., ruff/pytest errors) | Blocks merge | Fix within 3 attempts; common issues: import paths, missing `__init__.py`, lint errors |
| Branch protection requires specific reviewers | Blocks automated merge | Ruleset imported in Assignment 1 should allow self-approval for setup PRs |
| Merge conflicts with `main` | Merge fails | Rebase PR branch onto `main` before merge |
| Copilot/CodeQL auto-reviewers post many comments | Slow resolution | Wait for auto-reviewers, then batch-resolve |

#### Events

- **Post:** `validate-assignment-completion`, `report-progress`
- **Post-script-complete:** Apply `orchestration:plan-approved` label to the plan issue

---

## 4. Sequencing Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  PRE-SCRIPT-BEGIN EVENT                                                     │
│  ┌─────────────────────────┐                                                │
│  │  create-workflow-plan   │ ◄── This assignment (produces this document)    │
│  └──────────┬──────────────┘                                                │
└─────────────┼───────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  MAIN ASSIGNMENT SEQUENCE                                                   │
│                                                                             │
│  ┌──────────────────────────┐                                               │
│  │ 1. init-existing-repo    │──► [validate + report]                        │
│  │    (branch, labels, PR)  │                                               │
│  └──────────┬───────────────┘                                               │
│             │ PR# created                                                   │
│             ▼                                                               │
│  ┌──────────────────────────┐                                               │
│  │ 2. create-app-plan       │──► [validate + report]                        │
│  │    (plan issue, miles.)  │                                               │
│  └──────────┬───────────────┘                                               │
│             │ plan issue#                                                   │
│             ▼                                                               │
│  ┌──────────────────────────┐                                               │
│  │ 3. create-project-struct │──► [validate + report]                        │
│  │    (src/, tests/, CI)    │                                               │
│  └──────────┬───────────────┘                                               │
│             │ file structure                                                │
│             ▼                                                               │
│  ┌──────────────────────────┐                                               │
│  │ 4. create-agents-md      │──► [validate + report]                        │
│  │    (AGENTS.md at root)   │                                               │
│  └──────────┬───────────────┘                                               │
│             │                                                               │
│             ▼                                                               │
│  ┌──────────────────────────┐                                               │
│  │ 5. debrief-and-document  │──► [validate + report]                        │
│  │    (debrief report)      │                                               │
│  └──────────┬───────────────┘                                               │
│             │                                                               │
│             ▼                                                               │
│  ┌──────────────────────────┐                                               │
│  │ 6. pr-approval-and-merge │──► [validate + report]                        │
│  │    (merge PR, cleanup)   │                                               │
│  └──────────┬───────────────┘                                               │
│             │                                                               │
└─────────────┼───────────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  POST-SCRIPT-COMPLETE EVENT                                                 │
│  ┌────────────────────────────────────────────┐                             │
│  │  Apply `orchestration:plan-approved` label │                             │
│  │  to the plan issue from Assignment 2       │                             │
│  └────────────────────────────────────────────┘                             │
└─────────────────────────────────────────────────────────────────────────────┘

LEGEND:
  [validate + report] = post-assignment-complete events:
    → validate-assignment-completion (QA check)
    → report-progress (checkpoint + issue filing)
```

### Post-Assignment-Complete Event Flow (repeats after each assignment)

```
  Assignment N completes
       │
       ▼
  ┌──────────────────────────────┐
  │ validate-assignment-completion│  (independent QA agent)
  │  - Check files exist          │
  │  - Run verification commands  │
  │  - Create validation report   │
  │  - PASS / FAIL determination  │
  └──────────┬───────────────────┘
             │
             ▼
  ┌──────────────────────────────┐
  │ report-progress               │
  │  - Generate progress report   │
  │  - Capture outputs            │
  │  - Validate acceptance criteria│
  │  - Create checkpoint state    │
  │  - File action items as issues│
  └──────────┬───────────────────┘
             │
             ▼
  Proceed to next assignment
```

---

## 5. Open Questions

### Q1: Application Template Location

The `create-app-plan` assignment references an `ai-new-app-template.md` file in `plan_docs/`. The current `plan_docs/` directory does NOT contain a file with that exact name. Instead, the closest equivalent is the **OS-APOW Implementation Specification v1.md**. **Resolution needed:** Should the Implementation Specification serve as the primary application template, or does a separate `ai-new-app-template.md` need to be created or provided?

### Q2: Issue Template Availability

The `create-app-plan` assignment references `.github/ISSUE_TEMPLATE/application-plan.md`. The existence of this file in the template repository should be verified. If missing, the Appendix A template from the assignment itself will serve as the fallback.

### Q3: `GH_ORCHESTRATION_AGENT_TOKEN` Availability

The `init-existing-repository` assignment requires `GH_ORCHESTRATION_AGENT_TOKEN` (a PAT with `administration: write` scope) for branch protection ruleset import. If this token is not available in the environment, the ruleset import step will fail. **Resolution needed:** Confirm this secret is set in repository settings, or accept that ruleset import will be deferred.

### Q4: Existing AGENTS.md Replacement

The repository root already contains an `AGENTS.md` file with template-repository instructions. The `create-agents-md-file` assignment will need to **replace** this file (not create a new one). This should be explicitly called out to avoid confusion.

### Q5: Python Package Naming Convention

The Implementation Specification shows a flat `src/` structure (e.g., `src/notifier_service.py`), while Python best practices typically use a proper package (e.g., `src/workflow_orchestration_queue/notifier_service.py`). **Resolution needed:** Confirm the preferred package layout before `create-project-structure` executes.

### Q6: Existing Workflow Preservation

The repository already has critical workflows in `.github/workflows/` (orchestrator-agent, publish-docker, prebuild-devcontainer). The `create-project-structure` assignment must NOT modify or overwrite these. New CI/CD workflows should be created with distinct names.

### Q7: Self-Approval Scope for PR

The dynamic workflow states that the setup PR is eligible for self-approval. However, the branch protection ruleset imported in Assignment 1 may require external review. **Resolution needed:** Ensure the ruleset configuration allows the orchestrator's GitHub account to self-approve, or the PR approval step will deadlock.

---

## Appendix: Event Assignment Trace

### Pre-Script-Begin Events

| Assignment | Source | Purpose |
|---|---|---|
| `create-workflow-plan` | `project-setup.md` § pre-script-begin | Produce this execution plan before any work begins |

### Post-Assignment-Complete Events (repeat after each of the 6 main assignments)

| Assignment | Source | Purpose |
|---|---|---|
| `validate-assignment-completion` | `project-setup.md` § post-assignment-complete | Independent QA validation of the just-completed assignment |
| `report-progress` | `project-setup.md` § post-assignment-complete | Progress reporting, output capture, checkpoint, issue filing |

### Post-Script-Complete Events

| Action | Source | Purpose |
|---|---|---|
| Apply `orchestration:plan-approved` label | `project-setup.md` § post-script-complete | Signal to orchestrator pipeline that the plan is ready for epic creation |

### Internal Assignment Events (within `create-app-plan`)

| Assignment | Source | Purpose |
|---|---|---|
| `gather-context` | `create-app-plan.md` § pre-assignment-begin | Gather context before planning |
| `recover-from-error` | `create-app-plan.md` § on-assignment-failure | Error recovery if planning fails |
| `report-progress` | `create-app-plan.md` § post-assignment-complete | Progress reporting (nested within main workflow's post-assignment cycle) |
