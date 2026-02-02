---
name: product-to-tasks
description: >
  Transform a product idea document into complete, implementation-ready project documentation:
  brainstorming (gaps, edge cases, risks), technical PRD, system architecture, frontend design,
  and phased task files with roadmap README. Use when the user has a product idea (markdown file,
  description, or concept) and wants to go from idea to actionable development tasks. Triggers:
  (1) "generate PRD", "create architecture", "plan this project", "turn this idea into tasks",
  "product to tasks", "from idea to implementation", "generate project docs",
  (2) when user presents a product concept and needs structured technical planning,
  (3) when user has an idea document and wants full project scaffolding.
  Orchestrates subagents that use MCP Context7 for up-to-date library documentation and
  relevant domain skills for expertise.
---

# Product To Tasks

Transform a product idea into implementation-ready documentation and phased tasks.

## Workflow

```
idea.md → [1. Brainstorm] → [2. PRD] → [3a. Architecture | 3b. Frontend] → [4. Tasks + Roadmap]
```

5 steps, each producing a document that feeds the next. Steps 3a and 3b run in parallel.

## Before Starting

1. Locate the user's idea document (ask if not provided)
2. Read it fully
3. Create dirs: `docs/` and `docs/plans/` in project root

## Step 1: Brainstorming

Ask 3-5 technical decisions via AskUserQuestion (one at a time, multiple choice):
- Backend language/framework
- Database + ORM
- Task queue / background jobs
- Frontend framework
- Authentication method
- Deployment strategy
- Any project-specific decisions

Write `docs/plans/YYYY-MM-DD-brainstorming-gaps-design.md` directly (no subagent). Content:
- Stack decisions table
- Technical gaps (concurrency, multi-tenancy, state, integrations, security)
- Edge cases per module (table: case | impact | mitigation)
- Risks by severity (probability, impact, mitigation)
- Quick wins and opportunities
- Pending architectural decisions
- Preliminary data model (entities + relationships)

## Step 2: PRD

Launch subagent: `subagent_type: prd-generator`

Include in prompt:
- **MCP Context7 instruction** (see below)
- Paths to idea doc + brainstorming doc
- Stack summary from Step 1
- Section list from [references/prd-sections.md](references/prd-sections.md)
- "Resolve ALL gaps and edge cases from brainstorming"
- Output: `docs/PRD.md`

## Step 3: Architecture + Frontend (parallel)

Launch TWO subagents in a single message (parallel):

**3a. Architecture** — `subagent_type: backend-development:backend-architect`
- Skills to use: `senior-architect`, `software-architecture`, `database-design`, `api-design-principles`, `architecture-patterns`, `docker-expert`
- Read: idea, brainstorming, PRD
- Section list from [references/architecture-sections.md](references/architecture-sections.md)
- Output: `docs/ARCHITECTURE.md`

**3b. Frontend** — `subagent_type: javascript-typescript:typescript-pro`
- Skills to use: `nextjs-best-practices`, `react-patterns`, `react-ui-patterns`, `tailwind-patterns`, `ui-ux-pro-max`, `interface-design`, `frontend-design`, `frontend-dev-guidelines`, `typescript-expert`
- Read: idea, brainstorming, PRD
- Section list from [references/frontend-sections.md](references/frontend-sections.md)
- Output: `docs/FRONTEND.md`

## Step 4: Tasks + Roadmap

Launch subagent: `subagent_type: task-planner-generator`

Include in prompt:
- Paths to ALL previous docs (idea, brainstorming, PRD, architecture, frontend)
- Folder structure + task format from [references/task-format.md](references/task-format.md)
- Output: `tasks/` with phase folders + `tasks/README.md`

## MCP Context7 Instruction (include in EVERY subagent prompt)

```
IMPORTANT: Use MCP Context7 (resolve-library-id + query-docs) to consult
up-to-date documentation for EACH technology in the stack BEFORE writing
any technical specification. Do not use potentially outdated knowledge.
```

## Skill Mapping for Subagents

| Subagent | Skills to reference in prompt |
|---|---|
| PRD | `product-manager-toolkit` |
| Architecture | `senior-architect`, `software-architecture`, `database-design`, `api-design-principles`, `architecture-patterns`, `docker-expert` |
| Frontend | `nextjs-best-practices`, `react-patterns`, `react-ui-patterns`, `tailwind-patterns`, `ui-ux-pro-max`, `interface-design`, `frontend-design`, `frontend-dev-guidelines`, `typescript-expert` |
| Tasks | (reads all docs, no skills needed) |

## Progress Tracking

Use TaskCreate at the start with 5 tasks. Set dependencies (2 blocked by 1, 3a/3b blocked by 2, 4 blocked by 3a+3b). Update status as each completes.

## Final Summary

Present after all steps:

```
| Document       | Path                | Lines |
|----------------|---------------------|-------|
| Brainstorming  | docs/plans/...      | ~XXX  |
| PRD            | docs/PRD.md         | ~XXX  |
| Architecture   | docs/ARCHITECTURE.md| ~XXX  |
| Frontend       | docs/FRONTEND.md    | ~XXX  |
| Roadmap        | tasks/README.md     | ~XXX  |
| Tasks          | tasks/fase-*/       | XX    |
```
