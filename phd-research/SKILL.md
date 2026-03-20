---
name: phd-research
description: |
  Deep research skill that produces PhD-level (Harvard/MIT caliber) knowledge articles.
  Creates a NotebookLM notebook per topic, populates it with 8-15 high-quality sources,
  spawns parallel expert agents guided by a first-principles Director,
  and produces a full artifact set in a dedicated topic folder.

  Use when: user says "deep research", "phd research", "PhD-level", "expert analysis",
  wants comprehensive multi-disciplinary analysis, "dissertation-level" insight, or
  "research X and create a notebook".
  Do NOT use for: quick web lookups (use web search), refreshing existing knowledge bases,
  or competitive intelligence monitoring.
metadata:
  author: Hakeem Rashid
  version: 1.0.0
  license: MIT
  category: research
  tags: [research, notebooklm, multi-expert, phd, academic, synthesis]
sample-prompts:
  - 'do phd research on container sequencing for last mile delivery'
  - 'deep research: impact of gig economy regulation on 3P delivery platforms'
  - 'phd-level analysis of driver staggering optimization approaches'
  - 'research the state of offline-first mobile apps for field workers'
arguments:
  - [topic] - required, the research topic or question
  - [purpose] - optional, why this research matters (auto-prompted if missing)
  - [audience] - optional, who will consume the output (defaults to leadership)
  - [experts] - optional, comma-separated expert lenses (defaults to all 5)
---

# PhD Research

Deep multi-disciplinary research producing Harvard/MIT-caliber knowledge articles backed by
NotebookLM notebooks with a Director-guided parallel expert panel.

## Architecture

The Director (first-principles supervisor) guides 3-5 PhD expert agents through iterative
questioning rounds against a NotebookLM notebook loaded with high-quality sources.

**The Director**: First-principles thinker who cuts through noise, sets direction,
kills unproductive threads, and drives convergence. Thinks: "What would change a $500B company's strategy?"

**PhD Expert Panel**: 5 experts (Economist, Systems Thinker, Behavioral Scientist, Industry
Practitioner, Policy Analyst) each running as parallel agents with independent
context windows. See `references/expert-perspectives.md` for full definitions.

## Prerequisites

- **NotebookLM MCP server** configured in Claude Code (provides notebook_create, source_add, notebook_query)
- **Claude Code** with agent/task capabilities (for spawning parallel expert agents)
- **WebSearch** tool access (for supplementary source discovery)

## Workflow (8 Steps)

### Step 1: SCOPE

Before any research, confirm three elements. If any is missing, ask via AskUserQuestion.

| Element | Question | Default |
| ------- | -------- | ------- |
| **Topic** | What specific question or domain? | (required) |
| **Purpose** | Why does this matter? What decision does it inform? | General knowledge |
| **Audience** | Who reads the output? | Leadership team |

Also determine which expert perspectives to activate. Default: all 5.

Build the Research Context block:

```text
RESEARCH CONTEXT
Topic: {topic}
Purpose: {purpose}
Audience: {audience}
Active Experts: {list}
Date Initiated: {YYYY-MM-DD}
Output Location: {your-output-dir}/{topic-slug}/
```

### Step 2: RESEARCH

Collect 8-15 high-quality sources via two parallel tracks.

**Track A: NotebookLM Deep Research**

Use the built-in deep research for broad coverage.

```text
Tool: mcp__notebooklm-mcp__research_start
  query: "{topic} research academic analysis"
  source: "web"
  mode: "deep"
  title: "{Topic} — {Purpose} ({YYYY-MM-DD})"
```

Poll with `research_status` until complete (~2-5 min).
Then import the best sources via `research_import`.

**Track B: Targeted Academic Search (run in parallel)**

While deep research runs, use WebSearch for sources NotebookLM might miss:

1. `{topic} site:hbr.org OR site:mckinsey.com OR site:mit.edu`
2. `{topic} peer-reviewed journal OR systematic review`
3. `{topic} Stanford OR Harvard OR MIT research paper 2024 2025`
4. `{topic} case study enterprise implementation`

For each high-quality URL, add to notebook:

```text
Tool: mcp__notebooklm-mcp__source_add
  notebook_id: "{id}"
  source_type: "url"
  url: "{url}"
```

**Important**: Never WebFetch YouTube URLs. Add them directly to NotebookLM which natively processes video content.

**Source quality filter** (must meet 2+ criteria):

- Authored by named expert or institution (not anonymous blog)
- Contains data, case studies, or empirical evidence
- Published within last 3 years (unless seminal work)
- Peer-reviewed, institutional, or top-tier publication

**Target**: 8-15 total sources. Stop at 15 to avoid dilution.

### Step 3: NOTEBOOK SETUP

After sources are loaded:

