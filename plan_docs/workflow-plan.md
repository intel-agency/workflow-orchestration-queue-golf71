# Workflow Execution Plan: project-setup

**Document Version:** 1.0  
**Created:** 2026-03-20  
**Dynamic Workflow:** project-setup  
**Target Repository:** intel-agency/workflow-orchestration-queue-golf71

---

## 1. Overview

### Workflow Summary

This document provides a comprehensive execution plan for the `project-setup` dynamic workflow. The workflow orchestrates the initialization and setup of the **workflow-orchestration-queue (OS-APOW)** project—a headless agentic orchestration platform that transforms GitHub Issues into autonomous AI-driven development workflows.

| Attribute | Value |
|-----------|-------|
| **Workflow Name** | project-setup |
| **Total Main Assignments** | 6 |
| **Event Assignments** | 3 (create-workflow-plan, validate-assignment-completion, report-progress) |
| **Target Project** | workflow-orchestration-queue (OS-APOW) |
| **Primary Language** | Python 3.12+ |
| **Primary Framework** | FastAPI |

### Workflow Scope

This workflow establishes the foundational project infrastructure for OS-APOW, including:
- GitHub Project and issue tracking setup
- Application planning and milestone creation
- Project scaffolding and directory structure
- Repository documentation for AI agents
- Debrief and lessons learned documentation

---

## 2. Project Context Summary

### Project Overview

**workflow-orchestration-queue (OS-APOW)** is a headless agentic orchestration platform that transforms the current paradigm of "interactive" AI coding into an autonomous background production service. The system natively integrates into existing Agile workflows by translating GitHub Issues into automated Execution Orders.

### Technology Stack

| Category | Technologies |
|----------|--------------|
| **Language** | Python 3.12+ |
| **Web Framework** | FastAPI + Uvicorn |
| **Validation** | Pydantic |
| **HTTP Client** | HTTPX (async) |
| **Package Manager** | uv (Rust-based) |
| **Containerization** | Docker + DevContainers |
| **Shell Scripts** | PowerShell Core (pwsh), Bash |
| **AI Runtime** | opencode CLI + GLM-5 / Claude |

### Architecture Pillars

1. **The Ear (Notifier)** - FastAPI webhook receiver for GitHub events
2. **The State (Queue)** - GitHub Issues as distributed state management
3. **The Brain (Sentinel)** - Async Python polling service for task orchestration
4. **The Hands (Worker)** - DevContainer-based AI execution environment

### Key Constraints

- **Self-Bootstrapping**: The system is designed to build itself
- **Script-First Integration**: Uses existing devcontainer-opencode.sh scripts
- **State Visibility**: All state stored in GitHub for transparency
- **Polling-First Resiliency**: Polling backbone for self-healing

### Existing Repository State

- Repository is a **GitHub template repo** (intel-agency/workflow-orchestration-queue-golf71)
- AGENTS.md file already exists with template instructions
- Plan documents exist in `plan_docs/`:
  - OS-APOW Implementation Specification v1.md
  - OS-APOW Development Plan v4.md
  - OS-APOW Architecture Guide v3.md
  - notifier_service.py (skeleton)
  - orchestrator_sentinel.py (skeleton)
  - interactive-report.html

---

## 3. Assignment Execution Plan

### 3.1 Pre-Script-Begin Event

#### Assignment: `create-workflow-plan`

| Field | Content |
|-------|---------|
| **Goal** | Create a comprehensive workflow execution plan for the project-setup dynamic workflow |
| **Key Acceptance Criteria** | - Dynamic workflow file read and understood<br>- Every workflow assignment traced and read<br>- All documents in plan_docs/ read and summarized<br>- Workflow execution plan produced with all required sections<br>- Plan committed to plan_docs/workflow-plan.md |
| **Project-Specific Notes** | This is the current assignment. The OS-APOW project is primarily Python-based, so the workflow plan must account for Python project conventions (pyproject.toml, src/ layout, etc.) |
| **Prerequisites** | Access to dynamic workflow file, assignment files, and plan_docs/ |
| **Dependencies** | None (first assignment) |
| **Risks / Challenges** | - Assignment files must be fetched from remote repository<br>- Project context is Python-based but devcontainer includes .NET SDK |
| **Events** | None |

