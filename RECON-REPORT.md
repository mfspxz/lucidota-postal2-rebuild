# RECON REPORT — Postal 2 rebuild, Phase 0/1 (custody, format recon, charter)

Investigation: INV-2026-013 · Programme: REA recreation queue Q1
(~/workspace/rea-lab/REA-QUEUE.md) · Gate: GTA2 M7 closure
(DEC-2026-D6, GTA2 v1 VERIFIED-DONE) — satisfied 2026-12-05.
Date: 2026-12-05 · Author: Muse (REA lab lane)

**Evidence discipline for this report:** no Postal 2 files exist in
the estate to inspect (see §1), so §2–§3 are built from public
knowledge of the game's technology and are labelled as such,
claim by claim. Nothing in §2–§3 is a lab finding; every line names
the file-level evidence that will decide it once a copy is in
custody. §1 and §4 are estate measurements made today.

---

## 1. CUSTODY — verdict: NO COPY IN THE ESTATE (blocker)

**No copy of Postal 2 — installer, installed tree, disc image, or
loose game file — was located anywhere in the estate.** This is
the programme's named blocker: Phase 1 format work cannot start
until a copy is acquired under operator order, exactly as GTA2's
was (sandbox/targets/INV-2026-002/ACQUISITION.md is the template:
source, hashes, cross-check against the source's published
digests, staging at sandbox/targets/INV-<n>/{original,extracted}).

### Search coverage (all executed 2026-12-05)

| Surface | Method | Result |
|---|---|---|
| Live filesystem, /home/hatch to depth 6 | `find -iname '*postal*'` (full run, 210 s, completed) | 2 hits, both non-game: the rebuild programme's goal directory name; a chat-ingest file about a postal *code* |
| Live filesystem, ~/workspace to depth 5 | Transposition/expansion-tolerant filename patterns: `*potsal*`, `*postla*`, `*postal2*`, `*share.the.pain*`, `*apocalypse.weekend*` | 0 hits |
| Disc images, ~/workspace to depth 3 | `*.iso` / `*.bin` over 100 MB | 0 files |
| LIFEBOAT source census (2026-11-29) | grep over SOURCE-INVENTORY.jsonl — 148,989 files, hash-censused estate-wide | 0 hits |
| OPERATION-MIRROR SOURCE-INVENTORY.json | grep | 0 hits |
| full-take Drive census (drive-census.jsonl) | grep | 0 hits |
| Drive full inventory (spec-reconciliation/drive-full-inventory.csv) | grep incl. "scissors" / "running with scissors" | 0 hits |
| Drive inventory raw (inbox-zero-2026-11-18/drive-inventory-raw.jsonl) | grep | 0 hits |
| ESTATE-INVENTORY-2026-11-30.md, VM-INVENTORY-20261129.md | grep | 0 hits |
| Lab target staging (sandbox/targets/) | directory listing | Only INV-2026-002 (GTA2) and INV-2026-004 (GreenPAK) exist |
| Lab register + operator memory | register grep (1 hit = the Q1 queue entry itself); memory search | No acquisition, purchase, or copy record of any kind |

**Coverage limits, stated honestly:** the search is filename- and
inventory-level. File *contents* of arbitrarily-named archives
were not opened estate-wide, so a copy sealed inside an unnamed
archive cannot be excluded by this search. The inventories date
from 2026-11-18…30; the live filename search is current
(2026-12-05). Within those limits the verdict stands: **no
usable copy, no installer, no partial tree.**

### Acquisition recommendation (operator decision)

Postal 2 is commercial software (Running With Scissors, 2003) —
unlike GTA2 it has no official free release, so the GTA2 route
(free download) does not apply. Cleanest custody form, in order:
(1) the operator's own GOG offline installer (single-file,
hashable, no DRM runtime) staged per the INV-2026-002 pattern;
(2) the operator's Steam install tree copied whole, with the
Steam build id recorded. Either way: ACQUISITION.md with
SHA-256 of every principal file + a source-side digest
cross-check where the source publishes one, *before* any
analysis. Which edition (base / Share the Pain / Apocalypse
Weekend / Paradise Lost-era Steam build) is acquired decides
the rebuild's target build — see the charter's scope section.

---

## 2. FORMAT RECON — public knowledge, NOT from files

Postal 2 is publicly documented as an Unreal Engine 2 title
(Unreal Warfare lineage, Karma physics middleware). Everything
below is the *expected* format surface from that public record,
graded as expectation, not observation. The deciding evidence
for every row is the operator's copy, once acquired: file
inventory + the header reads specified per row.

### 2.1 The package container (all rows share it)

