# DSP Blueprint Rules

The single list of rules for every blueprint I generate, whatever it builds (antimatter, nanotubes, science, power...). Every rule has a level:

| Level | Meaning | When it may be broken |
|---|---|---|
| **PASTE** | The game refuses it, or pastes it but silently breaks a link. | Never. |
| **HAND** | Pastes fine, but the user could not build it by hand with the normal tools. | Only if (a) the design can't fit otherwise (show the user the fit problem and get their OK first, and keep the exception local), or (b) the user explicitly overrides it in that request. |
| **DESIGN** | The user's standing design and process preferences. | Only when the user says so. |

**Default: everything is hand-buildable** (user, 2026-11-30).

`bplib/bpcheck.py` checks the machine-checkable rules; their ids are in brackets. Run it on every file before handing it over (see SKILL.md). Each rule notes where its number came from:
- *code*: decompiled `dsp_decompiled/ac/*.cs`
- *paste*: an in-game paste result
- *hand-built*: measured from a blueprint the user built by hand. Reference: `1 of 5 - Yellow Row from raw v2.txt`.

---

## 1. Coordinates and the grid

- **Blueprint frame.**
  - Each building stores `x, y` in its own area's grid units and `z` in belt levels.
  - World height = `z × 1.3333 m + 0.2 m` above the surface. *code: BlueprintUtils*
  - Rows are 1.2566 m everywhere.
  - Columns shrink with latitude: `1.2566 × cos(row × 0.36°)` m per equator column.
- **Latitude bands.** The planet grid has bands with fixed column counts (segments):
  - Band segments run from the equator to the pole: 200, 160, 120, 100, 80, 60, 40, 32, 20, 16, 8, 4.
  - A band with S segments has S × 5 columns around the planet.
  - Band rows from the equator:

    | Segments | Rows |
    |---|---|
    | 200 | 1–80 |
    | 160 | 81–130 |
    | 120 | 131–155 |
    | 100 | 156–180 |
    | 80 | 181–195 |
    | 60 | 196–210 |
    | 40 | 211–220 |
    | 32 | 221–230 |
    | 20 | 231–235 |
    | 16 | 236–240 |
    | 8 | 241–245 |
    | 4 | 246–250 |
  - *code: PlanetGrid.DetermineLongitudeSegmentCount; flab2bp.dsp.planet.bands()*
- **Multi-area blueprints.**
  - Child areas chain poleward of their parent.
  - The sign of the children's `anchor_local_offset_y` says which way is poleward: negative in Yellow Rod v3 / AM v5 / Yellow Row v2, positive in Science/2250.
- **[PASTE] An area must fit inside one band.** Crossing a band edge gives "BlueprintAreaCrossTropic". *code, paste: CNT bands, AM wedge photon stub*
- **[HAND] [H-GRID-BLDG] [H-GRID-BELT] Everything sits on the band grid.**
  - Hand placement rounds positions to whole grid cells. *code: PlanetGrid.SnapTo, `Round(x*5)/5` of a segment*
  - In blueprint terms: `y` is a whole number, and `x × S_row / S_area` is a whole number. S_row is the segment count of the band the row is in; S_area is that of the building's own area.
  - Example: in a 200-seg frame, belts in the 160 band step 1.25 columns.
  - *hand-built:* 99.9% of buildings and 99% of belts in Yellow Row v2 satisfy this.
  - Exceptions the check allows:
    - belt nodes attached to a station, splitter or other building port;
    - rows within 1 of an area edge;
    - polar bands (≤ 40 segments), where hand belts follow the pole.
- **[DESIGN] Copies are shifted by whole grid steps in every band they cover**, so a copy stays on the grid. Examples:
  - 141 columns is whole in the 200 band but must be 141.25 (113 steps) in the 160 band.
  - Copy starts that are multiples of 50 columns are whole in every band.
  - A wedge that is not whole in every band will not tile next to itself.
  - *paste: AM wedge, Yellow 350*

## 2. Belts

- **[HAND] [H-BELT-STEP] One node per grid cell.**
  - Consecutive nodes of a hand belt are one cell apart, east-west or north-south, never diagonal and never longer.
  - Longer or fractional hops are "slides". They paste but can't be built by hand.
  - *hand-built:* 12,000+ unit steps, and no other horizontal steps outside polar bands and ports.
- **[HAND] [H-BELT-HEIGHT] Heights are whole or half levels:** 0, 0.5, 1, 1.5, ... Hand belts use levels 0–60. *code: BuildTool_Path altitude 0–60 at 1.3333 m*
  - Half levels are approved (user 2026-11-29), and the hand-built row uses them.
  - Belts attached to building ports take the port height.
- **[HAND] [H-BELT-RAMP] Height changes are vertical lifts:** stacked nodes at the same x,y in steps of 1 (or 0.5).
  - At most half a level of rise on a horizontal step.
  - No long inclined ramps. *user 2026-11-28; hand-built*
