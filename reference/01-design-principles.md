# Agent Design Principles

These six principles apply to every agent you build. Violating any of them is the root cause of most agent failures.

## 1. Single Responsibility

Each agent does one thing well. The more focused the agent, the better it follows instructions and the less it hallucinates.

**Why it matters:** A "do everything" agent (build, test, review, deploy) will do all of those poorly. Its instructions become long and conflicting, and the model's attention spreads thin across competing objectives.

**Example:**
- Good: "QA Agent that runs test suites, checks for regressions, and reports failures in structured format."
- Bad: "Agent that builds features, tests them, reviews the code, and deploys."

## 2. Never Let Agents Grade Their Own Homework

The agent that builds something must never be the agent that evaluates it. Separate creation from verification with different agents and ideally different models.

**Why it matters:** This is the single most common failure in multi-agent setups. An agent that writes code and then checks its own work will almost always approve it. It hallucinates successful test outputs, misreads error logs, and declares "done" prematurely. All four research sources flag this as the critical anti-pattern.

**Example:**
- Builder agent (Sonnet) writes code and runs basic tests.
- Verifier agent (separate Sonnet or Opus instance) re-runs tests, checks diffs against requirements, and returns APPROVED or REJECTED with evidence.
- The builder never sees the word "approved" unless the verifier says it.

## 3. Explicit Over Implicit

Tell agents exactly what to do, what NOT to do, when to stop and ask, what the output looks like, and what "done" means.

**Why it matters:** Subagents receive only their own system prompt, not the full Claude Code system prompt. If you don't explicitly give a subagent what it needs (what to read, how to decide, what to output, what counts as done), it will guess. And guessing is where hallucination, scope creep, and premature completion come from.

**Example:**
```
# You are NOT done until ALL of the following are true:
1. All specified files have been created/modified
2. All tests pass (run them and paste output)
3. No TypeScript/linting errors (run checks and paste output)
4. The output matches the requested format exactly
If ANY of these are not met, continue working. Do not say "done."
```

## 4. Minimize Context, Maximize Signal

Every token in an agent's instructions competes for attention. Keep instructions tight, structured, and high-signal. Aim for 300-600 tokens of instructions. Never exceed 1000 tokens.

**Why it matters:** Performance degrades as context fills. Long, rambling instructions get partially ignored. Shorter, structured instructions get followed reliably. This is Anthropic's own guidance from their best-practices documentation.

**Practical tips:**
- Don't duplicate CLAUDE.md content in agent instructions (agents inherit it).
- Use file references ("Read the spec in /docs/spec.md") instead of pasting full specs inline.
- Use Explore/Haiku agents for codebase scanning, and pass only the synthesized summary to the Implementation/Opus agent.

## 5. File System as Shared Memory

Agents don't talk to each other directly (outside of experimental Agent Teams). Use the file system as the inter-agent communication layer.

**Why it matters:** Each agent invocation is a fresh context window. Without a shared communication medium, context is lost between agents. Files provide a durable, structured way to pass context.

**Example:**
- Agent A writes a structured report to `/tmp/review-output.md`.
- Agent B's instructions say "Read `/tmp/review-output.md` for input."
- For long-running work, write HANDOFF.md files that summarize what worked, what failed, and exact next steps. A fresh agent reads the handoff to resume with a clean context window.

## 6. Fail Loudly

Design agents to surface problems rather than paper over them. An agent that silently makes assumptions is worse than one that stops and says "I need clarification."

**Why it matters:** Silent assumptions compound. An agent that guesses at an ambiguous requirement and proceeds will build the wrong thing, pass its own QA, and deliver broken output. An agent that stops and asks costs one clarification round but gets the right outcome.

**Example:**
```
# Handling Ambiguity
When requirements are unclear:
- List what you understand
- List what is ambiguous
- Propose your interpretation
- Ask for confirmation BEFORE proceeding
Do NOT silently fill in gaps with assumptions.
```