1. **Add Research Context note** to the notebook
2. **Verify notebook readiness** by running a baseline query: "Summarize the key themes across all sources."
3. If fewer than 8 sources loaded, add more from Track B.
4. **Create output directory**: `mkdir -p {output-dir}/{topic-slug}/`

### Step 4: DIRECTOR BRIEFING

Launch a single foreground agent as The Director:

- Query the NotebookLM notebook with 3-4 broad framing questions
- Produce a DIRECTOR BRIEFING with:
  - First-principles framing: What is the most fundamental truth here?
  - What matters and what doesn't (kill unproductive angles early)
  - Specific direction for each PhD expert (see `references/expert-perspectives.md`)
  - 2-3 key starting questions per expert
- Write briefing to: `{output-dir}/{topic-slug}/DIRECTOR_BRIEFING_R1.md`

### Step 5: EXPERT ROUND 1

Launch 3-5 parallel agents (one per active expert). Each expert:

1. Queries the NotebookLM notebook with their foundational questions
2. Adapts based on the Director's guidance
3. Identifies key findings with source citations, gaps, contradictions
4. Writes analysis to: `{output-dir}/{topic-slug}/{NN}_{EXPERT_SLUG}_ANALYSIS.md`

Launch ALL expert agents in a SINGLE message (parallel execution).

### Step 6: DIRECTOR SYNTHESIS

Launch the Director again to:

1. Synthesize across all experts — find patterns
2. Identify CONVERGENCE, TENSIONS, GAPS, DEAD ENDS
3. DECIDE: Do we need Round 2?
4. If yes, write specific redirect for each continuing expert
5. Write synthesis to: `{output-dir}/{topic-slug}/DIRECTOR_SYNTHESIS_R1.md`

### Step 7: EXPERT ROUND 2+ (Conditional)

Only launch experts the Director selected. Same pattern as Step 5 but with:
- Updated prompt including Director's Round 2 redirect guidance
- Deeper probing questions based on Round 1 gaps

**Hard stop at Round 3**: Non-convergence is itself a finding.

### Step 8: DELIVER

After final Director synthesis, produce:

- `00_EXECUTIVE_SUMMARY.md` — 2-3 page synthesis with actionable implications
- `06_CROSS_DISCIPLINARY_SYNTHESIS.md` — convergence, tensions, novel contribution
- `07_GAPS_AND_FUTURE_RESEARCH.md` — what couldn't be answered
- `SOURCES.md` — table of all sources with NotebookLM reference
- `README.md` — index of all files with notebook link

**Suggest CLI artifacts**: "Your research produced [finding type]. Create a [diagram/spreadsheet/deck] using [tool]?"

## Output Folder Structure

```text
{topic-slug}/
  README.md
  00_EXECUTIVE_SUMMARY.md
  01_ECONOMIST_ANALYSIS.md
  02_SYSTEMS_THINKER_ANALYSIS.md
  03_BEHAVIORAL_SCIENTIST_ANALYSIS.md
  04_INDUSTRY_PRACTITIONER_ANALYSIS.md
  05_POLICY_ETHICS_ANALYSIS.md
  06_CROSS_DISCIPLINARY_SYNTHESIS.md
  07_GAPS_AND_FUTURE_RESEARCH.md
  SOURCES.md
  DIRECTOR_BRIEFING_R1.md
  DIRECTOR_SYNTHESIS_R1.md
```

## Notebook Hygiene Rules

1. **One topic = one notebook**. Never add sources from a new topic to an existing notebook.
2. **Naming**: `{Topic} — {Purpose} ({YYYY-MM-DD})`
3. **Research Context note required**: Every notebook gets the context note from Step 1.
4. **Source cap**: 15 sources maximum per notebook. Quality over quantity.
5. **Register notebooks**: After creating any notebook, register it in your notebook tracking system.

## Error Handling

| Error | Action |
| ----- | ------ |
| `research_start` times out | Retry with `mode="fast"`. If still fails, use `notebook_create` + manual `source_add`. |
| Fewer than 5 sources | Supplement aggressively with WebSearch. Minimum 5 to proceed. |
| `notebook_query` returns thin answers | Rephrase with more specificity. If persistent, add more targeted sources. |
| Expert agent fails | Report to user. Remaining experts continue. Director notes the gap. |
| Non-convergence at Round 3 | Stop. Document non-convergence as a finding. |

## Performance Notes

- Full PhD research with 5 experts and 2 rounds takes 15-25 minutes
- Cite all sources with notebook IDs — uncited findings undermine the PhD standard
- Source quality filtering is non-negotiable
- Allow expert rounds to complete fully before synthesizing

## Self-Verification

Before completing, verify:
1. All tiers completed — Director briefing, expert rounds, synthesis, and final artifacts present
2. Sources are cited with NotebookLM references
3. Executive summary is under 3 pages with actionable implications
