# Precedence Network Diagram (Realtime Quiz — Lab 05)

Red nodes (`crit`) mark the critical path (`TF = 0`). Non-FS relationships and lags/leads are labeled directly on the arrows.

```mermaid
flowchart LR
  S((Start)) --> A01["A01 Charter<br/>4 d"]
  A01 --> A02["A02 WBS & baseline<br/>5 d"]
  A02 --> A03["A03 Repo, CI & Docker<br/>3 d"]
  A03 --> A04["A04 DB schema<br/>6 d"]

  A04 --> A05["A05 Auth & JWT<br/>9 d"]
  A04 --> A06["A06 Quiz REST API<br/>8 d"]
  A04 --> A08["A08 State machine<br/>3 d"]

  A06 -- "SS+3" --> A07["A07 Quiz editor<br/>10 d"]
  A08 --> A09["A09 SessionRegistry<br/>5 d"]
  A09 --> A10["A10 Open/close & timer<br/>7 d"]
  A10 -- "SS+4" --> A11["A11 WS client lib<br/>9 d"]
  A10 --> A12["A12 Scoring & leaderboard<br/>6 d"]

  A05 --> A13["A13 Host console<br/>10 d"]
  A11 --> A13
  A05 --> A14["A14 Student play page<br/>8 d"]
  A11 --> A14
  A12 --> A15["A15 Results & CSV<br/>5 d"]
  A06 --> A16["A16 Integration tests<br/>6 d"]
  A12 --> A16
  A05 --> A17["A17 Security hardening<br/>4 d"]
  A06 --> A17

  A07 --> A18["A18 E2E phone tests<br/>3 d"]
  A13 --> A18
  A14 --> A18

  A13 -- "FS-2" --> A19["A19 Load test (100)<br/>8 d"]
  A14 -- "FS-2" --> A19
  A15 -- "FS-2" --> A19
  A16 -- "FS-2" --> A19
  A17 -- "FS-2" --> A19

  A19 -- "FF" --> A20["A20 User guide<br/>4 d"]

  A18 --> A21["A21 Deploy on VPS<br/>5 d"]
  A19 --> A21
  A20 --> A21

  A21 -- "FS+5 reserve" --> A22["A22 Pilot (50 students)<br/>3 d"]
  A22 --> Z((End))

  classDef crit fill:#ffcccc,stroke:#cc0000,stroke-width:2px,color:#000;
  class A01,A02,A03,A04,A08,A09,A10,A11,A13,A19,A20,A21,A22 crit;