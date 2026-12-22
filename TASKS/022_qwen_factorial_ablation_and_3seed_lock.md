# TASK-022: Locked `Qwen3.5-9B` 2×2 Factorial Component Ablation & 3-Seed Replication (`q9_cfbind_g045_v2`)

- **Task ID**: `TASK-022`
- **Priority**: **P0 — Execute automatically immediately after `TASK-021` completes (~`2026-12-23 03:30 CST`), ZERO idle gap**
- **Depends On**: `TASK-021` (`COMPLETED`) and `FEEDBACK/026` (Locking `q9_cfbind_g045_v2` as canonical `Qwen3.5-9B` `CausalDDx`)
- **Estimated Wall Time (8×48GB RTX 4090)**: **~9.0 hours total** (`~7.8h` 3 matched 600-step runs + 7-panel eval; `~1.2h` Part B polarity-sliced forensics) → lands **`~2026-12-23 12:30 CST`**, delivering both the complete 2×2 factorial ablation AND 3-seed mean ± SD on `Qwen3.5-9B` **3.5 hours BEFORE the `2026-12-23 16:00 CST` Phase I Core Lock**!
- **Metric Contract**: Strictly follows `FEEDBACK/020` Unified Canonical Scorecard (identical 19 clinical endpoints + 4 faithfulness endpoints; zero metric switching).

---

## 1. Scientific Objectives

1. **Complete the Exact 2×2 Factorial Disentanglement Table on `Qwen3.5-9B` (Seed `2027`, Identical 600-Step Stream)**:
   - `(λ_proc = 0.00, λ_cf = 0.000)`: `q9_outcome_acl_v2` *(completed)*
   - `(λ_proc = 0.25, λ_cf = 0.000)`: `q9_sonly_ont_v2` *(completed — strong clinical, `Visual ΔP = -1.28 pp`)*
   - **`(λ_proc = 0.00, λ_cf = 0.045)`**: **`q9_cfbind_noproc_g045_v2`** *(NEW — isolates pure differentiable `L_CF-bind` without process reward `S`!)*
   - `(λ_proc = 0.25, λ_cf = 0.045)`: `q9_cfbind_g045_v2` *(locked canonical `CausalDDx` — `Derm7pt BAcc 63.00%`, `Visual ΔP = +14.28 pp`, `Absent Injection = +16.06 pp`, `CoT Flip = 35.95%`)*
2. **Full 3-Seed Reproducibility Confirmation of Locked `Qwen3.5-9B` `CausalDDx` (`seeds 2027, 2028, 2029`)**:
   - Replicate the exact locked `q9_cfbind_g045_v2` training configuration (`λ_proc = 0.25, λ_cf = 0.045, λ_flip = 0.0`, Bounded Smooth-L1 `m = 0.30, beta = 0.25, cap = 1.0`, `[unmapped] = 0.25`, clean `<25%` recipe `4dc230f6`, `obs_prefix = False`, `600` updates) at **seed `2028`** and **seed `2029`** (using distinct per-seed prompt order / rollout RNG streams matching the repository's multi-seed protocol, zero SFT or Stage-1 FiLM retraining).
   - Report 3-seed mean ± SD across all 19 clinical endpoints AND all faithfulness endpoints (`FActScore`, `CoT Flip Rate`, `Visual ΔP All / Absent Injection / Present Erasure`).

---

## 2. Execution Specification

### Part A (~7.8h) · Three 600-Step `Qwen3.5-9B` Runs + Full 7-Panel Clinical Evaluation

| Order | Run Name | Backbone | Seed | `λ_proc` | `[unmapped]` Floor | `λ_cf` (v2 Smooth-L1) | `λ_flip` | Prefix Mode |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 1 | **`q9_cfbind_noproc_g045_v2`** | Qwen3.5-9B | `2027` | **`0.00`** | `0.25` (n/a) | **`0.045`** | `0.00` | `Direct` (matches locked `g045_v2`) |
| 2 | **`q9_cfbind_g045_s2028`** | Qwen3.5-9B | **`2028`** | `0.25` | `0.25` | **`0.045`** | `0.00` | `Direct` (matches locked `g045_v2`) |
| 3 | **`q9_cfbind_g045_s2029`** | Qwen3.5-9B | **`2029`** | `0.25` | `0.25` | **`0.045`** | `0.00` | `Direct` (matches locked `g045_v2`) |

- Note on `q9_cfbind_noproc_g045_v2`: Uses the exact `2027` `V4_ORDER` prompt stream and exact same `L_CF-bind` cited/placebo pair selection as `q9_cfbind_g045_v2`, with `λ_proc = 0.0` (only outcome reward + `L_CF-bind`, zero step-support bonus!). Verify via focused CPU unit test before GPU launch that step-support gradients/rewards are identically zero while `L_CF-bind` receipts replay bitwise.
- Evaluate all 3 runs on the locked 7 clinical panels (`78,302` first answers each) with paired 10,000-draw cluster bootstrap contrasts vs `q9_outcome_acl_v2`, `q9_sonly_ont_v2`, and `q9_cfbind_g045_v2` (for the seed-2027 factorial arm).

### Part B (~1.2h) · Full Polarity-Sliced Visual Crossover, CoT Flip & 3-Seed Aggregation
Run the exact `TASK-020` Part C forensic suite on all 3 new runs:
1. Reciprocal Visual Crossover (`Visual ΔP` fixed-input decoder effect on `common_correct`, `all_eligible`, `concordant`) **with full Polarity Slices (`All`, `Absent Injection`, `Present Erasure`)** against `q9_outcome_acl_v2` and `q9_sonly_ont_v2`.
2. `FActScore` (`All / Present / Absent`), `CoT Flip Rate` (`All / Absent / Present`), template diversity (`Sets / Empty / Orders / Top-1 N / Entropy`), and `SkinCon` contradicted-present training drift.
3. Produce two camera-ready summary tables in `REPORTS/TASK-022_report.md`:
   - **Table 1 · 2×2 Factorial Disentanglement (`Qwen3.5-9B`, Seed `2027`)**: `Outcome (0,0)` | `S-Only Ont (0.25, 0)` | `CF-Bind Only (0, 0.045)` | `CausalDDx (0.25, 0.045)` across all `FEEDBACK/020` clinical + faithfulness columns.
   - **Table 2 · 3-Seed Stability (`Qwen3.5-9B` Locked `CausalDDx`, `λ_cf = 0.045`)**: per-seed rows (`2027`, `2028`, `2029`) + `Mean ± SD` across all `FEEDBACK/020` clinical + faithfulness columns.

---

## 3. Deliverables & Handoff

1. `REPORTS/TASK-022_report.md` — Leading with the `FEEDBACK/020` Unified Canonical Scorecard, Table 1 (2×2 Factorial), and Table 2 (3-Seed Mean ± SD).
2. `REPORTS/TASK-022_details.md` — Unit tests, step receipts, clinical paired contrasts, and full crossover matrices.
3. Append verified rows to `METRICS/leaderboard.csv`, update `STATE.json`, keep detached supervisor + 8-GPU keep-alive permanently online, and await Controller Phase II authorization (`FEEDBACK/027+` for `MedGemma-4B` final lock, `MedGemma-4B` 3-seed/ablation, `TASK-014` cross-specialty validation, and `outputs/paper/` v3).
