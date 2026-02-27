# Real-World Examples

Production configurations and patterns from public repos and practitioner reports.

## feiskyer/claude-code-settings (Production Agent Suite)

The most comprehensive public example of a mature agent ecosystem. Demonstrates:
- `pr-reviewer`: Analyzes PRs against security and performance metrics with strict verification checklists.
- `github-issue-fixer`: Reads an issue ticket, maps relevant files, generates a localized fix.
- `ui-engineer`: Instructed on modern frontend standards, restricted from backend modifications.
- `deep-reflector` and `insight-documenter`: Knowledge management agents that analyze completed sessions and record technical breakthroughs to MEMORY.md.
- 7-phase spec-driven development lifecycle where an Initializer agent builds a requirement document and an Executor processes tasks sequentially, logging to progress.md.

**Key takeaway:** The spec-driven pipeline (Initializer → Executor → progress.md) is the most mature public example of sequential agent coordination.

## darcyegb/ClaudeCodeAgents ("Karen" Pattern)

Direct answer to "agents grading their own homework." Key agents:
- `karen` (reality-check orchestrator): Forces independent validation. Assumes output is wrong by default. Requires severity-tagged gap lists.
- `Jenny` (verification agent): Examines actual codebase, never relies on reports. Cites file paths and line numbers as evidence.
- `task-completion-validator`: Strict approval/rejection output. Returns only APPROVED or REJECTED with evidence.

**Key takeaway:** The "assume wrong by default" mindset for validators produces dramatically better catch rates than neutral reviewers.

## VoltAgent/awesome-claude-code-subagents (Frontend Developer)

Structured agent with "context-manager" handshake and phased workflow:
- Strong description for routing: specifies when to use AND when not to use.
- Explicit workflow phases (Context Discovery → Development Execution → Handoff and Documentation).
- Progress update schema baked into the prompt.

**Key takeaway:** The phased workflow with explicit handoff documentation is a clean pattern for any specialist agent that participates in a larger pipeline.

## wshobson/agents (Terraform Specialist)

Opus-tier deep specialist for infrastructure:
- Heavy domain checklisting for state security and governance.
- Model: Opus (for high-risk infra decisions).
- Demonstrates that specialist agents in narrow domains outperform generalists.

**Key takeaway:** High-risk domains (infra, security, payments) justify Opus cost because the consequence of errors is severe.

## Trail of Bits (Hook-Based Security)

The `trailofbits/claude-code-config` repository demonstrates advanced lifecycle hooks:
- `PreToolUse` hooks that intercept and validate agent intent before execution (blocking gate).
- `PostToolUse` hooks for audit logging (non-blocking).
- Critical distinction: PreToolUse is blocking (can cancel the action). PostToolUse is non-blocking (action already happened).

**Key takeaway:** Hooks are the most reliable guardrail for dangerous automation because they're programmatic, not prompt-based. The agent can't talk its way past a hook.

## Tactical Production Patterns

From practitioner field reports:
- **tmux integration:** Split-pane visibility for monitoring multiple agents simultaneously.
- **E2B agent sandboxes:** Secure execution environments for untrusted agent code.
- **Color-coded terminals:** Purple for business logic, blue for coding tasks. Visual organization reduces operator confusion.
- **Multimodal inputs:** Voice via Whisper combined with automated screenshot contextualization.
- **"Boardroom" debates:** Virtual personas of tech leaders debating architecture, implementing the Competing Hypotheses pattern for business logic decisions.

## Patterns Worth Replicating

| Pattern | Source | Why it works |
|---------|--------|-------------|
| Spec-driven pipeline with progress.md | feiskyer | Creates audit trail, prevents scope drift |
| "Assume wrong" validator | darcyegb | Catches more issues than neutral reviewers |
| Phased workflow with handoff docs | VoltAgent | Clean context transfer between agents |
| Domain-specific checklists on Opus | wshobson | High-risk decisions get high-capability model |
| PreToolUse blocking hooks | Trail of Bits | Programmatic guardrails can't be talked past |
| HANDOFF.md for session continuity | Multiple | Resets context window without losing progress |
