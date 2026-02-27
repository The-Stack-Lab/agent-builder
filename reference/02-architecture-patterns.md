# Architecture Patterns

## 1. Single Agent (Solo Specialist)

**When to use:** Linear, short-horizon tasks where one role is sufficient. Writing a unit test, formatting a document, generating commit messages, running a linter.

**Structure:** User invokes one agent, it does the work, returns results.

**Limitations:** No separation of creation and evaluation. If the task requires both building and verifying, this pattern will produce self-approved work.

## 2. Orchestrator + Specialists (Most Common)

**When to use:** Any task complex enough to need multiple perspectives or skill sets. This is the default pattern for serious work.

**Structure:**
```
┌──────────────┐
│ Orchestrator  │  (Opus or user-as-orchestrator)
│   (Planner)   │
└──────┬───────┘
       │
  ┌────┼────┬────────┐
  ▼    ▼    ▼        ▼
┌────┐┌────┐┌──────┐┌────┐
│Build││ QA ││Review││Docs│  (Sonnet/Haiku)
└────┘└────┘└──────┘└────┘
```

**How it works:**
1. User gives task to orchestrator (or acts as orchestrator themselves).
2. Orchestrator breaks task into sub-tasks.
3. Orchestrator invokes specialist agents in sequence.
4. Each specialist writes output to files.
5. Orchestrator reads outputs and routes next steps.

**Key rule:** The orchestrator should NEVER implement code itself. It plans and delegates only.

## 3. Build-Review Loop

**When to use:** Any code changes that need quality validation. Prevents the "grading your own homework" problem.

**Structure:**
```
┌───────┐    ┌──────────┐
│Builder │───>│ Reviewer  │  (iterate until approved)
│(Sonnet)│<───│  (Opus)   │
└───────┘    └──────────┘
```

**Key:** The builder and reviewer MUST be different agents, ideally on different models. The reviewer has explicit criteria and is instructed to fight its natural tendency to approve.

## 4. Build-QA-Fix Loop

**When to use:** When you want automated test-driven iteration without human intervention between cycles.

**Structure:**
```
┌───────┐    ┌────┐    ┌───────┐
│Builder │───>│ QA │───>│ Fixer │  (loop until QA passes or max 3 cycles)
└───────┘    └──┬─┘    └───┬───┘
                │          │
                └──────────┘
```

**Key guardrail:** Cap iterations at 3. If still failing after 3 fix cycles, the fixer escalates to the user with remaining issues listed. Without this cap, agents enter infinite loops.

## 5. Sequential Pipeline

**When to use:** Well-defined workflows where each stage has clear inputs, outputs, and handoff criteria.

**Structure:** Plan → Build → Test → Review → Document → Done

Each stage writes its output to a known file location. The next stage reads it. This is the "spec-driven" pattern used in production by feiskyer/claude-code-settings.

## 6. Competing Hypotheses (Agent Teams)

**When to use:** Complex, deeply rooted bugs where a single agent might anchor on the wrong hypothesis. Requires experimental Agent Teams feature (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`).

**Structure:** Team Lead spawns 3-5 teammates, each investigating a different hypothesis. They use `SendMessage` to challenge each other's theories. The Lead synthesizes the consensus.

**Note:** This is an experimental feature. The basic pattern (multiple focused agents attacking the same problem from different angles) can be approximated with sequential subagent calls even without Agent Teams.

## 7. Parallel Fan-Out

**When to use:** Tasks that decompose into independent sub-tasks (multi-file review, feature-per-module implementation).

**Limitation:** Standard Claude Code subagents run sequentially. True parallelism requires Agent Teams or external orchestration (tmux, scripts). However, the logic of "decompose → delegate → merge" works even with sequential execution.

## Choosing a Pattern

| Situation | Pattern |
|-----------|---------|
| Simple, one-step task | Single Agent |
| Multi-step feature build | Orchestrator + Specialists |
| Any code change needing validation | Build-Review Loop |
| Automated iteration on failing tests | Build-QA-Fix Loop |
| Well-defined multi-stage workflow | Sequential Pipeline |
| Deep, multi-hypothesis debugging | Competing Hypotheses |
| Independent sub-tasks across files | Parallel Fan-Out |
| You want maximum control | Manual chaining (you as orchestrator) |
