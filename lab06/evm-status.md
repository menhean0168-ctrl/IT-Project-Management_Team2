# Earned Value Status Reports · Realtime Quiz

## 1. Week 4 Status Report

| Measure | Week 4 | Threshold | Status |
|---|---|---|---|
| BAC | 3,600 | — | — |
| PV · EV · AC | 1,000 · 885 · 985 | — | — |
| SV · CV | −115 · −100 | ≥ 0 | red |
| SPI · CPI | 0.89 · 0.90 | green ≥ 0.95 · amber 0.85–0.95 · red < 0.85 | amber · amber |
| EAC (1 · 2 · 3) | 3,700 · 4,007 · 4,405 | ≤ 3,850 baseline | red |
| ETC (formula 2) · VAC | 3,022 · −407 | — | — |
| TCPI to BAC · to EAC | 1.04 · 0.90 | ≤ CPI + 0.10 | amber · green |

The project is currently behind schedule and over budget by roughly 10%. While WBS 2 (Setup and CI) and WBS 3 (Accounts and security) are complete, they consumed 28 h and 52 h respectively against lower planned hours due to initial learning friction with Spring Boot 4 and Security 7 (risk R1). WBS 4 (Quiz authoring) is half-earned (50/50 rule) at 60 h spent, adding to the cost variance. Project management (LOE) and non-labour cash bills (85 USD) are tracking as planned.

The Estimate at Completion (EAC) ranges from 3,700 USD (optimistic, assuming future work hits planned efficiency) to 4,405 USD (pessimistic, factoring both cost and schedule efficiency). Formula 2 (**4,007 USD**) is the most realistic forecast because the CPI trend has declined steadily from 1.00 in Week 1 to 0.90 in Week 4. To prevent further slippage before the Week 7 MVP demo, the PM should review WBS 4 and WBS 5 technical blockers with the team and decide by **Week 5** whether to draw from R1's contingency reserve.

---

## 2. Week 8 Status Report

| Measure | Week 8 | Threshold | Status |
|---|---|---|---|
| BAC | 3,600 | — | — |
| PV · EV · AC | 2,400 · 2,000 · 2,300 | — | — |
| SV · CV | −400 · −300 | ≥ 0 | red |
| SPI · CPI | 0.83 · 0.87 | green ≥ 0.95 · amber 0.85–0.95 · red < 0.85 | red · amber |
| EAC (1 · 2 · 3) | 3,900 · 4,140 · 4,508 | ≤ 3,850 baseline | red |
| ETC (formula 2) · VAC | 1,840 · −540 | — | — |
| TCPI to BAC · to EAC | 1.23 · 0.87 | ≤ CPI + 0.10 | red · green |

Schedule performance has dropped into red (SPI 0.83) and cost performance remains in amber (CPI 0.87), meaning the project is earning 87 cents of value per dollar spent. The primary driver is **WBS 5 (Live session core)**, which has consumed 96 h (480 USD) against a 120 h (600 USD) budget while only half-earned under the 50/50 rule. WBS 6 (Scoring, 3 of 4 test suites green = 75%) and WBS 7 (Analytics, 2 of 4 milestones = 50%) are progressing steadily, while WBS 8, 9, and 10 have not started.

The forecast at completion spans **3,900 USD to 4,508 USD**, exceeding the 3,850 USD cost baseline across all three formulas. **Formula 2 (4,140 USD)** is selected as the working forecast because CPI has declined continuously for six weeks, making a sudden rebound to 1.23 (required to hit BAC) unrealistic. Recommendation: hold a **CCB meeting in Week 9** to decide on descoping optional "Could" features (chat/media) and formally releasing Risk R1's 100 USD contingency reserve.

---

## 3. SPI and CPI Trend (Weeks 1 to 8)

```mermaid
xychart-beta
  title "SPI and CPI, weeks 1 to 8"
  x-axis ["w1","w2","w3","w4","w5","w6","w7","w8"]
  y-axis "index" 0.6 --> 1.2
  line [1.00, 0.95, 0.91, 0.89, 0.87, 0.86, 0.84, 0.83]
  line [1.00, 0.96, 0.92, 0.90, 0.89, 0.88, 0.87, 0.87]