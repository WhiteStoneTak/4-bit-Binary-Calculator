# 4-bit Binary Marble Calculator (Laser-cut 2D)

A work-in-progress **mechanical** binary calculator built from **marble-based logic gates** (XOR / AND / OR + a custom **Y-split gate**) using **laser-cut 2D designs**.

**Bit encoding:** marble present = 1, marble absent = 0  
**Goal:** build a reproducible 1-bit module → scale to a full 4-bit calculator  
**Theme:** research → design → failure → iteration → open source

- **Technical Manual (build + test):** `docs/TECHNICAL_MANUAL.md`  
- **Evidence Pack (show your work):** `docs/EVIDENCE_PACK.md`  
- **Related Research (annotated reading list):** `docs/RELATED_RESEARCH.md`
- **HTML Demo (binary ↔ decimal UI):** `demo/index.html`

Repo: https://github.com/WhiteStoneTak/4-bit-Binary-Calculator

---

## Demo (HTML)
- **Run locally:** open `demo/index.html` in a browser (no install).
- **Backup recording:** `media/demo_15s.mov`

## What’s in this repo
- `calculator.dwg` — primary 2D CAD design file (laser-cut layout)
- `docs/TECHNICAL_MANUAL.md` — build workflow + test protocol (mechanical)
- `docs/EVIDENCE_PACK.md` — methods, truth tables, experiments, decisions (grading-ready)
- `docs/RELATED_RESEARCH.md` — annotated reading list (fluidic logic → mechanical logic → reliability)
- `demo/` — HTML demo (`demo/index.html`) (drag & drop inputs, read-only output)
- `slides/` — presentation exports (PDF)
  - `01_4-Bit Binary Calculator.pdf`
  - `02_4-Bit Calculator Progress.pdf`
  - `03_4-Bit Binary Calculator Final.pdf`
- `evidence/` — evidence artifacts
  - `search_log.png`
  - `angle_test_table.csv`
  - `y_gate_before_after.png`
- `LICENSE` — MIT License
- `media/` — backup screen recording

---

## Current status
✅ Individual gates working (XOR / AND / OR)  
✅ Angle stability tested; chosen build angle: **30°**  
✅ 1-bit parts printed  
⚠️ Integration issue: **Y-gate splitting is stable alone but can be unstable when integrated**  
🛠️ CAD revision: added a separator wall + constrained stop-bar to reduce “follower effect” (**not yet physically validated**)  
🧩 Next: stabilize 1-bit integration → replicate module for 4 bits

---

## Build specs (reproducibility)

### Material
- **MDF board**
- Thickness: **0.115 inch (~2.92 mm)**
- Board size: **23.5 × 11.5 inch (~596.9 × 292.1 mm)**

### Marbles
- Diameter: **15.6 mm** (fixed)

### Fasteners / mounting
- Nails:
  - head diameter: **Φ2.2 mm**
  - head height: **1.33 mm**
  - total length: **25.43 mm**
- Recommended fixing method:
  - apply adhesive on the back side (for rigidity)
  - then nail to secure
  - use a simple wooden jig for alignment/positioning

> Note: alignment tolerance matters. Small shifts can break reliability during integration.

---

## Logic specification (truth tables)
Truth tables used for Pass/Fail evaluation in testing (marble present=1 / absent=0).

| A | B | AND | OR | XOR |
|---|---|-----|----|-----|
| 0 | 0 |  0  | 0  |  0  |
| 0 | 1 |  0  | 1  |  1  |
| 1 | 0 |  0  | 1  |  1  |
| 1 | 1 |  1  | 1  |  0  |

**Y-gate (splitter / fan-out):** uses *staging* (it does not “create” a second marble).
- A marble is **preloaded/stored** behind a stop-bar.
- An incoming **trigger marble** releases the stored marble → **two marbles** enter the split region.
- **PASS** = they separate into **different branches** (one per output), with truth-table-correct behavior.

Full functional definition + Pass/Fail + reset protocol: `docs/TECHNICAL_MANUAL.md`  
(See Section “Test Protocol” + “Y-gate” inside the manual.) 
Evidence (before/after): `evidence/y_gate_before_after.png`

---

## Angle testing (10 trials per angle)
**Pass** = no jam + switching settles reliably + expected output behavior (truth-table correct)  
**Fail** = jam / unstable settling / unintended branching / output incorrect

Reset procedure (every trial):
1) clear marbles inside the gate  
2) return stop-bar to the same reference position  
3) start from the same input position  

Summary (passes / 10):
- 23°: 6/10 (60%)
- 25°: 9/10 (90%)
- 28°: 7/10 (70%)
- 30°: 9/10 (90%)  ← chosen (ease of setup + reproducibility)
- 32°: 8/10 (80%)
- 34°: 6/10 (60%)
- 36°: 1/10 (10%)

Observed stable window: **~25°–32°**  
Full raw table: `evidence/angle_test_table.csv`

---

## Evidence
See `docs/EVIDENCE_PACK.md` and `evidence/`:

- `search_log.png` — searches showing no reusable modular gate CAD found
- `angle_test_table.csv` — angle × pass/fail (10 trials each)
- `y_gate_before_after.png` — Y-gate iteration diff

---

## Prior art consulted (not directly reusable for my goal)
Examples of marble logic gates exist, but they did not provide reusable independent CAD modules for a multi-gate system:
- https://www.nathanielbrookes.com/articles/marble-logic-gate/
- https://binarymarbles.weebly.com/how-it-works.html
- https://blog.lapinozz.com/learning/2016/11/19/calculator-with-caordboard-and-marbles.html

For a broader annotated list of sources (including fluidic logic + reliability references), see:
- `docs/RELATED_RESEARCH.md`

---

## Known issues
- **Y-gate splitting** may be stable alone but becomes unreliable in integration due to tilt/misalignment sensitivity.
- Assembly misalignment and structural fragility can cause unexpected failures.

---

## License
MIT License (see `LICENSE`).