---

### 3.2 Main Script Assignments

#### Assignment 1: `init-existing-repository`

| Field | Content |
|-------|---------|
| **Goal** | Initialize the repository by creating GitHub Project, importing labels, and renaming workspace files |
| **Key Acceptance Criteria** | - PR and new branch created (dynamic-workflow-project-setup)<br>- Git Project created for issue tracking<br>- Git Project linked to repository<br>- Project columns created (Not Started, In Progress, In Review, Done)<br>- Labels imported from .labels.json<br>- Filenames changed to match project name |
| **Project-Specific Notes** | This is a template repository; some setup may already exist. The workspace file (ai-new-app-template.code-workspace) should be renamed to workflow-orchestration-queue.code-workspace. The devcontainer name in devcontainer.json should be updated to workflow-orchestration-queue-devcontainer. |
| **Prerequisites** | GitHub authentication with scopes: repo, project, read:project, read:user, user:email |
| **Dependencies** | None (first main assignment) |
| **Risks / Challenges** | - GitHub Project creation requires specific scopes<br>- Template placeholders may need replacement<br>- Branch naming must follow convention: dynamic-workflow-project-setup |
| **Events** | None |

---

#### Assignment 2: `create-app-plan`

| Field | Content |
|-------|---------|
| **Goal** | Create a comprehensive application plan for OS-APOW based on the plan documents |
| **Key Acceptance Criteria** | - Application template analyzed<br>- Project structure documented<br>- Detailed phase breakdown created<br>- All components and dependencies planned<br>- Technology stack and design principles followed<br>- Application plan documented in an issue<br>- Milestones created and issues linked<br>- implementation:ready label applied |
| **Project-Specific Notes** | The plan should reflect the 4-phase development roadmap: Phase 0 (Seeding), Phase 1 (Sentinel MVP), Phase 2 (Webhook Automation), Phase 3 (Deep Orchestration). The application is Python-based with FastAPI, not .NET. Key deliverables include notifier_service.py and orchestrator_sentinel.py. |
| **Prerequisites** | plan_docs/ directory with app spec and supporting documents |
| **Dependencies** | init-existing-repository (for labels and project structure) |
| **Risks / Challenges** | - Plan documents reference .NET but project is Python<br>- Must create milestones that align with the 4-phase roadmap<br>- Template in Appendix A may need adaptation for Python project |
| **Events** | pre-assignment-begin: gather-context<br>on-assignment-failure: recover-from-error<br>post-assignment-complete: report-progress |

---

#### Assignment 3: `create-project-structure`

| Field | Content |
|-------|---------|
| **Goal** | Create the actual project scaffolding for OS-APOW based on the application plan |
| **Key Acceptance Criteria** | - Solution structure created<br>- All required project files and directories established<br>- Initial configuration files created (pyproject.toml, Docker, etc.)<br>- Basic CI/CD pipeline structure established<br>- Documentation structure created<br>- Development environment validated<br>- Initial commit made<br>- Repository summary document created |
| **Project-Specific Notes** | For Python project, create: pyproject.toml, uv.lock, src/ directory with notifier_service.py and orchestrator_sentinel.py, scripts/ for shell bridge, local_ai_instruction_modules/, tests/, docs/. The skeleton files in plan_docs/ should be moved/refactored into src/. Docker configuration should support DevContainer workflow. |
| **Prerequisites** | Complete application plan documented |
| **Dependencies** | create-app-plan (for project structure decisions) |
| **Risks / Challenges** | - Existing AGENTS.md may conflict with new structure<br>- Skeleton Python files in plan_docs/ need migration<br>- CI/CD structure must align with existing GitHub workflows |
| **Events** | None |

