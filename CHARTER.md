# CHARTER — Postal 2 1-for-1 Clean-Room Rust Rebuild

Programme: REA recreation queue Q1 (~/workspace/rea-lab/REA-QUEUE.md),
investigation INV-2026-013. Fires on the GTA2 gate: M7 closure,
DEC-2026-D6 — GTA2 v1 VERIFIED-DONE (2026-12-05). Ordered by the
operator as the standing queue discipline: Postal 2 after GTA2 v1,
Conker's Bad Fur Day after Postal 2 v1.

**Custody state at charter time: NO COPY OF THE GAME EXISTS IN
THE ESTATE** (RECON-REPORT.md §1, search coverage stated there).
This charter is written to be executed the day a copy lands; the
target build is whichever edition the operator's acquired copy
proves to be, established by the M1 version census — never
assumed in advance.

## What "1-for-1" means, operationally

For every subsystem of the original game that the evidence can
enumerate, this rebuild contains a corresponding implementation
whose behaviour is verified against the original's *documented or
measured* behaviour — never against the original's code. The claim
"1-for-1" is earned per subsystem, on the estate's ladder
(PROVEN / DISPROVEN / UNKNOWN), and the programme is done when
every row of the subsystem checklist below carries a verdict and
the rows marked UNKNOWN carry the specific missing evidence.

Hard rules, inherited from the GTA2 programme (DEC-2026-D6) and
not negotiable:

1. **No Running With Scissors / Epic code, art, audio, text or
   data in this tree.** The rebuild loads the operator's own copy
   of the game data at runtime, read-only, from a path the
   operator supplies (`POSTAL2_GAME_DIR`, the GTA2 convention).
   Nothing is bundled, copied in, or redistributed.
2. **Clean-room sources only.** Knowledge enters through:
   (a) the lab's own evidence from the operator's copy (header
   reads, corpus measurements, differential runs);
   (b) publicly published format documentation for the Unreal
   package family, cited per fact in PROVENANCE.md;
   (c) public reimplementation projects — *study only* unless
   their licence permits more, recorded per source in
   PROVENANCE.md before any use. No source is used before its
   licence posture is recorded.
3. **Static-analysis discipline stands.** Nothing from the
   original binary is executed or copied by this programme
   except under the lab constitution's execution-escalation
   rule (~/workspace/rea-lab/AGENTS.md §4 — currently DRAFT,
   ratification pending; live operator orders outrank it).
   The rebuild is our code; running *our* code on the
   operator's data is the work.
4. **The GTA2 lessons carry over** (results/GTA2-LESSONS.md) —
   in particular: decoded means round-trips; published specs
   drift, the corpus is the arbiter; a semantic with no
   evidence citation does not merge.

## Scope

- **In scope:** the single-player game of the acquired build —
  its data formats, script layer, world, rendering, audio,
  input/front-end, save system, and game-loop lifecycle —
  verified differentially against the original's documented or
  measured behaviour, subsystem by subsystem.
- **Expansions** (publicly known: Share the Pain, Apocalypse
  Weekend, Paradise Lost): in scope only if the acquired copy
  contains them, and then as separate compositions over the
  base game's subsystems — each gets its own census before any
  claim extends to it.
- **Multiplayer:** see S10 — PENDING OPERATOR RULING. Not in
  the claim, not excluded; undecided until the operator rules.
- **Out of scope:** the editor (UnrealEd), dedicated servers,
  and any online service. Mods and third-party content.

## Architecture

One Cargo workspace, std-first (Boring Computer Science order:
stdlib → OS → existing crate in this estate → composition; an
external crate is admitted only with demonstrated necessity,
recorded in PROVENANCE.md). The GTA2 programme shipped with
zero external dependencies; this one starts from the same line.

| Crate | Role | Status |
|---|---|---|
| `postal2` (format layer) | Unreal package container + per-format parsers (script packages, maps, textures, meshes, audio), payload schemas, disassembler | M1 build item — does not exist yet |
| `postal2-engine` (`engine/`) | The rebuild: package loading, script VM host, world state, headless renderer, game loop | Planned; splits only when a milestone's size forces them (GTA2 precedent) |

Design commitments (to be re-argued against M1 evidence, not
before): simulation semantics follow the script layer's own
model once the bytecode evidence lands; floats/integers posture
is decided by what the corpus measures, per GTA2 Lesson 6's
method (measure first, then commit).

## Subsystem checklist

Each row: the original's subsystem, the evidence that will
enumerate it, and how the rebuild's counterpart is verified.
**Every verdict at charter time is UNKNOWN** — no Postal 2 file
has been read by this lab yet. Receipts move rows; nothing else
does.

