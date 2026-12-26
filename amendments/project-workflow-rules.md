# Current project workflow rules

Owner directions recorded as of December 25, 2026. These supplement the baseline within their stated scope, rather than rewriting historical workflows.

## Priority 0 — lawbook maintenance

- [AMEND-2026-12-25-002](2026-12-25-priority-zero-maintenance.md): lawbook upkeep accompanies every project and every development batch. Capture material evidence and submit amendments for owner ratification. Existing project priorities and approvals remain intact.

- [AMEND-2026-12-25-004](2026-12-25-continued-work-bundled-review.md): keep independent development moving while proposals are pending; related lawbook additions/edits may receive one clearly identified review and approval, with each item recorded separately.

## Cross-project controls

- Obtain explicit owner approval before running, rerunning, dispatching, or knowingly triggering GitHub Actions. Prefer local validation where practical.
- Preserve evidence and rollback paths; separate implementation, validation, acceptance, release, and deployment.
- Obtain separate authorization for production deployment, destructive actions, financial commitments, and live payments.
- Do not claim a commit, test, release, or deployment that has not been verified. Distinguish local results from remote evidence and actual device acceptance.
- Record actual owner approval for lawbook additions/edits using the [signed approval method](2026-12-25-signed-approval-method.md).
- The blocker-continuation rule is in [AMEND-2026-12-25-001](2026-12-25-blocker-continuity.md).

## Project-specific directions

- LFC: If LFC can own a capability, it owns it; adapt a vetted existing component when the necessary equivalent has not yet been built, until an appropriate owned replacement exists. Routine engineering is authorized within the applicable reviewed build-plan scope, but product acceptance and separate release gates remain the owner's.
- MSC: Keep work in the existing planned pull requests, in dependency order; complete and validate PR37 before progressing PR38–42. Do not open unnecessary pull requests.
- RMM, Kingdom-Plugin, and Project-Evolution: work on the individually designated working branch, not the owner's original branch or main, absent further explicit direction.
- Kingdom-Plugin and Project-Evolution: research, planning, and draft design are distinct review stages; implementation follows accepted design.
- Future moonshots require individually selected scopes and repositories when the owner chooses to proceed.

The original RMM archive records owner-controlled ZIP handoff without unapproved AI commits or pushes. Later specific branch/workflow authorizations allow only the designated work; they do not establish blanket commit, CI, merge, or deployment permission.
