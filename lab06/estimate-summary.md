# Estimate summary

## Roll-up by WBS element
| WBS | Element | Hours | Cost USD | Share |
|---|---|---|---|---|
| 1.1 | Project management | 248 | 1,660 | 20% |
| 1.2 | Setup, database and accounts | 144 | 720 | 9% |
| 1.3 | Quiz authoring | 144 | 720 | 9% |
| 1.4 | Live session | 360 | 1,800 | 21% |
| 1.5 | Scoring, results and export | 88 | 440 | 5% |
| 1.6 | Testing, deployment, guide and pilot | 592 | 2,960 | 35% |
| 11 | Non-labour | 0 | 160 | 2% |
| Total |  | 1,576 | 8,460 | 100% |

## Parametric cross-check
120 points x 6 h x 5 USD = **3,600 USD** labour (range 3,240 to 4,080 at 5.4 to 6.8 h/point).
Bottom-up labour is **8,300 USD**, 2.3 times the parametric figure, so the two are **not consistent**. Bottom-up implies 13.8 h per point.
The likely cause is that Lab-05 effort is calculated as duration_days x people x 8 h, which assumes full working days on each activity (about 27 h per student per week). The 120 points are the lab fallback, not a measured backlog (only the 30-point Sprint 1 backlog was available). The team should confirm the hours in Lab-05 before relying on this budget.

## Basis of estimate
- Hours: effort_h from Lab-05 estimates.csv (1,520 h), unchanged; plus 28 h supervision and 28 h stand-ups.
- Rates and cash items: rates.csv (sources and dates there).
- Weeks: Lab-05 dependencies and durations, Mon-Fri, start 2026-09-28; public holidays not considered.
- Changes to the Gantt: A07 starts 27 Oct (SS+3), A19 starts 2 Dec (FS-2), A20 runs 8-11 Dec (FF with A19). Update Lab-05 to match.
- WBS: no Lab-04 WBS exists, so elements are the level-2 codes of the Lab-05 work packages; element names are descriptive labels added here.
- Stand-ups are added as the lab requires; if Lab-05 effort already includes them, this double counts 140 USD.
- Assumptions and exclusions: see cost-management-plan.md.
- Accuracy class: definitive (-5/+10 %): 8,037 to 9,306 USD.
