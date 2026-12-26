# Article III — Patch Law

> Source: Dev Lawbook v1.2, June 24, 2026. Original numbering retained. See [amendments](../amendments/README.md) for later owner-approved rules.

**3.1.** Every patch must have a clear purpose, clear boundaries, and clear verification steps.

**3.2.** Patch packages must be traceable to their slice, phase, files changed, roadmap status, safety claims, and owner test instructions.

**3.3.** The preferred owner workflow is zip patch handoff, owner applies locally, owner runs commands, owner visually inspects, owner function tests, owner approves or rejects.

**3.4.** The normal run commands for RMM patch handoff are rmm_update.cmd, rmm_restart.cmd, and rmm_smoke.cmd unless a slice gives a justified alternate command set.

**3.5.** The patch manifest and roadmap/progress trackers must be updated as development proceeds. The project must not rely on scattered per-slice README files unless a README adds real value.

**3.6.** A patch must not silently change unrelated systems. If a wider impact is necessary, the wider impact must be stated.

**3.7.** A failed patch is not a disaster if it is traceable, recoverable, and honestly recorded.

## Primary references

`CASE-RMM-003`, `CASE-RMM-007`, `REF-PATCH-001`, `REF-SCRIPTS-001`
