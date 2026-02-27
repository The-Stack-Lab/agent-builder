# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

A working reference system for designing, creating, configuring, and optimizing Claude Code `/agents` (sub-agents). No build tools, no tests, no application code — this is a knowledge base of Markdown files used every time a new agent is built.

## Project Structure

- `reference/` — Knowledge base (8 numbered files covering principles through cheat sheet)
- `templates/` — Copy-paste ready agent configs: `builder`, `code-reviewer`, `orchestrator`, `qa-agent`, `researcher`, `writer`
- `my-agents/` — Custom agent configs stored as `agent-name.md`

## Core Principles (Always Apply)

1. **Single responsibility.** Each agent does one thing well.
2. **Never let agents grade their own homework.** Separate build from verify. Always.
3. **Explicit over implicit.** Tell agents what to do, what NOT to do, when to stop, what output looks like, and what "done" means.
4. **Minimize context, maximize signal.** Keep instructions under 1000 tokens. Aim for 300-600.
5. **File system as shared memory.** Agents communicate through files, not conversation history.
6. **Fail loudly.** Agents that stop and ask beat agents that silently assume.

## Agent Prompt Skeleton (Every Agent Gets This Structure)

```
Role → Scope Boundaries (IN/OUT/ESCALATE) → Workflow Steps → Hard Constraints →
Evidence Requirements → Output Format → Completion Criteria → When to Stop and Ask
```

## Workflow: Building a New Agent

1. Start from a template in `templates/` (pick the closest role).
2. Write the description using the routing formula in `reference/04-prompting-playbook.md`: `[Role] for [domain]. Use when [trigger]. Do NOT use for [exclusions].`
3. Write instructions following the prompt skeleton above. Full skeleton with examples is in `reference/04-prompting-playbook.md`.
4. Choose model using the guide in `reference/03-configuration-reference.md` (Opus for orchestration/review/debugging, Sonnet for implementation/QA/docs, Haiku for exploration/formatting).
5. Set frontmatter fields — all available fields documented in `reference/03-configuration-reference.md`.
6. Check `reference/06-failure-modes.md` before finalizing — verify the agent isn't vulnerable to premature completion, scope creep, self-evaluation bias, or hallucination.
7. Save finished config in `my-agents/agent-name.md`.

## Architecture Patterns (reference/02-architecture-patterns.md)

- **Single Agent** — one-step tasks
- **Orchestrator + Specialists** — default for complex work; orchestrator plans, never implements
- **Build-Review Loop** — builder (Sonnet) + reviewer (Opus), different agents, ideally different models
- **Build-QA-Fix Loop** — automated iteration, cap at 3 cycles or escalate
- **Sequential Pipeline** — plan → build → test → review → document, file-based handoffs
- **Competing Hypotheses** — experimental Agent Teams for multi-hypothesis debugging
- **Manual Chaining** — you as orchestrator, invoking `/agent:planner` → `/agent:builder` → `/agent:qa` → `/agent:reviewer`

## Rules for This Project

- When building a new agent, follow the workflow above. Always check failure modes before finalizing.
- When writing agent instructions, follow the skeleton in `reference/04-prompting-playbook.md`.
- When choosing a model, check the model selection guide in `reference/03-configuration-reference.md`.
- Store finished agent configs in `my-agents/` with the naming convention `agent-name.md`.
- Never duplicate CLAUDE.md content inside agent instructions. Agents inherit CLAUDE.md automatically.
- Agent files are Markdown with YAML frontmatter. The body is the system prompt. Format documented in `reference/03-configuration-reference.md`.

## Quick Navigation

- Design principles: `reference/01-design-principles.md`
- Architecture patterns: `reference/02-architecture-patterns.md`
- Configuration (models, memory, permissions, frontmatter): `reference/03-configuration-reference.md`
- Prompting (templates, negative constraints, anti-hallucination): `reference/04-prompting-playbook.md`
- Multi-agent coordination (handoffs, sequencing, preventing self-eval): `reference/05-multi-agent-coordination.md`
- Failure modes and fixes: `reference/06-failure-modes.md`
- Real-world examples and production configs: `reference/07-real-world-examples.md`
- Cheat sheet (one-page quick reference): `reference/08-cheat-sheet.md`
