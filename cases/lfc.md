# LFC case law

## CASE-LFC-001 — Matching Signed Release Can Still Be Expired

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-28T19:21:46-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-LFC-001; baseline `c47f705e452e15a0c98f3fa591f3f903dc36b4b0`. Git history identifies the accepted addition.

**Facts:** A signed TEST candidate, public trust and CI evidence matched the independently reviewed digests, but the previously staged candidate was denied when reverified later. An independent read of the exact published manifest established that its validity period had expired. The prior committed generation and disabled watcher remained intact.

**Holding:** Matching digests and signatures do not establish current release validity. Verify the signed validity interval against current time; preserve the last committed generation on denial. Require a fresh independently reviewed TEST successor and its own reviewed evidence, rather than weakening expiry or replay protection. A staged candidate is not activation and a replacement is not authorized merely by prior approval.

**Rule reinforced:** Articles VII, VIII, IX and XVII.

Detailed evidence remains in the authorized project record.
