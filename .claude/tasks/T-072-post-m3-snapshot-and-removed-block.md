---
id: T-072
title: "After 2026-12-15: delete the old data-volume snapshot and the removed block"
repo: cv-infra
status: done
owner: tech-product-owner
branch: chore/post-m3-leftovers
pr: https://github.com/erfeamor/cv-infra/pull/63
depends_on: [T-069]
risk: normal
security_review: false
---

> **Dated:** not before **2026-12-15**.

## Why

T-069 deleted the old 8 GiB MySQL volume and kept its snapshot for a few weeks as a rollback. `storage.tf` still has the `removed` block that detached that volume from state.

## Scope

- Delete snapshot `snap-06959e64ad62b3259` (eu-west-3, 8 GiB). **Irreversible: needs the human's OK at the time.** The command is in `docs/runbooks/mysql-volume.md`.
- Remove `removed { from = aws_ebs_volume.mysql_data … }` from `storage.tf`, with any check or test that pins it.

## Acceptance criteria

- [x] Before deleting: the app host is healthy and a recent backup exists in the backup bucket.
- [x] The snapshot is gone and `terraform plan` is empty.
- [x] cv-infra's offline gates pass.

## DONE (2026-12-22)

With the human's OK: the dump of 2026-12-22 was in the backup bucket and the app host (`i-0f2999fd101493bcd`) was running. Snapshot `snap-06959e64ad62b3259` deleted (the account now has no snapshots). [cv-infra#63](https://github.com/erfeamor/cv-infra/pull/63) drops the `removed` block, relaxes check-static 27, and marks the runbook steps done; fmt, validate, check-static, `terraform test` (25 passed) pass and `terraform plan` says No changes.
