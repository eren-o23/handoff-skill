---
name: handoff
description: >
  Write or update a handoff.md file at the end of a Claude Code session to preserve full context for the next session. Use this skill whenever the user says "handoff", "end session", "wrap up", "close out", "write a handoff", "update the handoff", "before we finish", or "let's stop here". Also trigger proactively if the session has involved significant code changes and the user signals they're done for now, or after a meaningful milestone mid-session.
---

# Handoff

Writes or updates a `handoff.md` file in the project root that captures everything needed to resume work without context loss. This file is for the **next Claude session**, not for the user — write it accordingly: specific, honest, and free of derivable noise.

## When to trigger

Trigger when the user says any of:
- "handoff", "write a handoff", "update the handoff"
- "end session", "wrap up", "we're done for now", "let's stop here"
- "before we finish / close out / sign off"

Also trigger proactively when the session involved meaningful code changes and the user signals they're wrapping up, OR after a significant milestone is reached mid-session (don't wait for a clean exit that may never come).

---

## Step 1. Gather ground truth

Before writing anything, pull the current repo state so you don't hand-record what git already knows:

```
git status
git diff --stat
git log --oneline -10
```

Do NOT transcribe the changed-files list into the handoff — git already has it. Use it to inform the sections below.

## Step 2. Check for an existing handoff.md

If `handoff.md` exists in the project root, read it first. You are **updating** it, not replacing it. Specifically:
- **Session History** is append-only — never overwrite previous entries.
- Refresh the live sections (Current State, Next Step, Don't Touch, Open Questions) to reflect now.
- Move resolved failures/blockers out — the file should describe the present, with history only in its dedicated section.

## Step 3. Write (or update) handoff.md

Populate every section of the template below. If a section is genuinely empty, write `_None._` rather than padding it.

## Step 4. Confirm with the user

After writing, tell the user in 2–3 lines:
- That `handoff.md` was written/updated in the project root
- The single Next Step you captured (so they can correct it)
- Whether this was a fresh write or an update

If the Next Step is ambiguous, ask the user before writing rather than guessing.

---

## handoff.md Template

```markdown
# Handoff — {project name}

_Last updated: {date}_

---

## Goal

What we're ultimately trying to build or fix. One paragraph, no fluff.

---

## Current State

What is working right now, confirmed. Name the files, functions, endpoints, or
features that are verified working — and say how they were verified (test, manual
run, etc.). Don't claim "done" for anything you only wrote but didn't run.

---

## Key Invariants

Non-obvious assumptions the code currently depends on that are NOT visible from the
diff — ordering requirements, implicit contracts, env/config the code expects,
shapes of data passed between modules, "this must run before that." The things a
fresh session would break by accident.

---

## What We Tried That Failed

Be brutally honest. Future Claude needs to know what NOT to retry.

| Approach | Why it failed |
|----------|--------------|
| ... | ... |

---

## Don't Touch

Things in a known-bad or fragile state that are intentionally being left alone
right now — half-working code, a flaky test we're ignoring, a workaround that's
load-bearing. Distinct from the failure table: this is what's deliberately frozen.

---

## Next Step

The single most important thing to do when picking this back up. One concrete
action — not a menu of possibilities.

---

## Open Questions / Blockers

Anything unresolved that needs a decision or external input before progress can
continue.

---

## Session History

_Append-only. One line per session — never overwrite previous entries._

- {date}: {one-line summary of what this session accomplished}
```

---

## Notes

- Keep the file in the **project root** so it's always findable.
- **Session History is sacred** — append only, never rewrite.
- Replace, don't duplicate, git's knowledge: no changed-files list, no commit log. Capture only what git can't tell the next session.
- Sparse and accurate beats thorough and wrong. An empty section labeled `_None._` is more useful than invented filler.
