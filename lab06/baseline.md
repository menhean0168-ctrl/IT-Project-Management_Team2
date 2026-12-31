# Cost baseline

## Reserves
| ID | Risk | P | Impact | EMV |
|---|---|---|---|---|
| R1 | Spring Boot 4 / Security 7 learning curve | 0.5 | 200 | 100 |
| R2 | WebSocket blocked by campus proxy | 0.3 | 100 | 30 |
| R3 | Load test fails, session registry rework | 0.4 | 150 | 60 |
| R4 | VPS resize to 8 GB | 0.4 | 50 | 20 |
| R5 | Student leaves, lecturer covers | 0.2 | 200 | 40 |

| Total | USD | Owner and release |
|---|---:|---|
| Cost estimate | 8,460 | PM |
| Contingency | 250 | PM, released through the change log |
| Cost baseline | 8,710 | PM; changes need the CCB (sponsor and PM) |
| Management reserve (10 %) | 871 | Sponsor, released on request |
| Project budget | 9,581 | Sponsor |

## Funding tranches
| Tranche | Milestone | Amount | Released total |
|---|---|---:|---:|
| 1 | Kick-off (week 0) | 1,500 | 1,500 |
| 2 | M1 plan approved (end of week 2) | 5,000 | 6,500 |
| 3 | M2 MVP session ready (end of week 10) | 3,081 | 9,581 |

A tranche is usable from the week after its milestone. The MVP milestone falls in week 10 in this schedule (not week 7), so tranche 2 is tied to M1 and covers spending up to the MVP.

| Week | Cumulative PV | Released | Headroom |
|---|---|---|---|
| 1 | 650 | 1,500 | 850 |
| 2 | 1,160 | 1,500 | 340 |
| 3 | 1,435 | 6,500 | 5,065 |
| 4 | 1,952 | 6,500 | 4,548 |
| 5 | 2,607 | 6,500 | 3,893 |
| 6 | 3,336 | 6,500 | 3,164 |
| 7 | 4,040 | 6,500 | 2,460 |
| 8 | 4,850 | 6,500 | 1,650 |
| 9 | 5,385 | 6,500 | 1,115 |
| 10 | 6,435 | 6,500 | 65 |
| 11 | 7,405 | 9,581 | 2,176 |
| 12 | 7,855 | 9,581 | 1,726 |
| 13 | 7,930 | 9,581 | 1,651 |
| 14 | 8,460 | 9,581 | 1,121 |

## S-curve
```mermaid
xychart-beta
  title "Cost baseline S-curve (cumulative PV, USD)"
  x-axis [1,2,3,4,5,6,7,8,9,10,11,12,13,14]
  y-axis "USD" 0 --> 10000
  bar [650,1160,1435,1952,2607,3336,4040,4850,5385,6435,7405,7855,7930,8460]
  line [8710,8710,8710,8710,8710,8710,8710,8710,8710,8710,8710,8710,8710,8710]
```
