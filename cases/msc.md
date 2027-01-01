# MSC case law

## CASE-MSC-001 — Current Scope Before Display

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-25T22:39:48-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-001; baseline `7cb01d2e4431bfce8b31c177603d67a177e020bb`. Git history identifies the accepted addition.

**Facts:** A filtered calendar view could retain records and controls belonging to the previous selection, or allow older asynchronous responses to overwrite the current view. Five isolated fixtures reproduced defects; six passed after repair.

**Holding:** A loaded screen is not proof of correct scope. A response must still belong to the current selected scope and refresh revision before it is displayed; stale or unavailable records must be withheld, not presented as valid.

**Rule reinforced:** Article V §§5.1, 5.6 and Article VII §7.4; CASE-RMM-005.

**Evidence:** synthetic local checks only, not actual browser, service, or production acceptance.

See [Article V](../articles/05-data-law.md), [Article VII](../articles/07-testing-and-verification-law.md) and [CASE-RMM-005](rmm.md). Detailed verification evidence is retained in the corresponding authorized project record.

### Follow-up evidence (edit/additional evidence; no new rule)

**Status:** Accepted evidence edit; original holding retained.

approved: LFC-Dot (edit) on 2026-12-26T08:16:16-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-001 follow-up evidence; baseline `9ca369826e30fd9c0cb099beaf97bb2ede5461b7`. Git history identifies the accepted edit.

The same selected-scope freshness defect was independently reproduced in two additional filtered read views handling financial and medical records. Nine of eleven synthetic checks failed before correction; all eleven passed after, and the combined calendar, minor-unit and scope-view checks passed 22/22. Existing request destinations, action handlers, permissions and durable records remained unchanged. These fixtures used synthetic records and stub presentation responses only, not actual financial or medical information, live integration or production acceptance. Applying the existing precedent across independently confirmed affected views is preferable to duplicating new governing rules.

## CASE-MSC-002 — Exact Values Before Financial Display

**Status:** Accepted precedent (addition) in the same approval bundle; not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-25T22:48:07-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-002, accepted with AMEND-2026-12-25-004; baseline `43a5b0e8ee153072c44ef2d530ec91bd12678dd4`. Git history identifies the accepted addition.

**Facts:** A financial view coerced malformed, missing, or imprecise numeric data into displayed minor-unit amounts, including apparent zero and misleading sign styling. Four isolated tests reproduced defects; all five passed after the repair.

**Holding:** Display monetary observations only when the amount is exactly representable and its currency is valid; otherwise identify the value as unavailable. A real zero is distinct from unknown. Preserve the underlying records.

**Rule reinforced:** Article V §5.1 and Article VII §§7.3–7.4.

**Evidence:** synthetic display fixtures, not actual financial records or live acceptance.

See [Article V](../articles/05-data-law.md), [Article VII](../articles/07-testing-and-verification-law.md), and [AMEND-2026-12-25-004](../amendments/2026-12-25-continued-work-bundled-review.md). Detailed evidence remains in the authorized project record.

## CASE-MSC-003 — Delayed CI Evidence

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-26T19:42:06-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-003; baseline `7d528b2acd9d2379494d7a9c80aaf6695bfdc1c0`. Git history identifies the accepted addition.

**Facts:** An approved PR update initially showed no workflow runs; a later check found two automatic runs, one successful and one failed.

**Holding:** Evaluate workflow triggers against the actual source/target branches, cumulative changes and workflow configuration. An initially empty run list is not proof that no run will occur; recheck observed events, obtain approval for possible workflow triggers, and preserve failed evidence without an unauthorized rerun.

**Rule reinforced:** Existing CI approval direction and Article VII.

Detailed evidence remains in the authorized project record.


### Follow-up evidence (edit/additional evidence; no new rule)

**Status:** Accepted evidence edit; original holding retained.

approved: LFC-Dot (edit) on 2026-12-28T19:21:46-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-003 follow-up evidence; baseline `c47f705e452e15a0c98f3fa591f3f903dc36b4b0`. Git history identifies the accepted edit.

An enabled workflow and a completed run with skipped jobs did not establish successful validation or deployment. Subsequent successful hosted validation and advancement of an approved revision were independently observed; physical installation and host acceptance remained distinct. Record enabled configuration, run initiation, conclusion and actual job results, approved revision, installed revision, and operational acceptance separately. No authorization to run further workflows follows from a prior result.

Detailed evidence remains in the authorized project record.

### Follow-up evidence (edit/additional evidence; no new rule)

**Status:** Accepted evidence edit; original holding retained.

approved: LFC-Dot (edit) on 2026-12-31T23:17:50-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-003 follow-up evidence; baseline `9a359e7d63331a5a1953003e31980dbf0a0f89e0`. Git history identifies the accepted edit.

