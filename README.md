# 4-bit Binary Marble Calculator (Laser-cut 2D)

A work-in-progress mechanical binary calculator built from **marble-based logic gates** (XOR / AND / OR + a custom **Y-split gate**) using **laser-cut 2D designs**.

**Bit encoding:** marble present = 1, marble absent = 0  
**Goal:** build a reproducible 1-bit module → scale to a full 4-bit calculator  
**Theme:** research → design → failure → iteration → open source

Repo: https://github.com/WhiteStoneTak/4-bit-Binary-Calculator

---

## What’s in this repo

- `calculator.dwg` — primary 2D CAD design file (laser-cut layout)
- `LICENSE` — MIT License
- `evidence/` — screenshots + test tables + iteration diffs
- `media/` — demo clips (for presentation backup)

---

## Current status

✅ Individual gates working (XOR / AND / OR)  
✅ Angle stability tested; chosen build angle: **30°**  
✅ 1-bit parts printed  
⚠️ Integration issue: **Y gate splitting is stable alone but unstable when integrated**  
✅ Iteration: improved durability / alignment ideas for Y gate  
🧩 Next: stabilize 1-bit integration → replicate module for 4 bits

---

## Build specs (reproducibility)

### Material
- **MDF board**
- Thickness: **0.115 inch (~2.92 mm)**
- Board size: **23.5 × 11.5 inch (~596.9 × 292.1 mm)**

### Marbles
- Diameter: ~**15.6 mm**

### Fasteners / mounting
- Nails:
  - head diameter: **Φ2.2 mm**
  - head height: **1.33 mm**
  - total length: **25.43 mm**
- Recommended fixing method:
  - apply adhesive on the back side (for rigidity)
  - then nail to secure
  - use a simple wooden jig for alignment/positioning

> Note: alignment tolerance matters a lot. Small shifts can break reliability in integration.

---

## Angle testing

I tested gate behavior at multiple slope angles (10 trials each).  
**Pass** = no jam + switching settles reliably + output behaves consistently  
**Fail** = jam / unstable settling / unintended branching

Summary (passes / 10):
- 23°: 6/10 (60%)
- 25°: 9/10 (90%)
- 28°: 7/10 (70%)
- 30°: 9/10 (90%)  ← chosen
- 32°: 8/10 (80%)
- 34°: 6/10 (60%)
- 36°: 1/10 (10%)

Recommended stable window (observed): **~25°–32°**  
Full raw table: `evidence/angle_test_table.csv`

---

## Evidence
Check `evidence/`:

- `search_log.png` — search queries + results showing no reusable gate CAD templates found
- `angle_test_table.csv` — angle × pass/fail (10 trials each)
- `y_gate_before_after.png` — iteration diff (integration instability → durability improvement)

---

## Prior art consulted (not directly reusable for my goal)
I found examples of marble logic gates, but they did not provide reusable independent CAD modules for a multi-gate system:

- https://www.nathanielbrookes.com/articles/marble-logic-gate/
- https://binarymarbles.weebly.com/how-it-works.html
- https://blog.lapinozz.com/learning/2016/11/19/calculator-with-caordboard-and-marbles.html

---

## Known issues
- **Y gate splitting** may be stable alone but becomes unreliable in integration.
- Assembly misalignment and structural fragility can cause unexpected failures.

---

## License
MIT License (see `LICENSE`).
