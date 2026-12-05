# Task manager — agent team protocol

File-based task board for agents (and humans) working on cv-project. Lives in the meta repo so every agent sees the same state; the actual work happens in the sibling product repos.

## Layout

```
.claude/tasks/
  README.md     ← this protocol
  TASKS.md      ← the board: one line per task, always current
  HISTORY.md    ← board consistency sweeps and close-out narratives (read when investigating drift)
  T-NNN-*.md    ← one file per task (frontmatter = state, body = spec)
```

Task IDs are grouped by layer: `T-0xx` design/meta/ops (incl. cv-infra) · `T-1xx` cv-domain-service · `T-15x` cv-database · `T-2xx` cv-bff-node · `T-3xx` cv-admin-react · `T-4xx` public sites (cv-public-vanilla, cv-public-react) · `T-5xx` cross-repo integration.

## Task lifecycle

`todo → in_progress → in_review → done` (plus `blocked` from anywhere, with a reason).

- **todo**: unowned, free to claim. A task is claimable only when every ID in `depends_on` is `done` (or the task file explicitly says work can start against the contract).
- **in_progress**: owned; branch exists in the target repo.
- **in_review**: PR is open; `pr:` field filled in.
- **done**: PR merged into `master`.

## Rules for agents

1. **Claim atomically.** Before starting, set `owner:` and `status: in_progress` in the task file AND update the board line in `TASKS.md`. If `owner:` is already set, pick another task — never reassign someone else's task except from `blocked`.
2. **One branch per task** in the target repo, named as the task file's `branch:` field says. Never commit to `master` — it is protected everywhere; all changes land by PR.
3. **The task's acceptance criteria are the definition of scope.** Anything beyond them goes in a new task file, not in your PR.
4. **The contract wins.** API-shaped tasks implement [docs/api-contract.md](../../docs/api-contract.md) exactly; if you believe the contract is wrong, set the task `blocked` and open a PR against the contract instead of improvising.
5. **Before opening the PR**: the repo's own tests and lint pass locally (each repo's CLAUDE.md documents the commands), and the repo's CI pipeline file covers your new code path.
6. **On PR open**: set `status: in_review` and paste the PR URL into `pr:`. **On merge**: set `status: done`.
7. **Check the board after editing it.** `python3 scripts/board-check.py` is read-only and exits 0 when the board is consistent. It catches what re-reading has repeatedly missed by eye — **duplicate frontmatter keys** above all, because YAML keeps the *last* one, so a shadowed `worktree:`/`pr:`/`security_review:`/`review_round:` leaves the line you actually edited looking correct while the file means the opposite. It also catches board-row/file status disagreement, a `todo` holding an owner, a `done` task still declaring a `checkpoint.worktree`, a missing `pr:`, unresolved `depends_on`, and vocabulary drift. `scripts/test-all.sh` runs it too.

   **Optional: run it automatically.** `scripts/board-check-hook.py` is a `PostToolUse` hook that stays silent unless the edit touched `.claude/tasks/`. It is **not** registered for you — deliberately. A hook committed to shared config executes on every clone with no prompt, which would make that script a supply-chain surface for anyone who ever collaborates here. Opt in per checkout by adding this to your own **`.claude/settings.local.json`** (personal, gitignored):

   ```json
   {
     "hooks": {
       "PostToolUse": [
         {
           "matcher": "Edit|Write|MultiEdit",
           "hooks": [
             { "type": "command",
               "command": "python3 \"${CLAUDE_PROJECT_DIR}/scripts/board-check-hook.py\"",
               "timeout": 20 }
           ]
         }
       ]
     }
   }
   ```

8. Board-state edits (status/owner flips) are working-tree edits in the meta repo — batch-commit them via a `chore/board-sync` PR periodically or when a milestone completes; don't open a PR per status flip.

## Current work

No milestone is open. M2 (the complete domain model) is tagged `M2` and M3 (cost first, on erfeamor.com) is tagged `M3`; both are in [TASKS.md](TASKS.md) as folded tables.

**Start at [TASKS.md](TASKS.md)'s *Now / Next / Later* lane**, which orders the claimable work and marks the dated items; `depends_on` stays authoritative wherever the two disagree. Before trusting any prose in a task file that has been open a while, read [HISTORY.md](HISTORY.md): its sweeps record prose that was true when written and never re-checked.

Done tasks from before 2026-11 often show unticked acceptance boxes. Their evidence is in each file's checkpoint or close-out notes; the boxes were not back-filled.
