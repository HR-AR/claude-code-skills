# Claude Code Skills Collection

A curated set of advanced Claude Code skills for research, self-improvement, multi-task orchestration, content quality, and CLI tool management. Each skill fills a gap in the public Claude Code skills ecosystem with zero existing competitors.

**Author**: [Hakeem Rashid](https://github.com/HR-AR)
**License**: MIT
**Requires**: Claude Code CLI (v2.1.70+)

## Skills

### 1. PhD Research (`phd-research/`)
**What**: Deep multi-disciplinary research producing Harvard/MIT-caliber knowledge articles. A Director (first-principles supervisor) guides 3-5 PhD expert agents through iterative questioning rounds against a NotebookLM notebook.

**Why it's unique**: No public skill implements a multi-expert panel with convergence tracking, iterative rounds, and NotebookLM-backed citation verification. This is a full research methodology, not just a prompt.

**Requires**: NotebookLM MCP server

### 2. Reflect (`reflect/`)
**What**: Self-improving memory system. Watches for correction signals in your messages ("No, use X instead", "I prefer Y"), captures them as structured learnings with confidence levels, and syncs approved items to your CLAUDE.md.

**Why it's unique**: No public skill implements persistent learning-from-corrections with triage, confidence scoring, and automatic CLAUDE.md updates. Makes Claude genuinely improve across sessions.

### 3. Do-Work (`do-work/`)
**What**: Context-isolated multi-task executor. Decomposes complex requests into independent requirement units, executes each in a fresh sub-context (only CLAUDE.md + task-specific files), and commits per task.

**Why it's unique**: Solves the "instruction decay" problem where Task 5 gets lower quality than Task 1 because of accumulated context. No public skill addresses this with formal context isolation.

### 4. Dual Verify (`dual-verify/`)
**What**: Multi-model verification for strategic documents. Sends the same document to Claude and Gemini CLI in parallel, compares outputs, and highlights disagreements for human review.

**Why it's unique**: Formalizes the "Model Musical Chairs" pattern into a repeatable skill. Surfaces blind spots that a single model would miss.

**Requires**: Gemini CLI (or any second model accessible via CLI)

### 5. Anti-Slop (`anti-slop/`)
**What**: Content authenticity checker. Reviews text against a banned-word database and optional NotebookLM research to identify AI-generated tells and suggest natural alternatives. Scores content 1-10 on authenticity.

**Why it's unique**: Combines a configurable banned-word database with NotebookLM-backed research on what makes AI content detectable. Includes voice profile matching.

### 6. CLI-Anything (`cli-anything/`)
**What**: Agent-native CLI toolkit. Manages a registry of 10+ CLI tools (draw.io, Mermaid, Graphviz, Pandoc, ImageMagick, D2, ffmpeg, etc.) with artifact routing from research outputs to the right tool.

**Why it's unique**: The CLI-Anything repo provides harnesses, but nobody has built the skill wrapper with registry management and artifact routing for Claude Code agents.

### 7. Gemini Web Research (`gemini-web-research/`)
**What**: Real-time web discovery using Gemini CLI with Google Search grounding. Discovers URLs, feeds them into NotebookLM for deep processing, and returns citation-backed synthesis.

**Why it's unique**: Cross-model research pipeline (Gemini for discovery, NotebookLM for synthesis, Claude for analysis). Leverages each model's strengths.

**Requires**: Gemini CLI, NotebookLM MCP server

## Installation

1. Clone this repo into your Claude Code skills directory:

```bash
# Project-level (recommended)
cp -r <skill-name>/ .claude/skills/<skill-name>/

# Global (available across all projects)
cp -r <skill-name>/ ~/.claude/skills/<skill-name>/
```

2. Verify the skill appears in Claude Code:
```
/skills
```

3. For skills requiring NotebookLM MCP:
```bash
# Install NotebookLM MCP server
nlm setup add claude-code
```

4. For skills requiring Gemini CLI:
```bash
# Install Gemini CLI
npm install -g @anthropic-ai/gemini-cli  # or your preferred method
```

## Skill Architecture

Each skill follows the [Anthropic Skills Guide](https://docs.anthropic.com/en/docs/claude-code/skills) structure:

```
skill-name/
  SKILL.md          # Skill definition with YAML frontmatter
  references/       # Supporting documentation
  scripts/          # Helper scripts (if needed)
  assets/           # Templates, registries (if needed)
```

### Design Patterns Used

| Skill | Pattern |
|-------|---------|
| phd-research | Sequential Workflow + Multi-MCP Coordination |
| reflect | Iterative Refinement + Domain-Specific Intelligence |
| do-work | Sequential Workflow + Context-Aware Tool Selection |
| dual-verify | Multi-MCP Coordination |
| anti-slop | Iterative Refinement + Domain-Specific Intelligence |
| cli-anything | Context-Aware Tool Selection |
| gemini-web-research | Multi-MCP Coordination |

## Contributing

Issues and PRs welcome. If you build on these skills, I'd love to hear about it.

## License

MIT
