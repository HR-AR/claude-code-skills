---
name: dual-verify
description: |
  Multi-model verification for strategic documents. Sends the same task to Claude and a
  second model (e.g., Gemini CLI) in parallel, compares outputs, and highlights
  disagreements for human review.
  Use when: verifying important emails before sending to leadership, cross-checking
  recommendations, validating strategic analysis, or when user says 'dual verify',
  'cross-check', 'second opinion'.
  Do NOT use for: quick drafts, internal team messages, or tasks where speed > accuracy.
allowed-tools:
  - Bash
  - Read
  - Write
  - Glob
  - Grep
  - WebSearch
metadata:
  author: Hakeem Rashid
  version: 1.0.0
  license: MIT
  category: quality
  tags: [verification, multi-model, cross-check, quality-assurance]
sample-prompts:
  - 'dual verify this email before I send it'
  - 'cross-check this analysis with another model'
  - 'get a second opinion on this recommendation'
---

# Dual Verify — Multi-Model Verification

Sends the same strategic document or question to both Claude (current session) and a
second model (e.g., Gemini CLI) for independent analysis. Compares outputs and surfaces
disagreements for human review.

Inspired by McKay Wrigley's 3-agent race pattern and Addy Osmani's "Model Musical Chairs" approach.

## When to Use

- Before sending emails to leadership or external partners
- When validating data-driven recommendations
- When cross-checking competitive analysis or market claims
- When you want confidence that a recommendation holds up across models

## Prerequisites

- **Gemini CLI** installed (`gem install gemini-cli` or equivalent)
- Or any second model accessible via CLI
- Configure the verification command in Step 3

## Workflow

### Step 1: Identify the Artifact

Either the user specifies a file, or auto-detect the most recently edited file in the session.

### Step 2: Generate Verification Prompt

Create a focused verification prompt based on document type:

| Document Type | Verification Focus |
|--------------|-------------------|
| Email to leadership | Tone, accuracy, strategic framing, completeness of asks |
| BRD / requirements | Feasibility, missing risks, cost assumptions |
| Strategy doc | Logic chain, competitive positioning, timeline realism |
| Data analysis | Statistical claims, methodology, alternative interpretations |
| Meeting prep | Completeness of agenda, missing stakeholder concerns |

### Step 3: Query Second Model

Run the verification prompt through your second model:

```bash
# Example with Gemini CLI
gemini -p "You are a senior reviewer. Review this document for accuracy, gaps, and risks.
Be critical — flag anything that could embarrass the sender or mislead leadership.

DOCUMENT:
[document content]

Respond with:
1. ACCURACY ISSUES: Factual claims that seem wrong or unverifiable
2. LOGIC GAPS: Reasoning that doesn't hold up
3. MISSING RISKS: Risks the author hasn't addressed
4. TONE ISSUES: Anything that doesn't match executive communication
5. VERDICT: SAFE TO SEND / NEEDS REVISION / MAJOR CONCERNS" --yolo --output-format text 2>/dev/null
```

### Step 4: Claude Self-Review (Parallel)

Independently review the same document applying the same checklist.

### Step 5: Compare & Synthesize

Present to user:

```markdown
## Dual Verification Report

### Agreement (Both models agree)
- [aligned findings]

### Disagreements (Models differ)
- [Claude says X, Gemini says Y — human decides]

### Combined Risk Assessment
- [merged concerns from both]

### Verdict
- Claude: [SAFE/REVISION/CONCERNS]
- Gemini: [SAFE/REVISION/CONCERNS]
- Recommendation: [synthesized recommendation]
```

### Step 6: Apply Fixes (if requested)

Apply agreed-upon fixes to the document.

## Performance Notes

- Second model calls take 5-15 seconds
- Total execution: ~30 seconds
- Best for documents >200 words where verification ROI justifies the time
- The value is in surfacing disagreements, not consensus

## Common Issues

- **Gemini CLI hangs**: Always use `--yolo` flag in headless mode
- **Models disagree on tone**: Defer to user's established voice profile
- **Both models miss the same issue**: This skill reduces but doesn't eliminate blind spots
