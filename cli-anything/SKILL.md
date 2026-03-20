---
name: cli-anything
description: |
  Transform open-source GUI applications into agent-native CLI tools using the CLI-Anything
  framework. Manages a registry of installed tools and provides artifact routing from
  research outputs to the right CLI tool.
  Use when: "cli-anything", "CLI harness", "agent-native CLI", "draw diagram", "drawio",
  "mermaid diagram", "graphviz", "pandoc convert", "imagemagick", "csv analysis",
  "what CLI tool for".
  Do NOT use for: existing dedicated skills (pptx, docx, xlsx have purpose-built skills),
  MCP server creation, or web browser automation.
metadata:
  author: Hakeem Rashid
  version: 2.0.0
  license: MIT
  category: dev-tools
  tags: [cli, agent-native, drawio, diagrams, harness, graphviz, pandoc]
---

# CLI-Anything Skill

Agent-native CLI toolkit for diagrams, documents, data, images, and media.

## Architecture

- **CLI-Anything repo**: github.com/nicholasgasior/cli-anything (pre-built agent harnesses for GUI apps)
- **Registry**: Tracks installed tools at `assets/registry.json`
- **Artifact Routing**: Maps research outputs to CLI tools (`references/artifact-routing.md`)

## Recommended Tools

| Tool | Command | Install | Best For |
|------|---------|---------|----------|
| **draw.io** | `cli-anything-drawio` | CLI-Anything repo | Complex architecture diagrams |
| **LibreOffice** | `cli-anything-libreoffice` | CLI-Anything repo | ODF documents, Excel formulas |
| **Mermaid CLI** | `mmdc` | `npm install -g @mermaid-js/mermaid-cli` | Quick diagram-as-code |
| **Graphviz** | `dot` | `brew install graphviz` | Network graphs, dependency trees |
| **Pandoc** | `pandoc` | `brew install pandoc` | Document conversion (40+ formats) |
| **ImageMagick** | `magick` | `brew install imagemagick` | Image processing |
| **csvkit** | `csvstat` | `brew install csvkit` | CSV analysis, SQL on flat files |
| **ffmpeg** | `ffmpeg` | `brew install ffmpeg` | Audio/video processing |
| **D2** | `d2` | `brew install d2` | Declarative diagramming |
| **yt-dlp** | `yt-dlp` | `brew install yt-dlp` | YouTube/video download |

## Quick Reference

### draw.io (`cli-anything-drawio`)

```bash
# Create diagram
cli-anything-drawio --json project new --preset letter -o output.drawio
cli-anything-drawio --json --project output.drawio shape add rounded --label "Service A" --x 100 --y 100
cli-anything-drawio --json --project output.drawio connect add <src> <dst> --style orthogonal
cli-anything-drawio --json --project output.drawio export render output.png --format png --overwrite
```

Shape types: rectangle, rounded, ellipse, diamond, cylinder, cloud, parallelogram, actor, note

### Mermaid (`mmdc`)

```bash
echo 'graph TD; A-->B; B-->C;' | mmdc -i - -o flow.png
echo 'sequenceDiagram; Client->>Server: Request' | mmdc -i - -o seq.png
```

### D2

```bash
d2 input.d2 output.svg
# Supports sequence, class, flow, grid layouts with clean syntax
```

### Graphviz (`dot`)

```bash
dot -Tpng input.dot -o output.png
# Engines: dot, neato, fdp, sfdp, circo, twopi
```

### Pandoc

```bash
pandoc report.md -o report.docx
pandoc input.md -o output.pdf
```

## Artifact Routing

When research produces findings, route to the right tool:

| Finding Type | Tool | Why |
|-------------|------|-----|
| System architecture | `cli-anything-drawio` | Precise positioning, styled boxes |
| Process flow | `mmdc` (Mermaid) | Quick text-defined diagrams |
| API sequence | `mmdc` (Mermaid) | Sequence diagram support |
| Dependency graph | `dot` (Graphviz) | Auto-layout for complex graphs |
| Comparison matrix | LibreOffice Calc | Real formulas and formatting |
| Executive report | `pandoc` | Convert to DOCX/PDF |
| Data analysis | `csvkit` | SQL on CSV, statistics |
| Image processing | `magick` | Resize, convert, annotate |
| Audio/video | `ffmpeg` | Trim, convert, extract |

## Registry Format

Track installed tools in `assets/registry.json`:

```json
{
  "version": "1.0",
  "harnesses": {
    "tool-name": {
      "command": "executable-name",
      "description": "What it does",
      "installed": "2026-03-19T00:00:00",
      "on_path": true,
      "notes": "Usage tips"
    }
  }
}
```

## Adding New Tools

1. Check if CLI-Anything has a pre-built harness: `ls /tmp/cli-anything-repo/`
2. If yes: Install the harness (copies executable to PATH)
3. If no: Install via brew/npm/pip
4. Add entry to `assets/registry.json`
5. Test with a quick sanity check

## Performance Notes

- draw.io diagrams with >50 shapes can be slow — batch shape additions
- Mermaid is faster than draw.io for simple diagrams but less customizable
- D2 offers the cleanest syntax for architecture diagrams
- Always use `--json` flag with cli-anything-drawio to capture shape IDs for connections