Every Unreal package file opens with the package header: magic
`0x9E2A83C1`, a package-version integer and a licensee-version
integer, then name / import / export tables and generation
info. **Header evidence to take from the files:** magic check,
package version + licensee version per file (the version census
across the corpus *is* the engine-build evidence — §3), table
counts. Container decode difficulty: **LOW** — the UE1/UE2
package format is exhaustively documented in public sources,
and the estate's own GTA2 format layer is the working precedent
for writing the parser as original Rust code.

### 2.2 Per-format expectations

| Format | Holds (expected) | Header evidence to take | Decode difficulty |
|---|---|---|---|
| `.u` | Compiled UnrealScript packages: class bytecode, state/function tables, default properties; some carry native DLL bindings | Package stamp; export classes named `Class`; native flag in class flags | Container LOW; **bytecode HIGH** (token stream + context opcodes; decompilation is the campaign, disassembly is M2) |
| `.unr` | Maps: BSP geometry, zones, actor instances, lightmaps, Karma data. (UT-lineage used `.unr`; the UT2003 branch also used `.ut2` — which one Postal 2 ships is decided by the inventory, not assumed) | Package stamp; `Level` / `Model` exports | MED (container + BSP + actor property decode) |
| `.utx` | Textures: mip chains, palette/DXT formats | Package stamp; format enum per texture export | LOW–MED |
| `.usx` | Static meshes: vertex/index streams, sections, collision | Package stamp; export class `StaticMesh` | MED |
| `.ukx` | Skeletal meshes + animation sets | Package stamp; `MeshAnimation` / `SkeletalMesh` exports | MED–HIGH |
| `.uax` | Sound packages: embedded WAV data | Package stamp; sample format per export | LOW (extraction), playback model is M5 |
| `.umx` | Music: tracker modules (era-typical) — Postal 2 may instead ship loose audio; decided by inventory | Module magic inside the package export | LOW |
| `.int` / `.ini` / `.ucl` | Plain-text localization, configuration, cache records | n/a (text) | LOW |
| Save files, demos, Postal-specific extensions | UNKNOWN — no public format claim is made here; the inventory names them if they exist | File inventory + magic bytes per unknown extension | UNKNOWN until files |
| Native binaries (`Postal2.exe`, `Core.dll`, `Engine.dll`, audio/render DLLs) | The engine itself; script VM host, renderer, Karma integration | PE headers (machine, timestamp, sections), version resources, import tables (see §3) | HIGH (Ghidra campaign, M2/M3 evidence) |

### 2.3 Estate tooling fit (measured today)

- **Installed and run-verified in the lab** (sandbox/tools,
  ENGINES-TRANCHE-2.md + RUN-2026-003/005): Ghidra 12.2 headless
  (JDK 25), Rizin 0.10.0, Capstone, Kuna + rz-ghidra, binwalk,
  unblob, WABT, JADX 1.5.7, apktool 3.0.3, JDK 21. Ghidra/Rizin
  cover the native-binary side.
- **No Unreal package tooling exists in the estate** — filename
  search for umodel / UEViewer / UELib / UTPT / *unreal* across
  ~/workspace (depth 4) returned nothing. Public tools of that
  class exist (study/cross-check candidates only, licence per
  PROVENANCE.md when acquired); the format layer itself will be
  original Rust, per the GTA2 precedent. Verdict: tooling gap is
  **not** a blocker — it is M1's first build item.

---

## 3. ENGINE-VERSION EVIDENCE — what the binary will tell us

No binary exists to read yet. The evidence plan, in the order
the reads happen once a copy is staged:

1. **Package-version census** — the version + licensee integers
   from every package header in System/ + Maps/ + Textures/;
   the modal value pins the engine build family.
2. **PE version resources** — `Postal2.exe` and `Engine.dll`
   FileVersion/ProductVersion strings.
3. **Import tables** — DLL names date and bound the build
   (audio middleware, Karma, DirectX era) from the binary
   itself, not from reputation.
4. **Build strings** — printable-string census of Engine.dll /
   Core.dll for build tags.
5. **Patch identity** — public record reports a "1337" patch
   line for this title; whether the acquired copy is retail,
   1337, or a later digital build is decided by reads 1–2
   alone. Public-report status: INFERENCE. Acquired-build
   identity today: **UNKNOWN**.

---

## 4. BLOCKERS

1. **NO COPY IN CUSTODY** (§1) — blocks all file-level work.
   Unblocks on: operator-ordered acquisition + ACQUISITION.md
   with hashes, per the INV-2026-002 template.
2. **Edition/build undecided** — a consequence of blocker 1;
   the charter scopes the claim to whichever build is acquired
   and requires the census (§3) as M1's first receipt.
3. **Multiplayer scope** — PENDING OPERATOR RULING (charter S10);
   does not block M1–M6 planning.

Everything else in the charter is executable planning. The
programme is stood up — charter, provenance, register, backup —
and waits on exactly one thing: the game.

— Muse, 2026-12-05
