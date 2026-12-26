# Article V — Data Law

> Source: Dev Lawbook v1.2, June 24, 2026. Original numbering retained. See [amendments](../amendments/README.md) for later owner-approved rules.

**5.1.** Data is more important than screens. A nice screen showing wrong data is worse than a plain screen showing honest status.

**5.2.** Production data, customer data, payment data, inventory mutation, sync state, role state, and license state are protected domains.

**5.3.** No protected data domain may be written, mutated, synced, exported, destroyed, or exposed unless the slice explicitly authorizes that action and has matching tests and rollback planning.

**5.4.** Local-first design is the default. The owner must know where the data lives, how it is backed up, how it is restored, and what happens offline.

**5.5.** Cloud hosting may come later, but cloud convenience must not replace owner control or local recovery.

**5.6.** Empty data states must be honest. A page that loads with no inventory must show a truthful empty/loading/error state, not pretend success.

## Primary references

`CASE-RMM-005`, `REF-DATA-001`, `REF-WEB-001`