A manual workflow was queued for 176 minutes, cancelled without job steps, and a separately approved retry on the exact candidate passed its actual job in 145 seconds. GitHub confirmed a hosted-runner assignment backlog. A queue delay or cancellation is not a code result. Record queue time, execution, exact candidate, attempt and outcome separately; do not modify code solely because runners are unavailable or retry without approval.

Detailed evidence remains in the authorized project record.

## CASE-MSC-004 — Completed Interaction Before Persistence

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-26T19:42:06-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-004; baseline `7d528b2acd9d2379494d7a9c80aaf6695bfdc1c0`. Git history identifies the accepted addition.

**Facts:** A local visualizer persisted incomplete gestures and accepted unrelated pointer input; ten fixture failures were reproduced and 18 checks passed after repair.

**Holding:** Separate temporary interaction state from a completed intentional action. Persist only completed changes, reject unrelated input and restore the preceding local preference on interruption. Synthetic input tests do not establish actual device/browser acceptance.

**Rule reinforced:** Articles V and VII.

Detailed evidence remains in the authorized project record.

## CASE-MSC-005 — Enabled Constraint Is Not Verified Integrity

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-26T19:42:06-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-005; baseline `7d528b2acd9d2379494d7a9c80aaf6695bfdc1c0`. Git history identifies the accepted addition.

**Facts:** Synthetic database review falsely accepted orphaned records; a narrower integrity check also missed a known constraint violation on the tested read-only connection. Separate invariant checks and actual pending migration admission corrected these defects; incompatible sources were held before writes.

**Holding:** A configured enforcement flag or passing narrower diagnostic does not prove integrity. Verify the required invariants separately, check prerequisites before mutation, hold combined success on failure, and preserve source records. Distinguish local fixture observations from broader live acceptance.

**Rule reinforced:** Articles V and VII.

Detailed evidence remains in the authorized project record.

## CASE-MSC-006 — Scope Before Replay Receipt

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-27T09:35:20-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-006; baseline `73e73ef3fc21dbf18aa5624b329df30c8104e784`. Git history identifies the accepted addition.

**Facts:** A synthetic replay witness returned a duplicate record without checking its scope. Four of six isolated checks failed before repair; twenty selected local checks passed afterward. Actual upstream scope and live acceptance remain pending.

**Holding:** A matching replay or idempotency identifier alone is not evidence that a receipt belongs to the current authorized scope. Hold conflicting scope without disclosing the other receipt or silently creating a duplicate. Preserve valid same-scope replays; independently test both positive and negative cases.

**Rule reinforced:** Article V §5.3, Article IX §§9.1, 9.3, 9.5, and CASE-MSC-001.

Detailed evidence remains in the authorized project record.


## CASE-MSC-007 — Static Diagnostic Errors, Not Raw Arguments

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-27T09:35:20-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-007; baseline `73e73ef3fc21dbf18aa5624b329df30c8104e784`. Git history identifies the accepted addition.

**Facts:** Four manual diagnostic entrypoints exposed synthetic private input and invocation details in parse errors or help. Seven independent methods failed before repair; 62 selected local checks passed afterward. Wider runtime surfaces remain pending.

**Holding:** Treat command-line arguments, invalid tokens, invocation paths and exception text as potentially private. Use stable reason codes and static usage, not raw supplied inputs. Preserve useful help and nonzero failure status. Test synthetic marker absence in stdout and stderr and reject invalid input before resource reads. This does not establish shell-history or OS argument confidentiality.

**Rule reinforced:** Article IX §9.5.

Detailed evidence remains in the authorized project record.



### Follow-up evidence (edit/additional evidence; no new rule)

**Status:** Accepted evidence edit; original holding retained.

approved: LFC-Dot (edit) on 2026-12-28T19:21:46-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-007 follow-up evidence; baseline `c47f705e452e15a0c98f3fa591f3f903dc36b4b0`. Git history identifies the accepted edit.

Synthetic presentation checks found raw transport errors, stale inactive labels and identifiers, malformed records, and misleading review controls. The repairs used bounded, redacted presentation and held malformed, missing, inactive or inconsistent records rather than presenting them as valid. This corroborates defensive data minimization; a displayed scope or successful fixture does not establish authoritative permission or live acceptance.

Detailed evidence remains in the authorized project record.

## CASE-MSC-008 — Read-Only Inspection Must Not Recreate State

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-27T09:35:20-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-008; baseline `73e73ef3fc21dbf18aa5624b329df30c8104e784`. Git history identifies the accepted addition.

**Facts:** A disposable audit fixture recreated a missing store and changed its journal policy through a writable connection. Six new methods failed before repair; 52 selected local checks passed afterward. Broader views, actual permissions and live acceptance remain pending.