- **[DESIGN] Keep belts low.**
  - Plan the ground route first. Rise only as far as needed: about z 1.4 hops, and z 5–6 runs over the low parts of machines.
  - Never route over tall machines (13 m colliders and the like). Go around them, or move a machine to open a ground-level exit.
  - "A belt at z 27 can be built" is not permission to route high. *user 2026-11-28*
- **[DESIGN] Belt crossings use whole levels, one level per tier: z 1 over a ground belt, z 2 over a z 1 belt, z 3 and so on.**
  - The Dark Fog farm series stacks crossings over several levels, and uses whole numbers only, never halves (user 2026-12-22).
  - Lift in whole steps on a plain straight node: not on a node a sorter feeds, and not on a band-edge jog.
  - Runs are straight, along rows or columns. Use diagonal or twisted runs only when nothing else fits.
  - The user's hand fix of Everything Farm 2 (2026-12-22) crossed two belts at z 1, starting the climb two cells back on the straight run.
  - My version stacked 0 → 1 → 1.5 on the sorter-fed node and crossed the 200/160 band edge while raised. It pasted, but it was "oddly twisted", which vanilla allows but is very hard to build by hand.
- **[PASTE] Height limits seen in Yellow 350:**
  - belts over towers need z ≥ 6.3 m (towers are 5.8 m);
  - raised belts must clear quantum chemical plant boxes (x −4.0..+4.3 m, z −1.6..+2.8 m at yaw 0, top 6.6).
  - One bad node turns the whole chain red ("Too far / connection target cannot be laid").
- **[PASTE] [P-BELT-HOP] A belt-to-belt hop is at most 2.30 m.** *code: sqrMagnitude > 5.3 is TooFar*
  - Pastes: 2.25 m. Fails: 3.76 m.
  - Hand belts never come close to this.
- **[PASTE] [P-BELT-LIFT] Height change per hop ≤ 1.7 levels.** *paste:* 2.15 failed; 1.5 (CNT) and 1.69 (2250) paste.
- **[PASTE] [P-NODE-MERGE] Chained nodes under ~0.1 m apart get merged and the link is lost.**
  - 0.05 m failed, 0.13 m kinks paste.
  - Only fold or dedupe nodes below 0.1 m. Folding larger kinks changed corners and caused collisions.
- **[PASTE] [P-SIDE-JOIN] Merge slots.**
  - A straight continuation uses `output_to_slot = 1`.
  - A side join uses **2 from the left, 3 from the right** of the target's flow: `cross(flow, target − joiner) > 0` means right.
  - Two inputs into one node both on slot 1 paste with no error, but one link is silently dropped. *paste: Yellow 350 #30/#31*
- **[PASTE] Pasting clean does not prove the links were made.** Compare the user's in-game save against the generated file by matching belts by position and comparing each node's output target.

## 3. Sorters

- **[HAND] Hand sorter ends snap to belt nodes or building slots.**
  - The game offers only those pose pairs, and the length setting is 1–3 grid cells. *code: BuildTool_Inserter*
  - So a hand sorter can only join belts that are on the grid.
  - A short sorter between two off-grid belts (e.g. lanes 0.8 rows apart) is HAND-violating even if it pastes.
  - Sorter seat positions are offset from the belt node by up to ~0.7 m. That's normal, so don't grid-check sorter coordinates.
- **[PASTE] Length limits.** Same for hand and paste. *code: BuildTool_Inserter:1320–1358, BuildTool_BlueprintPaste:3433–3504*

  | Ends | Length (m) | Grid cells across | min √(cells² + (Δheight/0.2 m)²) |
  |---|---|---|---|
  | belt–belt | 0.4–5.0 | ≤ 3.2 | ≥ 0.8 |
  | belt–machine | 0.6–5.5 | ≤ 3.499 | ≥ 0.88 |
  | machine–machine | 0.9–7.5 | ≤ 3.799 (−0.3) | ≥ 1.451 |

  - **[P-SORTER-LEN]** In practice a belt-to-belt sorter needs **≥ 1.09 m**: 1.0 and 1.08 m failed TooClose, 1.10 m pasted.
  - Watch high latitudes, where a fixed column gap is shorter in metres.
- **[PASTE] Skew.**
  - Hand: the two end rotations may differ by at most 24.1°.
  - Paste: 30° between the ends, and 24° between each end and the sorter's own axis. *code*
- **[PASTE] [P-SORTER-PROX] Ends of different sorters at least ~0.5 m apart.**
  - 0.50 m pastes in 2250, yet a 0.53 m pair collided in the AM wedge.
  - The check errors below 0.45 m and warns from 0.45 to 0.6 m.
  - Sorters sharing a belt node or machine are seated apart by the game, so they're exempt.
