# Lab-06: Estimates, budget and earned value baseline

## Deliverables

| File | Description |
|---|---|
| `rates.csv` | Resource rates table (labour and cash items) with dated sources |
| `cost-management-plan.md` | Cost categories, units, accuracy classes, reserves, EVM rules, and change control |
| `estimate.csv` / `estimate.xlsx` | Bottom-up activity estimates, formulas, and WBS roll-up |
| `estimate-summary.md` | WBS roll-up table, parametric cross-check, and basis of estimate |
| `cost-baseline.csv` | Time-phased W1–W14 cost baseline with `Check = 0` verification |
| `baseline.md` | Reserves, funding tranches, owners, and S-curve chart |
| `s-curve.png` | Rendered Mermaid S-curve of cumulative PV vs cost baseline |
| `evm.csv` | Weekly EVM metrics (PV, EV, AC, SV, CV, SPI, CPI, EAC, ETC, TCPI) for W1–W9 |
| `evm-status.md` | Week 4 and Week 8 status reports, interpretations, and SPI/CPI chart |
| `tco-business-case.md` | 3-year TCO, ROI, payback, NPV, sensitivity analysis, and recommendation |
| `recovery-options.md` | Week 9 CPI 0.80 recovery analysis comparing Options A, B, and C |
| `CR-09.md` | Change Request 09 for re-baselining after Week 9 overrun |
| `sponsor-briefing.md` | One-page sponsor briefing with headline, 4 metrics, chart, and decision |

## Inputs reused

| Input | File | Version |
|---|---|---|
| WBS & Dictionary | `lab04/wbs.md` | v1.0 |
| Activity list & PERT hours | `lab05/activity-list.csv` | v1.0 |
| Schedule / Baseline | `lab05/baseline.csv` | v1.0 |

**Budget:** 4,235 USD total project budget (cost baseline 3,850 USD + 10% management reserve 385 USD), accuracy definitive (−5/+10 %), compared against Lab-01 charter ROM of ~3,000 USD.

## Contributions

| Member | Tasks Completed | Files |
|---|---|---|
| Teammate (`heang201718-bit`) | Tasks 1, 2, 3 | `rates.csv`, `estimate.csv`, `estimate.xlsx`, `estimate-summary.md`, `cost-baseline.csv`, `baseline.md`, `s-curve.png`, `cost-management-plan.md` (Sections 1–2) |
| Chin Menghong (`menghong22`) | Tasks 4, 5, Challenge | `evm.csv`, `evm-status.md`, `tco-business-case.md`, `cost-management-plan.md` (Sections 3–6), `README.md`, `recovery-options.md`, `CR-09.md`, `sponsor-briefing.md` |

## Change log

| Date | Version | Change | Reason |
|---|---|---|---|
| 2026-12 | v1.0 | Completed Tasks 1–3 (rates, estimate, baseline) | Initial cost baseline setup |
| 2027-01-02 | v1.1 | Added Tasks 4–5 (EVM, TCO, cost plan) and Challenge (Week 9 recovery, CR-09, briefing) | Final Lab-06 completion |