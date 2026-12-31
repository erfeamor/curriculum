---
id: T-508
title: "Tag M4 in all nine repos"
repo: cross-repo
status: todo
owner:
branch: chore/m4-release
pr:
depends_on: [T-420, T-422, T-423, T-308, T-424]
risk: normal
security_review: false
---

## Why

Same procedure as M2 and M3 (CLAUDE.md, Releases).

## Scope

- `scripts/release-manifest.sh M4` on a branch, merge by PR, then `scripts/release-tag.sh M4` on the updated `master`.

## Acceptance criteria

- [ ] `scripts/release-verify.sh M4` passes.