---

#### Assignment 4: `create-repository-summary`

| Field | Content |
|-------|---------|
| **Goal** | Create a .ai-repository-summary.md file that provides AI coding agents with project context |
| **Key Acceptance Criteria** | - .ai-repository-summary.md file exists at repository root<br>- Contains project overview, tech stack, setup commands<br>- Contains build/test commands that have been verified<br>- Contains code style and conventions<br>- Contains project structure / directory layout<br>- File is committed and pushed |
| **Project-Specific Notes** | The AGENTS.md file already exists with template instructions. The .ai-repository-summary.md should complement AGENTS.md with specific build/test commands for the Python project. Key commands: `uv sync`, `uv run pytest`, `uv run fastapi dev`, `trunk check`. |
| **Prerequisites** | Project structure created |
| **Dependencies** | create-project-structure (for actual project files to document) |
| **Risks / Challenges** | - Must not duplicate AGENTS.md content<br>- Commands must be validated by running them<br>- Keep file under 32K tokens |
| **Events** | None |

---

#### Assignment 5: `create-agents-md-file`

| Field | Content |
|-------|---------|
| **Goal** | Create or update AGENTS.md file at repository root for AI coding agent context |
| **Key Acceptance Criteria** | - AGENTS.md file exists at repository root<br>- Contains project overview, setup commands, project structure<br>- Contains code style and conventions<br>- Contains testing instructions<br>- Commands listed have been validated<br>- File is committed and pushed<br>- Stakeholder approval obtained |
| **Project-Specific Notes** | AGENTS.md already exists with template content. This assignment should UPDATE it to reflect the actual OS-APOW project context, replacing template placeholders with project-specific information. Key sections to update: tech stack (Python, not .NET), build commands (uv, not dotnet), project structure (src/, scripts/, etc.). |
| **Prerequisites** | Project structure created, repository summary created |
| **Dependencies** | create-repository-summary (for complementary content) |
| **Risks / Challenges** | - Existing AGENTS.md is comprehensive but template-focused<br>- Must preserve valuable template instructions while adding project specifics<br>- Must validate all commands work |
| **Events** | None |

---

#### Assignment 6: `debrief-and-document`

| Field | Content |
|-------|---------|
| **Goal** | Create comprehensive debriefing report capturing key learnings and insights |
| **Key Acceptance Criteria** | - Detailed report created following structured template<br>- Report documented in .md file format<br>- All required sections complete<br>- Report reviewed and approved by stakeholders<br>- Report committed and pushed<br>- Execution trace documented |
| **Project-Specific Notes** | The debrief should capture lessons learned about setting up a Python-based agentic orchestration project. Execution trace should be saved to debrief-and-document/trace.md. Key metrics: files created, Python packages configured, DevContainer setup time. |
| **Prerequisites** | All prior assignments completed |
| **Dependencies** | All main script assignments |
| **Risks / Challenges** | - Must capture actionable insights for future projects<br>- Execution trace must be complete and accurate |
| **Events** | None |

---

### 3.3 Post-Assignment-Complete Event

#### Assignment: `validate-assignment-completion`

| Field | Content |
|-------|---------|
| **Goal** | Validate that each completed assignment has successfully met all acceptance criteria |
| **Key Acceptance Criteria** | - All required files from assignment exist<br>- All verification commands pass<br>- Validation report created<br>- Pass/fail status determined<br>- Remediation steps provided if failed |
| **Project-Specific Notes** | For Python projects, verification includes: `uv sync`, `uv run pytest`, `uv run ruff check`, `trunk check`. GitHub operations should verify issue/PR/project state via gh CLI. |
| **Prerequisites** | Assignment has completed |
| **Dependencies** | Prior assignment completion |
| **Risks / Challenges** | - Must delegate to independent QA agent<br>- Must query live GitHub state for verification |
| **Events** | None |

---

#### Assignment: `report-progress`

