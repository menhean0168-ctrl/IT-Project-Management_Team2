```markdown
# Critical Path Analysis & PERT Probability

## Key Paths (Start to End)

| Path (Start → End) | Work Length (d) | With FS+5 Reserve (d) | Note |
|---|---|---|---|
| `A01-A02-A03-A04-A08-A09-A10(SS+4)-A11-A13(FS-2)-A19-A21-A22` | **63 d** | **68 d** | **Critical path** (`TF = 0`) |
| `A01-A02-A03-A04-A08-A09-A10(SS+4)-A11-A14(FS-2)-A19-A21-A22` | 61 d | 66 d | Near-critical (`TF = 2 d`) |
| `A01-A02-A03-A04-A08-A09-A10(SS+4)-A11-A13-A18-A21-A22` | 60 d | 65 d | Near-critical (`TF = 3 d`) |
| `A01-A02-A03-A04-A08-A09-A10-A12-A16(FS-2)-A19-A21-A22` | 59 d | 64 d | Near-critical (`TF = 4 d`) |
| `A01-A02-A03-A04-A08-A09-A10-A12-A15(FS-2)-A19-A21-A22` | 58 d | 63 d | `TF = 5 d` |
| `A01-A02-A03-A04-A05-A13(FS-2)-A19-A21-A22` | 51 d | 56 d | `TF = 12 d` |
| `A01-A02-A03-A04-A06-A16(FS-2)-A19-A21-A22` | 46 d | 51 d | `TF = 17 d` |
| `A01-A02-A03-A04-A06(SS+3)-A07-A18-A21-A22` | 42 d | 47 d | `TF = 21 d` |

* **Driving critical path:** `A01 → A02 → A03 → A04 → A08 → A09 → A10 (SS+4) → A11 → A13 (FS-2) → A19 → A21 → (FS+5 reserve) → A22`
* **Note on `A20`:** Linked to `A19` via `FF` (finishes at day 55 alongside `A19`), so `A20` also has `TF = 0` but runs in parallel with `A19`.
* **Project duration:** **60 working days** pre-pilot (`A01`–`A21`), **63 working days** of work including the pilot, and **68 working days** including the 5-day visible reserve before `A22` (pilot runs days **65–68**, inside week 14: 28 Dec – 1 Jan).

## PERT Probability (Day 70 and Day 65)

Along the driving critical sequence (`A01, A02, A03, A04, A08, A09, A11, A13, A19, A21, A22`, plus `+4 d` for `SS+4` and `-2 d` for `FS-2`):

* **Sum of variances:**
  $$\sum \text{var} = 0.11 + 0.44 + 0.25 + 1.00 + 0.25 + 0.44 + 0.69 + 1.00 + 1.78 + 0.69 + 0.25 = 6.90$$
* **Path standard deviation:**
  $$\sigma_{\text{path}} = \sqrt{6.90} \approx 2.63\text{ days}$$
* **Expected duration (unrounded PERT means, excluding 5-day reserve):**
  * All work incl. pilot: $E_{\text{path}} = 63.84\text{ days}$
  * Pre-pilot work (`A01`–`A21`): $E_{\text{pre-pilot}} = 60.67\text{ days}$

### 1. Probability of finishing all work (incl. pilot) by Day 70
$$Z = \frac{70 - 63.84}{2.63} = 2.35 \implies P(\le 70) \approx \mathbf{99.0\%}$$

### 2. Probability of finishing pre-pilot work by Day 65
$$Z = \frac{65 - 60.67}{2.63} = 1.65 \implies P(\le 65) \approx \mathbf{95.0\%}$$