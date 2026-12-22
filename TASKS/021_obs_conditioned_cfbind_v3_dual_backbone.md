# TASK-021: Observation-Conditioned `L_CF-bind` v3 (`<obs>` Prefix, Zero `<differential>` Leakage) for Dual-Backbone Visual & CoT Causality

- **Task ID**: `TASK-021`
- **Priority**: **P0 — Execute automatically immediately after `TASK-020` (Parts A–D) completes (~`2026-12-22 18:45 CST`), unless superseded by `FEEDBACK/026` Final Adapter Lock**
- **Depends On**: `TASK-020` (`COMPLETED`)
- **Estimated Wall Time (8×48GB RTX 4090)**: **~9.6 hours total** (`~8.4h` for 3 matched 600-step runs + 7-panel eval; `~1.2h` Part B polarity-sliced forensics) → combined with `TASK-020` remaining (`~6.6h`), restores **`~16.2 hours`** of nonstop GPU runway through `2026-12-23 ~04:30 CST` (11.5h ahead of `2026-12-23 16:00 CST` Phase I Core Lock!).
- **Metric Contract**: Strictly follows `FEEDBACK/020` Unified Canonical Scorecard (identical 19 clinical endpoints + 4 faithfulness endpoints across both backbones).

---

## 1. Exact Root Cause & Architectural Fix (Zero SFT / Zero FiLM Retraining)

### Diagnosis From `TASK-017` & `TASK-019`
In `causalddx/rl/interventions.py` (`Evidence.answer()`), `L_CF-bind` currently evaluates gold diagnosis log-probability on `Question + <answer>{gold}` **without any `<obs>...</obs>` tokens** (originally to exclude `<differential>`).
- On `MedGemma-4B` (`4B` parameters), omitting `<obs>...</obs>` during `L_CF-bind` caused BOTH `mg4_cfbind_v1` (`λ_cf=0.15`) and `mg4_cfbind_g015_v2` (`λ_cf=0.015`) to collapse to **`CoT Flip Rate = 0.00%`** and own-decoder **`AA = -0.00 / AB = -0.00`** (whereas `mg4_sonly_ont_v2` at `λ_cf=0` preserved `CoT Flip Rate = 35.70%`): the 4B decoder learned a saturated `Question → <answer>` shortcut that ignores `<obs>` and resists visual edits once `<obs>` is present.

### Exact Fix: Observation-Conditioned `L_CF-bind` v3 (`obs_prefix = True`)
For every rollout $z$ containing at least one valid closed `<obs>...</obs>` block:
1. Extract the exact token prefix `obs_tokens = ids[:last_obs_end]` ending at the closing `</obs>` tag of the rollout's observations (**STRICT INVARIANT**: assert `<differential>` and `<answer>` NEVER appear inside `obs_tokens` — zero answer leakage!).
2. Form the observation-conditioned binding sequence:
   $$\text{seq}_{\text{obs}}(z, y^*) = \text{Question} \;\Vert\; \text{obs\_tokens}(z) \;\Vert\; \text{"\textbackslash n<answer>"} \;\Vert\; y^*$$
   with `label = -100` on all prefix tokens so loss/log-prob sums **strictly over the `{gold}` answer tokens $y^*$** (identical label masking to `Evidence.answer()`, identical frozen Stage-1 FiLM edits $q_{\text{cited}}$ vs $q_{\text{placebo}}$, identical detached intact anchor $\ell_\theta^{\text{obs}}(q_{\text{intact}})$).
3. Reuse the exact bounded Smooth-L1 loss from `TASK-019`/`TASK-020`:
   $$\mathcal{L}_{\text{CF-bind-obs}}(\theta) = \frac{1}{|P|}\sum_{(q_{\text{cited}}, q_{\text{placebo}})\in P} \min\!\left(1.0,\; \text{ReLU}\!\left(0.30 - \big(\ell_\theta^{\text{obs}}(q_{\text{placebo}}) - \ell_\theta^{\text{obs}}(q_{\text{cited}})\big)\right) + 1.0\cdot \text{SmoothL1}_{\beta=0.25}\!\big(\ell_\theta^{\text{obs}}(q_{\text{placebo}}) - \text{sg}(\ell_\theta^{\text{obs}}(q_{\text{intact}}))\big)\right)$$
4. **Mandatory Pre-Launch CPU Unit Tests**: Verify (a) zero `<differential>` / `<answer>` token presence inside `obs_tokens`, (b) exact intact-anchor detachment & signed gradient direction through `obs_tokens + <answer>{gold}`, (c) bitwise CPU replay of all 5 receipt metrics, and (d) full ACL regression suite pass before GPU launch.

---

## 2. Strict Shared Training Configuration

