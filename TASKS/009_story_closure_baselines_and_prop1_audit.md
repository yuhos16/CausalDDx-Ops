# TASK-009 · ACL 2027 Story-Closure Package: Proposition 1 Direct Verifier Benchmark, Symmetric `MedGemma-4B` Baselines & Stage 1 Grounding Maps

- **Status**: `PENDING` (launch **immediately** after `TASK-008` completes `q9_cvc_acl_v6` & `mg4_cvc_acl_v6`, without waiting for manual confirmation; 100% independent of the final `v4` vs `v6` lock)
- **Priority**: `P0`
- **Target Venue**: **ACL 2027 Oral** (Hard Experiment Freeze: `2026-12-28`; ARR Deadline: `2027-01-04 AoE`)
- **Scope Policy**: **Single primary `seed=2027` ONLY**. Preserve all existing `METRICS/leaderboard.csv` rows byte-identical (append new `TASK-009` rows only). Keep all weights, raw images, and rendered PDFs/PNGs local (never commit to Git).
- **Related Feedback**: `FEEDBACK/009_story_closure_and_auto_poll.md`

---

## Objective
Complete the three **method-independent** experimental pillars required to make the `CausalDDx` ACL 2027 Oral story airtight and symmetric across backbones:
1. **Direct Empirical Proof of Proposition 1** (Step-level verifier `Present AUC` vs `Absent AUC` comparing `Occlusion V-PMI`, `DermLIP`, and `CVC-PRM`);
2. **100% Symmetric Table 1 on `MedGemma-4B`** (`mg4_occlusion_acl_v2` and `mg4_valor_acl_v2` on the exact same 600-step `stratified_v2.json` schedule as `Qwen3.5-9B`, proving Occlusion's pertinent-negative collapse holds across two distinct MLLM families);
3. **Stage 1 Interpretability Visuals** (`Presence Grounding Maps` vs `Absence Verification Maps` for Paper Fig. 1 / Fig. 4).

---

## Part A · Direct Proposition 1 Step-Verifier Benchmark (Zero Training, ~20 min)
Directly quantify step-level verification quality on held-out labeled finding queries (`Derm7pt` official test `2,765` binary queries, `SkinCon` test `31,008` queries split into seen `24,548` & unseen `6,460`, and `IU-Xray` explicit test `607` queries) for **both** `Qwen3.5-9B` and `MedGemma-4B` locked Stage 1 / SFT verifiers:
1. Evaluate three step-level scoring rules on the **identical** labeled `(image, concept, polarity)` queries (zero test-set fitting!):
   - **`Occlusion V-PMI`**: Blank-image log-probability contrast (`log P(obs | Z) - log P(obs | blank)`) using the locked SFT reference.
   - **`External Proxy (DermLIP)`**: Cosine similarity between image and concept text prompts (`Derm7pt` & `SkinCon`; mark `IU-Xray` N/A or OOD dermatology proxy).
   - **`CausalDDx CVC-PRM` (Stage 1 Latent Counterfactual)**: Locked `q9_film_acl_v2` / `mg4_film_acl_v2` counterfactual margin (`v4/v5` raw consensus margin AND `v6` prior-debiased `m_LLR` margin, both using strictly training-only parameters!).
2. Report in `REPORTS/TASK-009_prop1_verifier_auc.md`:
   - `Present ROC-AUC` (truthful `present` vs contradicted `present`),
   - **`Pertinent-Negative (Absent) ROC-AUC`** (truthful `absent` vs contradicted `absent` — the direct empirical test of Proposition 1!),
   - Overall signed `ROC-AUC`, `Balanced Accuracy` at threshold 0, and **mean signed score on truthful `absent` vs truthful `present` claims** (directly verifying Proposition 1's prediction that `Occlusion V-PMI` collapses toward `<= 0` on truthful pertinent negatives while `CVC-PRM` stays cleanly positive on both polarities!).
   - Export aggregate JSON + local vector figure `outputs/paper/fig3_prop1_verifier_auc.pdf` (outside Git).

---

## Part B · Symmetric Matched Baselines on `MedGemma-4B` (`seed=2027`, ~3.0h total)
Train and fully evaluate the two missing matched RL controls on `MedGemma-4B` starting from the exact locked `mg4_sft_acl_v1/step_0002643/adapter` on the exact locked `stratified_v2.json` 600-step prompt schedule (`4ed2dc7...`, `seed=2027`, `lr=5e-6`, `kl_beta=0.02`, 8 GPUs under `checkpoint_guard.py --max_hours 70.0`):
1. **`mg4_occlusion_acl_v2`** (`--mode occlusion`, ~1.5h):
   - Full clinical eval (`39,151` questions, `<1%` unparsed check, DDI skin-tone breakdown), `Derm7pt` diagnostic trace audit (`Joint / 395`, `True+ / 699`), and matched paired bootstrap vs `mg4_sft_acl_v1`, `mg4_outcome_acl_v2`, and `CausalDDx`.
   - Specifically test whether **Proposition 1 replicates on `MedGemma-4B`** (i.e., whether `Occlusion-VPMI-GRPO` degrades `Derm7pt Checklist Neg. Spec.` and `SkinCon` specificity relative to `Outcome` and `CausalDDx`).
2. **`mg4_valor_acl_v2`** (`--mode valor`, DermLIP proxy on dermatology prompts + outcome alone on IU-Xray, identical to `q9_valor_acl_v2`, ~1.5h):
   - Full clinical eval + `Derm7pt` diagnostic trace audit + matched paired bootstrap.
3. Append all verified rows cleanly to `METRICS/leaderboard.csv` and log complete tables & paired CIs in `REPORTS/TASK-009_mg4_baselines.md`.

---

## Part C · Stage 1 Presence Grounding & Absence Verification Maps (Zero Training, ~15 min)
Using locked `q9_film_acl_v2` and `mg4_film_acl_v2` (and existing `scripts/acl_example_maps.py`):
1. Compute and verify quantitative spatial localization summary (attention-mass concentration, overlap on `VGMED` / `Derm7pt` lesion regions, and contrast between `y=+1` Presence Grounding Maps vs `y=-1` Absence Verification Maps).
2. Export publication-ready local map figures under `outputs/paper/fig4_grounding_maps/` (kept strictly outside Git) and log aggregate audit & SHA-256 manifest in `REPORTS/TASK-009_grounding_maps.md` and `REPORTS/TASK-009_report.md`.

---

## Post-Completion Behavior
Once Parts A, B, and C complete and `STATE.json` + `REPORTS/TASK-009_report.md` + `METRICS/leaderboard.csv` are pushed:
- Immediately `git pull --rebase origin main` to check for `TASKS/010_*.md` (Controller's final `v4` vs `v6` lock + disentangled ablation + final camera-ready paper build).
- If `TASKS/010_*.md` is not yet pushed, follow `AGENT_SYSTEM_PROMPT.md` Rule 6 (release GPUs cleanly and poll `CausalDDx-Ops` every 10–15 minutes autonomously without exiting).
