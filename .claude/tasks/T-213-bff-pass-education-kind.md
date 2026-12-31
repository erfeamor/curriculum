---
id: T-213
title: "BFF: pass education.kind through the aggregate"
repo: cv-bff-node
status: todo
owner:
branch: feat/education-kind
pr:
depends_on: [T-161]
risk: normal
security_review: false
---

## Why

The BFF rebuilds each field (allowlist), so a new field is dropped until it is added.

## Scope

- Add `kind` to the education normalizer and the types; a test proves an unknown extra field is still dropped.

## Acceptance criteria

- [ ] The `/cv` payload carries `kind`; allowlist tests stay green.
