# Article XVII — Release Bench Trial Law

> Source: Dev Lawbook v1.2, June 24, 2026. Original numbering retained. See [amendments](../amendments/README.md) for later owner-approved rules.

**17.1.** Before a major release, the project may hold a release bench trial: a structured review where the release scope is compared against laws, blockers, tests, devices, rollback, and owner confidence.

**17.2.** The bench trial must decide the actual question before it. A web/server alpha trial cannot accidentally certify Android or Windows if those clients remain carry-forward foundations.

**17.3.** A bench trial should produce one of four outcomes: release approved, release approved with narrowed scope, release deferred, or release rejected pending required fixes.

**17.4.** Evidence should include roadmap state, patch manifest state, smoke results, visual inspection, function testing, device verification, known blockers, documentation readiness, and rollback readiness.

**17.5.** A release bench trial cannot override protected data, security, licensing, access, or owner-control laws.

**17.6.** A passed bench trial is not permanent immunity. If a serious issue appears after approval but before shipment, the release may be reopened.

## Primary references

`CASE-RMM-006`, `REF-RELEASE-001`, `REF-ANDROID-003`, `REF-WINDOWS-003`
