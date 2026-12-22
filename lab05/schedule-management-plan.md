# Schedule Management Plan

1. **Scheduling method:** Hybrid—CPM/PERT network for milestones and critical path, paired with 2-week Scrum sprints.
2. **Tool & files:** ProjectLibre (`schedule.pod`, fallback `gantt.md`), Git (`lab-05`), CSV/XLSX (`activity-list.csv`, `milestones.csv`, `estimates.csv`, `cpm-table.csv`, `baseline.csv`).
3. **Units & calendar:** Working days Mon–Fri (8 h/day), starting Mon 28 Sep 2026 (70 working days; pilot in Week 14).
4. **Estimating approach:** Team three-point PERT (`O`, `M`, `P`) with formula-driven `E`, `sigma`, `var`, `duration_days`, and `effort_h`.
5. **Reserve policy:** Explicit `FS+5` reserve (5 working days) before `A22`, owned by the PM (never hidden inside task estimates).
6. **Control thresholds:** Any critical-path variance `> 2` working days triggers escalation to the sponsor within one week.
7. **Reporting cadence:** Weekly status update every Friday + sprint review/burnup at sprint boundaries.
8. **Baseline change rule:** `baseline.csv` is never edited in place; changes require a formal change request and sponsor approval under integrated change control.