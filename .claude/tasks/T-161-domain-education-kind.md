---
id: T-161
title: "Domain service: education.kind with validation"
repo: cv-domain-service
status: todo
owner:
branch: feat/education-kind
pr:
depends_on: [T-160, T-509]
risk: normal
security_review: false
---

## Why

The domain service owns the rules (T-509): `endDate` must be null for a certification or award.

## Scope

- Entity, DTOs, validation (`400` when a non-degree carries an `endDate`), OpenAPI. Tests first, including the default and the version/409 behaviour staying intact.

## Acceptance criteria

- [ ] Tests for every kind, the validation rule and the default pass; the Swagger doc shows the enum.
