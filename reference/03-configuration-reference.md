# Configuration Reference

## Agent File Format

Agents are Markdown files with YAML frontmatter. The body is the system prompt.

```md
---
name: code-reviewer
description: Reviews code for quality and best practices
tools: Read, Glob, Grep
model: sonnet
---
You are a code reviewer...
```

## Where Agents Live (Precedence: Higher Wins)

| Priority | Location | Scope |
|----------|----------|-------|
| 1 (highest) | `--agents` CLI flag | Session only |
| 2 | `.claude/agents/` | Project (version controlled) |
| 3 | `~/.claude/agents/` | User (all projects) |
| 4 | Plugin `agents/` | Plugin scope |

**Note:** Agents load at session start. If you add a file manually, restart Claude Code or use `/agents` to reload.

## Frontmatter Fields

| Field | Purpose | Values/Notes |
|-------|---------|-------------|
| `name` | Identifier and slash command | Required. Lowercase + hyphens. |
| `description` | Trigger condition for auto-routing | Required. Claude reads this to decide when to delegate. Make it specific. |
| `tools` | Tool allowlist | `Read, Write, Edit, Bash, Glob, Grep`, etc. |
| `disallowedTools` | Tool denylist | Block specific tools the agent shouldn't use. |
| `model` | Model selection | `opus`, `sonnet`, `haiku`, `inherit` |
| `permissionMode` | Autonomy level | `default`, `acceptEdits`, `dontAsk`, `bypassPermissions`, `plan` |
| `maxTurns` | Loop cap | Integer. Prevents runaway execution. |
| `skills` | Preloaded skill content | Injects full skill content into context. |
| `mcpServers` | MCP server access | Restrict which MCP servers are available. |
| `hooks` | Lifecycle event triggers | `PreToolUse`, `PostToolUse`, `SubagentStop`, etc. |
| `memory` | Persistent memory scope | `user`, `project`, `local` |
| `background` | Run as background task | `true` / `false` |
| `isolation` | Isolated git worktree | `worktree` for safe experimentation. |

## Model Selection Guide

| Model | Best For | Tradeoffs |
|-------|----------|-----------|
| **Opus** | Architecture, orchestration, deep debugging, security review, complex reasoning, Team Lead role | Slowest, most expensive, highest quality |
| **Sonnet** | Daily-driver implementation, standard code review, test generation, refactoring, most everyday tasks | Balanced speed/quality/cost |
| **Haiku** | Codebase exploration, file searching, summarizing, commit messages, lightweight triage, formatting | Fastest, cheapest, lower reasoning ceiling |

**Rules of thumb:**
- Orchestrator / Planner: Opus
- Builder / Implementation: Sonnet
- Code Reviewer: Opus (needs nuanced judgment)
- QA / Test Runner: Sonnet
- Formatting / Mechanical: Haiku
- Documentation: Sonnet
- Exploration / Search: Haiku
- Deep debugging: Opus

## Permission Modes

| Mode | Behavior | Risk Level |
|------|----------|------------|
| `default` | Standard interactive prompts for approval | Low |
| `acceptEdits` | Auto-approves file changes | Medium |
| `dontAsk` | Minimal interruptions | Medium-High |
| `bypassPermissions` | Total autonomy | **Dangerous** |
| `plan` | Read-only. Cannot write or execute. | Safe |

**Best practice:** Use `plan` for exploration and architecture agents. Use `default` or `acceptEdits` for builders. Reserve `bypassPermissions` for fully trusted, well-tested pipelines only.

**Note:** If the parent session uses `bypassPermissions`, it overrides the subagent's more restrictive permission mode.

## Memory Systems

There are two separate memory systems. Don't confuse them.

### A) Auto Memory (Project Memory for Claude Code Sessions)

- Location: `~/.claude/projects/<project>/memory/`
- Entrypoint: `MEMORY.md`
- First 200 lines of `MEMORY.md` are loaded each session. Push overflow into topic files.
- Toggle via `/memory`, settings, or env var.

### B) Agent Memory (Subagent-Specific Persistent Memory)

- Enabled via `memory: user|project|local` in frontmatter.
- Gives the agent its own persistent directory.
- Injects first 200 lines of agent's `MEMORY.md` plus curation instructions.

| Scope | Location | Best For |
|-------|----------|----------|
| `user` | `~/.claude/agent-memory/<agent>/` | Personal preferences, cross-project standards |
| `project` | `.claude/agent-memory/<agent>/` | Project-specific conventions, patterns, decisions |
| `local` | `.claude/agent-memory-local/<agent>/` | Temporary working state, testing new configs |
| None | N/A | Stateless utility agents |

### Memory Seeding Template

```markdown
# Project: [Name]

## Architecture
- Framework: [e.g., Next.js 14 with App Router]
- Database: [e.g., PostgreSQL with Prisma ORM]
- Key patterns: [e.g., Server components by default]

## Conventions
- File naming: [e.g., kebab-case for files, PascalCase for components]
- Testing: [e.g., Vitest for unit, Playwright for e2e]
- Error handling: [e.g., Result type pattern, no throwing in business logic]

## Known Issues
- [Issue 1 and workaround]

## Decisions Log
- [Date]: Chose X over Y because [reason]
```

## CLAUDE.md Interaction

- `CLAUDE.md` is the project-level instruction file loaded into every session automatically.
- Agents inherit CLAUDE.md context. Agent instructions layer on top.
- If there's a conflict, agent instructions take precedence.
- `CLAUDE.md` supports `@path/to/import` includes.
- For larger projects, split rules into `.claude/rules/` directory with YAML frontmatter `paths` fields for pattern-scoped rules (e.g., `paths: ["src/api/**/*.ts"]`).

**Critical insight:** Every subagent reads CLAUDE.md independently on initialization. Vague or contradictory rules in CLAUDE.md are amplified exponentially across all agents. Keeping CLAUDE.md rigorously defined is the prerequisite for all agent orchestration.

## MCP Server Integration

Agents can access external tools via MCP servers. Common integrations:
- **Design-to-Code:** Figma MCP for reading designs and generating components.
- **Issue Tracking:** Linear, Jira, GitHub MCP for reading/updating tickets.
- **Database:** PostgreSQL, Dataverse MCP for schema discovery and data validation.
- **Observability:** Sentry MCP for pulling stack traces and error context.
- **Filesystem Sandboxing:** `@modelcontextprotocol/server-filesystem` to restrict agent file access to specific directories.

**Configuration:** MCP servers are set at project or user level in Claude Code settings. Use the `mcpServers` frontmatter field in agent definitions to restrict which servers a specific agent can access.
