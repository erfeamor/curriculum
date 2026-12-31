---
id: T-160
title: "Migration: education.kind"
repo: cv-database
status: todo
owner:
branch: feat/education-kind
pr:
depends_on: [T-509]
risk: normal
security_review: false
---

## Why

Certifications and awards go in the education district (T-412). A `kind` column keeps them apart from degrees without a new table.

## Scope

- `V3__education_kind.sql`: `kind ENUM('DEGREE','CERTIFICATION','AWARD') NOT NULL DEFAULT 'DEGREE'`. Existing rows become `DEGREE`.
- Dev seed: add one certification and one award (seeds live only in `sql/dev-seeds/`).
- Runs against MySQL 8.4 in the migration gate. Production migrates on merge, so check that the default keeps old code working.

## Acceptance criteria

- [ ] The migration gate is green and existing rows read back as `DEGREE`.
