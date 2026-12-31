# AMEND-2026-12-30-001 — Remote Commit Preservation

**Status:** Accepted (addition to Article III, §3.8).

approved: LFC-Dot (addition) on 2026-12-30T21:51:03-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** AMEND-2026-12-30-001; baseline `3b829bdb993ac083fb4be6d78d2f34e8cf81f7af`. Git history identifies the accepted addition.

## Rule

**3.8.** Commit every completed, validated transaction and publish it promptly to its approved remote Git working branch. Verify the remote head and content; distinguish local-only, published and released work. If publication is blocked, preserve a separate recoverable copy, record the exact blocker and pending commit, and continue independent work. Never bypass CI approval, branch controls or release gates to publish. No secrets or unrelated work in the remote commit.

## Reason and application

See [CASE-LFC-006 — Local Commit Is Not Remote Preservation](../cases/lfc.md#case-lfc-006--local-commit-is-not-remote-preservation). This amendment supplements the historical baseline, completion-first transaction discipline and the existing blocker-continuation rule. It does not authorize workflow triggers, merge, deployment or transfers of private data outside the approved repository.
