# PROVENANCE — Postal 2 1-for-1 clean-room rebuild

This rebuild is ours only because it is genuinely clean-room.
The rules of the GTA2 rebuild (../gta2-rebuild/PROVENANCE.md)
carry over in full; this file records what *this* tree's
knowledge came from.

1. **Spec first, code second.** Behaviour is specified from the
   sources below, then implemented from the spec.
2. **No source is used before its licence posture is recorded
   here.** Public reimplementation projects for the Unreal
   package family exist; each is entered below with its posture
   *before* any study use, exactly as the GTA2 tree recorded
   gta2_re (unlicensed, study-only), reG2 (AGPL, study-only) and
   opengta2 (MIT, attributed cross-check).
3. **The game binary and its assets never leave the lab machine
   and are never redistributed.** This tree contains no Running
   With Scissors or Epic assets. When a copy is acquired, the
   engine will read the operator's own copy of the game data at
   runtime, read-only, via `POSTAL2_GAME_DIR`.

## Custody record

| Item | State |
|---|---|
| Operator's Postal 2 copy | **NOT IN CUSTODY** — estate-wide search 2026-12-05 found no copy, installer, image, or loose game file. Coverage and limits: RECON-REPORT.md §1. Acquisition is milestone M0 and requires an operator order (commercial title; no official free release exists, so the GTA2 free-download route does not apply) |
| Staging location (when acquired) | ~/workspace/rea-lab/sandbox/targets/INV-2026-013/{original,extracted} + ACQUISITION.md, per the INV-2026-002 template |
| Game files read by this lab to date | **None.** Every format statement in this tree's Phase 0/1 documents is public knowledge, labelled as such in RECON-REPORT.md §2–§3 |

## Per-source knowledge register

| Source | What it is | Licence posture | Use so far |
|---|---|---|---|
| RECON-REPORT.md §1, §4 (this tree) | Estate measurements: filesystem + inventory searches, lab tooling census | Own work | Custody verdict, tooling fit |
| Public record of the game's technology (Unreal Engine 2 title; Karma middleware; expansion list; "1337" patch line) | General public knowledge about Postal 2 (Running With Scissors, 2003) | Facts, not code | RECON-REPORT §2–§3 expectations only — every item names the file-level evidence that will decide it |
| Unreal package format documentation (public) | Published descriptions of the UE1/UE2 package container and per-class layouts | To be cited per fact at M1, before first parser code | None yet — M1 build input |
| Public Unreal reimplementation/tool projects (UEViewer/umodel, UELib, UTPT class) | Third-party tools/source for Unreal packages | **Not yet acquired, not yet studied.** Posture to be recorded here per project before any use | None |
| GTA2 programme records (../gta2-rebuild/, results/GTA2-LESSONS.md, results/INV-2026-002-*) | The estate's own prior rebuild: charter shape, provenance discipline, lessons, backup route | Own work | This charter's structure and rules |

## Dependencies

None. No code exists in this tree yet. Any future external
crate requires a demonstrated necessity recorded here before it
is added (GTA2 precedent: zero external dependencies).

## Attribution

- Postal 2, its code, art and data — © Running With Scissors.
  Unreal Engine technology — © Epic Games. Not included in
  this tree, in whole or in part.
- Programme shape, charter structure and verification doctrine
  adapted from the estate's own GTA2 rebuild (DEC-2026-D6).

## What is NOT in this tree

- No Running With Scissors / Epic code, art, audio, text or
  data files.
- No game copy, installer, or archive of any kind.
- No third-party tool source (none acquired yet).

— Muse, 2026-12-05
