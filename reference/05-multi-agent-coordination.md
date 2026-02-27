# Multi-Agent Coordination

## File-Based Handoff Protocol

Since standard subagents can't message each other directly, use file-based handoffs:

1. Agent A writes output to a known path (e.g., `/tmp/agent-a-output.md`).
2. Agent B's instructions say "Read `/tmp/agent-a-output.md` for input."
3. Agent B writes to `/tmp/agent-b-output.md`.
4. Continue the chain.

**For long sessions:** When context bloats, instruct the current agent to write a `HANDOFF.md` summarizing what worked, what failed, and exact next steps. Terminate the session and start a fresh agent pointed at `HANDOFF.md`. This resets the context window while preserving progress.

## Manual Chaining (You as Orchestrator)

```
/agent:planner "Build user authentication with OAuth"
[planner outputs implementation plan]
/agent:builder "Implement phase 1 from the plan above"
[builder implements]
/agent:qa "Run tests on the auth changes"
[QA reports results]
```

This is the simplest and most reliable multi-agent pattern. You maintain full control over sequencing, and you can adjust the plan between steps.

## Preventing Self-Evaluation

**The core rule:** The agent that writes code must never be the agent that approves it.

**Implementation:**
- Builder agent has `tools: Read, Write, Edit, Bash, Glob, Grep`.
- Verifier agent has `tools: Read, Bash, Glob, Grep` (no Write/Edit).
- Verifier returns only: `APPROVED` or `REJECTED` with evidence.
- The "karen" pattern (darcyegb/ClaudeCodeAgents) takes this further: it assumes output is wrong by default and forces consultation with validator agents before declaring anything done.

## Controlling Agent Delegation

To prevent "agent explosion" where agents recursively spawn other agents:
- Use `Task(subagent-name)` in the tools denylist to block specific subagent types.
- Use `--disallowedTools "Task(Explore)"` via CLI to block at runtime.
- Set `maxTurns` as a hard cap on execution cycles.

## Agent Teams (Experimental)

Enabled via `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Provides:
- A Team Lead session coordinating parallel Teammate instances.
- Shared task lists at `.claude/tasks/`.
- Inter-agent Mailbox at `.claude/teams/<team_id>/inbox/`.
- Five core tools: `TeamCreate`, `TaskCreate`, `TaskUpdate`, `SendMessage`, `TeamDelete`.

**Best for:** True parallel execution, competing hypotheses debugging, multi-dimensional code reviews (security + performance + test coverage simultaneously).

**Note:** This is experimental. For most workflows, sequential subagent calls with file-based handoffs are more reliable and predictable.

## Compact Mode Between Agent Calls

Use `/compact` between agent invocations to summarize conversation history and free up context window space. This is critical for long multi-agent pipelines.

## HANDOFF.md Template

When a session gets long and context is degrading, have the agent write this before terminating:

```markdown
# Handoff: [Task Name]
Date: [timestamp]

## What Was Accomplished
- [completed item 1]
- [completed item 2]

## What Failed and Why
- [failure 1]: [root cause]

## Current State
- [file 1]: [status]
- [file 2]: [status]

## Exact Next Steps
1. [next step 1]
2. [next step 2]

## Key Decisions Made
- [decision]: [rationale]

## Open Questions
- [question that needs resolution]
```

The next agent's instructions should include: "Read HANDOFF.md before starting any work."
