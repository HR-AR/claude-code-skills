---
name: reflect
description: |
  Self-improving memory system. Captures corrections, preferences, and learnings during sessions,
  triages by confidence level, and syncs approved learnings to persistent configuration (CLAUDE.md).
  Use when: user says '/reflect', at session end with pending learnings, or before context compaction.
  Do NOT use for: continuous activity logging, workspace file cleanup, or decision tracking.
metadata:
  author: Hakeem Rashid
  version: 1.0.0
  license: MIT
  category: meta-learning
  tags: [self-improving, memory, corrections, learning, meta]
sample-prompts:
  - '/reflect'
  - 'review pending learnings'
  - 'what have you learned from my corrections?'
---

# Reflect — Self-Improving Memory System

Captures corrections, preferences, and learnings during sessions and syncs them to
your CLAUDE.md for persistent memory. This enables Claude to learn from mistakes and
improve over time.

## How It Works

The system watches for correction signals in your messages, captures them as structured
learnings, triages by confidence level, and syncs approved items to your project configuration.

## Detection Patterns

| Pattern | Example | Confidence |
|---------|---------|------------|
| Direct correction | "No, use X instead" | HIGH |
| Preference statement | "I prefer Y over Z" | HIGH |
| Remember instruction | "Remember: always do X" | HIGH |
| Actually correction | "Actually, that should be..." | MEDIUM |
| Don't/Never | "Don't use that approach" | MEDIUM |
| Worked well | "That worked great" | LOW |

### Regex Patterns

```python
HIGH_CONFIDENCE = [
    r"(?i)no,?\s+(use|try|do)\s+",
    r"(?i)don't\s+(use|do|create)\s+",
    r"(?i)never\s+(use|do|create)\s+",
    r"(?i)always\s+(use|do|prefer)\s+",
    r"(?i)remember:?\s+",
    r"(?i)i\s+prefer\s+",
    r"(?i)instead,?\s+(use|try|do)\s+",
]

MEDIUM_CONFIDENCE = [
    r"(?i)actually,?\s+",
    r"(?i)that's\s+(wrong|incorrect|not right)",
    r"(?i)should\s+be\s+",
    r"(?i)not\s+like\s+that",
]

LOW_CONFIDENCE = [
    r"(?i)that\s+(worked|works)\s+(well|great|perfectly)",
    r"(?i)good\s+(approach|pattern|solution)",
    r"(?i)keep\s+(doing|using)\s+",
]
```

## Learnings Queue

Captured learnings are stored as JSON files:

```
.claude/learnings/
  queue/         # Pending review
  approved/      # Synced to CLAUDE.md
  rejected/      # False positives
```

### Learning Format

```json
{
  "id": "learn_20260105_143022",
  "timestamp": "2026-01-05T14:30:22Z",
  "type": "correction",
  "confidence": "HIGH",
  "context": "User corrected file organization approach",
  "original": "I suggested creating a new folder",
  "correction": "Use existing project structure instead",
  "pattern": "no, use X instead",
  "category": "workspace-organization",
  "status": "pending",
  "source_message": "No, use the existing projects folder instead of creating new ones"
}
```

## Categories

Learnings are auto-categorized:

| Category | Description |
|----------|-------------|
| `coding-style` | Code formatting, naming, patterns |
| `communication` | Writing style, tone, format preferences |
| `workspace-organization` | File/folder structure preferences |
| `workflow` | Process and tool preferences |
| `domain-knowledge` | Business/technical context |
| `tool-usage` | Specific tool preferences |
| `general` | Uncategorized |

## Commands

### /reflect

Review and sync pending learnings.

**Options**:
- `--scan-history` — Scan conversation for missed learnings
- `--dry-run` — Show what would be synced without changes
- `--dedupe` — Remove duplicate learnings
- `--category <name>` — Filter by category

**Workflow**:
1. Load pending learnings from queue/
2. Present each for review (approve/reject/edit)
3. Approved learnings synced to appropriate CLAUDE.md section
4. Move processed learnings to approved/ or rejected/
5. Git commit changes

### /reflect --auto

Run automatic sync without review (for session-end hooks):
- Only syncs HIGH confidence learnings
- MEDIUM confidence queued for manual review
- LOW confidence logged but not synced

## Hook Integration

### SessionEnd Hook

1. Scan recent messages for learnings
2. Auto-sync HIGH confidence items
3. Queue MEDIUM/LOW for review

### PreCompact Hook

1. Capture any unsaved insights before context compaction
2. Preserve critical context about to be compacted
3. Queue for review

## CLAUDE.md Sync Targets

Configure which sections receive which categories:

| Category | Target Section |
|----------|----------------|
| `coding-style` | Coding Conventions |
| `communication` | Communication Protocol |
| `workspace-organization` | Directory Structure |
| `workflow` | Working Patterns |
| `domain-knowledge` | Current Context |
| `tool-usage` | Tech Stack |

## Memory Decay (Optional)

| Age | Priority |
|-----|----------|
| < 30 days | HOT — Always include |
| 30-90 days | WARM — Include if relevant |
| > 90 days | COLD — Archive, include on request |

## Example

```
User: No, don't create a new folder. Use 01-projects/platform/ for that.

[System captures: HIGH confidence, workspace-organization]

User: /reflect

Claude: Found 1 pending learning:

  Learning #1 (HIGH confidence)
  Category: workspace-organization
  Learning: "Use existing project structure instead of creating new folders"

  [A]pprove | [R]eject | [E]dit | [S]kip

> A

Synced to CLAUDE.md under "Directory Structure"
```

## Performance Notes

- Detection runs on every user message via hook — adds ~50ms overhead
- Batch /reflect at session end rather than after every correction
- Deduplication prevents the same learning from accumulating
- Track approval rate weekly (target: >70%)
