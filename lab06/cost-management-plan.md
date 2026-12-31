# Cost management plan · Realtime Quiz

## 1. Cost categories and rates
| Resource | Kind | Rate | Unit | Basis | Source |
|---|---|---|---|---|---|
| Student developer (x4) | Labour | 5 | USD per hour | notional internal rate | course convention 2026-09 |
| Lecturer (PM) | Labour | 20 | USD per hour | notional internal rate | course convention 2026-09 |
| Linode Shared 4 GB VPS | Cash | 25 | USD per month | billed monthly | linode.com pricing 2026-09-26 |
| Domain gicitc.com | Cash | 15 | USD per year | renewal each October | registrar invoice 2025-10 |
| Paid tools (icon set + load test credit) | Cash | 45 | USD one-off | sponsor approved | quote 2026-09-20 |
| TLS certificate | Cash | 0 | USD per year | free certificate | Let's Encrypt, per lab brief 2026-09 |
| Backups | Cash | 0 | USD per month | declined (risk for Lab-09) | per lab brief 2026-09 |

| | Fixed | Variable |
|---|---|---|
| **Direct** | domain 15/year; paid tools 45 one-off | student hours x 5; lecturer hours x 20; VPS 25 x months |
| **Indirect** | lab room; GitHub organisation; lecturer base salary | campus Wi-Fi; electricity; shared CI minutes |

- Sunk cost at the MVP checkpoint (week 7): 3,336 USD (planned cost of weeks 1-6, including 110 USD cash). It is spent whichever way the MVP decision goes, so it must not influence that decision.
- Opportunity cost of 1,548 student hours: 7,740 USD at the notional rate. The same hours could build another feature, such as a mobile client, so added scope must be weighed against it.

## 2. Units and accuracy
- Currency: USD, whole numbers; hours to at most one decimal.
- Accuracy classes: ROM -50/+100 %, budgetary -15/+30 %, definitive -5/+10 %.
- The Task 2 estimate is definitive, because activities, three-point estimates and dated rates exist. The cost baseline uses the same class. The hours assumption in estimate-summary.md is the main limit on this.
- Excluded: laptops (already owned by the students).
- Excluded indirect costs: lab room, Wi-Fi, electricity, GitHub organisation, CI minutes and lecturer base salary (not attributable to this project alone).
- Assumption: all activity effort, including PM-owned activities, is student effort at 5 USD/h. Lecturer time is the 2 h/week supervision row.
