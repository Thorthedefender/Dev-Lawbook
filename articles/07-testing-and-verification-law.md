# Article VII — Testing and Verification Law

> Source: Dev Lawbook v1.2, June 24, 2026. Original numbering retained. See [amendments](../amendments/README.md) for later owner-approved rules.

**7.1.** Visual inspection and function testing are separate proofs. A page can look right but fail functionally. A function can pass while the UI is unusable.

**7.2.** Smoke tests are required proof, not ceremonial output.

**7.3.** A verifier must test the actual contract. If the verifier checks the wrong marker, wrong file, or outdated assumption, the verifier itself must be fixed.

**7.4.** Known failures must not be renamed as passes. A spinner hang, missing inventory, dependency error, or internal server error is a real development fact.

**7.5.** Connection tests, offline tests, reconnect tests, install tests, and launch tests must remain separate when they prove different risks.

**7.6.** Passing tests in a dev shell does not authorize production writes or real business actions unless the slice explicitly allows those actions.

## Primary references

`CASE-RMM-002`, `CASE-RMM-004`, `CASE-RMM-009`, `REF-SCRIPTS-001`
