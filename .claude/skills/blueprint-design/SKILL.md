---
name: blueprint-design
description: Design, generate, revise or check Dyson Sphere Program factory blueprints of any kind (antimatter rods, nanotubes, science, smelting, power, mall pieces...) as hand-buildable on-grid layouts. Use whenever the user asks to build, design, generate, shrink, rework, tile, fix or check a DSP blueprint, or to make a new factory block, band, wedge, slice or row, even if they only describe the production goal.
tools: Bash, PowerShell, Read, Write, Edit
---

# DSP Blueprint Design

This works for any blueprint type. The skill has two layers:
1. **Built-in knowledge.** It applies to every blueprint: the grid, spacing, belts, sorters, coaters, stations, file and process rules. It lives in **`rules.md` next to this file. Read rules.md in full before designing or editing anything.**
2. **Per-project inputs.** These change from build to build and are asked up front (step 1). Never assume them from the last project.

**Default style: everything hand-buildable in game** (rules.md levels).
- Paste-only methods (off-grid compression, slides, fractional sorter seats) are allowed only when the design can't fit otherwise or the user overrides in that request.
- If it can't fit, stop, show the user the fit problem with numbers, and get their OK. Then use off-grid only in that spot, and note it in the blueprint description.

## Tools (all paths absolute)

