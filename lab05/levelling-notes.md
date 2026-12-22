```markdown
# Levelling Notes

| # | Over-allocation | Option chosen | Float used | End date effect |
|---|---|---|---|---|
| 1 | S1 peak during backend/auth overlap (`A05` + `A08`/`A09`) | Keep `A08`–`A10` on critical path; `A05` uses its `TF = 12 d` (starts after `A04`, finishes before `A13`) | 12 d → 0 d (no extra) | No change to project finish |
| 2 | S2 load/test & deployment clustering (`A16`, `A19`, `A21`) | Sequence `A16` before `A19` (with `FS-2` lead), then `A21` (`2` people) | Uses `TF = 4 d` on `A16` | No change to project finish |
| 3 | Pilot placement in Week 14 (`28 Dec 2026 – 1 Jan 2027`) | Keep explicit `FS+5` reserve (`Reserve 5 d`) owned by PM before `A22` | N/A (visible reserve) | Pilot lands on days 65–68 (Week 14) |

CPM check: Task 3 `cpm-table.csv` EF = **68 working days** (60 d pre-pilot + 5 d reserve + 3 d pilot). Any ProjectLibre difference from holidays/non-working days should be documented alongside `schedule.pod` before setting Baseline 0.