---
id: T-412
title: "Decide the data behind the centre's contact and the \"others\" district"
repo: cross-repo
status: done
owner: tech-product-owner
branch: spike/city-contact-others-data
pr: none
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

- [x] A written decision in this file: what is public, which fields, which section.
- [x] Follow-up tasks filed for every repo it touches, with the contract change first. If the choice is "later", T-414 treats both as absent.

## Update after the T-411 spike (2026-12-31)

The centre now has one house per personal field (name, headline, address, summary, phone, email). Phone and email are stripped from the public payload today, and the model has only a `location` text, no street address. The full list of unused data is in [docs/city-design.md](../../docs/city-design.md).

## DECISION (human, 2026-12-31)

- **Email stays private. Phone stays private** (the `phone` column is used by no service today and stays unused).
- **Contact:** the centre has a "Contact me" house that opens a form. The message is mailed to the owner **server-side**; the address never leaves the server. The endpoint carries every abuse guard listed in [T-214](T-214-bff-contact-endpoint.md). The HTML CV gets the same form.
- **No "others" district.** Languages stay in the skills district (they are skills with a category such as Languages). **Certifications and awards go in the education district**, as an `education.kind` (`DEGREE | CERTIFICATION | AWARD`), so the city has four districts plus the centre.
- **Address:** the centre's house is labelled "Location" (the existing city text); no street address is made public.

## Follow-ups filed

[T-509](T-509-contract-education-kind-and-contact-endpoint.md) (contract first) → [T-160](T-160-education-kind-migration.md) → [T-161](T-161-domain-education-kind.md) → [T-213](T-213-bff-pass-education-kind.md), [T-308](T-308-admin-education-kind-field.md), [T-424](T-424-react-site-education-kind.md), [T-422](T-422-city-education-kinds.md). Contact: [T-074](T-074-ses-contact-mail.md) (SES in cv-infra) → [T-214](T-214-bff-contact-endpoint.md) → [T-423](T-423-city-contact-house-and-form.md). Cost: SES is about $0.10 per thousand mails, the account stays in the sandbox (the only recipient is the owner), and the global daily cap bounds both spam and cost.
