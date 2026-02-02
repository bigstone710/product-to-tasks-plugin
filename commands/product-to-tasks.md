---
name: product-to-tasks
description: Transform a product idea into complete technical documentation and phased implementation tasks
argument-hint: "[path/to/idea.md]"
allowed-tools:
  - Read
  - Write
  - Glob
  - Grep
  - Bash
  - Task
  - AskUserQuestion
  - TaskCreate
  - TaskUpdate
  - TaskList
  - mcp__context7__resolve-library-id
  - mcp__context7__query-docs
---

# Product to Tasks

Transform a product idea document into complete, implementation-ready project documentation.

## Flow

```
idea.md → [1. Brainstorm] → [2. PRD] → [3a. Architecture | 3b. Frontend] → [4. Tasks + Roadmap]
```

## Instructions

1. If a path argument was provided, use it as the idea document. Otherwise, ask the user for the path to their idea document (markdown file).

2. Read the idea document fully.

3. Follow the `product-to-tasks` skill — it contains the complete orchestration workflow with all steps, subagent configurations, skill mappings, and output formats.

4. Execute all 4 steps in order, using the exact subagent types and skill references specified in the skill.

5. Present the final summary table when all steps are complete.

## Key Requirements

- Use MCP Context7 (`resolve-library-id` + `query-docs`) in EVERY subagent prompt to ensure up-to-date documentation
- Steps 3a (Architecture) and 3b (Frontend) MUST run in parallel (single message with two Task tool calls)
- Write all documents in the user's language
- Track progress with TaskCreate/TaskUpdate throughout
