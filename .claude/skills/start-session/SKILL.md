---
name: start-session
description: Start a work session on open-assess-api. Use when Nick says he's starting a session, asks what to work on next, or runs /start-session.
disable-model-invocation: true
---

Start a work session. Session length: $ARGUMENTS (if blank, ask: weeknight ~45–60 min or weekend ~3–4 h).

1. Read `docs/PROGRESS.md` and the most recent session-log rows. Check `git status` and the current branch.
2. Check today's date against the schedule. If this is a buffer week (Feb 1–14, or the floating week), say so and suggest stopping.
3. In 3–5 lines, summarize: where things stand, anything unfinished from last session, and any blockers.
4. Propose **one** task that fits the session length, taken from the next unticked items. For a weeknight session pick something small (one test file, one endpoint, a README section). For a weekend block pick the harder item.
5. Say who writes what, per CLAUDE.md: if it's core logic (engine, mapping, parity tests), Nick writes it and you guide; if it's boilerplate, offer to draft it with explanations.
6. Suggest a branch name and wait for Nick to confirm before changing files.
