# Quick Reference Cheat Sheet

## Agent Creation Checklist

- [ ] Clear, specific name (lowercase, hyphenated)
- [ ] Description that defines WHEN to trigger (not just what it does)
- [ ] Role definition (who is this agent, one paragraph)
- [ ] Scope boundaries (IN SCOPE / OUT OF SCOPE / ESCALATE)
- [ ] Workflow steps (numbered, explicit)
- [ ] Hard constraints (what it NEVER does)
- [ ] Evidence requirements (file paths, line numbers, command output)
- [ ] Output format (exact schema)
- [ ] Completion criteria (when it's actually done)
- [ ] Clarification triggers (when to stop and ask)
- [ ] Appropriate model selected
- [ ] Memory scope configured
- [ ] Tools scoped to minimum necessary
- [ ] maxTurns set to prevent runaway execution

## Model Selection

| Task | Model |
|------|-------|
| Planning / Architecture | Opus |
| Implementation / Coding | Sonnet |
| Code Review / Critique | Opus |
| QA / Testing | Sonnet |
| Exploration / Search | Haiku |
| Formatting / Mechanical | Haiku |
| Documentation | Sonnet |
| Deep debugging | Opus |

## Memory Scope

| Need | Scope |
|------|-------|
| Project conventions/architecture | `project` |
| Personal preferences/standards | `user` |
| Temporary working state | `local` |
| Stateless utilities | None |

## The 5 Rules That Prevent 90% of Failures

1. **Never let agents grade their own homework.** Separate build from verify.
2. **Tell agents what NOT to do.** Negative constraints prevent more failures than positive instructions.
3. **Require proof of work.** "No claim without Bash output."
4. **Set maxTurns.** Every agent needs a kill switch.
5. **Keep instructions under 1000 tokens.** Shorter prompts get followed. Longer ones get ignored.

## Description Writing Formula

```
[Role] for [specific domain/context]. Use when [specific trigger conditions].
Do NOT use for [things that should go to other agents].
```

## The Universal Prompt Skeleton

```
Role → Scope Boundaries → Workflow Steps → Hard Constraints →
Evidence Requirements → Output Format → Completion Criteria → When to Stop and Ask
```

## Common Manual Chaining Pattern

```
/agent:planner "Describe what you want"
  → reads codebase, outputs phased plan
/agent:builder "Implement phase 1"
  → writes code, runs tests
/agent:qa "Validate the changes"
  → runs full test suite, reports pass/fail
/agent:reviewer "Review the diff"
  → security + quality check, approve or reject
```

## Permission Mode Quick Reference

| Safety need | Mode |
|-------------|------|
| Exploration only | `plan` |
| Normal development | `default` |
| Trusted automation | `acceptEdits` |
| Fully autonomous (dangerous) | `bypassPermissions` |

## When Things Go Wrong

| Problem | First thing to check |
|---------|---------------------|
| Agent says "done" too early | Missing completion criteria |
| Agent touches wrong files | Missing scope boundaries |
| Agent approves bad code | Builder and reviewer are same agent |
| Agent ignores rules | Instructions too long (>1000 tokens) |
| Agent hallucinates paths | Missing "verify before reference" rule |
| Quality degrades over time | Context exhaustion; use /compact |
| Agent loops forever | Missing maxTurns |
