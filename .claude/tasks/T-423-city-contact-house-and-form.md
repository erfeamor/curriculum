---
id: T-423
title: "Contact: the centre's Contact me house and form"
repo: cv-public-vanilla
status: todo
owner:
branch: feat/contact-form
pr:
depends_on: [T-214, T-417, T-418]
risk: normal
security_review: true
---

## Why

The email is private; the visitor writes a message instead (T-412). The HTML fallback must have the same form.

## Scope

- A "Contact me" house in the centre opens an HTML panel with the form; the plain HTML CV has the same form.
- Solve the proof-of-work challenge in the browser (a Web Worker, about a second), send the honeypot empty, show clear success and error states (`202`, `400`, `429`).
- No third-party script; CSP-friendly; accessible labels and keyboard use.

## Acceptance criteria

- [ ] Tests for the form states and the challenge solver. [ ] A manual run against the deployed BFF sends one mail.
