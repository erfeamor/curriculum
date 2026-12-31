---
id: T-422
title: "City: certifications and awards in the education district"
repo: cv-public-vanilla
status: todo
owner:
branch: feat/city-education-kinds
pr:
depends_on: [T-415, T-213]
risk: normal
security_review: false
---

## Why

Certifications and awards share the education district (T-412).

## Scope

- Same strip, smaller variants of the small wide building, one style per kind; the HTML panel and the HTML CV show the kind.
- Tests for each kind and for a payload without `kind` (old data).

## Acceptance criteria

- [ ] Each kind renders in the city and in the HTML CV, with the usual escape and empty-data tests.
