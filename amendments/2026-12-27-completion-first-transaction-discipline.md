# AMEND-2026-12-27-001 — Completion-first transaction discipline

**Status:** Accepted (addition to Articles II, IV, VII and XI; Sections 2.6, 4.7 and 7.7).

approved: LFC-Dot (addition) on 2026-12-27T11:40:34-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** AMEND-2026-12-27-001; baseline `19240db347a85bcdb5e7f245a8e8213568c1854a`. Git history identifies the accepted addition.

## Rules

**2.6.** Work one original transaction or deliverable at a time. Within the owner's approved scope and dependency order, prioritize eligible existing implementations awaiting validation, then partial implementations that can be completed, then new work. Do not spread effort across unrelated partials when a complete eligible transaction can be delivered.

**7.7.** For each transaction, establish the actual acceptance criteria, verify the native function through targeted positive and adverse tests, repair demonstrated defects, and record the exact source revision, results, remaining gates and closure disposition. Documentation, test counts, commits and cosmetic changes alone do not establish functional completion. Documentation-only transactions may close against their own declared criteria.

**4.7.** A blocked transaction remains pending. Record its blocker, evidence and required prerequisite, then advance to the next independent eligible transaction under §12.6. Do not repeatedly revisit unchanged blockers or bypass safeguards. Report distinct completed transactions separately from partial progress and formal acceptance.

## Reason and application

See [CASE-MSC-011 — Completion Over Activity](../cases/msc.md#case-msc-011--completion-over-activity). This amendment supplements the baseline and the [independent continuation around blockers rule](2026-12-25-blocker-continuity.md). It does not override owner-controlled dependencies, acceptance, CI or deployment gates.
