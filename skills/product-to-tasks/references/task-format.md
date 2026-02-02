# Task File Format and Folder Structure

## Folder Structure

```
{project}/tasks/
├── README.md                          (roadmap - main guide)
├── fase-0-fundacao/
│   ├── task-001-{slug}.md
│   ├── task-002-{slug}.md
│   └── ...
├── fase-1-mvp/
│   ├── task-010-{slug}.md
│   └── ...
├── fase-2-{name}/
│   ├── task-020-{slug}.md
│   └── ...
└── fase-3-{name}/
    ├── task-030-{slug}.md
    └── ...
```

Numbering: Fase 0 (001-009), Fase 1 (010-019+), Fase 2 (020-029+), Fase 3 (030-039+).
Phases and names adapt to the project. MVP is always Fase 1.
Fase 0 is always foundation/setup (infra, auth, DB, CI, design system).

## Task File Template

```markdown
# Task XXX: [Title]

## Phase
Fase X — [Phase Name]

## Priority
P0 / P1 / P2

## Description
[What needs to be done, in detail]

## PRD Requirements
[Direct references: RF-X.X, RNF-X.X from docs/PRD.md]

## Architecture Reference
[Relevant sections from docs/ARCHITECTURE.md]

## Frontend Reference
[Relevant sections from docs/FRONTEND.md — when applicable]

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2
- [ ] ...

## Dependencies
- Depends on: task-XXX
- Blocks: task-XXX

## Affected Files/Modules
- backend/src/...
- frontend/src/...

## Technical Notes
[Important details, edge cases, patterns to follow]
```

## README.md (Roadmap) Must Contain

1. Project overview (1 paragraph)
2. Tech stack summary
3. Phase map with objectives and deliverables
4. ALL tasks organized by phase (with status checkboxes)
5. Recommended execution order (critical path)
6. Dependency graph (simplified)
7. How to use this roadmap (developer instructions)
8. Definition of done per phase

## Rules

- Each task: completable in 1-3 days of work
- Tasks reference specific sections of PRD, ARCHITECTURE, FRONTEND
- Dependencies between tasks are explicit
- Acceptance criteria are verifiable
- Frontend tasks reference components/screens from FRONTEND.md
- Backend tasks reference endpoints/schemas from PRD.md and patterns from ARCHITECTURE.md
- Write in the user's language
