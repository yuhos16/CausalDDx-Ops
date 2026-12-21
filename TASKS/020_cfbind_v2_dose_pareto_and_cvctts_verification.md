# TASK-020: Bounded `L_CF-bind` v2 Dose-Response Pareto Curve (Both Backbones) & Visually-Bound `CVC-TTS` Verification

- **Task ID**: `TASK-020`
- **Priority**: **P0 — Execute automatically immediately after `TASK-019` completes (`~2026-12-22 03:40 CST`), ZERO idle gap**
- **Depends On**: `TASK-019` (`q9_cfbind_g015_v2`, `mg4_cfbind_g015_v2`, `q9_sonly_ont_v2`, `mg4_sonly_ont_v2` completed)
- **Estimated Wall Time (8×48GB RTX 4090)**: **~12.9 hours total** (`~10.0h` 4 matched 600-step runs + 7-panel eval; `~1.4h` Part C polarity-sliced forensics; `~1.5h` Part D `CVC-TTS` verification) → lands **`~2026-12-22 16:35 CST`**, right ahead of **`FEEDBACK/024` Final Model Lock (`2026-12-22 18:00 CST`)** and overnight `TASK-018` A2 Blind Judge!
- **Metric Contract**: Strictly adheres to `FEEDBACK/020` Unified Canonical Scorecard (identical 19 clinical endpoints + 4 faithfulness endpoints across both backbones; zero metric switching).

---

## 1. Scientific Motivation & Pre-Registered Hypotheses

