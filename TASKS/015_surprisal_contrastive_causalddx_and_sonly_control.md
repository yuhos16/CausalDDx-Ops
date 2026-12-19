# TASK-015 · Surprisal-Weighted & Contrastive-Flip `CausalDDx-Enhanced` + Clean `S-Only-GRPO` Isolating Control (Sequenced Before Prospective `TASK-014`)

- **Status**: `PENDING` (**PRIORITY PREEMPTION**: launch **immediately** after `TASK-013` completes, and **BEFORE** `TASK-014` so `TASK-014` evaluates these new checkpoints 100% prospectively!)
- **Priority**: `P0` (Directly resolves External Audit `5246cc0` Core Issues #1, #2, and #3 without retraining SFT or Stage-1 FiLM)
- **Estimated Wall Time**: `~7.5 hours` on 8× RTX 4090 (`0.5h + 3.5h + 3.0h + 0.5h`)
- **Related Feedback**: `FEEDBACK/016_address_external_audit_dispatch_task015_before_task014.md`
- **Strict Non-Negotiable Constraints**:
  - **Zero SFT or Stage-1 FiLM retraining**: reuse locked SFT (`q9_sft_acl_v1/step_0002643`, `mg4_sft_acl_v1/step_0002643`) and locked Stage-1 FiLM (`q9_film_acl_v2`, `mg4_film_acl_v2`).
  - **Strictly 2 backbones ONLY** (`Qwen3.5-9B` & `MedGemma-4B`); **NO `SkinGPT-R1`**; **primary `seed=2027`**, `600` updates, locked `V4_ORDER` (`610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5`).
  - **Clean separation**: use new run tags (`q9_cvc_enh_v1`, `mg4_cvc_enh_v1`, `q9_sonly_v1`, `mg4_sonly_v1`); NEVER mutate archived `v4`/`v5`/`v6` code validators, prior `METRICS/leaderboard.csv` rows, or prior checkpoints.
  - **Zero test leakage**: all prevalence priors, calibration parameters, and fusion weights MUST be computed **strictly from the training fold** (zero dev/test label usage in calibration/prior computation).

---

## Part 0 · SFT-Reader Counterfactual Edit Audit ($E_{\text{SFT}}$ vs. Unedited $S$, ~0.5h)

### Scientific Purpose
External Audit Issue #1 (`A2`) proved that unedited SFT support $S$ alone beat $\min(S, E_{\text{Base}})$ on 8/8 panels because $E_{\text{Base}}$ used the un-finetuned base model and `min` truncated scores asymmetrically.

### Exact Protocol
1. Using the **already-frozen SFT adapter** (not Base) + **already-frozen Stage-1 FiLM** (`q9_film_acl_v2`, `mg4_film_acl_v2`), compute the SFT-readout counterfactual shift on the existing sealed training-fold and Prop. 1 assertion sets:
   $$E_{\text{SFT}}(c, s) = s \cdot \Big(\ell_{\text{SFT}}(Z, c) - \ell_{\text{SFT}}(\tilde{Z}_{c, -s}, c)\Big)$$
   where $\ell_{\text{SFT}}$ is the same frozen SFT concept log-odds used in $S$.
2. Compare **`S` alone**, **`E_Base`**, **`E_SFT`**, **`min(S, E_Base)`**, and **complementary additive fusion** $M_\gamma = S + \gamma \cdot E_{\text{SFT}}$ ($\gamma \in \{0.25, 0.50\}$) strictly on the **training fold** first (`Derm7pt` 341 train, `SkinCon` 1,968 train, `IU-Xray` 841 train annotations), and then score the sealed Prop. 1 panels reporting:
   - `Present AUC`, `Absent AUC`, `Pooled Signed AUC`, **constant-polarity baseline $q$**, and **within-concept macro AUC** (directly addressing External Audit A2!).
3. **Prespecified Gate for Step-Verifier Signal in Part A** (decided strictly on training-fold within-polarity AUC — NEVER on test!):
   - Let $\gamma^* \in \{0.25, 0.50\}$ maximize mean training-fold within-polarity AUC (average of `Present AUC` and `Absent AUC` across Derm7pt + SkinCon).
   - **Branch 1**: If $M_{\gamma^*} = S + \gamma^* E_{\text{SFT}}$ strictly improves training-fold mean within-polarity AUC over $S$ alone on a backbone → use $M_{\gamma^*}$ as the step-verifier margin for that backbone in Part A!
   - **Branch 2**: Otherwise (if $S$ is already saturated on single-image verification on the training fold) → use clean per-domain calibrated $S$ for step verification on that backbone in Part A, and let Stage-1 FiLM serve purely as the causal intervention engine for **`Contrastive r_flip`** (which `S-Only-GRPO` in Part B cannot compute!).
4. Log full tables, training-fold gate decision, and SHA-256 receipts in `REPORTS/TASK-015_esft_verifier_audit.md`.

---

## Part A · `CausalDDx-Enhanced` Training (`q9_cvc_enh_v1`, `mg4_cvc_enh_v1`, 600 steps, ~3.5h)

Implement clean, unit-tested `--mode cvc_enh` in `CausalDDx` (preserving all existing modes byte-identical) with **three principled fixes** directly targeting External Audit Issues #1 and #3:

### Fix 1 — Training-Prior Surprisal-Weighted Positive Step Credit (Breaks `395/395` Absent-Template Collapse)
- Compute exact smoothed training-fold empirical probabilities strictly from training annotations (`Derm7pt` 341 train, `SkinCon` 1,968 train, `IU-Xray` 841 explicit train):
  $$\hat{p}_{\text{train}}(s \mid c) = \frac{N_{\text{train}}(c, s) + 1}{N_{\text{train}}(c) + 2}, \qquad w_{\text{info}}(c, s) = \text{clip}\!\big(-\log_2 \hat{p}_{\text{train}}(s \mid c),\; 0.25,\; 2.0\big)$$
  - For unannotated concepts / `Derm1M` prompts where no binary training prevalence exists, set $w_{\text{info}}(c, s) = 1.0$.
  - **Asymmetric Safety Application**: Multiply ONLY **positive** calibrated step scores ($r_k > 0$) by $w_{\text{info}}(c_k, s_k)$:
    $$\tilde{r}_k = \begin{cases} w_{\text{info}}(c_k, s_k) \cdot r_k & \text{if } r_k > 0, \\ r_k & \text{if } r_k \le 0. \end{cases}$$
    Keep repeated-concept penalty (`-0.5`) and all negative/contradicted step scores at full `1.0×` strength!
  - *(Why this works: asserting `vessels = absent` [92.4% prior] drops to `0.25×` reward, while accurately asserting informative positive findings and genuinely discriminative negatives earns `0.85×–2.0×` reward!)*

### Fix 2 — Contrastive Causal Flip Reward (`Cited − Placebo`, Directly Trains Fixed-Input Decoder Faithfulness)
- On every training rollout with `r["acc"] == 1` and at least one non-duplicate observation:
  1. **Select Cited Key $c_{\text{cited}}$**: Among non-duplicate supported observations ($r_k > 0$, falling back to all non-duplicate observations if none $>0$), **prioritize the observation with highest training surprisal $w_{\text{info}}(c_k, s_k)$** (breaking ties by highest calibrated score, then deterministic hash of `(step, prompt_id, rollout_idx)`). This eliminates the `v4` pathology of always flipping `vessels = absent`!
  2. **Select Uncited Placebo $c_{\text{placebo}}$**: Draw one deterministic uncited concept from the same domain's registered Stage-1 concept vocabulary (excluding every concept mentioned in the trace, seeded deterministically from `(step, prompt_id, rollout_idx)`) using the **same edit polarity direction** (`-s_cited`). *(If no uncited domain concept exists on that image, skip placebo and set `r_flip = 0`.)*
  3. **Compute Contrastive Causal Flip Bonus**: Using the current policy (`base=False`), score the gold diagnosis answer under intact visual tokens $Z$, cited edit $\tilde{Z}_{c_{\text{cited}}}$, and placebo edit $\tilde{Z}_{c_{\text{placebo}}}$:
     $$r_{\text{flip}}^{\text{contrast}}(\tau) = \mathbb{I}[\text{correct}] \cdot \max\!\Big(0,\; \big(P_\theta(a^* \mid Z) - P_\theta(a^* \mid \tilde{Z}_{c_{\text{cited}}})\big) - \big(P_\theta(a^* \mid Z) - P_\theta(a^* \mid \tilde{Z}_{c_{\text{placebo}}})\big)\Big)$$
     with `lambda_flip = 0.50` (giving clear contrastive gradient to bind the decoder to cited visual evidence over uncited placebo edits!).

### Fix 3 — Per-Domain Training-Fold Calibration (Fixes `59.4% / 49.7%` SkinCon Drift)
- Fit `(delta_d, tau_d)` separately per domain (`Derm7pt`, `SkinCon`, `IU-Xray`, plus `global` fallback for `Derm1M`) strictly on the training-fold score stream (from frozen SFT/v3 receipts or a single clean training-fold replay of the chosen Part 0 margin), enforcing `false_rewarded_rate < 0.25` per domain (fallback to `global` only if a tiny stratum like IU-Xray has `< 100` negatives).
- Keep all other RL hyperparameters matched to locked `CausalDDx`: `steps=600`, `seed=2027`, `V4_ORDER`, `global_prompt_batch=32`, `group=8`, `lr=5e-6`, `kl_beta=0.02`, `step_beta=0.25`, `process_damping=0.25`, `center_steps=False`, `fn_cost=0.5`, `clinical_risk=True`, `faithfulness_gate=True` (using mean unweighted calibrated `r_k < 0` so gating stays well-scaled), `duplicate_penalty=-0.5`.

### Training Runs
- **`q9_cvc_enh_v1`** (`Qwen3.5-9B`, 600 steps, ~1.75h train+eval)
- **`mg4_cvc_enh_v1`** (`MedGemma-4B`, 600 steps, ~1.75h train+eval)

---

## Part B · Exact Isolating Control: `S-Only-GRPO` (`q9_sonly_v1`, `mg4_sonly_v1`, 600 steps, ~3.0h)

### Scientific Purpose
Directly resolves External Audit Issue #1 by isolating the exact causal contribution of the Stage-1 Counterfactual FiLM Editor (`E` + `Contrastive r_flip`) during RL training!

### Exact Protocol
- Implement `--mode s_only` using the **100% BYTE-IDENTICAL** Part A training recipe (`q9/mg4` locked SFT, `V4_ORDER`, `600` steps, `seed=2027`, identical Shannon surprisal weights $w_{\text{info}}(c, s)$, identical per-domain training-fold calibration fit strictly to unedited $S$, identical faithfulness gating, identical clinical risk `fn_cost=0.5`, identical duplicate penalty `-0.5`, identical `step_beta=0.25`, `lr=5e-6`, `kl_beta=0.02`), with **ONLY Stage-1 FiLM turned OFF** (no FiLM editor loaded, step margin = unedited $S$ alone, `r_flip = 0`)!
- Train both matched runs:
  - **`q9_sonly_v1`** (`Qwen3.5-9B`, 600 steps, ~1.5h train+eval)
  - **`mg4_sonly_v1`** (`MedGemma-4B`, 600 steps, ~1.5h train+eval)

---

## Part C · Comprehensive Forensic Verification (~0.5h)

Evaluate ALL FOUR new policies (`q9_cvc_enh_v1`, `mg4_cvc_enh_v1`, `q9_sonly_v1`, `mg4_sonly_v1`) under the exact locked protocols and append verified clinical rows to `METRICS/leaderboard.csv`:
1. **7-Panel Clinical Suite** (`Derm7pt` Diag + Checklist, `SkinCon` All/Seen/Unseen, `DDI` All + V–VI, `Fitzpatrick17k`, `MedThinkVQA`, `IU-Xray`) with 10,000-draw paired bootstrap 95% CIs (`CausalDDx-Enhanced` vs `S-Only-GRPO`, vs `Outcome-GRPO`, vs `Step-Label-GRPO`, and vs historical `v4` `CausalDDx` in internal report only).
2. **On-Policy Training Calibration Drift Check**: Measure `SkinCon` contradicted-positive rewarded error rate on the completed 600-step logs of `q9_cvc_enh_v1` and `mg4_cvc_enh_v1` (confirming fix of the `59.4% / 49.7%` drift!).
3. **Full 7-Criterion Coverage & Template-Diversity Audit** (exact same schema as `TASK-013_external_audit_response.md`):
   - Distinct concept-order patterns (`Patterns`, `Largest pattern / 395`), `Negative-only traces`, `FActScore Atomic Claim Precision (All / Present / Absent / Pos. Hallucination)`, **Explicitly Supported Positives `/ 699`**, and **Shared-Position Precision / Sensitivity / Specificity**!
4. **Fixed-Input Reciprocal Visual Crossover + Pure-Text `Lanham` CoT Flip**:
   - Run exact reciprocal visual input exchange (`CausalDDx-Enhanced` ↔ `S-Only-GRPO` and `CausalDDx-Enhanced` ↔ `Outcome-GRPO`), decomposing **Own Diagonal**, **Input Source Effect**, **Fixed-Input Decoder Effect**, and **Interaction** (directly checking whether `Contrastive r_flip` produces a genuine positive fixed-input decoder effect!).
   - Run pure-text `Lanham` CoT Polarity-Inversion Flip Rate on all 4 new runs.
5. Write complete results, paired CIs, and SHA-256 receipts to **`REPORTS/TASK-015_enhanced_and_sonly.md`** and pointer **`REPORTS/TASK-015_report.md`**.

---

## Post-Completion Transition (Prospective `TASK-014`!)
Once `TASK-015` completes and is pushed:
- **Immediately launch `TASK-014` (`TASKS/014_cross_department_medical_benchmarks.md`)** using `FEEDBACK/015`'s prespecified `raw` primary prompt (`structured` diagnostic on `VQA-RAD` only), **adding `q9_cvc_enh_v1`, `mg4_cvc_enh_v1`, `q9_sonly_v1`, and `mg4_sonly_v1`** into `TASK-014`'s evaluated model matrix (`16` models total)!
- Because none of `TASK-014`'s 5 cross-department benchmarks (`VQA-RAD`, `MMMU-Med`, `MedXpertQA-MM`, `PMC-VQA`, `OmniMedVQA`) have ever been downloaded or inspected prior to `TASK-015`, `TASK-014` provides an airtight, 100% prospective zero-selection-bias evaluation!
- Do **NOT** overwrite `outputs/paper/` yet — after `TASK-014` finishes, release GPUs and enter Rule 6 lightweight 10–15 min polling while Controller audits `TASK-015` + `TASK-014` to lock the final camera-ready method & optional 3-seed confirmation before the `2026-12-28` freeze.
