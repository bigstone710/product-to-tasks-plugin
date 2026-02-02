# product-to-tasks-plugin

Transforms a product idea (markdown document) into complete technical documentation and phased implementation tasks.

## What it does

```
idea.md → Brainstorming → PRD → Architecture + Frontend Design → Tasks + Roadmap
```

5 steps that produce a full project documentation set:

| Step | Output | Subagent |
|------|--------|----------|
| 1. Brainstorming | `docs/plans/YYYY-MM-DD-brainstorming-gaps-design.md` | Direct (no subagent) |
| 2. PRD | `docs/PRD.md` | `prd-generator` |
| 3a. Architecture | `docs/ARCHITECTURE.md` | `backend-development:backend-architect` |
| 3b. Frontend | `docs/FRONTEND.md` | `javascript-typescript:typescript-pro` |
| 4. Tasks + Roadmap | `tasks/` directory + `tasks/README.md` | `task-planner-generator` |

Steps 3a and 3b run in parallel.

## Installation

### 1. Install the plugin

```bash
claude plugins add /home/pedro/.claude/plugins/product-to-tasks-plugin
```

Or add to your project's `.claude/plugins.json`:

```json
["/home/pedro/.claude/plugins/product-to-tasks-plugin"]
```

### 2. Configure MCP Context7 (required)

The plugin relies on MCP Context7 to query up-to-date library documentation. All subagents use it to avoid outdated knowledge.

Add Context7 to your Claude Code MCP configuration (`~/.claude/settings.json` or project `.mcp.json`):

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp@latest"]
    }
  }
}
```

Verify it's working:

```bash
claude /mcp
```

You should see `context7` listed with `resolve-library-id` and `query-docs` tools.

## Usage

### Via command

```
/product-to-tasks docs/ideia.md
```

### Via natural language

Just describe what you want:

- "Tenho uma ideia em docs/ideia.md, gera o projeto completo"
- "Turn this idea into tasks"
- "Generate PRD and architecture from my idea document"
- "Product to tasks"

The orchestrator skill triggers automatically on these phrases.

## Included Skills

### Orchestrator
- **product-to-tasks** — Main workflow orchestration (SKILL.md + 4 reference files)

### PRD
- **product-manager-toolkit** — Product management expertise for PRD generation

### Architecture (6 skills)
- **senior-architect** — System design and architecture decisions
- **software-architecture** — Software architecture patterns
- **database-design** — Database schema, indexing, migrations
- **api-design-principles** — REST/GraphQL API design
- **architecture-patterns** — Backend architecture patterns
- **docker-expert** — Containerization and orchestration

### Frontend (9 skills)
- **nextjs-best-practices** — Next.js App Router patterns
- **react-patterns** — Modern React patterns
- **react-ui-patterns** — React UI component patterns
- **tailwind-patterns** — Tailwind CSS styling
- **ui-ux-pro-max** — UI/UX design intelligence
- **interface-design** — Interface design principles
- **frontend-design** — Frontend visual design
- **frontend-dev-guidelines** — Frontend development guidelines
- **typescript-expert** — TypeScript advanced patterns

## Built-in Subagent Types Used

These are built-in Claude Code agent types (no custom agents needed):

- `prd-generator` — Generates the technical PRD
- `backend-development:backend-architect` — Generates architecture document
- `javascript-typescript:typescript-pro` — Generates frontend design document
- `task-planner-generator` — Generates phased tasks and roadmap

## Output Structure

After running, your project will have:

```
project/
├── docs/
│   ├── plans/
│   │   └── YYYY-MM-DD-brainstorming-gaps-design.md
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   └── FRONTEND.md
└── tasks/
    ├── README.md                    (roadmap)
    ├── fase-0-fundacao/
    │   ├── task-001-*.md
    │   └── ...
    ├── fase-1-mvp/
    │   ├── task-010-*.md
    │   └── ...
    └── fase-N-*/
        └── ...
```

## Requirements

- Claude Code CLI
- MCP Context7 server configured (see installation above)
- Node.js (for npx to run Context7)
