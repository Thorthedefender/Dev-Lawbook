# Current project workflow rules

Owner directions recorded as of December 30, 2026. These supplement the baseline within their stated scope, rather than rewriting historical workflows.

## Priority 0 — lawbook maintenance

- [AMEND-2026-12-25-002](2026-12-25-priority-zero-maintenance.md): lawbook upkeep accompanies every project and every development batch. Capture material evidence and submit amendments for owner ratification. Existing project priorities and approvals remain intact.

- [AMEND-2026-12-25-004](2026-12-25-continued-work-bundled-review.md): keep independent development moving while proposals are pending; related lawbook additions/edits may receive one clearly identified review and approval, with each item recorded separately.

## Cross-project controls

- Obtain explicit owner approval before running, rerunning, dispatching, or knowingly triggering GitHub Actions. Prefer local validation where practical.
- Preserve evidence and rollback paths; separate implementation, validation, acceptance, release, and deployment.
- [AMEND-2026-12-30-001](2026-12-30-remote-commit-preservation.md): commit validated transactions and publish promptly to approved remote working branches; verify remote heads and content, record any publication blocker and preserve recoverable evidence. All existing workflow, branch and release gates remain in force.
- Obtain separate authorization for production deployment, destructive actions, financial commitments, and live payments.
- Do not claim a commit, test, release, or deployment that has not been verified. Distinguish local results from remote evidence and actual device acceptance.
- Record actual owner approval for lawbook additions/edits using the [signed approval method](2026-12-25-signed-approval-method.md).
- The blocker-continuation rule is in [AMEND-2026-12-25-001](2026-12-25-blocker-continuity.md).

## Project-specific directions

- LFC: If LFC can own a capability, it owns it; adapt a vetted existing component when the necessary equivalent has not yet been built, until an appropriate owned replacement exists. Routine engineering is authorized within the applicable reviewed build-plan scope, but product acceptance and separate release gates remain the owner's.
- MSC: PR37 has been merged; carryover deliverables belong in its existing draft PR51. Complete one original numbered transaction at a time through implementation, targeted validation and an individually traceable commit/closure. If genuinely blocked, document the evidence and prerequisite, leave it pending and continue the next independent eligible transaction. Distinguish local engineering closure from formal acceptance. PR38–42 remain gated and in dependency order; do not open unnecessary PRs. The owner's temporary CI hold permits commits/pushes only where workflow triggers are verified held. Deployment remains held.

  approved: LFC-Dot (edit) on 2026-12-26T19:42:06-06:00

  **Ratifying authority:** ThorTheDefender.

  **Associated revision:** MSC project workflow rule edit; baseline `7d528b2acd9d2379494d7a9c80aaf6695bfdc1c0`. Git history identifies the accepted edit.

  **Conditional CI edit:** Thor's December 27 direction authorizes one PR51 validation CI cycle only once 100 of the original 500 distinct local engineering closures are verified on the published head. Partial and validation-pending work does not count. No workflow modification, merge or deployment is authorized. Below the threshold and after this single cycle, the CI hold remains; further runs require separate approval. This is a record of the owner's conditional direction, not additional execution authority.

  approved: LFC-Dot (edit) on 2026-12-27T09:35:20-06:00

  **Ratifying authority:** ThorTheDefender.

  **Associated revision:** MSC conditional CI workflow record edit; baseline `73e73ef3fc21dbf18aa5624b329df30c8104e784`. Git history identifies the accepted edit.

  **Completion-first workflow edit:** PR51 shall use the completion-first queue, beginning with eligible originally implemented/validation-pending transactions. Complete and individually validate each original ID; publish traceable commits and distinguish local engineering closure from formal verification. The 100/500 distinct local closure CI gate, existing one-run limits, deployment hold and later-PR dependency order remain unchanged.

  approved: LFC-Dot (edit) on 2026-12-27T11:40:34-06:00
  
  **Ratifying authority:** ThorTheDefender.
  
  **Associated revision:** MSC completion-first workflow record edit; baseline `19240db347a85bcdb5e7f245a8e8213568c1854a`. Git history identifies the accepted edit.

  **Specific one-shot hosted validation record edit:** Thor separately authorized two reviewed PR51-only hosted validation exceptions before the conditional milestone. The earlier isolated run passed 205 checks; the later run passed 217 isolated fixture checks and four PowerShell syntax-only checks, with no target scripts executed. Both authorizations are specific to their exact reviewed revision and one run; each is spent on execution. A historical rerun cannot validate a later revision. Any later workflow definition or run remains subject to applicable separate owner approval. The existing conditional 100/500 authorization and deployment hold remain unchanged; no merge, live-host or formal acceptance is established by these results.

  approved: LFC-Dot (edit) on 2026-12-27T18:47:56-06:00
  
  **Ratifying authority:** ThorTheDefender.
  
  **Associated revision:** MSC specific one-shot hosted validation record; baseline `629fdab087904fdec9e517ad3320cfd5f6603746`. Git history identifies the accepted edit.

  **PR51 merge and PR38 continuation record edit (supersedes the earlier PR51-specific operational direction):** Thor authorized the outstanding-deliverable record, PR51 merge into main, and separately approved main validation and deployment attempt. PR51's 415 unfinished original items carry into PR38 together with 16 new objectives, for 431 tracked items. Continue one original transaction at a time, distinguish local engineering closure from integration and formal acceptance, and preserve the exact remaining gates. Owner-approved hosted validation of the published PR38 batch succeeded; this is not PR38 deployment or formal owner acceptance. Thor explicitly paused MSC after that CI result on December 28. Leave MSC development paused until further owner direction. Prior PR51 threshold and specific one-shot CI authorizations are historical and spent or superseded; later workflows, publication and deployment remain subject to their applicable separate approvals. This record does not authorize a new run, merge, deployment or resume.

  approved: LFC-Dot (edit) on 2026-12-28T19:21:46-06:00

  **Ratifying authority:** ThorTheDefender.

  **Associated revision:** MSC PR51 merge, PR38 carryover and pause record edit; baseline `c47f705e452e15a0c98f3fa591f3f903dc36b4b0`. Git history identifies the accepted edit.

- RMM, Kingdom-Plugin, and Project-Evolution: work on the individually designated working branch, not the owner's original branch or main, absent further explicit direction.
- Kingdom-Plugin and Project-Evolution: research, planning, and draft design are distinct review stages; implementation follows accepted design.
- Future moonshots require individually selected scopes and repositories when the owner chooses to proceed.

The original RMM archive records owner-controlled ZIP handoff without unapproved AI commits or pushes. Later specific branch/workflow authorizations allow only the designated work; they do not establish blanket commit, CI, merge, or deployment permission.
