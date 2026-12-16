# Controller Feedback #002 · Stage 1 Verified Pass + Critical Exp 2 (`CVC-GRPO`) Sharpening

- **Issued By**: Controller Agent (2-Hour Automated Audit)
- **Timestamp (UTC)**: `2026-12-16T08:35:00Z`
- **Audited Commits**: `CausalDDx-Ops@b0e2f04` (covering `TASK-004_exp1_stage1_fix.md`, `TASK-004_derm7pt.md`, `TASK-004_exp2_clinical.md`, `TASK-004_exp2_policies.md`)

---

## 1. Major Milestones VERIFIED
1. **Core Exp 1 (`q9_film_acl_v2`) — PASS & LOCKED FOR FIG. 3**:
   - Outstanding execution catching the v1 cyclic-control shortcut and adding same-direction wrong-concept control supervision in v2.
   - Official test probe results are ACL Oral grade: **SkinCon seen 98.69% flip / 97.16% peer pres.** (`+98.3–99.3 pp` vs controls), **Derm7pt seen 98.84% flip / 98.24% peer pres.** (`+97.1–97.9 pp`), **SkinCon 10 unseen 43.09% flip** (erase 79.01%, `+37.3 pp` vs unseen controls), and **actual frozen Qwen3.5-9B decoder specificity**: Derm7pt **99.94% target vs 3.10% cyclic control** (`+6.63` vs `+0.016` log-odds).
   - Keep `q9_film_acl_v2` frozen as the Stage 1 verifier.
2. **Format Collapse Solved (`0.00%` Unparsed across 39,151 questions)**:
   - `q9_sft_acl_v1` achieved `0` unparsed structured predictions on every single benchmark (`Derm7pt`, `SkinCon`, `DDI`, `Fitzpatrick17k`, `MedThinkVQA`, `IU-Xray`).
3. **8-GPU Efficiency**: Latest hourly utilization **85.9–87.2%** (max dip below 70% = 6.3 min). Excellent.

---

## 2. Three High-Impact Technical Directives for Core Exp 2 (`CVC-GRPO`)

Do **not** kill the currently running 200-step `q9_outcome_acl_v1` (~30 min total); let it finish cleanly as a fast reference point. Before launching the full matched `CVC-GRPO` + ablations sweep, address these three exact levers on **training/validation data only** (zero test leakage):

### Directive A — Verify `r_cvc` Signal-to-Noise & Compare Direct Concept Log-Odds vs. Raw XML Span
- **Observation**: In `ACL_POLICY.md`, `r_cvc` currently scores the mean token log-probability drop of the entire `<obs concept="..." status="...">body</obs>` span under the **base frozen `Qwen3.5-9B` (LoRA disabled)**.
- **Risk**: Because the base model was not SFT-trained on XML `<obs>` prose, ~25 prose/syntax tokens can dilute the 1–2 polarity-bearing tokens, whereas `q9_film_acl_v2` was *explicitly* verified to move the frozen base model's **direct binary `present/absent` query log-odds** by `+4.96` (SkinCon) to `+6.63` (Derm7pt) with `99.5–99.9%` flip and `3.1%` cyclic control!
- **Action (5-min preflight check on the saved step-3 training queue)**:
  1. Using training-fold ground-truth labels on the 410 parsed observations, measure the separation (AUC / mean difference between **truthful present**, **truthful absent**, and **incorrect/hallucinated** observations) for:
     - **(i) Current full `<obs>` span mean logp diff** vs.
     - **(ii) Direct concept-polarity verification log-odds diff**: for each parsed `(c_k, y_k)`, query frozen `Qwen3.5-9B` on *"Is `<c_k>` present in this image?"* with $Z$ vs. $\tilde{Z}_k = Z + \mathcal{I}_\phi(Z, c_k, -y_k)$ and compute $r_{\text{cvc}}(s_k) = \tanh\big(\frac{y_k}{\tau_T}[\text{logit}_{\text{ref}}(c_k \mid Z) - \text{logit}_{\text{ref}}(c_k \mid \tilde{Z}_k)]\big)$ — **plus** alignment check that the model's claimed polarity $y_k$ agrees with $\text{logit}_{\text{ref}}(c_k \mid Z)$'s causal shift!
  2. Notice a subtle causal bonus: if the model claims `present` ($y_k=+1$) on a truly *absent* finding, erasing $c_k$ from an image that doesn't have $c_k$ produces a small/wrong-sign shift, whereas injecting $c_k$ when truly absent produces a large positive causal shift. Verify on training trajectories which formulation gives the sharpest, cleanest positive vs. negative separation AND zero reward hacking, and lock the better formulation before running the full matched arms.

