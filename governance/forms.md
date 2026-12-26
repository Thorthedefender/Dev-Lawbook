# Form schedule — amendment, precedent and bench trial templates

## Motion to amend

```text
MOTION: Amend [Article / Section / Case / Reference]
Reason: [why clarification, addition, correction, replacement, or retirement is needed]
Evidence: [case, project event, blocker, owner decision, test result, or release need]
Proposed change: [plain-language rule]
Status: Proposed / Accepted / Deferred / Rejected
```

## Case study entry

```text
CASE-[AREA]-### - [Short name]
Facts:
Holding:
Rule Created:
References:
```

## Release bench trial finding

```text
RELEASE TRIAL: [version / scope]
Question: [what is being approved]
Evidence reviewed: [tests, devices, blockers, docs, rollback]
Finding: Approved / Approved with narrowed scope / Deferred / Rejected
Owner authority: [approval text/date]
```

## Blocker record — added December 25, 2026

```text
Item / exact revision:
Status: BLOCKED (pending)
Blocker:
Observed evidence:
Prerequisite to resume:
Dependent items held:
Next independent eligible item:
Review / resolution:
```

## Signed approval record — Article XIV, §14.7

Use this record only after actual owner ratification. Choose the actual change type, and record the time zone.

```text
approved: [operator] (addition/edit) on [timestamp]
Ratifying authority: ThorTheDefender
Associated amendment or edit revision: [identifier and revision]
```

Example: `approved: LFC-Dot (addition) on 2026-12-25T22:28:59-06:00`.

See [AMEND-2026-12-25-003](../amendments/2026-12-25-signed-approval-method.md). The record is evidence of real approval, not a substitute for it.

## Bundled proposal review — Article XIV, §14.8

```text
BUNDLE: [identifier / title]
Item 1: [identifier, change type, exact proposal, reason and evidence]
Item 2: [identifier, change type, exact proposal, reason and evidence]
[Additional clearly identified items]
Owner finding: [approved all, specifically approved items, rejected or deferred items]
Ratifying authority: ThorTheDefender
Approval time and time zone: [timestamp]
Individual signed records for accepted items: approved: [operator] (addition/edit) on [timestamp]
```

See [AMEND-2026-12-25-004](../amendments/2026-12-25-continued-work-bundled-review.md); independent eligible work may continue during review. Record each item’s actual disposition, never assume pending text is governing.
