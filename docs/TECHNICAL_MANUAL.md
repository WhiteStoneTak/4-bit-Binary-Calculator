# Technical Manual — 4-Bit Binary Marble Calculator (Laser-cut 2D, MDF)

> **What this is (and isn’t):**  
> This manual documents a **mechanical, marble-based** binary logic project fabricated with **laser-cut 2D MDF**.  
> It is **not** an electronic breadboard/IC adder manual. (Your current draft reads like a 74HC-series breadboard build — that mismatch is the #1 fix.)

---

## 0) Quick Summary (1 paragraph)
This project implements **visible binary logic** using **marbles** as bits (**present = 1**, **absent = 0**) and **gravity + geometry** to route motion through modular gates (**XOR / AND / OR + custom Y-split gate**). The engineering focus is **system integration + repeatability**: documenting the missing blueprint problem (no usable CAD online), a controlled **angle experiment** (10 trials/angle), and a key integration failure mode (Y-gate splitting instability) followed by iteration (before/after).

---

## 1) Scope & Current Status
### 1.1 Scope
- Provides: build specs, fabrication workflow, test protocol, pass/fail definition (truth-table correctness), angle calibration method, evidence artifacts.
- Does **not** claim full 4-bit physical completion if not achieved yet.

### 1.2 Current Status (truthful, evidence-based)
- ✅ Individual gates: XOR / AND / OR **validated as standalone modules**
- ✅ Angle stability window measured (10 trials per angle) → **30° chosen**
- ✅ 1-bit parts fabricated
- ⚠️ **Integration issue:** Y-gate splitting can be stable alone but unreliable when integrated (tolerance + alignment sensitivity)
- ✅ Iteration exists: **Y-gate before/after** geometry adjustment to reduce “follow” failures

---

## 2) Repository Map (so someone else can reproduce)
- `calculator.dwg` — primary 2D layout for laser cutting (modular gates + routing)
- `docs/EVIDENCE_PACK.md` — full evidence pack (methods, decisions, results)
- `evidence/search_log.png` — proof of “no usable modular CAD found”
- `evidence/angle_test_table.csv` — raw angle × pass/fail (10 trials each)
- `evidence/y_gate_before_after.png` — iteration diff image
- `media/` — optional demo clips for presentation backup
- `LICENSE` — MIT

Repo: https://github.com/WhiteStoneTak/4-bit-Binary-Calculator

---

## 3) Build Specifications (Reproducibility)
### 3.1 Material
- MDF board
- Thickness: **0.115 inch (~2.92 mm)**
- Board size: **23.5 × 11.5 inch (~596.9 × 292.1 mm)**

### 3.2 Marbles (fixed)
- Diameter: **15.6 mm** (fixed across experiments)
- Encoding: marble present = **1**, marble absent = **0**

### 3.3 Fasteners / Mounting
- Nails: head **Φ2.2 mm**, head height **1.33 mm**, length **25.43 mm**
- Recommended fixing method:
  1) Apply adhesive on the back side (rigidity)
  2) Nail to secure
  3) Use a simple wooden jig (あて木) for alignment/positioning  
- Note: **alignment tolerance matters**. Small shifts can break reliability during integration.

---

## 4) Conceptual Background (keep short; don’t over-teach)
> Keep this section concise in the manual because your project’s value is **engineering evidence**, not textbook repetition.

### 4.1 Binary + Truth Tables (what matters here)
The calculator’s logic is defined by truth tables. A gate **passes** only if its physical output matches the truth table across repeated trials.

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

**Y-Gate (splitter) — functional requirement**
- Input = 1 → two outputs each receive a marble (duplicate “1” into two paths), consistently
- Input = 0 → no marbles out

> If your Y-gate is “split one marble into two marbles,” you must be explicit that this is **implemented by feeding two marbles or a stored supply**, because physics can’t create a second marble.  
> If your mechanism is “route/duplicate” from a staged pair, document that staging.  
> (If you’re not doing staging, rewrite the Y-gate description to “branching selector” instead of duplication.)

---

## 5) Fabrication Workflow (Laser-cut 2D)
### 5.1 Tools Required
- Laser cutter compatible with MDF (school lab)
- CAD tool capable of editing `.dwg` (e.g., AutoCAD, Fusion, etc.)
- Ruler / calipers (for quick verification)
- Adhesive + nails
- Jig (あて木) for alignment

