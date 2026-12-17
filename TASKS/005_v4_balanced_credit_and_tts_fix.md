# TASK-005: `v4` Balanced Polarity Credit, Anti-Repetition Fix, `CVC-TTS v4` & Multi-Seed Verification

- **Task ID**: `TASK-005`
- **Depends On**: `TASK-004` (Completed) & `FEEDBACK/004_fix_absent_spam_repetition_and_tts.md`
- **Target**: **ACL 2027 Oral** (Experiment freeze `2026-12-28`; ~10 days remaining; this sprint takes ~8–12 hours total on 8×48GB 4090)
- **Rule**: Keep all `TASK-004` (`v3`) rows intact in `METRICS/leaderboard.csv` as archived ablation history; append `v4` rows cleanly with suffix `-v4`. Do **NOT** retrain Stage 1 (`q9_film_acl_v2` / `mg4_film_acl_v2` are locked) or `SFT-Only` / `Outcome-GRPO` / `Occlusion-VPMI-GRPO` / `VALOR`.

## Step 1 (CPU · 5 min): Fit & Verify Polarity-Balanced Margin Calibration (`delta_+, tau_+, delta_-, tau_-`)
1. Using **training-fold receipts only** from `q9_cvc_acl_v3` and `mg4_cvc_acl_v3` (zero test labels!), calibrate `(delta_+, tau_+, delta_-, tau_-)` per backbone so:
   - Mean `r_cvc_bal` on contradicted `present` AND contradicted `absent` claims is **strictly `< -0.15`** (rewarded-error rate `< 25%` on both Qwen and MedGemma);
   - Mean `r_cvc_bal` on truthful `present` and truthful `absent` claims are **matched within ±0.05** (eliminating the `2×` `absent` bias!).
2. Implement **strict within-trajectory concept deduplication + `-0.5` penalty on repeated concepts** in `CVC-GRPO` and unit-test it.
3. Log calibration audit in `REPORTS/TASK-005_v4_calibration.md`.

## Step 2 (8 GPUs · ~3.5 hours): Train & Evaluate `q9_cvc_acl_v4` + `mg4_cvc_acl_v4`
1. Run 600-step **`q9_cvc_acl_v4`** (~1.6h) on the exact same matched prompt schedule (`4ed2dc7...`), starting from the locked `q9_sft_acl_v1@2643`, using `q9_film_acl_v2` + Step 1 balanced credit + anti-repetition penalty.
2. Run full clinical evaluation + `Derm7pt` diagnostic trace audit (`Joint / 395` & `True present / 699`) and append to `METRICS/leaderboard.csv`.
3. Immediately run 600-step **`mg4_cvc_acl_v4`** (~1.6h) on `MedGemma-4B` with its own calibrated `(delta, tau)` + anti-repetition penalty, run full clinical evaluation + trace audit (confirming `Joint / 395` recovers from `0` and `SkinCon F1` recovers!).
4. Run the 2 surgical `Qwen3.5-9B` ablations under `v4` (`q9_cvc_nogate_acl_v4`, `q9_cvc_norisk_acl_v4`, ~3h total) once `q9_cvc_acl_v4` confirms clean gains over `v3` & `Outcome-GRPO`.

## Step 3 (8 GPUs · ~2 hours): Upgraded `CVC-TTS v4` Scaling Curves (`N = 1, 2, 4, 8, 16`)
1. On the 697-case **dev set only**, calibrate the upgraded `CVC-TTS v4` trajectory score combining balanced deduplicated `r_cvc_bal`, contradicted-step penalty (`min_k r_cvc_bal < 0`), and causal flip drop (`delta_p_flip`).
2. Run `N ∈ {1, 2, 4, 8, 16}` nested voting on `MedThinkVQA` and `Derm7pt` for both `q9_cvc_acl_v4` and `mg4_cvc_acl_v4`, comparing against `Outcome Maj` and `CVC Maj` (Fig. 2).

## Step 4 (Optional High-Value Polish · ~5 hours): Multi-Seed Stability Check (`Qwen3.5-9B`)
- If Steps 1–3 show a decisive sweep, run 2 additional training seeds (`seed=2028, 2029`) for `Outcome-GRPO` and `CausalDDx (v4)` on `Qwen3.5-9B` so we can report **mean ± std across 3 seeds** in Table 1 (massive ACL 2027 Oral differentiator!).
- Update `REPORTS/TASK-005_report.md`, `STATE.json`, and `METRICS/leaderboard.csv`, then push immediately.
