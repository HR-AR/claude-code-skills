---
name: anti-slop
description: |
  Content authenticity checker that reviews any text (email, LinkedIn post, video script,
  article) against a configurable banned-word database and NotebookLM research notebook
  to identify AI-generated tells and suggest natural alternatives.
  Use when: user says '/anti-slop', 'check for slop', 'does this sound AI',
  'authenticity check', or before publishing any content.
  Do NOT use for: writing new content from scratch, grammar/spelling checks,
  or technical documentation review.
allowed-tools:
  - mcp__notebooklm-mcp__notebook_query
  - Read
  - Edit
metadata:
  author: Hakeem Rashid
  version: 1.0.0
  license: MIT
  category: quality
  tags: [authenticity, writing, content-review, anti-slop, voice]
sample-prompts:
  - 'check this for AI slop'
  - 'does this sound natural'
  - 'anti-slop check on this email'
  - 'slop check before I post'
---

# Anti-Slop Content Authenticity Checker

Review any content for AI-generated tells, score its authenticity, and suggest fixes.

## The Problem

AI-generated content has recognizable patterns: overuse of certain words ("delve",
"landscape", "robust"), generic openings, promotional tone, and cadence uniformity.
Readers increasingly detect and distrust this content. LinkedIn AI posts get 30% less
reach and 55% less engagement (Cybernews research).

## Workflow

### Step 1: Identify Content

Accept content from:
- A file path provided by the user
- Inline text in the user's message
- Most recently edited file in the workspace

Determine content type: email, LinkedIn post, video script, narration, or general writing.

### Step 2: Query Research Notebook (Optional)

If you have a NotebookLM notebook with AI-slop research, query it:

```
"Analyze this text for AI-generated tells based on common complaints: {first 500 chars}"
```

This returns citation-backed identification of specific patterns.

### Step 3: Scan Against Banned Words

Check content against the banned words list in `references/banned-words.md`:

1. **Banned word scan**: Flag each occurrence with line number
2. **Pattern scan**: Check for generic openings, cadence uniformity, verbose padding
3. **Voice match**: Compare against your configured voice profile
4. **Video-specific** (if script): Check for `[pause]` markers, emphasis, sentence variety

### Step 4: Score and Report

Score on a 1-10 scale:

| Score | Meaning |
|-------|---------|
| 9-10 | Sounds completely human — publish as-is |
| 7-8 | Minor tells — quick fixes listed |
| 5-6 | Multiple AI patterns — rewrite flagged sections |
| 1-4 | Heavy slop — full rewrite needed |

Output:

```markdown
## Anti-Slop Check: {content type}

**Score**: X/10
**Banned words found**: {list with line numbers, or "none"}
**Pattern violations**: {list, or "none"}
**AI tells detected**: {from notebook query, with citations}

### Fixes Required
1. Line {N}: "{original}" -> "{suggested replacement}"

### What's Working
- {authenticity strengths}
```

### Step 5: Auto-Fix (Optional)

If score < 7, offer to rewrite flagged sections with natural voice applied:
- Replace banned words with natural alternatives
- Rewrite generic openings with specific, direct leads
- Add first-person assertive voice markers
- For video scripts: add `[pause]`, emphasis caps, varied pacing
- Re-score after fixes

## Configuring Your Voice

Create a voice profile that the checker compares against. Include:
- Your typical sentence structure (short punches vs. long explanations)
- Words you actually use vs. words you never use
- Your sign-off style
- Whether you use data/numbers (and how)
- Whether you use humor (and what kind)

## Self-Check Protocol

Before ANY content output, run this mental checklist:

1. **Banned word scan** — zero tolerance
2. **"Would a reader suspect AI?"** — if yes, rewrite
3. **"Does this contain MY specific perspective?"** — if no, add or flag
4. **"Could any other AI have written this?"** — if yes, needs more voice

## Performance Notes

- NotebookLM queries add ~5-10 seconds. For quick checks on short content (<200 words), the local rule scan alone may suffice.
- For batch checking multiple files, run the rule scan first, then notebook query only on files scoring below 8.

## Example

Input (LinkedIn post draft):
```
In today's fast-paced world of digital transformation, it's worth noting that
AI is revolutionizing how we delve into comprehensive solutions. Not only does
this foster innovation, but also streamlines the ever-evolving landscape of
technology. Game-changer!
```

Output:
```
## Anti-Slop Check: LinkedIn Post

**Score**: 1/10
**Banned words found**: "fast-paced" (L1), "digital transformation" (L1),
  "worth noting" (L1), "revolutionizing" (L2), "delve" (L2), "comprehensive" (L2),
  "foster" (L3), "streamlines" (L3), "ever-evolving" (L3), "landscape" (L3),
  "Game-changer" (L4)
**Pattern violations**: Generic opening, promotional tone, zero specifics

### Fixes Required
1. Full rewrite — 11 of 20 banned words detected
2. Start with a specific experience or data point
3. Add first-person perspective and a real number

### What's Working
- Nothing. This could have been generated by any LLM with zero prompting.
```
