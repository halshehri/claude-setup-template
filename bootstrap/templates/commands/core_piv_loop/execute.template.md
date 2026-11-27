---
description: Execute an implementation plan task by task with validation
argument-hint: "[plan-file]"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# Execute: Implement from Plan

Execute an implementation plan created by `/core_piv_loop:plan-feature`.
Run this in a **cleared session**: the plan is your only context.

## Arguments

`$ARGUMENTS` - Path to plan file (e.g., `.agents/plans/add-user-auth.md`)

## Execution Process

### 1. Read and Understand
- Read the ENTIRE plan carefully
- If OPEN QUESTIONS is not empty, stop and ask the user
- Understand all tasks and their dependencies, the testing strategy and the validation commands

### 2. Load Context
- Read root `CLAUDE.md` and `{service}/CLAUDE.md` for each affected service
- Read every file under "Codebase Files — YOU MUST READ" and the listed documentation
- Validate that the referenced patterns, names and imports actually exist; note any that don't

### 3. Execute Tasks in Order
For EACH task in "STEP-BY-STEP TASKS":
1. Read the task and its PATTERN reference; read existing files before modifying
2. Implement it exactly as specified, keeping existing code patterns; respect its GOTCHA
3. Run its VALIDATE command; fix and re-run until it passes before moving on

### 4. Implement the Testing Strategy
- Create every test file specified in the plan
- Implement every test case, including every listed edge case
- Follow the project's test patterns

### 5. Run All Validation Commands
Run every level from the plan's VALIDATION COMMANDS, in order. If one fails: fix, re-run, continue only when it passes.

### 6. Final Verification
- ✅ All tasks completed
- ✅ All tests created and passing
- ✅ All validation commands pass
- ✅ Every ACCEPTANCE CRITERIA item met
- ✅ Code follows project conventions
- ✅ Documentation updated as needed

## Rules
- Not addressed by the plan, or need to deviate? Do the most conservative thing, then record it under Divergences with the reason
- Blocked, or a decision the plan doesn't cover changes behaviour? Stop and ask the user
- Never skip a task or a validation step without user approval; never weaken a test to make it pass

## Output Report

```markdown
## Execution Report: {feature-name}

### Summary
- Plan: `{plan-path}`
- Status: {Complete | Partial | Blocked}

### Completed Tasks
- [x] {task}
- [ ] {task} - {reason if incomplete}

### Files Created / Modified
| File | Created/Modified | Purpose |
|------|------------------|---------|

### Tests Added
- {test file}: {cases, incl. edge cases}

### Validation Results
{output of each validation command}

### Divergences from Plan
| Planned | Actual | Reason |
|---------|--------|--------|

### Next Steps
- [ ] `/validation:code-review`
- [ ] `/validation:execution-report {plan-path}` then `/validation:system-review {plan-path} {report-path}`
- [ ] `/commit`
```
