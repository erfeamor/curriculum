---
id: T-412
title: "Decide the data behind the centre's contact and the \"others\" district"
repo: cross-repo
status: todo
owner:
branch: spike/city-contact-others-data
pr:
depends_on: []
risk: normal
security_review: true
---

## Why

Two parts of the idea have no data today. The public payload `GET /bff/api/v1/people/:id/cv` carries name, headline, location, summary and the four sections, and **never an email** (contract rule 5 strips ids, versions and emails). There is no contact field at all, and no section that is not experience, education, skills or projects.

## Scope

Decide with the human, then file the follow-up tasks (this task decides, it does not build):

- **Contact in the centre:** which links go public (LinkedIn, GitHub, a contact form, a mail link) and which stay private; whether an email may be public at all (spam, privacy). Needs a contract change, a column in `cv-database`, the domain service, the BFF allowlist and the admin form.
- **"Others" district:** what lives there (languages, certifications, interests, talks) and whether it is a new section (a new resource across all five repos) or derived from existing data (for example skills grouped by category).
- Cheapest path: ship the city without them and add them later. Say so if that is the choice.

## Acceptance criteria

- [ ] A written decision in this file: what is public, which fields, which section.
- [ ] Follow-up tasks filed for every repo it touches, with the contract change first. If the choice is "later", T-414 treats both as absent.

## Update after the T-411 spike (2026-12-31)

The centre now has one house per personal field (name, headline, address, summary, phone, email). Phone and email are stripped from the public payload today, and the model has only a `location` text, no street address. The full list of unused data is in [docs/city-design.md](../../docs/city-design.md).
