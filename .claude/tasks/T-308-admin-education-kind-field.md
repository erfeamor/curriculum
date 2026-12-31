---
id: T-308
title: "Admin: choose the education kind"
repo: cv-admin-react
status: todo
owner:
branch: feat/education-kind
pr:
depends_on: [T-161]
risk: normal
security_review: false
---

## Why

The owner needs to enter certifications and awards.

## Scope

- A kind selector in the education form (default Degree); the end-date field is disabled for certifications and awards, matching T-509. Tests, keyboard access and a story.

## Acceptance criteria

- [ ] Saving each kind round-trips; the 409 handling still works.
