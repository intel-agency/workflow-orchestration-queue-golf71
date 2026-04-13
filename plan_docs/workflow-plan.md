# Workflow Execution Plan: project-setup

## 1. Overview

- **Workflow name:** project-setup
- **File reference:** `dynamic-workflows/project-setup.md`
- **Project name:** workflow-orchestration-queue (OS-APOW)
- **Repository:** `intel-agency/workflow-orchestration-queue-golf71`
- **Total assignments:** 6 main assignments + 3 event assignments
- **Summary:** Initialize a freshly cloned template repository for the workflow-orchestration-queue system — an autonomous agentic orchestration platform built with Python 3.12+, FastAPI, Pydantic, uv, and Docker. The workflow creates the project structure, plans the application, sets up the development environment, and merges the initial setup PR.

## 2. Project Context Summary

- **Application:** workflow-orchestration-queue — a headless agentic orchestration platform that turns GitHub Issues into autonomous AI-driven development tasks.
- **Tech Stack:** Python 3.12+, FastAPI, Pydantic, uv (package manager), Docker/Docker Compose, GitHub CLI, Bash/PowerShell shell scripts.
- **No .NET:** This is NOT a .NET project. The `global.json` in the repo root is from the template and will remain; the actual project does not use .NET.
- **Key Components:** notifier_service.py (FastAPI webhook receiver), orchestrator_sentinel.py (polling daemon), shell bridge scripts, Markdown instruction modules.
- **Phases:** Phase 0 (Seeding), Phase 1 (Sentinel MVP), Phase 2 (Ear/Webhook), Phase 3 (Deep Orchestration).
- **Repository:** Freshly cloned from `intel-agency/workflow-orchestration-queue-golf71` template. Contains plan docs in `plan_docs/`.
- **Branch:** All work on `dynamic-workflow-project-setup` branch.

## 3. Assignment Execution Plan

### Assignment 1: `create-workflow-plan` (pre-script-begin event)

| Field | Content |
|---|---|
| **Assignment** | `create-workflow-plan`: Create Workflow Plan |
| **Goal** | Produce a structured workflow execution plan for all assignments |
| **Key Acceptance Criteria** | Dynamic workflow fully read; all assignments traced; plan covers every assignment; plan committed to `plan_docs/workflow-plan.md` |
| **Project-Specific Notes** | Plan docs contain 3 detailed spec files; project is Python-based, not .NET |
| **Prerequisites** | Dynamic workflow file accessible; plan_docs/ exists |
| **Dependencies** | None (first event) |
| **Risks** | None — this is a planning-only step |
| **Events** | None (this IS the pre-script-begin event) |

### Assignment 2: `init-existing-repository`

| Field | Content |
|---|---|
| **Assignment** | `init-existing-repository`: Initiate Existing Repository |
| **Goal** | Set up the repository: branch protection, labels, GitHub Project, rename files, create PR |
| **Key Acceptance Criteria** | (0) New branch created; (1) Branch protection ruleset imported; (2) GitHub Project created; (3) Project linked to repo; (4) Project columns: Not Started, In Progress, In Review, Done; (5) Labels imported from `.github/.labels.json`; (6) Filenames changed to match project; (7) PR created |
| **Project-Specific Notes** | Ruleset file has spaces: `.github/protected branches - main - ruleset.json`; devcontainer name already correct (`workflow-orchestration-queue-golf71`); workspace file needs renaming; use `GH_ORCHESTRATION_AGENT_TOKEN` for ruleset import |
| **Prerequisites** | GitHub auth with admin scope; `gh` CLI authenticated |
| **Dependencies** | None (first main assignment) |
| **Risks** | Branch protection import may fail if PAT lacks `administration: write` scope; GitHub Project creation requires `project` scope |
| **Events** | post-assignment-complete: validate-assignment-completion, report-progress |

### Assignment 3: `create-app-plan`

| Field | Content |
|---|---|
| **Assignment** | `create-app-plan`: Create Application Plan |
| **Goal** | Analyze plan docs and create a comprehensive application plan as a GitHub Issue |
| **Key Acceptance Criteria** | Application template analyzed; plan documented per Appendix A; detailed phase breakdown; tech stack documented; all mandatory requirements addressed; plan as GitHub Issue; milestones created; issue linked to project; labels applied |
| **Project-Specific Notes** | Primary spec is `plan_docs/OS-APOW Implementation Specification v1.md`; supporting docs in `plan_docs/`; Python/FastAPI stack; project uses uv for dependency management; NO .NET code |
| **Prerequisites** | `init-existing-repository` completed; labels imported; GitHub Project exists |
| **Dependencies** | GitHub Project from init-existing-repository; labels for applying to issue |
| **Risks** | Plan may be complex due to 4-phase architecture; need to ensure milestones align with phases |
| **Events** | post-assignment-complete: validate-assignment-completion, report-progress |

