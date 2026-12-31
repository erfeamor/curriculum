---
id: T-214
title: "BFF: the contact endpoint with abuse guards"
repo: cv-bff-node
status: todo
owner:
branch: feat/contact-endpoint
pr:
depends_on: [T-509, T-074]
risk: normal
security_review: true
---

## Why

The email stays private (human, 2026-12-31) but the centre has a "contact me" action that sends the owner an email. A public endpoint that sends mail is an abuse target (spam, cost, header injection).

## Scope

- Implements T-509 exactly. The recipient is read **server-side** from the person's record with the BFF's service token; no response ever contains it.
- Guards, all of them: honeypot field; a self-hosted **proof-of-work challenge** (signed, expires in minutes, single use; no third-party captcha); a minimum time between challenge and submit; per-IP rate limit; a **global daily cap** (it also caps cost); 2 kB body limit; strict validation; plain-text mail only; user input never goes into a header except a validated `Reply-To`, with CR/LF rejected; same-origin only.
- Mail goes out through SES (T-074). When the cap is hit, answer `429`, never queue.
- Tests first: each guard has a failing case, plus header-injection and oversize cases.

## Acceptance criteria

- [ ] Each guard is shown rejecting its abuse case in a test, and the happy path sends one mail in an integration test against a stubbed SES.
- [ ] A security review (`/security-review`) is recorded.
