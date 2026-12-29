# RMM case law

Historical precedent summaries from Dev Lawbook v1.2 (June 24, 2026). These are not claims about current live status.

| Case | Facts | Holding / rule created | References |
|---|---|---|---|
| CASE-RMM-001 — Real Android client | Owner clarified the client must be a real API-connected native foundation, not merely a browser wrapper. | Diagnostic fallback is not a complete native feature; VI 6.1–6.3. | REF-ANDROID-001, REF-ANDROID-003 |
| CASE-RMM-002 — Android proof sequence | Phase 25 recorded distinct install, open/navigation, health connection, offline and reconnect milestones. | Separate proofs for separate risks; VII and VI. | REF-ANDROID-002, REF-SCRIPTS-001 |
| CASE-RMM-003 — Patch handoff | Repeated standardized apply, update, restart and smoke handoffs. | Lean, repeatable, complete verification instructions; III 3.3–3.5. | REF-PATCH-001, REF-PATCH-002, REF-SCRIPTS-001 |
| CASE-RMM-004 — Windows verification | Phase 26 recorded build, install, launch/navigation, connection, offline/reconnect and local-only panels. | Passing foundation slices do not equal a production-ready client; VI–VIII. | REF-WINDOWS-001/002/003 |
| CASE-RMM-005 — Missing inventory and spinner | Web pages loaded without expected data or remained on loading states; navigation needed to reflect completed pages. | Loaded is not usable; report empty, stuck, and missing-data states honestly; IV, V 5.6, VII 7.4. | REF-WEB-001 |
| CASE-RMM-006 — Phase count is not readiness | High client slice counts were recognized as foundation work, subject to carry-forward. | A phase ending is not a shipping order; II and VIII. | REF-ANDROID-003, REF-WINDOWS-003, REF-RELEASE-001 |
| CASE-RMM-007 — Rolling manifest and lean docs | Owner requested updated roadmap/manifest, not unnecessary per-slice READMEs. | Keep authoritative records current without busywork; III 3.5, XI 11.4. | REF-PATCH-002, REF-ROADMAP-001 |
| CASE-RMM-008 — Route reconciliation | Seeded tests identified missing features and the roadmap gained an existing-route audit gate. | Audit legacy/current behavior before rebuilding; IV 4.3. | REF-ROADMAP-001, REF-ROUTE-001 |
| CASE-RMM-009 — Dependency error as evidence | Historical update and backend failures interrupted a web slice. | Treat environment/dependency issues as blockers until fixed and verified; III 3.7, VII 7.4. | REF-WEB-002, REF-SCRIPTS-001 |
| CASE-RMM-010 — Business setup before persistence | Required stages added for business setup, access, reports, and licensing before actual live DB actions. | Live business data requires identity, permissions, reporting, and licensing boundaries; V, VIII, IX. | REF-RELEASE-001, REF-SECURITY-001 |

See the [reference index](../appendices/b-reference-index.md). Public-safe case summaries preserve the original identifiers and holdings.

## CASE-RMM-008 — Follow-up route reconciliation evidence

**Status:** Accepted evidence edit; original holding retained.

approved: LFC-Dot (edit) on 2026-12-28T19:21:46-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-RMM-008 follow-up evidence; baseline `c47f705e452e15a0c98f3fa591f3f903dc36b4b0`. Git history identifies the accepted edit.

An apparent divergent branch history was found to contain no conflicting main-side tree changes when compared against exact recursive source trees. A legacy route and template inventory was reconstructed from available committed source; historical counts did not reconcile because the original overlay was unavailable. Keep historical discrepancies and unidentified blockers explicit. Reconcile actual tree differences against the relevant baseline; never invent missing deliverables or infer completion from ancestry alone. Static source checks do not establish database, runtime or owner acceptance.

Detailed evidence remains in the authorized project record.