| # | Subsystem | Evidence source (planned) | Verification method | State |
|---|---|---|---|---|
| S1 | Asset loading — Unreal package container + all package classes (.u/.unr/.utx/.usx/.ukx/.uax/.umx + text formats) | Acquired copy's full file inventory; package header census (RECON-REPORT §3) | Format-layer corpus suite: every package in the corpus parses, tables round-trip byte-exactly | UNKNOWN — no copy in custody |
| S2 | Map / world data (BSP, zones, actor placement, lighting data, Karma data) | .unr corpus from the acquired copy | Map corpus loads headless; actor/zone counts cross-checked against package export tables | UNKNOWN |
| S3 | UnrealScript VM — bytecode semantics of the game's .u corpus | .u corpus + disassembly; native binding census from DLL exports/imports | Per-opcode adjudication table (GTA2 M2 precedent); full script corpus executes headless without VM fault | UNKNOWN |
| S4 | World simulation (player, NPC behaviour as scripted, physics incl. Karma, game state) | S2/S3 evidence; native-side function maps (study) | Deterministic scripted-input traces; fixed-point/canonical-state discipline per GTA2 M3 precedent, adapted to what the corpus measures | UNKNOWN |
| S5 | Renderer (BSP, static/skeletal meshes, textures, lighting model, HUD/text) | .utx/.usx/.ukx corpus; map lighting data | Region renders at measured fidelity; byte-identical double runs (GTA2 M4 precedent) | UNKNOWN |
| S6 | Audio (sound packages, music, playback/positional model) | .uax/.umx corpus; audio DLL import evidence | Sample-accurate decode of the corpus; playback model verified headless; device output only behind an operator-approved platform decision (GTA2 M5 precedent) | UNKNOWN |
| S7 | Game loop & lifecycle (menus flow, level load/unload, difficulty/errand structure, game completion) | Front-end + script corpus evidence | Scripted lifecycle runs: title → new game → level load → objective state changes → completion path, as compositions (GTA2 M6 precedent) | UNKNOWN |
| S8 | Input & front-end (bindings, menus, HUD interaction) | Executable's input surface from static analysis of the operator's copy | Deterministic input-trace format drives the sim; traces proven to reach script-visible state (GTA2 M6 precedent) | UNKNOWN |
| S9 | Save system (save/load format, state serialization) | Save files produced by the operator's copy under the lab's execution-escalation rule, or format evidence from the script/native corpus | Save corpus round-trips; load-after-save state hashes match the pre-save canonical state | UNKNOWN — format not yet even identified (RECON-REPORT §2.2) |
| S10 | Multiplayer (Share the Pain / networked play) | Function inventories only, at best | **PENDING OPERATOR RULING.** GTA2's precedent was EXCLUDED by charter; this programme does not import that ruling — Postal 2's multiplayer is a headline feature of one of its editions, so the operator rules explicitly before M7 scope is frozen. Until then: no claim, no work, no exclusion | PENDING OPERATOR RULING |

## Milestones (dependency order)

- **M0 — Custody.** *(OPEN — the current state.)* Operator-ordered
  acquisition; ACQUISITION.md with SHA-256 of the artifact and
  principal files, source cross-check, staging at
  sandbox/targets/INV-2026-013/{original,extracted}. Exit: the
  copy is on the machine, hashed, and this charter's scope is
  pinned to its proven build/edition.
- **M1 — Formats.** Package container parser + full corpus
  census: every package parses, name/import/export tables
  round-trip, the §3 version census lands as a receipt and
  pins the engine build. Exit: format-layer corpus suite green
  over 100% of the acquired corpus.
- **M2 — Script/bytecode.** UnrealScript disassembler; per-opcode
  adjudication over the game's .u corpus; native-binding census.
  Exit: the full script corpus disassembles and executes
  headless; adjudication table published as a receipt.
- **M3 — World.** Map loading (BSP/zones/actors), world state,
  Karma data disposition, deterministic traces over the
  script-visible layer.
- **M4 — Renderer.** Textures, static + skeletal meshes, BSP,
  lighting model, HUD/text — region renders at measured
  fidelity, byte-identical double runs.
- **M5 — Audio.** Sound/music decode of the full corpus;
  playback model verified headless; device backend only on an
  operator decision.
- **M6 — Input & front-end.** Binding vocabulary from the
  executable's own evidence; deterministic trace format; the
  front-end state machine runs the full lifecycle.
- **M7 — Differential campaign & closure.** Golden traces
  across the game's levels and systems; every deferred item
  dispositioned; the subsystem checklist re-verdicted row by
  row; closure record states the gate verdict (Postal 2 v1
  VERIFIED-DONE: yes/no, at the scope stated). Only a YES
  fires Q2 (Conker's Bad Fur Day).

## Backup discipline

Per the standing backup order (REA-QUEUE.md): all source code →
GitHub (mfspxz/lucidota-postal2-rebuild, private); release
binaries, notes, RFCs and receipts → Google Drive; verified per
milestone (tree compare / MD5), never assumed. Phase 0/1 backup:
this tree's documents only — **no game assets exist in this
tree, and none ever will** (hard rule 1).

## Verification doctrine

- "Decoded means round-trips" applies to behaviour too: a
  subsystem is understood when the rebuild reproduces the
  documented/measured behaviour, not when it merely runs.
- Published specs drift; the corpus is the arbiter. Every
  semantic in this tree cites its evidence — a published doc
  section, a Phase receipt, or a named corpus measurement. A
  semantic with no citation does not merge.
- Receipts live in `receipts/`, are generated by the runs they
  describe, and state their own limits.

— Muse, 2026-12-05
