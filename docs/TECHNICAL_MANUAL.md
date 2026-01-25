# Technical Manual — 4-Bit Binary Marble Calculator (Laser-cut 2D, MDF)

> **What this is (and isn’t):**  
> This manual documents a **mechanical, marble-based** binary logic project fabricated with **laser-cut 2D MDF**.  
> It is **not** an electronic breadboard / IC adder manual. All testing and “correctness” here refer to **physical gate behavior vs truth tables**, not voltage signals.

---

## 0) Quick Summary
This project implements **visible binary logic** using **marbles** as bits (**present = 1**, **absent = 0**) and **gravity + geometry** to route motion through modular gates (**XOR / AND / OR + custom Y-gate for fan-out**). The engineering focus is **system integration + repeatability**: documenting the missing-blueprint problem (no reusable CAD found online), running a controlled **angle experiment** (**10 trials per angle**), and analyzing a key integration failure mode (Y-gate splitting instability) followed by an iteration (before/after).

---

## 1) Scope & Current Status
### 1.1 Scope (what this manual provides)
- Build specs (material, marble, mounting)
- Fabrication workflow (laser-cut 2D)
- **Test protocol** (controlled variables, reset procedure, Pass/Fail criteria)
- Angle calibration method + summary results
- Integration notes (1-bit module bottleneck)
- Links to evidence artifacts

### 1.2 Current Status (truthful, evidence-based)
- ✅ Individual gates: XOR / AND / OR **validated as standalone modules**
- ✅ Angle stability window measured (**10 trials per angle**) → **30° chosen**
- ✅ 1-bit parts fabricated (system integration in progress)
- ⚠️ **Integration issue:** Y-gate can be stable alone but **unreliable when integrated** (tolerance + alignment sensitivity)
- ✅ Iteration exists: **Y-gate before/after** geometry adjustment to reduce “follow” failures

---

## 2) Repository Map (how to reproduce this project)
- `calculator.dwg` — primary 2D layout for laser cutting (modular gates + routing)
- `docs/EVIDENCE_PACK.md` — grading-ready “show your work” (decisions, data, failures)
- `docs/RELATED_RESEARCH.md` — annotated reading list (fluidic/mechanical logic + reliability)
- `evidence/search_log.png` — proof of “no reusable modular CAD found”
- `evidence/angle_test_table.csv` — raw angle × PASS/FAIL (**10 trials each**)
- `evidence/y_gate_before_after.png` — Y-gate iteration diff image
- `media/` — optional demo clips (backup for presentation)
- `LICENSE` — MIT

Repo: https://github.com/WhiteStoneTak/4-bit-Binary-Calculator

---

## 3) Build Specifications (Reproducibility)
### 3.1 Material
- MDF board
- Thickness: **0.115 inch (~2.92 mm)**
- Board size: **23.5 × 11.5 inch (~596.9 × 292.1 mm)**

### 3.2 Marbles (fixed)
- Diameter: **15.6 mm** (fixed across all experiments)
- Encoding: marble present = **1**, marble absent = **0**

### 3.3 Fasteners / Mounting
- Nails: head **Φ2.2 mm**, head height **1.33 mm**, length **25.43 mm**
- Recommended fixing method:
  1) Apply adhesive on the back side (rigidity)
  2) Nail to secure
  3) Use a simple wooden jig (あて木) for alignment/positioning  
- Note: **alignment tolerance matters**. Small shifts can break reliability during integration.

---

## 4) Functional Specification (Truth Tables + Y-gate definition)
### 4.1 Truth tables (PASS/FAIL reference)
A gate **passes** only if its physical output matches the truth table.

**AND**
| A | B | Out |
|---|---|-----|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

**OR**
| A | B | Out |
|---|---|-----|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

**XOR**
| A | B | Out |
|---|---|-----|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### 4.2 Y-gate (fan-out / splitter) — project-specific definition (staged release)

**Purpose:** In system integration, one logical signal sometimes needs to feed **two downstream paths** (“fan-out”).

**Physical implementation (staging):**
- The Y-gate does **not** create a second marble.
- Instead, **one marble is preloaded (stored) behind a stop-bar**.
- When an input marble passes, it **mechanically triggers the stop-bar**, releasing the stored marble.
- Result: **two marbles** (the input + the released stored marble) enter the splitting region.

**PASS condition (as intended):**
- After triggering, the two marbles **separate into two different outputs (one per branch)**.
- No “following” (both marbles going to the same branch).
- The outputs match the functional requirement consistently across repeated trials.

**FAIL condition (observed in integration):**
- “Follower effect”: the second marble frequently follows the first into the **same branch**.
- Any jam/stall, unstable stop-bar settling, or incorrect routing.

> Status note: The improved “after” geometry is currently a **CAD revision not yet laser-cut/tested**, so its performance is a hypothesis until validated.

---

## 5) Fabrication Workflow (Laser-cut 2D)
### 5.1 Tools / materials
- Laser cutter compatible with MDF (school lab)
- CAD tool for `.dwg` (AutoCAD / Fusion / etc.)
- Ruler / calipers (quick verification)
- Adhesive + nails
- Alignment jig (あて木)
- Optional: sandpaper / file for edge cleanup

### 5.2 Laser-cut process (repeatable workflow)
1) Open `calculator.dwg`
2) Confirm **scale units** before cutting (mm vs inch)
3) Cut **one gate at a time** for early validation (XOR → AND → OR → Y)
4) Clean/deburr edges to reduce friction variance
5) Label parts immediately (gate type + revision)

