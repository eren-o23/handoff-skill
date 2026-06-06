# handoff — Claude Code Skill

A Claude Code skill that writes or updates a `handoff.md` file at the end of a session, so the next session can resume without context loss.

## What it does

When you finish a coding session, type `/handoff` (or any of the trigger phrases below). The skill:

1. Pulls ground truth from git (`status`, `diff --stat`, `log`)
2. Reads the existing `handoff.md` if one exists — it updates, not replaces
3. Writes a structured file covering: goal, current state, key invariants, what failed, what not to touch, the single next step, and open blockers
4. Confirms the captured Next Step with you so you can correct it before the session ends

The result is a file the **next Claude session** reads at the start to pick up exactly where you left off.

## Install

Copy `SKILL.md` into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/handoff
cp SKILL.md ~/.claude/skills/handoff/SKILL.md
```

Claude Code auto-discovers skills in `~/.claude/skills/` — no further config needed.

## Trigger phrases

The skill activates when you say any of:

- `/handoff`
- "write a handoff", "update the handoff"
- "end session", "wrap up", "we're done for now"
- "let's stop here", "before we finish", "close out", "sign off"

It also triggers proactively if the session involved significant code changes and you signal you're wrapping up.

## The handoff.md format

```
# Handoff — {project name}

## Goal              — what you're building/fixing
## Current State     — what's verified working and how
## Key Invariants    — non-obvious assumptions a fresh session would break
## What We Tried That Failed  — table of dead ends, so they don't get retried
## Don't Touch       — fragile/frozen things being intentionally left alone
## Next Step         — single concrete action to take when resuming
## Open Questions    — decisions or external inputs still needed
## Session History   — append-only log, one line per session
```

## Design decisions

**No "Active Files" section** — `git status` already knows that. The skill pulls git state directly rather than hand-recording what's derivable.

**Key Invariants over a file list** — the valuable thing to capture is what a fresh session wouldn't know: ordering requirements, implicit contracts, env assumptions, module shape contracts. That's what causes regressions on resume.

**Don't Touch vs. What Failed** — two distinct concerns. The failure table is for approaches that were attempted and abandoned. Don't Touch is for things that are currently in a known-bad/fragile state and deliberately left alone.

**Session History is append-only** — it's the project journal across sessions. The skill never overwrites it.

**Sparse beats padded** — empty sections are written as `_None._`, not filled with invented filler.

## License

MIT
# handoff-skill
