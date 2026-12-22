# Sponsor Decision Memo · Open Day Pilot Acceleration

**To:** Head of the IT Department (Sponsor)  
**From:** Team 2 (CHIN MENGHONG, PONG MENGHEANG, RASMEY RITHYSAK)  
**Date:** Mon 12 Oct 2026 · **Decision needed by:** Fri 16 Oct 2026  

**Recommendation:** **Option 2 (Reduced-scope open-day pilot + full Week 14 pilot)** is recommended. Crashing our 68-day baseline schedule by 8 days to hit Day 60 (Fri 18 Dec) requires **88 extra hours ($880 USD at $10/h)** and still shows high schedule risk under our 10-run triangular Monte Carlo check (0/10 runs ≤ 60 days using unadjusted `O, M, P` with the 5-day reserve), whereas a 20-student demo on Open Day preserves quality and keeps the full 50-student validation in Week 14.

## Compression Steps (68 d → 60 d)

| Step | Technique | Item | Saved | Extra h | New dur | Critical path after |
|---:|---|---|---:|---:|---:|---|
| 1 | Crash | `A11` (10 h/d) | 2 d | 20 h | 66 d | Unchanged (`A01..A22`) |
| 2 | Crash | `A13` (10 h/d) | 2 d | 20 h | 64 d | Unchanged (`A01..A22`) |
| 3 | Crash | `A10` (12 h/d) | 2 d | 24 h | 62 d | Unchanged (`A01..A22`) |
| 4 | Crash | `A09` (12 h/d) | 2 d | 24 h | 60 d | Unchanged (`A01..A22`) |

* **Total extra effort & cost:** `88 h` → **$880 USD** at `$10/h` (traces to `compression.csv`).

## Monte Carlo vs. PERT Z Comparison

* **Monte Carlo (10 runs, `monte-carlo.csv`):** **0 / 10 (0%)** ≤ 60 days when sampling `O, M, P` with the 5-day reserve intact (range **66.1–77.9 d**; coarse 10% step size).
* **PERT Z (compressed work mean $E_{\text{comp}} = 55.84\text{ d}$, $\sigma = 2.63\text{ d}$):** $Z = (60 - 55.84)/2.63 = 1.58 \implies \mathbf{94.3\%}$ on pure work excluding the 5-day reserve (highlighting that reserve consumption and `A19` tail variance drive the gap).

## Options & Risks

| Option | Cost / Scope | Probability / Forecast | Key risks |
|---|---|---|---|
| **1. Full crash + fast-track to Day 60** | **$880 USD** (`88 h`), full 50-student pilot | 0/10 MC (with reserve); 94.3% PERT work-only | Burnout on S1–S4, regression/rework on `A10`/`A11` contracts, flaky load tests |
| **2. Reduced Open Day pilot (Recommended)** | **$0 extra**; 20-student live demo on Day 60, full 50-student pilot W14 | High for demo; full validation preserved | Two pilot runs to coordinate; Open Day feedback is smaller sample |
| **3. Keep Week 14 (`baseline.csv`)** | **$0 extra**; pilot 28 Dec 2026 – 1 Jan 2027 | ~99% by Day 70 (Task 3) | Misses sponsor's Open Day showcase request |