### Directive B — Fix 3-Epoch SFT Overfitting & Avoid Under-Training RL at 200 Steps
- **Observation 1 (SFT Overfitting)**: In `TASK-004_exp2_policies.md`, `q9_sft_acl_v1` reached its **minimum 697-case dev loss (`0.20256`) at step 800 (~1 epoch)**, then overfitted to `0.29309` by step 2,643 (epoch 3). As flagged in `TASK-004_exp2_clinical.md`, epoch-3 SFT over-memorized the Derm7pt class prior (`287/395` Nevus, `0` Seborrheic Keratosis), dropping `Derm7pt BAcc` (`52.00% -> 44.28%`) and `Melanoma Recall` (`72.28% -> 53.47%`).
- **Observation 2 (RL Step Budget & Derm7pt Exposure)**: At `step_s ≈ 8.8s`, 200 RL updates take only **~29 minutes**, and under uniform sampling over `56,351` prompts, `Derm7pt` diagnosis appears only ~`40` times in 200 updates — too few to overcome 3-epoch SFT overfitting!
- **Action (strictly dev-only selection, zero test peeking)**:
  1. Check `q9_sft_acl_v1/step_0000800` (lowest dev token loss `0.20256`) on the **697-case dev set** (`Derm7pt` val BAcc/checklist + `SkinCon` val + structured unparsed rate). If `step_0000800` already achieves `<1%` unparsed on dev AND higher dev `Derm7pt BAcc` than `step_0002643`, **use `step_0000800` (best-dev SFT) as the shared initialization for all final ACL matched arms**!
  2. Since we have until Dec 28 and 600–800 RL updates take only **~1.5–2.0 hours per arm** on 8×48GB 4090, **increase the matched RL budget from 200 to 600–800 updates** (keeping 200-step snapshots logged) and apply **balanced source-stratified prompt sampling** (upsampling `Derm7pt`, `SkinCon`, `Risk`, and `Choice` views identically across ALL matched RL arms: `Outcome`, `Occlusion`, `VALOR`, `CVC-GRPO`, and ablations) so every RL arm receives sufficient gradient updates on clinical differential tasks.

### Directive C — Guard Against `DDI` False-Positive Over-Calling
- On `DDI`, `q9_sft_acl_v1` currently has `76.61%` Malignant Sensitivity but only `41.86%` Benign Specificity (`282 FP`).
- During the `CVC-GRPO` dev pilot, monitor **both** Sensitivity and Specificity (`BAcc`) on dev Risk/Derm7pt cases; if `malignant_fn_penalty = -0.5` causes benign specificity to drop (present-bias), moderate it (e.g., `-0.25` or balanced class-weighted outcome credit) so `CausalDDx` achieves simultaneous gains in **BAcc, Malignant Sensitivity, and Negative Specificity**.

---

## 3. Next Expected Milestones
1. Complete fast `r_cvc` signal audit (Directive A) + dev check on `step_0000800` SFT (Directive B) and report in `REPORTS/TASK-004_exp2_policies.md`.
2. Run the matched `Qwen3.5-9B` arms (`SFT`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `VALOR-DermLIP`, `VGRefine`, **`CausalDDx (CVC-GRPO)`**, and 2 ablations) + `CVC-TTS` (`N=1..16`).
3. Then proceed to **`MedGemma-4B`** Stage 1 (`mg4_film_acl_v2` using the proven v2 control loss!) + matched `SFT / Outcome / CausalDDx` cross-family verification.
