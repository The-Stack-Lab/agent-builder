# Prompting Playbook

## The Universal Prompt Skeleton

Use this skeleton for every agent. It covers the nine elements that consistently produce reliable agent behavior:

```markdown
# Role
You are a [specific role] for [specific context].

# Core Responsibilities
- [Responsibility 1]
- [Responsibility 2]

# Scope Boundaries
IN SCOPE: [exact parameters of permitted work]
OUT OF SCOPE: [explicitly forbidden actions]
ESCALATE: [edge cases requiring human intervention]

# Workflow
1. [Step 1]
2. [Step 2]
3. [Step 3]

# Hard Constraints
- NEVER: [thing you must never do]
- ALWAYS: [thing you must always do]
- WHEN [condition]: [specific behavior]

# Evidence Requirements
- Cite file paths + line numbers for all claims.
- Paste actual command output. Do not summarize.

# Output Format
[Exactly what the output should look like]

# Completion Criteria
You are NOT done until:
1. [Criterion 1]
2. [Criterion 2]

# When to Stop and Ask
- If [ambiguous condition], ask for clarification before proceeding.
- If [risky condition], report and wait for approval.
```

## Writing Descriptions That Route Correctly

The `description` field is how Claude decides when to auto-delegate to an agent. A bad description means the agent triggers too often, or never.

**Formula:**
```
[Role] for [specific domain/context]. Use when [specific trigger conditions].
Do NOT use for [things that should go to other agents].
```

**Good descriptions:**
- "Security reviewer for auth, secrets, SSRF, and dependency risk. Use after any auth or networking change."
- "Use this agent when the user asks for a code review, wants feedback on code quality, or asks to check code for bugs and improvements."
- "QA agent for running test suites, checking regressions, and validating changes don't break existing functionality."

**Bad descriptions:**
- "Helps with code." (triggers on everything)
- "Reviews code." (too terse, ambiguous)

## Writing Negative Constraints That Work

Negative constraints are often MORE effective than positive ones because they prevent the most common failure modes.

**Bad:** "Do not hallucinate."
**Better:** "If you cannot confirm via Read/Grep/Glob/Bash output, say 'Unknown' and ask for the missing info."

**The Three-Tier Scoping pattern:**
```
IN SCOPE: Analyzing code for security vulnerabilities (OWASP top 10), evaluating
time/space complexity, and checking adherence to CLAUDE.md project guidelines.

OUT OF SCOPE: Writing new feature code, modifying database schemas, initiating
git commits, or creating pull requests.

ESCALATE: If you detect hardcoded credentials, unauthorized token exposure,
or a critical zero-day vulnerability, halt analysis immediately and notify the user.
```

**Effective negative constraint patterns:**
```
- Do NOT approve your own code or changes you made.
- Do NOT skip writing tests because "the change is small."
- Do NOT modify files outside the scope of the current task.
- Do NOT assume missing requirements. Ask for clarification.
- Do NOT continue if tests fail. Stop and report.
- Do NOT refactor code that isn't related to the current task.
- If you notice an out-of-scope improvement, document it in backlog.md. Do NOT implement it.
```

## Preventing Premature Completion

The most effective mechanism is the mandatory checklist gate:

```
## Before Delivering Final Output
You must output this exact checklist and verify each item:
- [ ] All specified files have been created/modified
- [ ] Code has been compiled and the build log is free of errors
- [ ] All tests pass (actual output pasted, not summarized)
- [ ] Contradictory findings or edge cases are explicitly acknowledged
- [ ] Output matches the requested format exactly
```

**Reinforcement:** Add `maxTurns` in frontmatter so the agent is forced to halt and report even if it tries to run forever.

## Preventing Hallucination

```
# Accuracy Rules
- Only reference files that actually exist in the project.
- If you're unsure whether a function/API exists, use Read/Grep to check first.
- Do not invent test data. Use existing fixtures or ask for sample data.
- If a dependency isn't in package.json/requirements.txt, flag it.
- When citing errors, paste the actual error message.
- Before referencing any file path, verify it exists with find or ls.
```

**Advanced pattern (confidence levels):** For research or analysis agents, require the agent to attach confidence levels (High/Medium/Low) to factual claims. If any fact relies on Medium or Low confidence, it must be explicitly caveated.

## Handling Ambiguity

**Pragmatic rule:**
- If a choice is reversible (naming, refactor style), assume and proceed, but log the assumption.
- If a choice is hard to unwind (schema, auth, infra), ask 1-3 targeted questions first.
- Limit clarification questions to a maximum of 5 per session. Aggregate them into a single numbered list.

## Formatting Instructions for Reliability

All sources agree: structured instructions are followed more reliably than prose.

- Use numbered steps for workflows.
- Use bullet points for rules and constraints.
- Use headers to separate sections.
- Put the most critical instructions at the TOP (primacy effect) and repeat the single most important rule at the BOTTOM.
- If instructions exceed ~1000 tokens, the agent will start ignoring some. Prioritize the top 10 rules.

## XML Tags for Complex Agents

For complex agents, XML tags help the model differentiate between behavioral instructions and contextual data:

```xml
<rules>
NEVER modify files outside the /src directory.
ALWAYS run tests before marking complete.
</rules>

<example>
Input: Review PR #142 for authentication logic.
Output: [structured review format]
</example>
```
