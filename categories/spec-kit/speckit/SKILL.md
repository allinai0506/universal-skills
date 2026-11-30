---
name: speckit
version: "2026.11.30-1"
synced-at: "2026-11-30T07:56:46"
description: "Spec Kit workflow router (specify, clarify, plan, tasks, analyze, checklist, converge, implement, constitution, and git helpers). Use when unified-dev-flow routes to spec_backend=speckit or when running any speckit-* command."
---

# Spec Kit Router

Single entry point for all Spec Kit sub-skills stored under `~/universal-skills/categories/spec-kit/`.
Do **not** invent steps from memory — read the exact sub-skill `SKILL.md` for the requested phase before executing it.

## Sub-skill Routing Table

### Core Spec Lifecycle
| Command / Phase | Sub-skill Path | Purpose |
|---|---|---|
| `speckit-constitution` | `~/universal-skills/categories/spec-kit/speckit-constitution/SKILL.md` | Create/update project constitution from principles |
| `speckit-specify` | `~/universal-skills/categories/spec-kit/speckit-specify/SKILL.md` | Create/update feature spec from natural language |
| `speckit-clarify` | `~/universal-skills/categories/spec-kit/speckit-clarify/SKILL.md` | Resolve underspecified spec areas (up to 5 questions) |
| `speckit-plan` | `~/universal-skills/categories/spec-kit/speckit-plan/SKILL.md` | Generate implementation plan and design artifacts |
| `speckit-tasks` | `~/universal-skills/categories/spec-kit/speckit-tasks/SKILL.md` | Generate dependency-ordered `tasks.md` |
| `speckit-analyze` | `~/universal-skills/categories/spec-kit/speckit-analyze/SKILL.md` | Cross-artifact consistency analysis (`spec.md` / `plan.md` / `tasks.md`) |
| `speckit-checklist` | `~/universal-skills/categories/spec-kit/speckit-checklist/SKILL.md` | Generate custom requirements checklist |
| `speckit-converge` | `~/universal-skills/categories/spec-kit/speckit-converge/SKILL.md` | Audit codebase vs spec/plan/tasks and append unbuilt tasks |
| `speckit-implement` | `~/universal-skills/categories/spec-kit/speckit-implement/SKILL.md` | Execute all tasks defined in `tasks.md` |
| `speckit-agent-context-update` | `~/universal-skills/categories/spec-kit/speckit-agent-context-update/SKILL.md` | Refresh managed Spec Kit section in agent context files |

### Git Helpers
| Command | Sub-skill Path | Purpose |
|---|---|---|
| `speckit-git-initialize` | `~/universal-skills/categories/spec-kit/speckit-git-initialize/SKILL.md` | Initialize Git repo with initial commit |
| `speckit-git-feature` | `~/universal-skills/categories/spec-kit/speckit-git-feature/SKILL.md` | Create feature branch with sequential/timestamp numbering |
| `speckit-git-validate` | `~/universal-skills/categories/spec-kit/speckit-git-validate/SKILL.md` | Validate branch follows feature branch naming |
| `speckit-git-remote` | `~/universal-skills/categories/spec-kit/speckit-git-remote/SKILL.md` | Detect Git remote URL for GitHub integration |
| `speckit-git-commit` | `~/universal-skills/categories/spec-kit/speckit-git-commit/SKILL.md` | Auto-commit changes after a Spec Kit command completes |

> Note: `speckit-taskstoissues` is deprecated and omitted from the active router.
