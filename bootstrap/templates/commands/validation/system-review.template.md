---
description: Analyze an implementation against its plan and propose improvements to the PIV process
argument-hint: "<plan-file> <execution-report-file>"
allowed-tools: Read, Write, Glob, Grep, Bash(git log:*), Bash(git diff:*)
---

# System Review

Meta-level analysis of how well the implementation followed the plan, to improve the process that produced it.

**System review is NOT code review.** You are looking for bugs in the process, not in the code.

- Good divergence reveals plan limitations → improve planning
- Bad divergence reveals unclear requirements → improve communication
- Repeated issues reveal missing automation → create commands

## Inputs

- Plan command: `.claude/commands/core_piv_loop/plan-feature.md` (how plans are made)
- Generated plan: `$1` (what was SUPPOSED to happen)
- Execute command: `.claude/commands/core_piv_loop/execute.md` (how execution is guided)
- Execution report: `$2` (what ACTUALLY happened, see its "Divergences from Plan")

## Workflow

1. **Planned approach**: from `$1`, extract planned tasks, architecture, validation and patterns referenced.
2. **Actual implementation**: from `$2`, extract what was built, what diverged, what was hard, what was skipped and why.
3. **Classify each divergence**:
   - **Good ✅**: plan assumed something that didn't exist; a better pattern found; a performance or security issue required a change
   - **Bad ❌**: ignored a plan constraint; new architecture instead of existing patterns; shortcuts adding tech debt; misunderstood requirements
4. **Root cause** of each bad divergence: unclear plan, missing context, missing validation, or a repeated manual step: where and why.
5. **Process improvements**: concrete text to add to CLAUDE.md, plan-feature, execute, or a new command.

## Output

Save to `.agents/system-reviews/{feature-name}-review.md`:

```markdown
# System Review: {feature-name}
- Plan: {$1}
- Execution report: {$2}
- Date: {date}

## Alignment Score: __/10
(10 perfect, all divergences justified · 7-9 minor justified · 4-6 mixed · 1-3 major problematic)

## Divergences
- divergence: ...
  planned: ...
  actual: ...
  reason: ...
  classification: good ✅ | bad ❌
  root_cause: ...

## Pattern Compliance
- [ ] Followed codebase architecture
- [ ] Used documented patterns (CLAUDE.md)
- [ ] Applied testing patterns, edge cases covered
- [ ] Met validation requirements

## Improvement Actions
**CLAUDE.md**: - [ ] <exact text to add>
**plan-feature**: - [ ] <missing step or clarification>
**execute**: - [ ] <validation step>
**New command**: - [ ] `/<name>` for <manual process repeated 3+ times>

## Key Learnings
- Worked well: ...
- Needs improvement: ...
- Next time: ...
```

## Rules

- Be specific: not "plan was unclear" but "plan didn't say which auth pattern to use"
- Focus on patterns: one-off issues aren't actionable
- Every finding comes with the concrete text to add
- Propose only; the user approves changes before any command or CLAUDE.md is edited
