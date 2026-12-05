---
id: T-307
title: "Admin UI: add a Sign out button"
repo: cv-admin-react
status: todo
owner:
branch: feat/sign-out
pr:
depends_on: [T-306]
risk: normal
security_review: true
---

## Why

During T-306 the human wanted to force a new Cognito login on `erfeamor.com/admin` and had no way to. `logout()` exists in `CognitoContext.tsx`, but no UI calls it.

## Scope

- A visible Sign out control that calls `logout()`, which must also end the Cognito hosted-UI session (not just clear `sessionStorage`), and returns to an allowed logout URL.

## Acceptance criteria

- [ ] After Sign out, opening `/admin/` asks for credentials again.
- [ ] Unit tests cover the control and the logout redirect; the control is accessible by keyboard and has a story.
