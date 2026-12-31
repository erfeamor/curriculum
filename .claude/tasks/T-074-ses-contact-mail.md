---
id: T-074
title: "SES identity and sending permission for the contact endpoint"
repo: cv-infra
status: todo
owner:
branch: feat/ses-contact
pr:
depends_on: [T-412]
risk: normal
security_review: true
---

## Why

T-214 must send mail. SES costs about $0.10 per thousand emails, so it fits the cost-first rule; the account starts in the SES sandbox, which only sends to verified addresses. The only recipient is the owner, so the sandbox is enough and no production-access request is needed.

## Scope

- SES identity for `erfeamor.com` with DKIM records in Route 53, plus the owner's address verified as the recipient.
- IAM on the app host's role: `ses:SendEmail` only, only from the one contact address.
- **Check first** that the private, IPv6-only host can reach the SES API endpoint (the host has no public IPv4). If it cannot, say so in this task and propose the cheapest fix before building anything.
- A budget or alarm note: the global daily cap in T-214 is the cost guard.
- Terraform tests and `check-static` as for any cv-infra change. **The human runs `terraform apply`.**

## Acceptance criteria

- [ ] `terraform plan` is clean after apply, a test mail arrives from the host, and the cost note is in cv-infra's CLAUDE.md.
