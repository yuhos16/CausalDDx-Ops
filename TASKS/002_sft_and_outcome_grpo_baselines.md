# TASK-002: Unified Dataset Formatting, SFT Baseline & Outcome/Occlusion GRPO Baselines

- **Task ID**: `TASK-002`
- **Depends On**: `TASK-001`
- **Estimated Wall Time**: 24–36 hours on 8×48GB RTX 4090 (run under `checkpoint_guard.py --max_hours 70.0`)

## Objectives
Build the strict same-backbone / same-data control baselines on **`Qwen/Qwen3.5-9B`** (required for Table 1, Table 2, and Table 3, plus empirical proof of Proposition 1):

1. **Build Unified Structured Clinical Training Corpus**:
   - Combine `Derm1M` concept subset (~45K) + `Derm7pt` train/val + `SkinCon` train (holding out 10 unseen concepts!) + open radiology (`IU-Xray`/`CheXpert` explicit pos/neg findings) into JSONL format following our `<obs concept="..." status="present|absent">`, `<ddx>`, `<answer>` schema.
   - Verify zero patient/image leakage between train and test splits.
2. **Baseline A — `SFT-Only` (`Qwen3.5-9B`, 8-GPU ZeRO-2 LoRA)**:
   - LoRA `r=32, alpha=64`, Global BS=64, `lr=2e-4`, 3 epochs.
   - Evaluate on all benchmarks in `EXPERIMENT_PLAN.md` and log to `METRICS/leaderboard.csv`.
3. **Baseline B — `Outcome-only GRPO` (`Qwen3.5-9B`, 4-GPU vLLM + 4-GPU ZeRO-2)**:
   - Starting from SFT checkpoint, run standard outcome-only GRPO (`G=8`, `max_new_tokens=512`, `lr=5e-6`, `kl_beta=0.02`, 2,000 steps) using accuracy + format reward only.
   - Also run Majority Voting (`N=1, 2, 4, 8, 16`) on `MedThinkVQA` and `Derm7pt` to obtain the baseline Test-Time Scaling curve for **Fig. 2**.
4. **Baseline C — `Occlusion V-PMI GRPO` (`Qwen3.5-9B`, Empirical Proof of Proposition 1)**:
   - Same GRPO setup, adding occlusion-based V-PMI step reward (`log P(s_k | V) - log P(s_k | blank)`).
   - Explicitly track **Positive F1 vs. Negative Specificity** on `Derm7pt` and `SkinCon` during training to confirm Proposition 1 (positive F1 rises while Negative Specificity degrades!).

## Deliverables to Push to `CausalDDx-Ops`
1. `REPORTS/TASK-002_report.md` with training curves, checkpoint paths, Proposition 1 verification numbers, and `Maj@N` scaling numbers.
2. Updated `METRICS/leaderboard.csv` with `SFT-Only`, `Outcome-GRPO`, and `Occlusion-VPMI-GRPO` rows.
3. Clean code committed to `CausalDDx` (data builder + eval/GRPO scripts).
4. Update `STATE.json` and immediately chain into `TASK-003`.
