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

### Follow-up evidence (edit/additional evidence; no new rule)

approved: LFC-Dot (edit) on 2026-12-29T18:48:27-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-LFC-001 follow-up; baseline `4d407710b08cfb237afb0771709a070cdc31aaff`. Git history identifies the accepted edit.

**Follow-up evidence:** A fresh higher-sequence TEST successor passed independent signature, CI evidence and inert-generation review; its separately reviewed profile allowed the ordinary watcher to commit the successor. A later approved software release retained the selected recovery-generation anchor. The owner recorded deferred physical acceptance separately. This corroborates the existing expiry holding; it does not establish live health, formal production acceptance, or authorize a replacement without review.

Detailed evidence remains in the authorized project record.

## CASE-LFC-002 — Portable Test Coverage Is Not Native Build Coverage

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-29T18:48:27-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-LFC-002; baseline `4d407710b08cfb237afb0771709a070cdc31aaff`. Git history identifies the accepted addition.

**Facts:** Portable fixture tests passed, but the native SDK compile revealed a missing source file in the explicit build inventory. Only that inclusion was repaired, and two fresh native unsigned builds matched byte-for-byte.

**Holding:** Verify the actual target build's source inventory and compiler entry point separately from portable tests. Preserve the original failure, correct the actual build input, and verify the rebuilt artifact. Neither a portable pass nor a successful unsigned compile establishes on-device installation, rendering, signing or acceptance.

**Rule reinforced:** Articles VI, VII, VIII.

Detailed evidence remains in the authorized project record.

## CASE-LFC-003 — A Version Label Is Not Artifact Identity

**Status:** Accepted precedent (addition); not a new governing rule.

approved: LFC-Dot (addition) on 2026-12-29T18:48:27-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-LFC-003; baseline `4d407710b08cfb237afb0771709a070cdc31aaff`. Git history identifies the accepted addition.

**Facts:** Two unpublished native builds carrying the same development version had different bytes; separately rebuilt outputs were reproducible for their exact inputs. A distinct successor identity was reserved before later compilation.

**Holding:** Identify candidate artifacts by exact digest, size, source/build inputs and target package/version identity. Do not treat an equal version string, filename, or successful rebuild as authorization to substitute bytes. Keep prior evidence historical and preserve OS signing, independently reviewed successor eligibility, installation and acceptance gates.

**Rule reinforced:** Articles II, VII, VIII and XVII.

Detailed evidence remains in the authorized project record.

## CASE-LFC-006 — Local Commit Is Not Remote Preservation

**Status:** Accepted precedent (addition); governing amendment recorded separately.

approved: LFC-Dot (addition) on 2026-12-30T21:51:03-06:00

**Ratifying authority:** ThorTheDefender.

**Associated revision:** CASE-LFC-006; baseline `3b829bdb993ac083fb4be6d78d2f34e8cf81f7af`. Git history identifies the accepted addition.

**Facts:** Five tested LFC commits existed locally but were absent from GitHub. The owner identified the risk of device failure, duplicated work and overlooked changes. Publication was completed and all five remote file trees were verified against the local evidence.

**Holding:** Local completion is not durable remote publication. Verify the approved remote branch head and content, preserve pending work and record publication blockers. Publication does not constitute release or override required CI approval.

**Rule created:** [Article III §3.8 — Remote Commit Preservation](../amendments/2026-12-30-remote-commit-preservation.md).

**Rules reinforced:** Articles II, III, VII, VIII, IX and XI.

Detailed evidence remains in the authorized project record.
