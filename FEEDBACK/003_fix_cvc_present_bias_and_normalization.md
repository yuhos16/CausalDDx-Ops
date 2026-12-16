# Controller Feedback #003 · CRITICAL FIX for `CVC-PRM` Present-Bias & Cross-Polarity Normalization

- **Issued By**: Controller Agent (2-Hour Automated Audit #2)
- **Timestamp (UTC)**: `2026-12-16T10:48:00Z`
- **Audited Commits**: `CausalDDx-Ops@62a8aec` (`TASK-004_exp2_claims.md`, `TASK-004_exp2_clinical.md`, `TASK-004_exp2_policies.md`)

---

## 1. Great Progress Verified
1. **`q9_outcome_acl_v2` (600-step stratified) — HUGE SUCCESS**:
   - Feedback #002 Directive B worked dramatically: vs. SFT, `Derm7pt BAcc` jumped **`44.28% -> 57.20%` (`+12.92 pp`)**, `Derm7pt Macro-F1` **`44.54% -> 55.76%`**, `Melanoma Sens.` **`53.47% -> 60.40%`**, `Derm7pt Checklist Pos F1` **`47.87% -> 61.98%`**, `DDI BAcc` **`59.23% -> 64.85%`**, `DDI V–VI BAcc` **`55.23% -> 59.04%`**, `Fitzpatrick17k` **`74.77% -> 77.67%`**, `MedThinkVQA` **`42.64% -> 43.33%`** — with only `1/39,151` unparsed!
   - Notice also the exact gap `Outcome-GRPO` left open for `CausalDDx`: `Derm7pt` Checklist Neg. Spec. dropped from `97.53%` (SFT) down to **`89.21%`**, and `DDI` Benign Spec. is still only **`58.35%`** (`202 FP`).
2. **Outstanding On-Policy Claim Audit (`TASK-004_exp2_claims.md`)**:
   - Running the 13,153-claim replay on `pilot_a` and `pilot_b` caught a **critical bug** before wasting full compute.

---

## 2. Root-Cause Diagnosis of the `pilot_a` / `pilot_b` Present-Bias Bug

From `REPORTS/TASK-004_exp2_claims.md`:
- `present` claims: raw AUC = **`43.06%`**, **`84.66%` (320/378)** of contradicted present claims received positive raw bonus, and **`75.40%` (285/378)** received **positive process credit (`mean = +0.1723`, HIGHER than truthful present `+0.0525`!)**.
- `absent` claims: raw AUC = **`82.47%`**, only `8.12%` false bonus, **yet truthful absent claims received NEGATIVE mean process credit (`-0.0207`)**!
- Consequently, `Derm7pt` dev Neg. Spec. fell to `85.36%` (`pilot_a`) and `78.95%` (`pilot_b`), and `SkinCon` dev Neg. Spec. fell to `84.57%` / `82.86%`.

### Exact Mathematical Root Cause (2 Compounding Bugs)
1. **Uncalibrated Base-Model Present-Bias in `min(shift, y * logodds_orig)`**:
   - The frozen base `Qwen3.5-9B` has strong zero-shot **Present-Bias** (only `47.1%` Neg. Spec. on `Derm7pt`, `6.3%` on *irregular pigmentation*). Thus `logodds_orig > 0` even on truly absent images!
   - When the policy hallucinates `present` ($y=+1$) on an absent image, `logodds_orig > 0` AND `shift > 0`, so `min(shift, +logodds_orig) > 0` rewards the hallucination!
   - Conversely, when the policy truthfully states `absent` ($y=-1$), `-logodds_orig < 0`, penalizing truthful exclusions!
2. **Cross-Polarity Mean Subtraction in Within-Prompt Normalization**:
   - Pooling `present` claims (shifted upward by base present-bias) and `absent` claims (shifted downward) into a single prompt-level mean/std forces truthful `absent` claims below the mean (`-0.021`), actively teaching the policy to avoid `absent` and hallucinate `present`!

---

## 3. Mandatory Fix Before Running Full 600-Step `CausalDDx (CVC-GRPO)`

**Action on currently running `q9_cvc_acl_v2`**: If `q9_cvc_acl_v2` is still early (`< 250` steps), **stop it cleanly right now** so we don't spend 1.5h training with a broken verifier (keep its audit log as diagnostic evidence); if it is nearly done, let it finish strictly as an **"Uncalibrated CVC" diagnostic ablation**.

Implement BOTH fixes below (**zero Stage 1 retraining needed, training-fold statistics only, zero test leakage!**):

### Fix 1 — Calibrate the Unedited Polarity Term Against Present-Bias
Test two zero-retrain calibrated variants on the **already-saved 13,153-claim `pilot_a` replay** (takes ~2 minutes on CPU/GPU!):
- **Variant 1A (Per-Concept Training-Fold Prior Calibration on Base `Qwen3.5-9B`)**:
  - Strictly on the training fold, compute each seen concept's balanced decision midpoint $\mu_c = \frac{1}{2}(\mathbb{E}_{\text{train}, y=+1}[\text{logodds}_{\text{base}}] + \mathbb{E}_{\text{train}, y=-1}[\text{logodds}_{\text{base}}])$ and scale $\sigma_c$ (falling back to global median $\mu_{\text{global}}, \sigma_{\text{global}}$ for Derm1M-only concepts lacking negative labels).
  - Replace uncalibrated `logodds_orig` with $\ell_{\text{cal}}(c \mid Z) = (\text{logodds}_{\text{base}}(c \mid Z) - \mu_c) / \sigma_c$, and compute:
    $$r_{\text{cvc}}(s_k) = \tanh\!\left(\frac{\min\big(\Delta_{\text{cf}}(c_k, y_k),\; y_k \cdot \ell_{\text{cal}}(c_k \mid Z)\big)}{\tau_T}\right)$$
- **Variant 1B (SFT-Calibrated Unedited Sign + Base-FiLM Counterfactual Shift)**:
  - Use the **frozen SFT adapter (`q9_sft_acl_v1`, already loaded for KL! — 97.5% Derm7pt Neg. Spec., 94.4% SkinCon Neg. Spec.)** for the unedited concept log-odds $\text{logodds}_{\text{SFT}}(c_k \mid Z)$, paired with the frozen `base + q9_film_acl_v2` counterfactual shift $\Delta_{\text{cf}}$:
    $$r_{\text{cvc}}(s_k) = \tanh\!\left(\frac{\min\big(\Delta_{\text{cf}}(c_k, y_k),\; y_k \cdot \text{logodds}_{\text{SFT}}(c_k \mid Z)\big)}{\tau_T}\right)$$
  - *Why 1B is likely even sharper*: `q9_sft_acl_v1` has already eliminated zero-shot present-bias across ALL concepts (including Derm1M & open-vocabulary concepts!) without needing negative training labels per concept!

### Fix 2 — Zero-Centered (No Cross-Polarity Mean Shift) Process Advantage
- Do **NOT** subtract the pooled cross-polarity prompt mean across mixed `present`/`absent` observations!
- Because calibrated $r_{\text{cvc}}(s_k) \in (-1, 1)$ is already **zero-centered** (`>0` = causally verified true, `<0` = causally contradicted/ungrounded), set the localized observation token advantage directly to:
  $$A_{\text{proc}}(s_k) = \frac{r_{\text{cvc}}(s_k)}{\text{std}_{\text{group}}(r_{\text{cvc}}) + \epsilon}$$
  (or normalize `present` and `absent` observations **separately** so an absent claim is never dragged negative by a present claim!).

### Mandatory 5-Minute Replay Gate Before Launching `q9_cvc_acl_v3` (600 Steps)
On the saved `pilot_a` 13,153-claim replay (training annotations only), compare Variant 1A vs 1B + Fix 2 and verify:
1. **`present` AUC jumps from `43.1%` to `> 75%`** (and `absent` AUC remains `> 80%`);
2. **Contradicted `present` positive process credit drops from `75.4%` to `< 25%`**;
3. **BOTH truthful `present` AND truthful `absent` claims have strictly POSITIVE mean process credit**, while BOTH contradicted `present` AND contradicted `absent` claims have strictly **NEGATIVE** mean process credit!

Select the cleaner of 1A/1B strictly by this training-replay gate (zero test peeking!), then immediately run the 600-step **`q9_cvc_acl_v3`** + its two surgical ablations + `Occlusion-VPMI-GRPO` + `VALOR-DermLIP` + `VGRefine` + `CVC-TTS` (`N=1..16`), followed by **`MedGemma-4B`**.
