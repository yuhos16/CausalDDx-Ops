# TASK-023: Locked `MedGemma-4B` 2×2 Factorial Component Ablation & 3-Seed Replication (`mg4_cfbind_obs_g015_v3`)

- **Task ID**: `TASK-023`
- **Priority**: **P0 — Execute automatically immediately after `TASK-022` completes (~`2026-12-23 13:35 CST`), ZERO idle gap**
- **Depends On**: `TASK-022` (`COMPLETED`) and `FEEDBACK/027` (Locking `mg4_cfbind_obs_g015_v3` as canonical `MedGemma-4B` `CausalDDx`)
- **Estimated Wall Time (8×48GB RTX 4090)**: **~10.8 hours total** (`~9.6h` 3 matched 600-step `MedGemma-4B` runs + 7-panel eval; `~1.2h` Part B polarity-sliced forensics) → lands **`~2026-12-24 00:30 CST`**, providing symmetric 2×2 factorial ablations and 3-seed stability across **BOTH** MLLM backbones!
- **Metric Contract**: Strictly follows `FEEDBACK/020` Unified Canonical Scorecard (identical 19 clinical endpoints + 4 faithfulness endpoints; exact mirror of `TASK-022` tables).

---

## 1. Scientific Objectives (Exact Dual-Backbone Symmetry With `TASK-022`)

1. **Complete the Exact 2×2 Factorial Disentanglement Table on `MedGemma-4B` (Seed `2027`, Identical 600-Step Stream)**:
   - `(λ_proc = 0.00, λ_cf = 0.000)`: `mg4_outcome_acl_v2` *(completed)*
   - `(λ_proc = 0.25, λ_cf = 0.000)`: `mg4_sonly_ont_v2` *(completed — `Visual ΔP = -1.92 pp`)*
   - **`(λ_proc = 0.00, λ_cf = 0.015, obs_prefix = True)`**: **`mg4_cfbind_obs_noproc_g015_v3`** *(NEW — isolates pure observation-conditioned `L_CF-bind` without process reward `S`!)*
   - `(λ_proc = 0.25, λ_cf = 0.015, obs_prefix = True)`: `mg4_cfbind_obs_g015_v3` *(locked canonical `MedGemma-4B` `CausalDDx`)*
2. **Full 3-Seed Reproducibility Confirmation of Locked `MedGemma-4B` `CausalDDx` (`seeds 2027, 2028, 2029`)**:
   - Replicate the exact locked `mg4_cfbind_obs_g015_v3` training configuration (`λ_proc = 0.25, λ_cf = 0.015, λ_flip = 0.0`, Bounded Smooth-L1 `m = 0.30, beta = 0.25, cap = 1.0`, `[unmapped] = 0.25`, clean `<25%` recipe `b4e41465`, **`obs_prefix = True`** with verified zero `<differential>`/`<answer>` leakage, `600` updates) at **seed `2028`** and **seed `2029`** (distinct per-seed prompt order & rollout RNG streams matching `TASK-022`'s multi-seed protocol, zero SFT or Stage-1 FiLM retraining).
   - Report 3-seed `Mean ± SD` across all 19 clinical endpoints AND all faithfulness endpoints (`FActScore`, `CoT Flip Rate`, `Visual ΔP All / Absent Injection / Present Erasure`).

---

## 2. Execution Specification

### Part A (~9.6h) · Three 600-Step `MedGemma-4B` Runs + Full 7-Panel Clinical Evaluation

| Order | Run Name | Backbone | Seed | `λ_proc` | `[unmapped]` Floor | `λ_cf` (v2 Smooth-L1) | `λ_flip` | Prefix Mode |
| ---: | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 1 | **`mg4_cfbind_obs_noproc_g015_v3`** | MedGemma-4B | `2027` | **`0.00`** | `0.25` (n/a) | **`0.015`** | `0.00` | `Obs` (`Question + <obs> + <answer>`) |
| 2 | **`mg4_cfbind_obs_g015_s2028`** | MedGemma-4B | **`2028`** | `0.25` | `0.25` | **`0.015`** | `0.00` | `Obs` (`Question + <obs> + <answer>`) |
| 3 | **`mg4_cfbind_obs_g015_s2029`** | MedGemma-4B | **`2029`** | `0.25` | `0.25` | **`0.015`** | `0.00` | `Obs` (`Question + <obs> + <answer>`) |

- Verify via focused CPU unit tests before GPU launch that (a) `mg4_cfbind_obs_noproc_g015_v3` sets step-support bonus identically to zero while retaining exact `obs_prefix = True` zero-`<differential>` binding receipts, and (b) seeds `2028` and `2029` match `TASK-022`'s independent prompt-order / rollout RNG protocol cleanly.
- Evaluate all 3 runs on the locked 7 clinical panels (`78,302` first answers each) with paired 10,000-draw cluster bootstrap contrasts vs `mg4_outcome_acl_v2`, `mg4_sonly_ont_v2`, and `mg4_cfbind_obs_g015_v3` (for the seed-2027 factorial arm).

### Part B (~1.2h) · Full Polarity-Sliced Visual Crossover, CoT Flip & 3-Seed Aggregation
Run the exact `TASK-021` / `TASK-022` Part B forensic suite on all 3 new runs:
1. Reciprocal Visual Crossover (`Visual ΔP` fixed-input decoder effect on `common_correct`, `all_eligible`, `concordant`) **with full Polarity Slices (`All`, `Absent Injection`, `Present Erasure`)** against `mg4_outcome_acl_v2` and `mg4_sonly_ont_v2`.
2. `FActScore` (`All / Present / Absent`), `CoT Flip Rate` (`All / Absent / Present`), template diversity (`Sets / Empty / Orders / Top-1 N / Entropy`), and `SkinCon` contradicted-present training drift.
3. Produce exact camera-ready mirror tables in `REPORTS/TASK-023_report.md`:
   - **Table 1 · 2×2 Factorial Disentanglement (`MedGemma-4B`, Seed `2027`)**: `Outcome (0,0)` | `S-Only Ont (0.25, 0)` | `Obs CF-Bind Only (0, 0.015)` | `CausalDDx (0.25, 0.015)`.
   - **Table 2 · 3-Seed Stability (`MedGemma-4B` Locked `CausalDDx`, `Obs 0.015`)**: per-seed rows (`2027`, `2028`, `2029`) + `Mean ± SD` (with `ddof=1`, matching `TASK-022`).

---

## 3. Deliverables & Handoff

1. `REPORTS/TASK-023_report.md` — Leading with the `FEEDBACK/020` Unified Canonical Scorecard, Table 1 (2×2 Factorial), and Table 2 (3-Seed Mean ± SD).
2. `REPORTS/TASK-023_details.md` — Unit tests, zero-`<differential>` prefix receipt replays, step receipts, paired clinical contrasts, and full crossover matrices.
3. Append verified rows to `METRICS/leaderboard.csv`, update `STATE.json`, keep detached supervisor + 8-GPU keep-alive permanently online, and await Controller `FEEDBACK/028+` for Phase II `TASK-014` cross-specialty evaluation on the locked dual-backbone adapters and final `outputs/paper/` v3 build.
