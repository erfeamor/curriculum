---
id: T-420
title: "Docs and the live check on erfeamor.com"
repo: cross-repo
status: todo
owner:
branch: docs/city
pr:
depends_on: [T-419]
risk: normal
security_review: false
---

## Why

READMEs, CLAUDE.md files and the architecture doc must describe the city; the deploy must be verified live.

## Scope

- Update `cv-public-vanilla` README and CLAUDE.md, the meta `README.md` and `README.es.md` (same content, Spanish keeps its CRLF endings), and `docs/architecture.md`.
- Check on `erfeamor.com`: the HTML CV, entering and leaving the city, 3D off, the chunk's cache headers, and that `/react` and `www` are unaffected.

## Acceptance criteria

- [ ] Docs match the live site. The live check is recorded in this file.