| Field | Content |
|-------|---------|
| **Goal** | Provide progress reporting and output capture after each workflow step |
| **Key Acceptance Criteria** | - Structured progress report generated<br>- Step outputs captured and recorded<br>- Step acceptance criteria validated<br>- Workflow state checkpointed<br>- Optional user notifications provided |
| **Project-Specific Notes** | Progress should be tracked against the 6 main assignments. Checkpoint data should enable resume-from-interruption. |
| **Prerequisites** | Workflow step completed |
| **Dependencies** | Prior step completion |
| **Risks / Challenges** | - Must execute quickly to minimize overhead<br>- All outputs must be properly tagged |
| **Events** | None |

---

## 4. Sequencing Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROJECT-SETUP WORKFLOW EXECUTION FLOW                     │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│ PRE-SCRIPT-BEGIN EVENT                                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────┐                                                 │
│  │ create-workflow-plan    │ ──► plan_docs/workflow-plan.md (THIS DOCUMENT)  │
│  └─────────────────────────┘                                                 │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ MAIN SCRIPT                                                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌───────────────────────────┐                                               │
│  │ init-existing-repository  │ ──► GitHub Project, Labels, Branch           │
│  └───────────────────────────┘                                               │
│              │                                                               │
│              ▼                                                               │
│  ┌───────────────────────────┐                                               │
│  │ create-app-plan           │ ──► Application Plan Issue, Milestones       │
│  └───────────────────────────┘                                               │
│              │                                                               │
│              ▼                                                               │
│  ┌───────────────────────────┐                                               │
│  │ create-project-structure  │ ──► pyproject.toml, src/, tests/, docs/      │
│  └───────────────────────────┘                                               │
│              │                                                               │
│              ▼                                                               │
│  ┌───────────────────────────┐                                               │
│  │ create-repository-summary │ ──► .ai-repository-summary.md                │
│  └───────────────────────────┘                                               │
│              │                                                               │
│              ▼                                                               │
│  ┌───────────────────────────┐                                               │
│  │ create-agents-md-file     │ ──► AGENTS.md (updated)                      │
│  └───────────────────────────┘                                               │
│              │                                                               │
│              ▼                                                               │
│  ┌───────────────────────────┐                                               │
│  │ debrief-and-document      │ ──► Debrief Report, trace.md                 │
│  └───────────────────────────┘                                               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ POST-ASSIGNMENT-COMPLETE EVENT (after each assignment)                       │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌───────────────────────────────┐     ┌─────────────────────────┐          │
│  │ validate-assignment-completion│ ──► │ report-progress         │          │
│  └───────────────────────────────┘     └─────────────────────────┘          │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Dependency Graph

```
create-workflow-plan (CURRENT)
         │
         ▼
init-existing-repository
         │
         ▼
create-app-plan ─────────────────┐
         │                        │
         ▼                        │
create-project-structure ◄────────┘
         │
         ├────────────────────────┐
         ▼                        ▼
create-repository-summary    create-agents-md-file
         │                        │
         └────────┬───────────────┘
                  ▼
        debrief-and-document
```

---

## 5. Open Questions

The following questions should be addressed before or during workflow execution:

### 5.1 Template vs Project Specificity

| # | Question | Context | Suggested Resolution |
|---|----------|---------|---------------------|
| 1 | Should AGENTS.md be completely replaced or incrementally updated? | AGENTS.md contains valuable template instructions that may apply to child projects | Incremental update: preserve template guidance, add project-specific sections |
| 2 | Should the existing .NET SDK in devcontainer be retained? | Devcontainer includes .NET SDK but project is Python-based | Retain for now - template may need .NET for future projects; document in AGENTS.md |

### 5.2 File Migration

| # | Question | Context | Suggested Resolution |
|---|----------|---------|---------------------|
| 3 | Should skeleton Python files in plan_docs/ be moved to src/? | notifier_service.py and orchestrator_sentinel.py exist as skeletons | Yes - move to src/ during create-project-structure, update imports |
| 4 | What should happen to plan_docs/ after project structure is created? | Plan docs contain valuable specifications | Retain as documentation reference; do not delete |

