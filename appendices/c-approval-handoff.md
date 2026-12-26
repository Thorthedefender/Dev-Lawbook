# Appendix C — Standard approval and handoff language

## Owner approval record

```text
APPROVED: v8-pXX-sYY
Visual inspection: PASS or N/A
Function Test: PASS or N/A
APPROVED: proceed to v8-pXX-sZZ
```

This is a template, not a pre-approved result.

## Standard RMM patch handoff

1. Apply the patch package locally.
2. Run `scripts/rmm_update.cmd`.
3. Run `scripts/rmm_restart.cmd` if the server or UI needs restarting.
4. Run `scripts/rmm_smoke.cmd`.
5. Perform the slice's required visual inspection.
6. Perform the required function test.
7. Approve, reject, or report a blocker with exact evidence.

Alternate commands may be used when justified in the slice. These historical RMM commands are not instructions to execute now. For later projects, use the appropriate reviewed local entry point and owner gates.
