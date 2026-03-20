---
name: gemini-web-research
description: |
  Real-time web discovery using Gemini CLI with Google Search grounding.
  Primary workflow: discover URLs via Gemini CLI, then feed into NotebookLM for
  deep processing and citation-backed synthesis.
  Use when: finding YouTube videos, current news, latest documentation,
  competitive intelligence, or market trends.
  Do NOT use for: technical deep dives (use dedicated research agents),
  reading specific known URLs (use WebFetch directly).
allowed-tools:
  - Bash
metadata:
  author: Hakeem Rashid
  version: 1.0.0
  license: MIT
  category: research
  tags: [web-research, gemini, google-search, notebooklm, discovery]
sample-prompts:
  - 'find YouTube videos about container optimization'
  - 'what is the latest news on AI in logistics'
  - 'research current gig economy trends'
---

# Gemini Web Research

Use Gemini CLI's Google Search grounding for real-time web discovery, then
optionally feed results into NotebookLM for deep processing and querying.

## Prerequisites

- **Gemini CLI** installed and authenticated
- **NotebookLM MCP** configured (for Mode A pipeline)
- Gemini CLI command: `gemini -p "<query>" --yolo --output-format text 2>/dev/null`

## When to Use

- Find YouTube videos on a topic (for NotebookLM ingestion)
- Get latest news, current events, or market trends
- Discover current documentation or library versions
- Competitive intelligence and industry research
- Source discovery for NotebookLM notebooks

## When NOT to Use

- Technical architecture deep dives (use dedicated research agents)
- Reading a specific known URL (use WebFetch directly)
- Codebase exploration (use Explore agent)
- PhD-level multi-expert research (use phd-research skill)

## Gemini CLI Flags

```bash
gemini -p "<query>" --yolo --output-format text 2>/dev/null
```

| Flag | Purpose |
|------|---------|
| `-p` | Headless (non-interactive) mode |
| `--yolo` | Auto-approves tool execution (REQUIRED or script hangs) |
| `--output-format text` | Clean text output |
| `2>/dev/null` | Suppress stderr noise |

## Mode A: Discovery + NotebookLM Pipeline (Primary)

Use when you want to research a topic deeply via video/web sources.

### Step 1: Discover sources

```bash
gemini -p "Find 5-8 YouTube videos and articles about {TOPIC}. For each, provide: title, channel/author, and direct URL." --yolo --output-format text 2>/dev/null
```

**Important**: Gemini returns Google redirect URLs. For NotebookLM ingestion:
- Try adding redirect URLs directly (they often resolve)
- If rejected: `curl -Ls -o /dev/null -w '%{url_effective}' "<redirect_url>"`
- **Never WebFetch YouTube URLs** — add them directly to NotebookLM which natively processes video

### Step 2: Create or select NotebookLM notebook

### Step 3: Add discovered URLs as sources

NotebookLM natively processes YouTube videos (extracts transcripts and content).

### Step 4: Query the notebook

Get citation-backed answers synthesized from all video/web sources.

## Mode B: Quick Web Query (Standalone)

For quick factual lookups where NotebookLM is overkill.

```bash
gemini -p "{QUESTION}" --yolo --output-format text 2>/dev/null
```

Use for: "What's the latest version of X?", "When did Y happen?", "What's trending in Z?"

## Output Format

```markdown
## {Topic} — Web Research Results

**Source:** Gemini CLI (Google Search grounding)
**Date:** {YYYY-MM-DD}
**Mode:** {A: Discovery+NotebookLM | B: Quick Query}

### Sources Discovered
| # | Title | Type | URL |
|---|-------|------|-----|
| 1 | {title} | {video/article} | {url} |

### Key Findings
- {finding with source attribution}

### NotebookLM Notebook
- **ID:** {notebook_id} (if Mode A)
- **Sources added:** {count}
```

## Security Note

The `--yolo` flag auto-approves ALL Gemini CLI tool actions. Only use for
read-only research queries. Never pass prompts that could trigger file modifications.

## Performance Notes

- Gemini CLI calls take 5-15 seconds
- URL resolution via curl adds ~2 seconds per URL
- NotebookLM source ingestion takes 10-30 seconds per source
- Full Mode A pipeline: ~3-5 minutes for 5-8 sources
