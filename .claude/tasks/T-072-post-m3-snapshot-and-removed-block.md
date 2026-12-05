---
id: T-072
title: "After 2026-12-15: delete the old data-volume snapshot and the removed block"
repo: cv-infra
status: todo
owner:
branch: chore/post-m3-leftovers
pr:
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

- [ ] Before deleting: the app host is healthy and a recent backup exists in the backup bucket.
- [ ] The snapshot is gone and `terraform plan` is empty.
- [ ] cv-infra's offline gates pass.