**Holding:** A declared read-only inspection must not initialize a missing database or change persistent journal policy. Use read-only access; report missing or unavailable data as unknown or held rather than an empty replacement. Verify write denial, preserve state and journal policy, and distinguish sidecar mechanics from mutation.

**Rule reinforced:** Article V §§5.3, 5.6 and Article VII.

Detailed evidence remains in the authorized project record.

## CASE-MSC-009 — Validate the Requested Postcondition Before Commit

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-27T10:07:23-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-009; baseline `0112f6a71851d088b3e5d99dc384ec121c2f1fe6`. Git history identifies the accepted addition.

**Facts:** Disposable persistence fixtures demonstrated that a held operation could leave a mismatching committed record and receipt or an untyped missing-record error. Five of six new methods failed before repair; 34 selected checks passed afterward. Earlier successful units were preserved. Wider cross-store and live acceptance remain pending.

**Holding:** An operation that reports rejection or a hold must not silently commit a mismatching requested postcondition. Verify the exact expected result and corresponding receipt within an atomic write before commit, with a typed hold and rollback on failure. Preserve earlier independently committed units. For non-atomic effects, accurately record the partial result rather than claim full rollback. Test actual disposable persistence failures and reopen contradicted closures until revalidated.

**Rule reinforced:** Articles V and VII.

Detailed evidence remains in the authorized project record.

### Follow-up evidence (edit/additional evidence; no new rule)

**Status:** Accepted evidence edit; original holding retained.

approved: LFC-Dot (edit) on 2026-12-27T18:47:56-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-009 follow-up evidence; baseline `629fdab087904fdec9e517ad3320cfd5f6603746`. Git history identifies the accepted edit.

A second disposable configuration activation and rollback path independently confirmed the postcondition principle. Observed selected and prior records, pointer, target, and action label must match the intended result within the atomic write; mismatches remain held and rolled back. Thirty-one local checks passed, with broader actual recovery and host acceptance pending.

Detailed evidence remains in the authorized project record.

## CASE-MSC-010 — A Reviewed Pin Is Not Structural Evidence

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-27T10:07:23-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-010; baseline `0112f6a71851d088b3e5d99dc384ec121c2f1fe6`. Git history identifies the accepted addition.

**Facts:** An executable evidence index accepted missing, duplicate, extra or incorrectly classified closure rows when a reviewed document pin changed. Six new methods failed before repair; 127 local checks passed afterward. All original IDs have explicit dispositions; underlying historical attribution and formal acceptance remain pending.

**Holding:** A reviewed pin establishes exact bytes, not semantic correspondence or truth. Reconcile each claimed closure to its unique structured authoritative row; require the correct acceptance level and remaining gate. Hold mismatched counts or categories even when a document has been repinned. Distinguish local engineering, pending validation and formal acceptance.

**Rule reinforced:** Articles VII and XI; CASE-MSC-005.

Detailed evidence remains in the authorized project record.

### Follow-up evidence (edit/additional evidence; no new rule)

**Status:** Accepted evidence edit; original holding retained.

approved: LFC-Dot (edit) on 2026-12-27T18:47:56-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-010 follow-up evidence; baseline `629fdab087904fdec9e517ad3320cfd5f6603746`. Git history identifies the accepted edit.

Separate read-only static reports corroborated the distinction between reviewed source and structural evidence. Missing, duplicate, contradictory, or nested lexical declarations and inconsistent prerequisites are held rather than treated as verified ownership or actual invocation. Aggregate gap counts remain distinct from a bounded displayed sample. Independently reviewed local checks passed; dynamic invocation and actual host acceptance remain pending.

Detailed evidence remains in the authorized project record.


### Follow-up evidence (edit/additional evidence; no new rule)

**Status:** Accepted evidence edit; original holding retained.

approved: LFC-Dot (edit) on 2026-12-28T19:21:46-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-010 follow-up evidence; baseline `c47f705e452e15a0c98f3fa591f3f903dc36b4b0`. Git history identifies the accepted edit.

A workflow edit passed text-level checks but introduced a YAML syntax error; its provider-recognized name disappeared. Full syntax parsing, semantic delta comparison with the reviewed parent, and observation of the restored provider-recognized workflow identity corroborated the repair. Exact source inventory, structural checks and isolated parser results remain distinct from actual execution and runtime acceptance. Compare constituent evidence as well as totals, and keep unavailable or contradictory evidence explicitly held.

Detailed evidence remains in the authorized project record.

## CASE-MSC-011 — Completion Over Activity

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-27T11:40:34-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-011; baseline `19240db347a85bcdb5e7f245a8e8213568c1854a`. Git history identifies the accepted addition.