- **[DESIGN] Sorter length 1/2/3 cells**, like the hand-built rows.
- **[DESIGN] A machine row can't use a lane whose 3 sorter positions the neighbouring row already fills.** Place the next row's machines where that lane is free.
- Collider output sorters need a filter: 1122 (antimatter) or 1120 (hydrogen).

## 4. Spray coaters and proliferator

- **Game mechanics.** *code + paste, CNT 2026-11-26*
  - A coater links to the nearest belt within 1.0 of its cargo point (its centre) and of its supply point, which is **1.25 m behind the centre, +1 level**.
  - Spraying happens at the centre tile.
  - A join landing on the coater's own tile arrives after the spray point and is **not** sprayed. Joins must land at least one tile upstream.
  - The coater box is about 3.8 m long along its axis, so its cargo belt must run straight for about 1.9 m on each side. A coater at a belt corner collides.
  - The game takes the **minimum** spray level across a machine's inputs.
- **[DESIGN] [D-SPRAY-INPUT] Every machine input is sprayed (Mk.III).**
  - Feeding the existing coaters is not enough. Trace every input back to a coater, including machine-to-machine lanes.
  - Put a coater between the last producer and the first consumer on every lane. *user 2026-11-29: "everything is supposed to be proliferated"*
- **[DESIGN] [D-SPRAY-STATION] Items made on the planet are sprayed at the source**, before they enter a station. Stations keep spray.
  - Example: photons go ray receivers → coater → ILS → colliders, never bypassing the ILS.
- **[DESIGN] [D-COATER-SIDE] Coater supply belts enter from the side**, perpendicular to the cargo belt, never from the rear. Approved patterns:
  1. **Parallel feeder (default):** a proliferator belt runs alongside the coater column, with a pile sorter (filter 1143) onto a short side stub into each coater.
  2. **Serpentine:** one proliferator belt snakes past each coater from the side. Use it where there's no room for sorters.
  3. **Stacked tiers + pass-through:**
     - Parallel lanes 1.25 columns apart at ground level and at 2.0, with coaters stacked on one row.
     - A proliferator belt at 1.0 / 3.0 crosses the row over every supply point.
     - Feeds and exits cross at the odd heights using vertical lifts. *user's TJ1, confirmed working*
- **[DESIGN] [D-COATER-FED] Every coater has a supply belt.**
- **[DESIGN] Don't change belt height near a coater.** Keep the cargo belt at its source height over the coater's whole span.

## 5. Stations, power and other spacing

- **[PASTE] [P-ILS-SPACING] ILS centres ≥ 29 m apart** (TowerTooClose; 16 m failed).
  - Check across copies too: the east copy and the mirrored hemisphere.
- **[PASTE] [P-ILS-KEEPOUT] Distance from an ILS centre:**
  - Belts at least **3.5 m** (3.58–3.8 m paste at any height).
  - Coaters and their stubs at least **4.35 m** (4.1 m collided).
  - Port belts are exempt.
- **[PASTE] [P-POWER-SPACING] Tesla towers ≥ 3.75 m apart.** 2.81 m failed "too close to another power facility"; 3.79 m pasted.
- **[PASTE] Smelters are bigger in game than flab2bp's collider box.** Keep vertical belts at least 2.3 m from a smelter centre.
- **[PASTE] Near the pole, ray receivers rotate by dlon·sin(lat).** A flat collision check misses that; use the projected check.
- Power coverage: tesla 10.5 m, artificial star 5 m, satellite substation 26.5 m (amlib.unpowered).

## 6. File and process rules

- **[PASTE] [P-INDEX-GAPS] Building indices must be 0..n−1 with no gaps.** Deleting records leaves gaps, which the game rejects as "corrupted file / path too long". `amlib.make_bp` renumbers them.
- **[DESIGN] Naming.**
  - Iterations are `<Series> #NN - <Short Title> (Testing)`.
  - Final files are named by the user.
- **[DESIGN] Never delete blueprint files**, in the game folder or the repo, including my own Testing files.
  - Overwriting my own in-progress Testing file while iterating is allowed.
  - Never overwrite or rename a file the user named (e.g. `Antimatter Rod Farm (NQ) v5.txt`, `Yellow Rod v3.txt`, the CNT band files).
- **[DESIGN] Test blueprints set ILS slots to supply, never demand**, so repeated test pastes don't ship items in. Switch to the real settings only at the end.
- **[DESIGN] Grafting user edits.**
  - Snapshot the user's save into the project's `user_edits/` folder and graft from the snapshot. A TJ file's paste offset changes between saves, so never read it live for a graft.
  - Diff by position.
- **[DESIGN] Staged builds.** Build in blocks (A, AB, ABC... or #NN), each a test paste, so a failure points at one block.
- **[DESIGN] Self-sufficiency is per project.** Example: the AM wedge must make all its own photons; importing them is a failure. Ask which inputs may be imported.
- Python patches containing apostrophes go into a file, not a bash heredoc.