### 5.2 Laser-cut Process (repeatable)
1) Open `calculator.dwg`
2) Confirm scale (mm/inch) is correct before cutting  
3) Cut one gate at a time for early validation (XOR → AND → OR → Y)
4) Deburr/clean edges to reduce friction variance

---

## 6) Test Protocol (this is the “engineering core”)
### 6.1 Pass/Fail Definition (non-negotiable)
A trial is **PASS** only if the physical output matches the **truth table** for the gate being tested:
- AND / OR / XOR outputs must match expected output state
- Y-gate must perform its defined split/branch behavior reliably

A trial is **FAIL** if any of the following occur:
- Jam / stall
- Stop-bar does not settle reliably
- Unintended branching / incorrect output state
- Output is inconsistent with truth table

### 6.2 Reset Procedure (every single trial)
1) Clear the gate path (remove any marbles inside)
2) Reset the stop-bar to the reference position
3) Start from the **same input position**
4) Run the trial and record PASS/FAIL

> This reset protocol is essential; without it your trials are not comparable.

### 6.3 Controlled Variables
- Marble diameter: **15.6 mm fixed**
- Trials per angle: **10**
- Same gate geometry per test batch
- Same start position per trial

---

## 7) Angle Calibration Experiment (10 trials per angle)
### 7.1 Hypothesis
There exists a slope-angle window where gravity is sufficient to overcome friction and switching resistance, but not so steep that settling becomes unstable.

### 7.2 Results (from `evidence/angle_test_table.csv`)
Success rates:
- 23°: 6/10 (60%)
- 25°: 9/10 (90%)
- 28°: 7/10 (70%)
- 30°: 9/10 (90%)  ← chosen
- 32°: 8/10 (80%)
- 34°: 6/10 (60%)
- 36°: 1/10 (10%)

Observed stable window: ~25°–32° (edges 23°/34° less reliable)

### 7.3 Why 30° (even though 25° also 9/10)
25° and 30° tied in success rate, but **30° was chosen for reproducibility**:
- easier to set up consistently in a classroom fixture
- practical reference angle for repeated demonstrations
- good performance within the stable window

---

## 8) System Integration Notes (1-bit module)
### 8.1 The Core Integration Lesson
A part that works alone may fail in a system.

### 8.2 Known Integration Failure Mode (Y-gate)
Observed issue:
- Y-gate splitting/branching can be stable alone but unreliable when integrated due to tolerance stack-up and alignment sensitivity.

### 8.3 Iteration — Y-gate Before/After (what changed)
Based on `evidence/y_gate_before_after.png`, the stability issue came from a slight tilt causing a marble to “follow” into the wrong branch or fail to separate reliably.

**Design change (plain words):**
- Made the two marble paths **more independent**
- Constrained the stop-bar by **clamping it between walls** so it settles predictably

> This is the “show your work” moment: failure mode → hypothesis → geometry change → improved repeatability path.

---

## 9) Prior Art (consulted, not directly reusable for modular CAD goal)
These were found but not directly reusable for independent modular gate CAD or system-level composition:
- https://www.nathanielbrookes.com/articles/marble-logic-gate/
- https://binarymarbles.weebly.com/how-it-works.html
- https://blog.lapinozz.com/learning/2016/11/19/calculator-with-caordboard-and-marbles.html

Evidence screenshot: `evidence/search_log.png`

---

## 10) Troubleshooting (Mechanical)
### Symptom: frequent jamming at low angles
- Cause: insufficient gravity component vs friction/switching resistance
- Fix: operate within tested stability window (25°–32°), prefer 30°

### Symptom: inconsistent outputs even at 30°
- Cause: alignment tolerance / mounting shift / warping
- Fix: use jig for placement, adhesive + nails, verify flatness and consistent mounting

### Symptom: Y-gate fails only when integrated
- Cause: tolerance stack-up; bar settling drift; branch interference
- Fix: use updated Y-gate geometry (paths separated, bar constrained), verify stop-bar reset, minimize assembly play

---

## 11) Evidence Pack Link (for grading / recommendation letter)
See `docs/EVIDENCE_PACK.md` for:
- decision log
- test protocol
- raw data (CSV)
- iteration evidence (before/after)
- search proof that no usable modular CAD was available

---

## 12) License
MIT License — remix encouraged with attribution.
