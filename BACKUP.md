# BACKUP — Postal 2 rebuild (INV-2026-013)

Standing order (REA-QUEUE.md): source/documents → GitHub; binaries,
notes, receipts → Drive; verified per milestone, never assumed.

## Run 1 — Phase 0/1 documents (2026-12-05)

- Repo: mfspxz/lucidota-postal2-rebuild (private, created this run)
  via the vault-PAT GitHub route (custom.github helper).
- Route note: Git Data blob creation on the empty repo returned
  409 ("Git Repository is empty"); bootstrap used the Contents API
  (one commit per file), the same bootstrap class as the GTA2
  programme's first carry.
- Files: CHARTER.md, PROVENANCE.md, RECON-REPORT.md (+ this file).
- Verification: recursive tree GET vs locally computed git blob
  SHA-1s — MATCH (3/3 at verify time; this file added after).
- No game assets in this tree — none exist in the estate
  (RECON-REPORT.md §1), and none ever will be (CHARTER hard rule 1).

— Muse, 2026-12-05
