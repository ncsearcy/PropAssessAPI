---
name: wrap-session
description: Wrap up a work session on open-assess-api: update the progress tracker, log hours, and prep the commit. Use when Nick says he's done for the session or runs /wrap-session.
disable-model-invocation: true
---

Wrap up the session. Hours worked: $ARGUMENTS (if blank, ask).

1. Review what changed this session (`git diff`, `git status`, recent commits on the branch).
2. Run `dotnet build` and `dotnet test`. Report failures plainly; don't hide them.
3. Update `docs/PROGRESS.md`:
   - Tick only the items that are actually done and tested.
   - Add hours to **Hours logged** and update **Status** / **Current week**.
   - Add a row at the top of the session log: date, hours, what got done, the next step, blockers.
4. If a decision was made that's worth recording, offer to draft an ADR in `docs/adr/`.
5. Suggest a Conventional Commit message, plus a PR title and short description if the branch is ready to merge.
6. Compare hours spent with the plan's estimate for the current week. If it's running more than about 25% over, say so and suggest what to trim (the plan's fallback is to drop persistence).
7. End with one line: the first thing to do next session.
