---
name: do-work
description: |
  Autonomous multi-task execution with strict context isolation per task.
  Decomposes complex requests into independent requirement units, executes each in a
  fresh sub-context, and commits per task. Prevents instruction decay so Task 5 gets
  the same quality as Task 1.
metadata:
  author: Hakeem Rashid
  version: 1.0.0
  license: MIT
  category: orchestration
  tags: [multi-task, context-isolation, instruction-decay, autonomous, batch]
sample-prompts:
  - '/do-work create 5 analysis reports for different departments'
  - 'do work: update all README files, create migration guide, draft announcement email'
---

# Do-Work — Context-Isolated Multi-Task Executor

## The Problem It Solves

When Claude Code executes 5+ tasks sequentially in one session, later tasks receive
degraded attention as context accumulates from earlier work. Task 5 gets lower quality
than Task 1 because the model is juggling residual context from Tasks 1-4.

**Do-Work solves this** by decomposing requests into independent requirement units
and executing each in a fresh sub-context.

## When to Use

- Batch artifact creation (multiple reports, emails, analyses)
- Cross-domain work touching unrelated areas
- Any request where Task 5 must match Task 1 quality
- Long session work that would degrade from context pressure

## When NOT to Use

- Single-task requests
- Tightly coupled iterative work on one document
- Quick lookups or status checks

## Execution Protocol

### Step 1: DECOMPOSE

Parse the request into independent task units. Create numbered requirement files:

**Location**: `.claude/temp/requirements/REQ-001.md`, `REQ-002.md`, etc.

```markdown
# REQ-{NNN}: {Short Title}

## Task
{Specific, self-contained description}

## Context Pointers
- Reference files: {list specific files to read}
- Templates: {which template to use}
- Dependencies: {REQ-NNN output file, if depends on another}

## Expected Output
- **Format**: {markdown, xlsx, pptx, email draft, etc.}
- **Location**: {exact file path}

## Acceptance Criteria
- [ ] {Criterion 1}
- [ ] {Criterion 2}

## Priority
{P0/P1/P2}
```

**Rules**:
- Each REQ must be independently executable with only project config + its own context
- Make cross-REQ dependencies explicit
- Group by domain when possible

### Step 2: VERIFY

Before executing, check:

1. **Coverage**: Every part of the original request maps to a REQ
2. **Gap Detection**: Nothing in the request is uncovered
3. **Overlap Detection**: No two REQs duplicate work
4. **Dependency Validation**: All cross-REQ dependencies declared
5. **Feasibility**: Each REQ can be completed with listed context

Present decomposition for approval before executing.

### Step 3: ISOLATE AND EXECUTE

For each requirement, in priority/dependency order:

**a. Fresh Context Load**:
- Read: Project config (CLAUDE.md)
- Read: This REQ file only
- Read: Reference files listed in the REQ
- Do NOT carry forward working memory from prior tasks

**b. Execute**: Perform the task as described

**c. Write Output**: To the exact path specified

**d. Mini-Verification**: Check each acceptance criterion

**e. Git Commit**:
```
[do-work] REQ-{NNN}: {description}
```

**f. Log Completion**: Update session log with status

### Step 4: SYNTHESIZE

After all requirements complete:

1. Re-read original request — does combined output satisfy it?
2. Create summary report at `.claude/temp/requirements/SUMMARY.md`
3. Present summary with links to all output files

## Context Isolation Rules (Hard Constraints)

| Rule | Description |
|------|-------------|
| **Fresh Start** | Each task begins with ONLY: project config + its REQ file + listed reference files |
| **No Context Bleed** | Never carry forward working context from Task N to Task N+1 |
| **Output-Only Dependencies** | If Task N+1 depends on Task N, it reads Task N's OUTPUT FILE, not its working context |
| **Iterative Exception** | Refining the same document within one task is permitted |

## Agent Team Integration

For parallel execution of independent REQs:

- Each agent gets: "You are working on REQ-{NNN} only. Load context from project config and the REQ file."
- Agents report: completion status + output file location
- Maximum parallel agents: 4

## Context Health Monitoring

| Metric | Threshold | Action |
|--------|-----------|--------|
| Context utilization per task | >60% | Clear before next task |
| Task execution time | >15 min | Flag as overscoped; suggest splitting |
| Failed acceptance criteria | Any | Fix in-task before proceeding |

## Error Handling

| Scenario | Action |
|----------|--------|
| REQ fails after fix attempt | Stop. Report with diagnosis. Offer: retry, skip, abort. |
| Dependency output missing | Stop dependent REQs. Report upstream failure. |
| Original request ambiguous | Ask for clarification BEFORE executing. |

## Performance Notes

- Decomposition adds ~2 minutes upfront but saves quality degradation across 5+ tasks
- Per-task commits create clean git history for review
- Context isolation means each task runs at peak quality regardless of position
