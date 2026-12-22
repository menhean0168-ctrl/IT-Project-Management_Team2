# Realtime Quiz · Baseline v1.0 (Gantt Fallback)

Calendar: Mon–Fri working days starting **2026-09-28** (weekends excluded). Includes the 4 milestones (`M1`–`M4`) and the 5-day reserve before `A22` so the pilot lands in week 14.

```mermaid
gantt
  title Realtime Quiz · baseline v1.0
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  excludes weekends

  section 1 Plan
  A01 Charter                 :crit, a01, 2026-09-28, 4d
  A02 WBS and baseline        :crit, a02, after a01, 5d
  M1 Plan approved            :milestone, m1, after a02, 0d

  section 2 Build
  A03 Repo, CI & Docker       :crit, a03, after a02, 3d
  A04 DB schema & Flyway      :crit, a04, after a03, 6d
  A08 State machine           :crit, a08, after a04, 3d
  A09 SessionRegistry         :crit, a09, after a08, 5d
  A10 Open/close & timer      :crit, a10, after a09, 7d
  A05 Auth & JWT              :a05, after a04, 9d
  A06 Quiz REST API           :a06, after a04, 8d
  A07 Quiz editor (SS+3)      :a07, 2026-10-26, 10d
  A11 WS client (SS+4)        :crit, a11, 2026-11-09, 9d
  A12 Scoring & leaderboard   :a12, after a10, 6d
  A13 Host console            :crit, a13, after a11, 10d
  A14 Student play page       :a14, after a11, 8d
  A15 Results & CSV export    :a15, after a12, 5d
  A16 Integration tests       :a16, after a12, 6d
  A17 Security hardening      :a17, after a05, 4d
  M2 MVP session ready        :milestone, m2, after a13, 0d

  section 3 Verify and pilot
  A18 E2E phone tests         :a18, after a13, 3d
  A19 Load test (100 users)   :crit, a19, 2026-12-01, 8d
  A20 User guide (FF w/ A19)  :crit, a20, 2026-11-26, 4d
  A21 Deploy on VPS           :crit, a21, after a19, 5d
  M3 Ready for pilot          :milestone, m3, after a21, 0d
  Reserve 5 d (PM)            :res, after a21, 5d
  A22 Pilot (50 students)     :crit, a22, after res, 3d
  M4 Pilot done               :milestone, m4, after a22, 0d