| What | Where |
|---|---|
| Rules | `C:\Users\buffy\dsp\dsp_blueprints\.claude\skills\blueprint-design\rules.md` |
| Preflight check | `C:\Users\buffy\dsp\bplib\bpcheck.py "<file>" [--mode hand\|paste] [--n 5]` |
| Blueprint frame / band grid / metres | `C:\Users\buffy\dsp\bplib\frame.py` (`Frame(path)`) |
| Hand-buildable belt paths | `C:\Users\buffy\dsp\bplib\handbelt.py` (`hand_path`, `snap`, `on_grid`) |
| Decode / encode / colliders | `flab2bp.dsp.codec` (`decode`, `encode_blueprint`), `flab2bp.dsp.colliders`, `flab2bp.dsp.planet` |
| Generator helpers (records, belts, sorters, make_bp, collision checks) | `C:\Users\buffy\dsp\am_scripts\amlib.py` |
| Python | `C:\Users\buffy\dsp\dsp_factory_creator\.venv\Scripts\python.exe` |
| Game Blueprint folder | `C:\Users\buffy\Documents\Dyson Sphere Program\Blueprint\` |
| Decompiled game code (exact rules) | `C:\Users\buffy\dsp\dsp_decompiled\ac\` (e.g. `BuildTool_Path.cs`, `BuildTool_Inserter.cs`, `BuildTool_BlueprintPaste.cs`, `PlanetGrid.cs`) |

Notes on the tools:
- **Building templates:** clone records from a blueprint the user built, so model indices and parameters match the game. amlib clones from `Science/2250.txt` and `Antimatter Rod Farm (NQ) v4.txt`.
- **amlib.Net.belt warning:** it interpolates long hops into sub-cell nodes, which makes HAND-violating slides. Feed it `handbelt.hand_path(...)` points instead.
- **Each project gets its own script folder:** `C:\Users\buffy\dsp\<project>_scripts\`, with user snapshots in `user_edits/`. Add `!/<folder>/` to `C:\Users\buffy\dsp\.gitignore` so the private `dsp-blueprint-scripts` repo tracks it.
- **Reusable code goes in `bplib/`**, not in a project script.

## Workflow

### 1. Intake: the per-project inputs

Ask about anything the request doesn't settle, in one short message. Offer a recommended default for each.

- **Goal and output:** item and rate (e.g. 720 antimatter rods/min), or "as many as fit".
- **Shape and footprint.** Examples:
  - pole-to-equator wedge (AM Wedge 10: 100 cols, 10 per hemisphere);
  - one latitude band (CNT 100/120/160 bands);
  - equator strip (CNT Equator Full/Half/Quarter Height);
  - 1-of-N pizza slice (CNT Pizza Slice 1 of 40);
  - long row (Yellow 350, 350 cols).
- **Copies per planet**, and what it must tile next to: itself, an east copy, the mirrored hemisphere, other factories.
- **Inputs and logistics:**
  - what arrives by ILS or PLS, and what is made locally;
  - which imports are forbidden (e.g. the AM wedge must not import photons);
  - warpers;
  - ILS count and slot plan.
- **Power:** self-powered (ray receivers with DF lenses, artificial stars, how much margin) or imported.
- **Proliferator:** Mk.III everywhere. Which machines use speedup and which extra products (the user's FactorioLab sheet decides).
- **Other constraints:** shield, towers, clearance for a later rework, anything the user wants kept from an existing blueprint.

### 2. Numbers before layout

- **Machine counts:** from the user's FactorioLab sheet/link, or FactorioLab itself, rounded up, with proliferator modes applied. Record the table in the project memory.
- **Band math (rules.md §1):**
  - which bands the footprint covers;
  - columns available per band;
  - whether the width tiles (whole grid steps in every band: multiples of 50 cols tile everywhere);
  - copies per hemisphere;
  - each area fits one band.
- **Power and photon budget**, if self-powered (e.g. receivers needed vs available ray area).
- **Sanity check against past builds:**
  - AM Wedge 10: 36 colliders, 24 rod assemblers, 109 rays, 15 stars, 720 rods/min.
  - Yellow 350: 128 assemblers, 192 strange matter colliders, 1,440 rods/min.
  - CNT bands: about 100 plants and 1 ILS per band block.

### 3. Lay out in stages

- Write a generator (`<project>_scripts/<name>.py`) that takes a stage argument.
- Each stage adds one block (colliders → products → intermediates → smelters → stations → power → rays → proliferator → settings) and writes `"<Series> #NN - <Short Title> (Testing)"` into a Testing folder in the game Blueprint folder.
- Layout rules that apply everywhere:
  - **Everything on the band grid.** Machines, belts and coaters are placed with `handbelt.snap`/`on_grid`. Belts are built with `hand_path`: one node per cell, vertical lifts, whole/half levels.
  - **Plan ground routes first.** Rise only to cross something, never over tall machines, and go around before going up (rules.md §2).
  - **Sorters between on-grid belt nodes and machine slots**, length 1–3 cells, belt-to-belt ≥ 1.09 m.
  - **A coater on every lane between producer and consumer,** fed from the side, on a straight run, with no height change nearby. Joins land at least one tile upstream (rules.md §4).
  - **Station spacing:** ILS ≥ 29 m apart, including across copies. Belts ≥ 3.5 m and coaters ≥ 4.35 m from ILS centres.
  - **Test stages set ILS slots to supply.**

### 4. Check every file before handing it over

```bash
"C:/Users/buffy/dsp/dsp_factory_creator/.venv/Scripts/python.exe" "C:/Users/buffy/dsp/bplib/bpcheck.py" "<path>"
```

- The file must be **CLEAN** in hand mode, unless an approved exception covers the remaining HAND findings. Then list them.
- Also run:
  - a collision check (`amlib.check`, or `flab2bp.dsp.colliders`), against neighbouring copies too (`amlib.neighbours`);
  - a power coverage check (`amlib.unpowered`).
- **Report to the user:** file name, what the stage added, the check summary line, and anything that still needs an in-game look.
- Don't call a file "proliferated", "clean" or "done" unless the checks back it up.

### 5. Paste test and the user's edits

- The user pastes each stage. A red paste comes back as a screenshot or error.
  - Find the rule it broke.
  - If the rule wasn't known, **add it to rules.md** (and to `bpcheck.py` if it can be checked), with the measured pass/fail values.
- When the user edits in game and saves (e.g. `TJ1.txt`):
  - Snapshot the save into `user_edits/` with a date.
  - Diff it against the generated file by position (see `am_scripts/tjdiff.py`, `tj10diff.py`; saves may come back rotated 180° or shifted).
  - Bring the edits into the generator, so the next stage keeps them.
- "Pasted clean" doesn't prove the links were made. When it matters, compare the user's save against the generated links.

### 6. Finish

- Switch ILS slots to the real supply/demand settings.
- Write the description: output, inputs, power needed, copies per planet. Follow the style of `Antimatter Rod Farm (NQ) v5`.
- The user saves the final under their own name. After that, never touch it.
- Run the `sync-blueprints` skill to push the blueprints.
- Commit and push the scripts repo (`C:\Users\buffy\dsp`, private `dsp-blueprint-scripts`).
- Update the project memory: status, release file name, open items.

## When a request is a rework of an existing blueprint

- Run `bpcheck.py` on the current release first. The HAND / DESIGN counts are the rework scope; show them grouped by block.
- Example: `Yellow Rod v3.txt` has ~16.5k off-grid belt nodes and ~1.8k off-grid buildings. Its rework back onto the grid is planned, done block by block as AM planets are built.
- Rework one block per stage, and keep everything else byte-identical, so each paste isolates the change.
