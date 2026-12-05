---
id: T-507
title: "Decide whether to move the CV to serverless before the credits expire (May 2027)"
repo: cross-repo
status: todo
owner: 
branch: spike/cv-serverless-decision
pr:
depends_on: [T-506]
risk: normal
security_review: false
---

> **Conditional, dated.** Not schedulable before **2027-05-01**. Claim it then, so the decision lands before the credits expire on **2027-07-12** and the bill starts going to the card.

## Why

[T-506](T-506-spike-serverless.md) priced the move ([docs/spike-serverless.md](../../docs/spike-serverless.md)) and said no-go **today**: it saves ~$6.90/month, only after 2027-07-12, for a rewrite of the data layer (JPA on Aurora DSQL, no foreign keys, Flyway, cold starts). That verdict depends on one thing that will change: the human is building budgetPlanner serverless, which tries some of the same pieces in practice.

> **Input changed, 2026-11-22.** budgetPlanner's refinement chose **DynamoDB + S3 Vectors, not Aurora DSQL** (its `docs/plan.md`, decision R3). This task will get budgetPlanner's measured Lambda + DynamoDB cost and experience instead of DSQL experience (budgetPlanner task T-032, due 2027-04-30). Any DSQL question for the CV needs its own small spike.

## Scope

Re-decide, with measurements instead of estimates:

- **Inputs:** budgetPlanner's real AWS cost (Cost Explorer, tagged by app); how Lambda and DynamoDB behaved there (cold starts, deploys, limits hit), from its task T-032's note; the CV's run rate then (it was **$0.25/day** on 2026-11-20); credits left and the card bill expected from 2027-07-12.
- **Re-price** the CV move with that experience, and list what is reusable (infra modules, migration flow, auth).
- **If the CV move still means Aurora DSQL**, file a small spike first (IAM-token connections, migrations, missing foreign keys); budgetPlanner won't have proven it.
- **Budgets after 2027-07-12:** retire cv-infra's `credit_runway` budget (informational only once the credits are gone) and re-check the `gross_usage` limit.
- **Also price the cheaper levers** T-506 did not: a one-year Compute Savings Plan on the app host, and any host right-sizing.

## Acceptance criteria

- [ ] A short decision note (update docs/spike-serverless.md or add a dated section) with go / no-go, and the number it rests on.
- [ ] On **go**: follow-up tasks per repo, with the migration order and the date the host can be switched off. On **no-go**: say what the bill will be after 2027-07-12 and that the host stays.
