---
id: T-073
title: "Docs still describing the retired CI host"
repo: cross-repo
status: in_review
owner: tech-product-owner
branch: docs/retire-ci-host-prose
pr: https://github.com/erfeamor/curriculum/pull/148
depends_on: [T-064]
risk: trivial
security_review: false
---

## Why

T-064 deleted the CI host and the meta repo's English docs were updated, but some files were missed (found by the 2026-12-05 board sweep).

## Scope

One PR per repo:

- **meta:** `README.es.md` still describes Jenkins, DroneCI and the old pipelines. Bring it in line with `README.md`, including the `M3` state and the domain.
- **cv-admin-react:** `CLAUDE.md` says the old Drone deploy key "is removed with the CI host by T-064"; it has been removed.
- **cv-observability:** `docs/logging.md` says the doorbell and reaper Lambdas log to their own groups; they no longer exist.

## Acceptance criteria

- [x] No current-state prose in any repo's docs names Jenkins, Drone or the doorbell as live. Historical notes stay.
- [x] `README.es.md` matches `README.md`'s CI, deploy and infrastructure sections.

## Progress (2026-12-22)

One PR per repo: meta (this one), [cv-admin-react#20](https://github.com/erfeamor/cv-admin-react/pull/20), [cv-observability#4](https://github.com/erfeamor/cv-observability/pull/4). `README.es.md` now mirrors `README.md` for CI/CD, infrastructure and roadmap (CRLF endings kept). The status moves to done when all three are merged.
