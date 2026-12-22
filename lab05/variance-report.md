# Schedule Variance Report

* **Status date:** Fri 20 Nov 2026 (end of Week 8)
* **Baseline:** v1.0 (`baseline.csv`, untouched)

| id | Activity | Base finish | Actual / forecast | Var (d) | Status | Cause |
|---|---|---|---|---|---|---|
| A10 | Timer | 2026-11-11 | 2026-11-17 (actual) | -4 | done | Timer/race-condition rework |
| A05 | Auth API | 2026-11-03 | 2026-10-30 (actual) | +2 | done | Early JWT completion |
| A11 | WS client | 2026-11-19 | 2026-11-24 (forecast) | -3 | active | S3 ill for 3 days in W8 |

* **Critical path forecast:** Slips by **~4 days** at the `A10` merge point, partially absorbed by `A11` overlap; net impact requires re-checking `A13`–`A21` forward pass.
* **Reserve status:** `5 d` reserve intact unless `A21` slips past `M3` (0 d consumed so far; 5 d remaining).
* **Updated probability:** Recompute `Z = (70 - E_updated) / sigma_path` once `A11` actual finish is locked.
* **Proposal (decision needed by Mon 23 Nov):** Fast-track `A14` with a 2-day lead and hold the 5-day reserve for `A22`; if `A19` also slips, request sponsor approval to defer non-critical `Could` scope or re-baseline.