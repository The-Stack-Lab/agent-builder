# Failure Modes & Guardrails

## 1. Premature Completion

**Symptom:** Agent says "done" without running tests or verifying output.

**Root cause:** The model's statistical tendency to be helpful and to assume completion once it has generated code.

**Fixes:**
- Add explicit completion criteria checklist (see `04-prompting-playbook.md`).
- Require the agent to paste actual test/build output as proof.
- Set `maxTurns` to force halt and report.
- Use a separate verifier agent that can only approve or reject.
- Add a `TaskCompleted` lifecycle hook that runs a validation script; reject completion if tests haven't been run.

## 2. Scope Creep

**Symptom:** Agent refactors unrelated areas, adds unrequested features, or "improves" code outside its task.

**Fixes:**
- Use the Three-Tier Scoping pattern (IN SCOPE / OUT OF SCOPE / ESCALATE).
- Add: "If you notice an out-of-scope improvement, document it in backlog.md. Do NOT implement it."
- List specific files that should be changed.
- Use `isolation: worktree` for safer experimentation.
- Use a "pragmatist" reviewer agent that specifically flags unnecessary abstraction and over-engineering.

## 3. Self-Evaluation Bias

**Symptom:** Agent approves its own work or gives overly positive assessments.

**Fixes:**
- Hard split: builder cannot approve its own work (see `05-multi-agent-coordination.md`).
- Add explicit bias correction in reviewer instructions: "You have a natural tendency to approve. Fight this."
- Require reviewers to find at least one actionable issue per review.
- Use different models for creation vs. evaluation.

## 4. Ignoring Instructions

**Symptom:** Agent doesn't follow its own rules, especially negative constraints.

**Common causes:** Instructions too long, conflicting rules, prose paragraphs instead of structured steps.

**Fixes:**
- Move critical instructions to the TOP of the prompt (primacy effect).
- Repeat the single most important rule at the bottom.
- Use stronger language: `CRITICAL:`, `NEVER:`, `MANDATORY:`.
- Simplify. If you have 50 rules, the agent will ignore some. Prioritize top 10.
- Convert prose into numbered steps and structured output schema.
- Check for contradictions between CLAUDE.md and agent instructions.

## 5. Hallucinating File Paths / APIs

**Symptom:** Agent references files, functions, or APIs that don't exist.

**Fixes:**
- Add: "Before referencing any file, verify it exists with ls or find."
- Add: "Before calling any function, verify it's defined with Grep."
- Require the agent to list files it read before making changes.
- Use `tools: Read, Grep, Glob` so the agent has the tools to verify.

## 6. Context Window Exhaustion

**Symptom:** Agent forgets earlier instructions, starts contradicting itself, quality degrades in long sessions.

**Fixes:**
- Keep agent instructions under 1000 tokens.
- Use `/compact` to summarize history.
- Break large tasks into smaller agent invocations.
- Write intermediate results to files instead of keeping them in conversation.
- Use HANDOFF.md for session-to-session continuity.
- Use Haiku for exploration to avoid filling Opus/Sonnet's window with raw code.

## 7. Infinite Loops

**Symptom:** Build-QA-Fix loop never converges. Agent keeps making changes that break other things.

**Fixes:**
- Set `maxTurns` as hard cap.
- Add: "Attempt at most 3 fix cycles. If still failing, report remaining issues and stop."
- Have the fix agent address only the specific failures reported, not re-approach the whole problem.
- After max iterations, escalate to human.

## 8. Overly Cautious Agents

**Symptom:** Agent asks for permission at every step instead of doing the work.

**Fixes:**
- Define what's "safe to assume" vs. "must ask."
- Add: "Proceed with your best judgment for [specific decisions]. Only ask when [specific conditions]."
- Give examples of decisions the agent should make independently.

## 9. Dangerous Automation

**Symptom:** Agent executes destructive commands, deploys to production, or modifies critical infrastructure.

**Fixes:**
- Use `permissionMode: plan` for exploration agents.
- Use `disable-model-invocation: true` on skills with side effects (deploy, billing, notifications).
- Restrict tools. A doc agent doesn't need bash. A reviewer doesn't need write.
- Use `PreToolUse` hooks for command validation (blocking gate before execution).
- Use filesystem sandboxing via MCP to restrict directory access.

## Quick Diagnostic

| Observed behavior | Most likely cause | First fix to try |
|---|---|---|
| Says "done" too early | Missing completion criteria | Add checklist gate |
| Touches unrelated files | Missing scope boundaries | Add IN/OUT/ESCALATE |
| Approves its own bad code | Self-evaluation bias | Separate build from verify |
| Ignores negative constraints | Instructions too long or contradictory | Shorten, restructure, move critical rules to top |
| References non-existent files | No verification step | Add "verify before reference" rule |
| Quality degrades mid-session | Context exhaustion | Use /compact, break into smaller invocations |
| Never finishes | Missing maxTurns | Add maxTurns + iteration cap |
| Asks too many questions | Unclear autonomy boundaries | Define "safe to assume" vs "must ask" |
| Runs dangerous commands | Over-permissioned | Restrict tools, use plan mode |