### 5.3 Workflow Execution

| # | Question | Context | Suggested Resolution |
|---|----------|---------|---------------------|
| 5 | Should the branch be created in init-existing-repository or earlier? | Branch naming convention is dynamic-workflow-project-setup | Create in init-existing-repository as specified in assignment |
| 6 | How should milestones align with the 4-phase development roadmap? | Plan docs describe Phases 0-3 | Create milestones: Phase 0-Bootstrapping, Phase 1-Sentinel-MVP, Phase 2-Webhook-Automation, Phase 3-Deep-Orchestration |

### 5.4 Validation Strategy

| # | Question | Context | Suggested Resolution |
|---|----------|---------|---------------------|
| 7 | What verification commands should be used for Python project? | Assignment templates reference .NET commands | Use: `uv sync`, `uv run pytest`, `uv run ruff check`, `uv run mypy src/` |
| 8 | Should trunk check be required? | AGENTS.md references trunk check | Yes - run `trunk check` as part of validation |

---

## 6. Risk Register

| Risk ID | Risk Description | Impact | Likelihood | Mitigation |
|---------|------------------|--------|------------|------------|
| R1 | GitHub API rate limiting during project setup | High | Medium | Use GitHub App installation tokens (5,000 req/hr); implement caching |
| R2 | Assignment files unavailable from remote repository | High | Low | Cache fetched assignments; have fallback local copies |
| R3 | Python project structure conflicts with template expectations | Medium | Medium | Adapt assignment templates for Python conventions; document deviations |
| R4 | AGENTS.md update loses valuable template instructions | Medium | Medium | Backup existing file; incremental update approach |
| R5 | DevContainer build failures during project structure creation | High | Low | Validate Dockerfile before commit; use pre-built images |
| R6 | Concurrency issues with multiple workflow runs | Medium | Low | Use branch naming convention; implement locking via GitHub Assignees |

---

## 7. Success Criteria

The workflow execution will be considered successful when:

1. **Repository Initialization**
   - [ ] GitHub Project created and linked
   - [ ] Labels imported
   - [ ] Branch `dynamic-workflow-project-setup` created

2. **Application Planning**
   - [ ] Application plan issue created with all phases documented
   - [ ] Milestones created for each development phase
   - [ ] Issue linked to project and appropriate milestone

3. **Project Structure**
   - [ ] pyproject.toml created with all dependencies
   - [ ] src/ directory with notifier_service.py and orchestrator_sentinel.py
   - [ ] tests/ directory with test structure
   - [ ] Documentation structure established

4. **Repository Documentation**
   - [ ] .ai-repository-summary.md created with validated commands
   - [ ] AGENTS.md updated with project-specific context

5. **Debrief and Trace**
   - [ ] Debrief report created with all 12 sections
   - [ ] Execution trace documented

6. **Validation**
   - [ ] All verification commands pass
   - [ ] Validation reports generated

---

## 8. Appendix: Assignment File References

| Assignment | Source |
|------------|--------|
| project-setup (dynamic workflow) | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/dynamic-workflows/project-setup.md |
| init-existing-repository | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/init-existing-repository.md |
| create-app-plan | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/create-app-plan.md |
| create-project-structure | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/create-project-structure.md |
| create-repository-summary | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/create-repository-summary.md |
| create-agents-md-file | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/create-agents-md-file.md |
| debrief-and-document | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/debrief-and-document.md |
| create-workflow-plan | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/create-workflow-plan.md |
| validate-assignment-completion | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/validate-assignment-completion.md |
| report-progress | https://raw.githubusercontent.com/nam20485/agent-instructions/main/ai_instruction_modules/ai-workflow-assignments/report-progress.md |

---

**Plan Prepared By:** Planner Agent  
**Date:** 2026-03-20  
**Status:** Ready for Stakeholder Review  
**Next Step:** Stakeholder approval, then commit to repository
