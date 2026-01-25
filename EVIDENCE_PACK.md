# Evidence Pack — 4-bit Binary Marble Calculator (Laser-cut 2D)

## 0) One-line summary
A mechanical binary calculator concept built from marble-based logic gates (XOR/AND/OR + custom Y-split “duplicator”), iterated via laser-cut 2D designs, with documented experiments, failures, and reproducible decisions.

---

## 1) Build specs (reproducibility)

### Material
- MDF board
- Thickness: 0.115 inch (~2.921 mm)
- Board size: 23.5 × 11.5 inch (~596.9 × 292.1 mm)

### Marbles
- Diameter: 15.6 mm (fixed for all tests)
- Bit encoding: marble present = 1, marble absent = 0

### Fasteners / mounting
- Nails: head Φ2.2 mm, head height 1.33 mm, length 25.43 mm
- Recommended fixing:
  - apply adhesive on the back side (rigidity), then nail to secure
  - use a wooden jig (あて木) for alignment / positioning

---

## 2) Timeline (high level)
- Decided to build a 4-bit binary calculator.
- Found water-based/fluidic logic research → judged leakage + 3D sealing/pressure control too complex for school environment.
- Pivoted to marbles.
- Could not find reusable 3D/2D CAD models for modular marble XOR/AND/OR gates online at a usable level.
- Studied logic gate theory (papers/resources) → decided to model from scratch.
- Switched from 3D printing to laser-cut 2D to reduce iteration cost.
- Designed and built XOR/AND/OR gates one by one.
- Discovered need to split one input into two → designed a Y gate (duplicator/splitter).
- Angle testing: observed stability window → chose 30° for reproducibility.
- Designed starter/switch + assembly plan.
- Printed 1-bit parts.
- Integration revealed Y-splitting instability → iterated design for durability.
- Decided to open-source → uploaded to GitHub.
- End-of-term time constraint → prioritized final presentation.
- Next (optional): refine geometry justification, camera/drag UI → decimal demo, organize docs, iterate integration.

---

## 3) Decision log (show your work)

### 3.1 Water → Marbles (pivot)
- Motivation: inspired by water-driven mechanisms + fluidic logic research / analogies.
- Problems:
  - leakage risk through small gaps
  - low visibility of state
  - difficulty stabilizing pressure/flow; outputs not always unambiguous
- Decision: use marbles for discrete, visible, debuggable bits (15.6 mm diameter).

### 3.2 3D printing → Laser-cut 2D
- Motivation for 3D: familiarity with TinkerCAD and visual modeling.
- Switch reason: iteration cost/time is high when prints fail.
- Result: laser-cut 2D enabled faster try-and-error (with an initial learning curve).

### 3.3 Why 30° slope (angle testing)
- Key idea: there exists a slope window where gravity is enough to overcome friction/switching resistance, but not so steep that the mechanism becomes unstable.
- Note: 25° and 30° both reached 9/10 in my trials, but 30° was chosen because it is easier to set up and reproduce consistently in a typical classroom fixture.

### 3.4 Why open source (MIT)
- Full 4-bit integration not completed this semester; integration can reveal new errors.
- Core parts and layout exist in 2D; remaining work is detailed routing + assembly + iteration.
- Major time sink: lack of publicly available reusable CAD for modular marble gates.
- Goal: provide a reusable baseline so others can build/remix without starting from zero.

---

## 4) Logic specification (truth tables)
Bits are encoded as marble presence (1) / absence (0).

### AND (A ∧ B), OR (A ∨ B), XOR (A ⊕ B)
| A | B | AND | OR | XOR |
|---|---|-----|----|-----|
| 0 | 0 |  0  | 0  |  0  |
| 0 | 1 |  0  | 1  |  1  |
| 1 | 0 |  0  | 1  |  1  |
| 1 | 1 |  1  | 1  |  0  |

### Y gate (duplicator / splitter)
Not a boolean gate: it replicates one input into two paths.
| A (in) | Out1 | Out2 |
|--------|------|------|
|   0    |  0   |  0   |
|   1    |  1   |  1   |

---

## 5) Prototypes / iterations (log)
1. First prototype: weak mounting + unstable output.
2. Revised design: improved stability by nailing / more rigid fixation.
3. Printed other gates; calibrated slope angle.
4. Printed 1-bit; discovered Y gate instability in integration.
5. Revised non-Y parts and reprinted; stable behavior achieved excluding Y integration.

---

## 6) Angle test results (10 trials each)

### Test protocol (reproducibility)
- Marble diameter fixed: 15.6 mm.
- 10 trials per angle.
- Reset procedure (every trial):
  1) clear marbles inside the gate
  2) return stop-bar to the same reference position
  3) start from the same input position
- Pass/Fail criteria:
  - Gate produces the expected behavior according to the INPUT/OUTPUT truth table:
    - AND/OR/XOR: matches truth table output
    - Y gate: splits/duplicates reliably to both outputs when input=1

Raw table: see `evidence/angle_test_table.csv`

### Definitions
Pass:
- no jam + switching settles reliably + expected output behavior (truth-table correct)

Fail:
- jam / unstable settling / unintended branching / output unreliable or incorrect

### Success rates (passes / 10)
- 23°: 6/10 (60%)
- 25°: 9/10 (90%)
- 28°: 7/10 (70%)
- 30°: 9/10 (90%)  ← chosen (reproducibility + ease of setup)
- 32°: 8/10 (80%)
- 34°: 6/10 (60%)
- 36°: 1/10 (10%)

Observed stable window: ~25°–32° (edges 23°/34° less reliable)

---

## 7) Failure analysis (current)
### Main issue (integration)
- Y gate splitting can be stable alone but unreliable in system integration.

### Root cause (observed)
- Even a slight tilt or alignment error can make the marble “follow” one path and fail to split consistently.

### Design response (before/after)
- Change: made the two output paths more independent, and constrained the stop-bar by clamping it between walls so it settles predictably and reduces sensitivity to tilt/misalignment.

---

## 8) Search / prior art (evidence)
Sites found but not directly reusable for independent modular gate CAD (for my system goal):
- https://www.nathanielbrookes.com/articles/marble-logic-gate/
- https://binarymarbles.weebly.com/how-it-works.html
- https://blog.lapinozz.com/learning/2016/11/19/calculator-with-caordboard-and-marbles.html

---

## 9) Related research / references (optional, supports “research → design”)
(Used for context and design inspiration; not all are directly reusable CAD.)
- https://www.science.org/doi/10.1126/sciadv.adl3014
- (To be expanded via Deep Research: see prompt in `docs/RESEARCH_PROMPT.md`)

---

## 10) Evidence artifacts (files)
- `evidence/search_log.png`
- `evidence/angle_test_table.csv`
- `evidence/y_gate_before_after.png`

Repo link:
https://github.com/WhiteStoneTak/4-bit-Binary-Calculator