> **Tip:** edge roughness changes friction a lot. Keep your edge cleanup method consistent across test batches.

---

## 6) Test Protocol (Engineering Core)
### 6.1 Controlled variables (fixed during experiments)
- Marble diameter: **15.6 mm fixed**
- Trials per angle: **10**
- Same start position per trial
- Same gate geometry per test batch

### 6.2 PASS/FAIL definition (non-negotiable)
A trial is **PASS** only if the gate output matches the truth table / functional definition:
- AND / OR / XOR: physical output corresponds to expected output state
- Y-gate: two marbles separate into two outputs reliably (no “follow”)

A trial is **FAIL** if any occur:
- Jam / stall
- Stop-bar does not settle reliably
- Unintended branching / incorrect output
- Output inconsistent with truth table

### 6.3 Reset procedure (every single trial)
1) Clear the gate path (remove any marbles inside)
2) Reset the stop-bar to the reference position
3) Start from the **same input position**
4) Run the trial and record PASS/FAIL (+ brief note if fail)

> This reset protocol is essential. Without it, trials are not comparable.

### 6.4 Recommended logging format (for future tests)
If you expand testing, log as:
- `date, gate, revision, angle_deg, trial_id, inputs, expected, observed, pass_fail, notes`

---

## 7) Angle Calibration Experiment (10 trials per angle)
### 7.1 Hypothesis
There exists a slope-angle window where gravity is sufficient to overcome friction and switching resistance, but not so steep that settling becomes unstable.

### 7.2 Setup method (how angle was defined)
- Gates mounted on a board
- Board placed on a support (box/fixture)
- Reference marks used to compute angle using basic trigonometry (sine-based geometry)
- Angle held constant during each set of 10 trials

### 7.3 Results (from `evidence/angle_test_table.csv`)
Success rates:
- 23°: 6/10 (60%)
- 25°: 9/10 (90%)
- 28°: 7/10 (70%)
- 30°: 9/10 (90%)  ← chosen
- 32°: 8/10 (80%)
- 34°: 6/10 (60%)
- 36°: 1/10 (10%)

Observed stable window: **~25°–32°** (edges 23°/34° less reliable)

### 7.4 Why 30° (even though 25° also 9/10)
25° and 30° tied in success rate, but **30° was chosen for reproducibility**:
- easier to set up consistently in a classroom fixture
- practical reference angle for repeated demos
- strong performance inside the stable window

---

## 8) System Integration Notes (1-bit module)
### 8.1 Core integration lesson
**A part that works alone may fail in a system.**  
Integration introduces tolerance stack-up, friction changes, and timing interactions.

### 8.2 Known Integration Failure Mode (Y-gate)

Observed issue (current physical build):
- The Y-gate can appear stable alone, but when integrated it becomes unreliable.
- After the trigger releases the stored marble, **both marbles often exit to the same branch**.
- Primary failure mechanism: a small tilt or asymmetry at the split causes the second marble to **follow** the first.

This looks like “no progress,” but it is a real constraint discovered by integration:
**system-level timing + alignment sensitivity** matters more than standalone behavior.

### 8.3 Iteration — Y-gate Before/After (what changed, and what is still unverified)

Evidence file: `evidence/y_gate_before_after.png`

**Root cause hypothesis:**
- At the split, small angle/position differences bias flow to one branch.
- Once the first marble commits to a branch, the second marble experiences a “low-resistance path” and follows.

**Design change (CAD revision):**
- Added a **separator wall** so the two marbles are guided into **independent paths**.
- Modified the stop-bar region so the bar is **constrained between walls** and settles predictably (“pressed into place” by friction).
- Goal: prevent the second marble from sharing the same branch as the first.

**Verification status:**
- CAD updated in AutoCAD ✅
- Laser-cut + physical validation ❌ (not tested yet)
- Next step: run the same PASS/FAIL protocol at 30° to confirm.

---

## 9) Prior Art (consulted, not directly reusable for modular CAD goal)
Found but not directly reusable for independent modular gate CAD or system-level composition:
- https://www.nathanielbrookes.com/articles/marble-logic-gate/
- https://binarymarbles.weebly.com/how-it-works.html
- https://blog.lapinozz.com/learning/2016/11/19/calculator-with-caordboard-and-marbles.html

Evidence screenshot: `evidence/search_log.png`

For broader literature context (fluidic logic + reliability references), see:
- `docs/RELATED_RESEARCH.md`

---

## 10) Troubleshooting (Mechanical)
### Symptom: frequent jamming at low angles
- Likely cause: insufficient gravity component vs friction/switching resistance
- Fix: operate within **25°–32°**, prefer **30°**

### Symptom: inconsistent outputs even at 30°
- Likely cause: alignment tolerance / mounting shift / warping
- Fix: use jig for placement, adhesive + nails, verify flatness and consistent mounting

### Symptom: Y-gate fails mainly when integrated
- Likely cause: tolerance stack-up; stop-bar settling drift; branch interference
- Fix: use updated Y-gate geometry (paths separated, bar constrained), verify reset position, reduce assembly play

---

## 11) Evidence Pack Link (grading / recommendation letter)
See `docs/EVIDENCE_PACK.md` for:
- decision log
- test protocol
- raw data (CSV)
- iteration evidence (before/after)
- search proof that no usable modular CAD was available

---

## 12) License
MIT License — remix encouraged with attribution.