### Assignment 4: `create-project-structure`

| Field | Content |
|---|---|
| **Assignment** | `create-project-structure`: Create Project Structure |
| **Goal** | Create actual project scaffolding: directories, config files, Dockerfile, tests, CI/CD, docs |
| **Key Acceptance Criteria** | Solution/project structure created; all required files established; Docker/infra configs; documentation structure; CI/CD foundation; repository summary created; all GitHub Actions pinned to SHA |
| **Project-Specific Notes** | Python project using uv; structure: src/ with notifier_service.py, orchestrator_sentinel.py, models/, interfaces/; scripts/ for shell bridge; pyproject.toml; Dockerfile; docker-compose.yml; NO .NET sln/csproj |
| **Prerequisites** | Application plan created; tech stack documented |
| **Dependencies** | Plan issue from create-app-plan for structure guidance |
| **Risks** | Must ensure Dockerfile COPY order for uv editable installs; healthcheck must not use curl; all CI actions pinned to SHA |
| **Events** | post-assignment-complete: validate-assignment-completion, report-progress |

### Assignment 5: `create-agents-md-file`

| Field | Content |
|---|---|
| **Assignment** | `create-agents-md-file`: Create AGENTS.md File |
| **Goal** | Create an AGENTS.md file at the repo root with project context for AI agents |
| **Key Acceptance Criteria** | AGENTS.md exists at root; contains project overview, setup/build/test commands, code style, project structure, testing instructions, PR/commit guidelines; commands validated; file committed and pushed |
| **Project-Specific Notes** | Python project: build with `uv`, test with pytest, lint with ruff/mypy; project structure is Python-specific |
| **Prerequisites** | Project structure created; build/test commands exist |
| **Dependencies** | create-project-structure for actual commands and structure |
| **Risks** | Commands must be validated by running them — need working Python environment |
| **Events** | post-assignment-complete: validate-assignment-completion, report-progress |

### Assignment 6: `debrief-and-document`

| Field | Content |
|---|---|
| **Assignment** | `debrief-and-document`: Debrief and Document Learnings |
| **Goal** | Create comprehensive debriefing report capturing learnings, insights, and improvements |
| **Key Acceptance Criteria** | Report created with all 12 sections; committed to repo; execution trace saved |
| **Project-Specific Notes** | Should cover all deviations, errors, and learnings from the workflow execution |
| **Prerequisites** | All main assignments completed |
| **Dependencies** | All prior assignments |
| **Risks** | None — documentation step |
| **Events** | post-assignment-complete: validate-assignment-completion, report-progress |

### Assignment 7: `pr-approval-and-merge`

| Field | Content |
|---|---|
| **Assignment** | `pr-approval-and-merge`: PR Approval and Merge |
| **Goal** | Complete PR approval, merge, and cleanup |
| **Key Acceptance Criteria** | CI passes; code review delegated; review comments resolved; approval obtained; merge successful; branch deleted; related issues closed |
| **Project-Specific Notes** | Self-approval acceptable for setup PR; CI remediation loop up to 3 attempts; PR number from init-existing-repository |
| **Prerequisites** | All work committed to PR branch |
| **Dependencies** | PR number from init-existing-repository; all prior work on the branch |
| **Risks** | CI may fail requiring remediation; branch protection may block merge |
| **Events** | post-assignment-complete: validate-assignment-completion, report-progress |

## 4. Sequencing Diagram

```
pre-script-begin: create-workflow-plan
  │
  ├─► init-existing-repository ──► [validate] [report-progress]
  │     │
  │     └─► creates PR #N (branch: dynamic-workflow-project-setup)
  │
  ├─► create-app-plan ──► [validate] [report-progress]
  │     │
  │     └─► creates plan issue #I, milestones, project link
  │
  ├─► create-project-structure ──► [validate] [report-progress]
  │     │
  │     └─► creates src/, pyproject.toml, Dockerfile, etc.
  │
  ├─► create-agents-md-file ──► [validate] [report-progress]
  │     │
  │     └─► creates AGENTS.md at repo root
  │
  ├─► debrief-and-document ──► [validate] [report-progress]
  │     │
  │     └─► creates debrief report
  │
  └─► pr-approval-and-merge ──► [validate] [report-progress]
        │
        └─► merges PR #N, deletes branch, closes issues
  │
post-script-complete: apply orchestration:plan-approved label to plan issue #I
```

## 5. Open Questions

- None. All planning documents are comprehensive and the project context is clear.
