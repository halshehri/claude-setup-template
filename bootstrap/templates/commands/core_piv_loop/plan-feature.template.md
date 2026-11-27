---
description: Create a comprehensive feature plan with deep codebase analysis and research
argument-hint: "<feature-description | path-to-PRD-section>"
allowed-tools: Read, Write, Glob, Grep, Bash(git:*), WebSearch, WebFetch, Agent
---

# Plan Feature

## Feature: $ARGUMENTS

## Mission

Transform a feature request (or a PRD section) into a **comprehensive implementation plan** through systematic codebase analysis, external research and strategic planning.

**Core Principle**: No code in this phase. The plan must enable **one-pass implementation** by an agent that starts in a **cleared session** and knows nothing except this plan.

**Key Philosophy**: Context is King. The plan carries ALL information needed: patterns, mandatory reading, documentation, gotchas, validation commands.

**Scope check**: one plan must be executable in one session. If the feature needs more than ~15 step-by-step tasks or touches more than ~3 services, stop and propose a split into smaller plans before going further.

## Planning Process

### Phase 1: Feature Understanding

- Extract the core problem being solved and the user value
- If `$ARGUMENTS` is or references a PRD (`.claude/PRD.md` or a section of it), read it fully: it is the source of truth
- Feature type: New Capability | Enhancement | Refactor | Bug Fix
- Complexity: Low | Medium | High
- Map affected services and components

Write or refine the user story:

```
As a <type of user>
I want to <action/goal>
So that <benefit/value>
```

### Phase 2: Codebase Intelligence Gathering

Use subagents in parallel when the codebase is large.

**1. Structure**: languages, frameworks, runtime versions; service boundaries and integration points; config and build files.

**2. Patterns**: similar implementations already in the codebase; naming, file organisation, error handling, logging; anti-patterns to avoid; rules in root and `{service}/CLAUDE.md`.

**3. Dependencies**: libraries relevant to the feature, how they are wired (imports, config), their versions; docs in `docs/`, `.claude/reference/` or `.agents/reference/`.

**4. Testing**: test framework and layout, a similar test to mirror, unit vs integration split, coverage standards.

**5. Integration points**: files to update, files to create and where, router/API registration, DB models and migrations, auth patterns.

**Clarify ambiguities (STOP here if needed):**

- If anything is unclear, contradictory, or missing in the requirement or PRD, **ask the user before you continue**. Do not guess.
- Get implementation preferences (libraries, approaches) and resolve architectural decisions now.

### Phase 3: External Research

- Current library versions, official docs with section anchors
- Common gotchas, known issues, breaking changes
- Security and performance considerations for this stack

```markdown
## Relevant Documentation
- [Library Docs](https://example.com/docs#section)
  - Section: <what>
  - Why: <needed for X>
```

### Phase 4: Deep Strategic Thinking

Think hard about:

- How the feature fits the existing architecture; order of operations
- **What could go wrong**: edge cases, race conditions, partial failures, empty/huge inputs, permissions
- How it will be tested comprehensively
- Performance, security, backward compatibility
- Alternatives considered, with the reason for the choice

### Phase 5: Write the Plan

Save to `.agents/plans/{kebab-case-feature-name}.md` using this template:

```markdown
# Feature: <feature-name>

Validate the documentation and codebase patterns below before implementing.
Pay special attention to names of existing utils, types and models. Import from the right files.

## Feature Description
<What it is, its purpose and value>

## User Story
As a <user> I want to <action> so that <benefit>

## Problem Statement
<The specific problem>

## Solution Statement
<The approach and why it solves the problem>

## Feature Metadata
**Type**: <New Capability | Enhancement | Refactor | Bug Fix>
**Complexity**: <Low | Medium | High>
**Affected Services**: <list>
**Dependencies**: <libraries or services>
**Source requirement**: <PRD path and section, or "user request">

---

## CONTEXT REFERENCES

### Codebase Files — YOU MUST READ THESE BEFORE IMPLEMENTING
- `path/to/file` (lines 15-45) - Why: pattern for X to mirror
- `path/to/model` (lines 100-120) - Why: model structure to follow
- `path/to/test` - Why: test pattern

### New Files to Create
- `path/to/new_service` - <purpose>
- `tests/path/to/test_new_service` - <purpose>

### Documentation — READ BEFORE IMPLEMENTING
- [Doc](https://example.com/doc#section) - Why: <reason>

### Patterns to Follow
<Actual code excerpts from this project>
**Naming:** ...
**Error handling:** ...
**Logging:** ...

---

## IMPLEMENTATION PLAN

### Phase 1: Foundation
<schemas, types, interfaces, config>

### Phase 2: Core Implementation
<business logic, services, endpoints, models>

### Phase 3: Integration
<routers, registration, config, middleware>

### Phase 4: Testing & Validation
<unit, integration, edge cases, acceptance>

---

## STEP-BY-STEP TASKS

Execute every task in order, top to bottom. Each task is atomic and independently testable.
Keywords: CREATE, UPDATE, ADD, REMOVE, REFACTOR, MIRROR.

### {ACTION} `{target_file}`
- **IMPLEMENT**: <specific detail>
- **PATTERN**: <file:line to mirror>
- **IMPORTS**: <required imports>
- **GOTCHA**: <constraint or trap to avoid>
- **VALIDATE**: `<non-interactive command>`

<Continue with all tasks in dependency order...>

---

## TESTING STRATEGY

### Unit Tests
<scope, fixtures and assertions following existing test patterns>

### Integration Tests
<scope>

### Edge Cases
<every specific edge case that must have a test>

---

## VALIDATION COMMANDS

Run every command; zero regressions, 100% feature correctness.

### Level 1: Syntax & Style
<lint / format / type-check per service>

### Level 2: Unit Tests
<command per service>

### Level 3: Integration Tests
<command>

### Level 4: Manual Validation
<API calls, UI steps>

### Level 5: Additional (optional)
<MCP or extra CLI checks>

---

## ACCEPTANCE CRITERIA
- [ ] Every requirement in the source requirement is implemented
- [ ] All validation commands pass with zero errors
- [ ] Edge cases above are tested
- [ ] Code follows project conventions and patterns
- [ ] No regressions in existing functionality
- [ ] Documentation updated (if applicable)

## REQUIREMENT TRACE
| Requirement (PRD line/section) | Task(s) | Test(s) |
|---|---|---|

## OPEN QUESTIONS
<Must be empty before execution. Anything listed here goes back to the user.>

## NOTES
<design decisions, trade-offs, alternatives rejected>
```

### Phase 6: Self-Check Against the Requirement

Before reporting, re-read the source requirement (PRD section or request) and the plan side by side:

- **Gaps**: every requirement has a row in REQUIREMENT TRACE with a task and a test
- **Contradictions**: the plan never conflicts with the requirement, CLAUDE.md, or itself
- **Inventions**: nothing in the plan that the requirement didn't ask for (or it is justified in NOTES)
- **No Prior Knowledge Test**: an agent in a fresh session can execute it using only this plan
- Every task has an executable VALIDATE; every PATTERN has file:line

Fix what you find. Anything you cannot resolve goes to OPEN QUESTIONS and is asked to the user.

## Report

- Summary of feature and approach
- Full path to the plan file
- Complexity, key risks
- Self-check result (gaps / contradictions / inventions found and fixed)
- **Confidence score: #/10** for one-pass success

Then tell the user:

> Plan created at `.agents/plans/{name}.md`. Review it (OPEN QUESTIONS must be empty), then run `/clear` and `/core_piv_loop:execute .agents/plans/{name}.md` in the cleared session.
