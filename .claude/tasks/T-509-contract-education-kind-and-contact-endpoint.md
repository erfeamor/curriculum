---
id: T-509
title: "Contract: education kind and the contact endpoint"
repo: cross-repo
status: todo
owner:
branch: docs/contract-kind-contact
pr:
depends_on: [T-412]
risk: normal
security_review: true
---

## Why

T-412 decided two data changes for the 3D city (see that task). The contract is the first step, and API work must match it exactly.

## Scope

- **`education.kind`**: `DEGREE | CERTIFICATION | AWARD`, default `DEGREE`, present in every response (rule 7, never absent). For `CERTIFICATION` and `AWARD`, `startDate` is the date obtained and `endDate` must be `null`; the "null end date means current" rule applies to `DEGREE` only. The BFF aggregate passes `kind` through. Ordering is unchanged (`startDate` descending).
- **`POST /bff/api/v1/people/:id/contact`**, anonymous: body `{ name, replyTo, message, challenge, solution, website }` (`website` is a honeypot and must be empty). `202` on accept, `400` on invalid input, `429` on a limit, never a body that reveals the recipient. Also a `GET .../contact/challenge` that returns a signed proof-of-work challenge. Limits: body at most 2 kB, message at most 1,000 characters, per-IP rate, and a global daily cap.
- State plainly that the person's email never appears in any response and that the recipient is looked up on the server.

## Acceptance criteria

- [ ] Contract amended and merged; the amendment is listed in the contract header.
- [ ] Every field, status code and limit above is written down, so T-160, T-161, T-213, T-214 and T-308 have nothing to guess.