**Facts:** Repeated partial repairs and documentation activity did not yield proportionate completed transactions. The owner directed focus toward eligible existing implementations and actual functional validation.

**Holding:** Progress is measured in substantiated original deliverables completed at their defined acceptance level, not volume of effort. Preserve useful partial repairs without counting them as closures. Apply dependency and blocker rules; never manufacture completion to meet a quota.

**Rule reinforced:** Articles II, IV, VII and XI; AMEND-2026-12-27-001.

Detailed evidence remains in the authorized project record.

## CASE-MSC-012 — Detached Evidence, Immutable Definitions

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-27T18:47:56-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-012; baseline `629fdab087904fdec9e517ad3320cfd5f6603746`. Git history identifies the accepted addition.

**Facts:** Synthetic read-only catalog fixtures showed that returned metadata or index objects could alias authoritative definitions. Attempts to mutate detached evidence were independently checked after correction.

**Holding:** Read-only projections must return detached data; immutable declarations must not expose mutable authoritative fields or replaceable indexes. Test that an attempted mutation cannot alter later independent reports or their source contract. Hold invalid shape rather than claim acceptance.

**Rule reinforced:** Articles VII and XI.

Detailed evidence remains in the authorized project record.

## CASE-MSC-013 — Cached Lifecycle State Is Not Current Admission Evidence

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-27T18:47:56-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-013; baseline `629fdab087904fdec9e517ad3320cfd5f6603746`. Git history identifies the accepted addition.

**Facts:** Disposable lifecycle fixtures showed that cached acceptance could persist after durable generation evidence was replaced, missing, conflicting or unavailable. The local read-only check now holds conflicting or unavailable evidence without recreating it.

**Holding:** When admission depends on a durable current generation, never substitute cached acceptance for current evidence. Hold on missing or conflicting evidence, preserve durable records and distinguish local observation from actual process exclusion. No live worker or host acceptance is established.

**Rule reinforced:** Articles V and VII.

Detailed evidence remains in the authorized project record.

## CASE-MSC-014 — Exact Parent Before Local Evidence Edits

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-27T18:47:56-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-014; baseline `629fdab087904fdec9e517ad3320cfd5f6603746`. Git history identifies the accepted addition.

**Facts:** A resumed workspace contained an older cumulative evidence index and tests. A candidate losing newer evidence was caught before publication; exact parent content was restored and prior evidence preserved before the corrected scoped change was published.

**Holding:** Before editing a resumed workspace, compare each affected existing file with its exact published parent. Reconcile cumulative evidence and the actual parent delta. Reject stale workspace candidates that silently drop prior work even if their tests pass.

**Rule reinforced:** Articles VII and XI; CASE-MSC-010 and CASE-MSC-011.

Detailed evidence remains in the authorized project record.

## CASE-MSC-015 — Dependency Identity Is Not Build Provenance

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-28T19:21:46-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-015; baseline `c47f705e452e15a0c98f3fa591f3f903dc36b4b0`. Git history identifies the accepted addition.

**Facts:** A reviewed dependency lock was compatible with one interpreter but an actual hosted consumer selected another interpreter's artifact, causing hash-checked installation to fail before tests. Independently reviewed consumer-specific artifacts and an isolated offline resolution established compatible identity; later approved hosted validation passed. These observations did not by themselves establish publisher or build provenance, or operational acceptance.

**Holding:** Validate reviewed artifact identity, compatibility, and dependencies for every actual consumer platform and interpreter before promotion. Preserve hash verification; distinguish declarations, registry and artifact identities, isolated resolution, build provenance and operational acceptance. Treat known advisories as separately reviewed remediation.

**Rule reinforced:** Articles VII, IX and XI; CASE-MSC-010.

Detailed evidence remains in the authorized project record.

## CASE-MSC-016 — Uncertain Finalization Is Not Permission to Retry

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-28T19:21:46-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-MSC-016; baseline `c47f705e452e15a0c98f3fa591f3f903dc36b4b0`. Git history identifies the accepted addition.

**Facts:** Disposable finalization fixtures reproduced an interruption after a downstream sample could have been accepted but before a completion receipt was recorded. The repaired local review held uncertain state and retained staged bytes and metadata across reopening; normal completed fixture receipts remained distinguishable.

**Holding:** When a downstream effect may have committed without a verified completion receipt, do not repeat it or discard the source merely because finalization is uncertain. Hold the affected operation, preserve evidence, and reconcile against independently verified receipts before a separately authorized continuation. Local fixture evidence is not actual downstream or recovery acceptance.

**Rule reinforced:** Articles V, VII and IX; CASE-MSC-009.

Detailed evidence remains in the authorized project record.