1. **Pure Bounded `L_CF-bind` v2 Dose-Response Curve (Zero Scalar `λ_flip` Contamination)**:
   - `TASK-017` proved pure differentiable `L_CF-bind` (`q9_cfbind_v1`, `λ_cf = 0.15, λ_flip = 0.0`) delivers **`Visual ΔP = +23.60 pp [+21.27, +25.87]`** vs Outcome (`+28.01 pp` on `Absent Injection`, `AB = +24.30 pp` on Outcome's own reasoning text!), whereas adding scalar `λ_flip = 0.10` (`q9_cfbind_hybrid_v1`) destroyed `AB` (`+0.12 pp`) and collapsed template entropy (`0.046 bits`).
   - `TASK-019` tests the gentle bounded Smooth-L1 anchor (`SmoothL1(beta=0.25)`, per-pair `min(1.0)` clamp, `m = 0.30`, `α_loc = 1.0`, `λ_flip = 0.0`, clean `<25%` recipes `4dc230f6` / `b4e41465`, `[unmapped] = 0.25`) at `λ_cf = 0.015` vs `λ_cf = 0.000` (`sonly_ont_v2`).
   - **Goal of Parts A–C**: Complete an exact **4-point single-parameter dose-response curve** on BOTH backbones — holding SFT, Stage-1 FiLM, `<25%` calibration, `[unmapped] = 0.25`, `λ_flip = 0.0`, seed `2027`, and the 600-step `V4_ORDER` stream **100% identical** — so we identify the indisputable Phase I clinical-causal sweet spot for `FEEDBACK/024` final lock AND give the paper a textbook monotonic **Clinical Accuracy vs Fixed-Input Visual Causality (`Visual ΔP` & `Absent Injection ΔP`)** curve!
2. **Decisive Test of Contribution #3 (`CVC-TTS` Evidence-Weighted Test-Time Aggregation)**:
   - Prior `CVC-TTS` tests (`TASK-005`/`TASK-011`) ran on legacy scalar-RL policies that had `Visual ΔP ≈ 0` (so visual counterfactual scoring at test time carried little decoder signal).
   - **Goal of Part D**: Run a strictly controlled `K=8` test-time aggregation study on fixed, pre-registered **`TASK-019` bounded `L_CF-bind` v2 policies (`q9_cfbind_g015_v2`, `mg4_cfbind_g015_v2`)** side-by-side with **`Outcome-GRPO` (`q9_outcome_acl_v2`, `mg4_outcome_acl_v2`)** across `Derm7pt (395)`, `DDI (656, incl. 207 V–VI)`, and `MedThinkVQA (720)`. Directly tests whether evidence-weighted voting (`S + Δ_vis`) yields real clinical `BAcc / Mal. Sens. / Acc` gains over `Pass@1` and unweighted `MV@8` specifically when the decoder is visually bound!

---

## 2. Strict Shared Training Configuration (Zero SFT / Zero FiLM Retraining)

All 4 training runs in Parts A & B reuse the exact frozen `TASK-019` bounded Smooth-L1 `L_CF-bind` v2 code path and signed inputs:
- **Loss**:
  $$\mathcal{L}_{\text{CF-bind-v2}}(\theta) = \frac{1}{|P|}\sum_{(q_{\text{cited}}, q_{\text{placebo}})\in P} \min\!\left(1.0,\; \text{ReLU}\!\left(0.30 - \big(\ell_\theta(q_{\text{placebo}}) - \ell_\theta(q_{\text{cited}})\big)\right) + 1.0\cdot \text{SmoothL1}_{\beta=0.25}\!\big(\ell_\theta(q_{\text{placebo}}) - \text{sg}(\ell_\theta(q_{\text{intact}}))\big)\right)$$
- **Frozen Invariants**: `seed = 2027`, `600` updates (`V4_ORDER`), `λ_proc = 0.25`, **`λ_flip = 0.0`**, `γ_ESFT = 0.0` (support `S` only), `[unmapped] = 0.25` on `Derm7pt / SkinCon / IU-Xray` (`1.0` on `Derm1M`), clean `<25%` calibration recipes (`Qwen3.5-9B`: `4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f`; `MedGemma-4B`: `b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d`).
- **Pre-Registered Training-Only Stability Rule for `MedGemma-4B` (ZERO Held-Out Test Peeking!)**:
  - Inspect **ONLY** the signed `TASK-019` step-600 training receipts of `mg4_cfbind_g015_v2` and `mg4_sonly_ont_v2` (never touch clinical test scores for branching!):
    - **Branch UP (`mg4` healthy at `0.015`)**: If `mg4_cfbind_g015_v2` finishes 600 steps with `training invalid traces <= 20` (out of `153,600`), `step-600 mean training accuracy >= mg4_sonly_ont_v2 step-600 mean training accuracy - 2.0 pp`, AND `mean squared placebo drift <= 0.25`, then run **`mg4_cfbind_g045_v2` (`λ_cf = 0.045`)** in Part A and **`mg4_cfbind_g005_v2` (`λ_cf = 0.005`)** in Part B (completing `{0.000, 0.005, 0.015, 0.045}`).
    - **Branch DOWN (`mg4` strained at `0.015`)**: Otherwise, do NOT waste GPU on `0.045`; instead run **`mg4_cfbind_g005_v2` (`λ_cf = 0.005`)** in Part A and **`mg4_cfbind_g002_v2` (`λ_cf = 0.002`)** in Part B (completing `{0.000, 0.002, 0.005, 0.015}`).
  - Log the exact deterministic branch decision and training-only receipt hash before launching Part A.

---

## 3. Execution Specification

### Part A (~5.0h) · Core Mid-Dose `L_CF-bind` v2 Pair + Full 7-Panel Clinical Evaluation
| Order | Run Name | Backbone | Recipe (`<25%` cap) | `λ_cf` (v2 Smooth-L1) | `λ_flip` |
| ---: | :--- | :--- | :--- | ---: | ---: |
| 1 | **`q9_cfbind_g045_v2`** | Qwen3.5-9B | `4dc230f6...` | **`0.045`** | `0.00` |
| 2 | **`mg4_cfbind_g045_v2`** *(or `mg4_cfbind_g005_v2` if Branch DOWN)* | MedGemma-4B | `b4e41465...` | **`0.045`** *(or `0.005`)* | `0.00` |

### Part B (~5.0h) · Completing the Exact 4-Point Dose-Response Curve on Both Backbones + Full 7-Panel Evaluation
| Order | Run Name | Backbone | Recipe (`<25%` cap) | `λ_cf` (v2 Smooth-L1) | `λ_flip` |
| ---: | :--- | :--- | :--- | ---: | ---: |
| 3 | **`q9_cfbind_g090_v2`** | Qwen3.5-9B | `4dc230f6...` | **`0.090`** | `0.00` |
| 4 | **`mg4_cfbind_g005_v2`** *(or `mg4_cfbind_g002_v2` if Branch DOWN)* | MedGemma-4B | `b4e41465...` | **`0.005`** *(or `0.002`)* | `0.00` |

- Evaluate all 4 runs on the locked 7 clinical panels (`78,302` first answers each, exact `FEEDBACK/020` Unified Canonical Scorecard) with paired 10,000-draw cluster bootstrap contrasts against `Outcome`, `S-Only` (`TASK-015`), `sonly_ont_v2` (`TASK-019`), and `cfbind_g015_v2` (`TASK-019`).

### Part C (~1.4h) · Polarity-Sliced Visual Crossover & Template/FActScore Forensics
Run the exact `TASK-019` Part B forensic audit on all 4 new `TASK-020` policies:
1. Reciprocal Visual Crossover (`Visual ΔP` fixed-input decoder effect on `common_correct`, `all_eligible`, `concordant`) **with full Polarity Slices (`All`, `Absent Injection`, `Present Erasure`)** against BOTH `Outcome` and `sonly_ont_v2` (and `S-Only`).
2. `FActScore` (`All / Present / Absent`), `CoT Flip Rate` (`All / Absent / Present`), volunteered finding diversity (`Sets / Empty / Orders / Top-1 N / Entropy`), and `SkinCon` training contradicted-present reward drift.
3. Produce a clean **4-Point Dose-Response Summary Table** per backbone (`Qwen3.5-9B`: `λ_cf ∈ {0.000, 0.015, 0.045, 0.090}`; `MedGemma-4B`: `λ_cf ∈ {0.000, 0.005, 0.015, 0.045}` or `{0.000, 0.002, 0.005, 0.015}`) aligned strictly to `FEEDBACK/020` columns.

### Part D (~1.5h) · Controlled `CVC-TTS` (`K=8` Evidence-Weighted Aggregation) Verification
Evaluate on the **fixed, pre-registered checkpoints** (zero held-out selection!):
- **Visually-Bound Arms**: `q9_cfbind_g015_v2`, `mg4_cfbind_g015_v2` (from `TASK-019`)
- **Unbound Controls**: `q9_outcome_acl_v2`, `mg4_outcome_acl_v2` (locked historical controls)
- **Panels (`1,771` cases total)**: `Derm7pt (395)`, `DDI (656, with 207 V–VI subgroup)`, `MedThinkVQA (720)` under the primary structured prompt.
- **Sampling & Aggregation Protocol**:
  - Draw `K = 8` i.i.d. rollouts per case (`temperature = 0.7`, `top_p = 0.9`, fixed seed `2027`, max new tokens matching primary eval) once per model and cache all rollouts deterministically.
  - Score **4 deterministic aggregators on the exact same `K = 8` cached rollouts** (zero extra decoding cost across aggregators!):
    1. **`Greedy Pass@1`** (locked primary first answer),
    2. **`MV@8`** (unweighted majority vote over valid parsed diagnoses; tie-break by mean sequence log-prob),
    3. **`CVC-TTS (Support-Only)`** (weights each rollout by calibrated frozen-SFT finding support `exp(τ_s · mean_S(z))`),
    4. **`CVC-TTS (Support + Visual Contrast)`** (weights each rollout by `exp(τ_s · mean_S(z) + τ_v · Δ_vis(z, y))` where `Δ_vis(z, y)` is the cited-minus-placebo counterfactual gold-diagnosis probability drop using the frozen Stage-1 FiLM editor on that rollout's cited finding; fixed pre-registered weights `τ_s = 1.0, τ_v = 2.0`, zero test-set tuning!).
  - Report strictly on `FEEDBACK/020` unified metrics (`Derm7pt BAcc / Mal. Sens.`, `DDI BAcc / Mal. Sens.`, `DDI V–VI BAcc / Mal. Sens.`, `MedThinkVQA Acc`) with paired 10,000-draw bootstrap CIs for `CVC-TTS minus MV@8` and `CVC-TTS minus Greedy Pass@1` on both `L_CF-bind` and `Outcome-GRPO`.

---

## 4. Required Deliverables & Handoff

1. `REPORTS/TASK-020_report.md` — Leading with the `FEEDBACK/020` Unified Canonical Scorecard, the 4-Point Dose-Response Comparison Table per backbone (including Polarity-Sliced `Visual ΔP` `All / Absent Injection / Present Erasure`), and the Part D `CVC-TTS` (`K=8`) Controlled Verification Table.
2. `REPORTS/TASK-020_details.md` — Training-only branch audit, step receipts, clinical paired contrasts, full crossover `2×2` matrices, and `CVC-TTS` replay hashes.
3. Append verified rows to `METRICS/leaderboard.csv`, update `STATE.json`, keep detached supervisor + 8-GPU keep-alive active, and await **`FEEDBACK/024`** (Final Phase I Model Lock + `TASK-018` A2 Blind Judge Unlock). Do **NOT** start `TASK-018` A2, `TASK-014` inference, or 3-seed runs until `FEEDBACK/024` arrives.
