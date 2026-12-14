# Computer Architecture (3rd Year) — Lab 6: Superscalar & VLIW Processors

Lab 6 materials, simulation files, verified results, and study PDFs for **Superscalar and VLIW Processors** using **SimDE v1.4** (UCLM).

## Repository Contents

- **`Lab6.pdf`** — Official Lab 6 assignment sheet.
- **`Lab6_files/`** — Assembly & memory initialization files:
  - `practica6.pla` — Original sequential program ($w[i] = 2\pi \cdot v[i]^2$ for $N=16$ elements).
  - `memPractica6.mem` — Initial memory & registers (`MEM[10] = 3.141`, `MEM[11] = 16`, vector $v$ at `100..115`).
  - `practica6_unrolled4.pla` — Part 1d: 4× unrolled and scheduled version using `F6–F9` (`86` dynamic instructions).
  - `practica6.vliw` — Part 2: 15-row static VLIW schedule (`0..14`) with branch delay slot.
- **`Lab6_PDFs/`** — Generated study & exam-prep PDFs:
  - `Lab6_A4_Cheat_Sheet.pdf` — Single-page A4 exam reference sheet.
  - `Lab6_Test_QA.pdf` — 20 practice quiz questions & answers (metrics, bottlenecks, cycle-level internals, and VLIW theory).
  - `Lab6_Step_by_Step_Guide.pdf` — Complete start-to-end guide for running all parts in SimDE v1.4.
- **`previous_quizzes/`** — Reference screenshots from previous lab quizzes.
- **`Zoom configuration parameters of Superscalar and VLIW.png`** — Reference functional unit counts and latencies.

## Verified SimDE v1.4 Results

| Part | Architecture / Config | Cycles | Executed Instr. | CPI | Speedup vs. Baseline (`142`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **1a** | Superscalar, `Issue = 2`, `1` FU each | `142` | `134` | `1.059701` | `1.0000×` |
| **1b** | Superscalar, `Issue = 4`, `1` FU each | `138` | `134` | `1.029851` | `1.0290×` |
| **1b** | Superscalar, `Issue = 6, 8, 16`, `1` FU each | `134` | `134` | `1.000000` | `1.0597×` |
| **1c** | Superscalar, `Issue = 8`, `4` FUs each (`Branch = 1`) | `84` | `134` | `0.626866` | `1.6905×` (+69.05%) |
| **1d** | Superscalar, `Issue = 2`, `1` FU each, 4× unrolled | `101` | `86` | `1.174419` | `1.4059×` (+40.59%) |
| **2** | VLIW, `1` FU each (`practica6.vliw`) | `198` | `134` | `1.477612` | `0.7172×` |