- **Frozen Invariants**: `seed = 2027`, `600` updates (`V4_ORDER`), `λ_proc = 0.25`, **`λ_flip = 0.0`**, `γ_ESFT = 0.0`, `[unmapped] = 0.25` on `Derm7pt / SkinCon / IU-Xray` (`1.0` on `Derm1M`), clean `<25%` calibration recipes (`Qwen3.5-9B`: `4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f`; `MedGemma-4B`: `b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d`).
- **Pre-Registered Training-Only Stability Rule for Run 2 (`MedGemma-4B`, ZERO Held-Out Test Peeking!)**:
  - After Run 1 (`mg4_cfbind_obs_g015_v3`) finishes 600 steps, inspect **ONLY** its signed step-600 training receipts vs `mg4_sonly_ont_v2`:
    - If `training invalid traces <= 20` AND `step-600 mean train acc >= mg4_sonly_ont_v2 step-600 mean train acc - 2.5 pp` AND `mean squared placebo drift <= 0.50`: run **`mg4_cfbind_obs_g045_v3` (`λ_cf = 0.045`)** in Run 2!
    - Otherwise: run **`mg4_cfbind_obs_g005_v3` (`λ_cf = 0.005`)** in Run 2!

---

## 3. Execution Specification (Ordered to Unlock `MedGemma-4B` First Tonight!)

### Part A (~8.4h) · Three Matched 600-Step Observation-Conditioned Runs + Full 7-Panel Clinical Evaluation

| Order | Run Name | Backbone | Recipe (`<25%` cap) | Prefix Mode | `λ_cf` (v2 Smooth-L1) | `λ_flip` |
| ---: | :--- | :--- | :--- | :--- | ---: | ---: |
| 1 | **`mg4_cfbind_obs_g015_v3`** | MedGemma-4B | `b4e41465...` | `Question + <obs> + <answer>` | **`0.015`** | `0.00` |
| 2 | **`mg4_cfbind_obs_g045_v3`** *(or `g005_v3` per training-only rule)* | MedGemma-4B | `b4e41465...` | `Question + <obs> + <answer>` | **`0.045`** *(or `0.005`)* | `0.00` |
| 3 | **`q9_cfbind_obs_g045_v3`** | Qwen3.5-9B | `4dc230f6...` | `Question + <obs> + <answer>` | **`0.045`** | `0.00` |

Evaluate all 3 runs on the locked 7 clinical panels (`78,302` first answers each, exact `FEEDBACK/020` Unified Canonical Scorecard) with paired 10,000-draw cluster bootstrap contrasts vs `Outcome`, `sonly_ont_v2`, and the matched non-obs `cfbind` run (`mg4_cfbind_g015_v2` / `q9_cfbind_g045_v2`).

### Part B (~1.2h) · Full Polarity-Sliced Visual Crossover & CoT Flip Verification
Run the exact `TASK-019` / `TASK-020` Part C forensic audit on all 3 new `v3` endpoints:
1. Reciprocal Visual Crossover (`Visual ΔP` fixed-input decoder effect on `common_correct`, `all_eligible`, `concordant`) **with full Polarity Slices (`All`, `Absent Injection`, `Present Erasure`)** against `Outcome`, `S-Only`, and `sonly_ont_v2`.
2. `FActScore` (`All / Present / Absent`), **`CoT Flip Rate` (`All / Absent / Present`)**, template diversity (`Sets / Empty / Orders / Top-1 N / Entropy`), and `SkinCon` contradicted-present training drift.
3. Explicitly verify the key mechanistic test: does `obs_prefix = True` restore **`CoT Flip Rate > 25%`** AND push **`Visual ΔP > 0` (`Absent Injection > 0`)** on `MedGemma-4B` while keeping or boosting `Qwen3.5-9B`'s `63.00% Derm7pt BAcc` clinical-causal peak?

---

## 4. Deliverables & Handoff

1. `REPORTS/TASK-021_report.md` — Leading with the `FEEDBACK/020` Unified Canonical Scorecard directly comparing `obs_prefix = False` (`TASK-019`/`020`) vs `obs_prefix = True` (`TASK-021`) across both backbones, including Polarity-Sliced `Visual ΔP` (`All / Absent Injection / Present Erasure`) and `CoT Flip Rate`.
2. `REPORTS/TASK-021_details.md` — Unit tests, zero-`<differential>` leakage assertions, training-only branch receipt, clinical paired contrasts, and full `2×2` crossover matrices.
3. Append verified rows to `METRICS/leaderboard.csv`, update `STATE.json`, keep detached supervisor + 8-GPU keep-alive permanently active, and await **`FEEDBACK/026`** (Final Phase I Model Lock + `TASK-018` A2 Unlock + Phase II Launch). Do **NOT** launch `TASK-018` A2, `TASK-014` inference, or 3-seed runs until explicitly authorized.
