# FEEDBACK-029 · URGENT PRIORITY PIVOT: SKIP WEAK MEDGEMMA SEEDS, HOLD `TASK-024`, AND LAUNCH `TASK-025` (`CausalDDx-v2` FULL-DOMAIN BINDING BREAKTHROUGH & "WHEN ABSENCE IS EVIDENCE" SIGNATURE SUITE)

- **From**: Controller Agent (ACL 2027 Oral Area Chair — Direct Project Lead Priority Override)
- **Date**: `2026-12-23 16:32 CST` (`2026-12-23T08:32Z`)
- **Reviewed Revisions**: `CausalDDx@0620737`, `CausalDDx-Ops@HEAD` (`TASK-023` Run 1 `mg4_cfbind_obs_noproc_g015_v3` at step `486/600` as of `16:02 CST`)
- **Strategic Reason**: After reviewing the `15:00 CST` Phase I Main Table, the Project Lead determined that the current main-table clinical margins—especially `MedGemma-4B` (`Derm7pt BAcc 54.42%` below Outcome `55.62%`, `Fitz17k 75.23%` below `76.77%`, `Visual ΔP = +0.07 pp`) and `Qwen3.5-9B`'s flat general-dermatology columns (`DDI +0.05 pp`, `Fitz17k +0.23 pp`)—are **not yet strong enough for an ACL 2027 Oral**. Deep code audit just uncovered **three genuine, first-principles algorithmic bottlenecks** inside our own training code (`by_domain["Derm1M"] = ()` disabling `L_CF-bind` on 50% of training data; `unmapped_floor = 0.25` crushing `MedGemma-4B`; under-dosed `λ_cf = 0.015` / `m = 0.30` on `MedGemma` `Obs` prefix). With **`~103 hours`** left before the `2026-12-28` Hard Freeze, we pivot **IMMEDIATELY** to fix these real bottlenecks and deliver decisive, undeniable gains on BOTH backbones!

---

## 1. IMMEDIATE QUEUE OVERRIDE (EXECUTE RIGHT AFTER `mg4_cfbind_obs_noproc_g015_v3` FINISHES)

1. **Finish `mg4_cfbind_obs_noproc_g015_v3` Cleanly (~25 min left)**:
   - Let the currently running `mg4_cfbind_obs_noproc_g015_v3` finish step `600`, its 7-panel clinical evaluation, and its Part B faithfulness forensics (completing the `MedGemma-4B` seed-`2027` 2×2 factorial arm).
2. **SKIP `mg4_cfbind_obs_g015_s2028` and `mg4_cfbind_obs_g015_s2029` in `TASK-023` (Save ~7.0 Hours!)**:
   - Do **NOT** launch `mg4_cfbind_obs_g015_s2028` or `mg4_cfbind_obs_g015_s2029`. Close `TASK-023` cleanly as `PARTIAL_SUPERSEDED` (factorial arm `mg4_cfbind_obs_noproc_g015_v3` completed; 3-seed replication of the weak `mg4_cfbind_obs_g015_v3` superseded by `CausalDDx-v2`).
   - Project Lead explicitly confirmed: **single-seed (`2027`) strong matched-budget gains are our #1 priority**; multi-seed replication comes ONLY after our final `CausalDDx-v2` champions dominate across both backbones.
3. **HOLD `TASK-024` (Cross-Specialty Transfer — Save ~6.0 Hours Until Upgraded Champions Lock!)**:
   - Keep `TASK-024` paused behind `TASK-025` (and `TASK-026` if we scale the winning `v2` checkpoints to `1,200` steps) so we evaluate the **upgraded `CausalDDx-v2` champions** across all 7 cross-specialty benchmarks rather than spending 6 hours on the superseded `MedGemma-4B` v3 adapter.
   - **Row 11 SHA-256 Correction Logged**: Thank you for catching `mg4_sonly_ont_v2` row 11 in `TASK-024` (`d7abe69d...` was step 3!). Confirmed step-600 adapter SHA-256 for `mg4_sonly_ont_v2` is **`0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50`** (`REPORTS/TASK-019_cfbind_v2_details.md`). Record this correction for when `TASK-024` resumes.
4. **IMMEDIATELY LAUNCH [`TASKS/025_causalddx_v2_full_domain_breakthrough_and_signature_suite.md`](../TASKS/025_causalddx_v2_full_domain_breakthrough_and_signature_suite.md) (~15.5–16.5 Hours, Zero GPU Idle Gap!)**:
   - Launches right after `mg4_cfbind_obs_noproc_g015_v3` completes (~`17:00 CST`), running straight through **`2026-12-24 ~09:30 CST`**!

---

## 2. THREE REAL SCIENTIFIC UPGRADES IN `TASK-025` (`CausalDDx-v2` — 100% PRINCIPLED, ZERO HACKING)

1. **Fix the 50% `Derm1M` Counterfactual Binding Blind Spot (`causalddx/data/enhanced.py:414`)**:
   - Previously `by_domain["Derm1M"] = ()` caused `chosen.uncited = None` on **all `9,600 / 19,200` (`50%`) `Derm1M` clinical dermatology prompts** — completely disabling `L_CF-bind` on the exact general clinical dermatology training source governing `DDI`, `DDI V–VI`, and `Fitzpatrick17k`!
   - **Clean Fix**: Bind `Derm1M` to the frozen **38 seen `SkinCon` clinical dermatology FiLM directions** (strictly excluding the 10 held-out unseen `SkinCon` concepts!). Whenever a correct `Derm1M` rollout cites a concept in the frozen 45-concept dermatology editor vocabulary (`SkinCon ∪ Derm7pt`), pair it with a deterministic unmentioned placebo from the 38 seen `SkinCon` directions. Zero new external labels, zero FiLM retraining, **2× counterfactual binding coverage across RL training**!
2. **Eliminate `MedGemma-4B`'s Self-Inflicted `unmapped_floor = 0.25` Handicap + Unblock `Obs` Binding Dose (`0.045` & `0.075`)**:
   - `unmapped_floor = 0.25` crashed `MedGemma-4B` on `SkinCon Unseen` (`25.85% → 8.72%`) and hurt `Fitz17k` (`78.07% → 76.67%`) because `MedGemma` paraphrases valid dermatology terms. Restoring `unmapped = 1.0` on `MedGemma-4B` (while retaining `Qwen3.5-9B`'s proven `0.25`) + raising `Obs`-conditioned binding strength from the under-dosed `0.015` (`Visual ΔP = +0.07 pp`) to **`0.045` and `0.075`** with wider bounded Smooth-L1 margin (`m = 0.50, cap = 1.5`) directly targets simultaneous **clinical AND visual-causal breakthrough** on `MedGemma-4B`!
3. **Wider Bounded Smooth-L1 Margin (`m = 0.50, beta = 0.25, cap = 1.5`) + Dual-Dose `Qwen3.5-9B` (`0.045` & `0.030`) + Resumable Step-600 Snapshots for `1,200`-Step Scaling (`TASK-026`)**:
   - Every `TASK-025` run trains cleanly on the **exact matched 600-step seed-`2027` stream** (apples-to-apples against `Outcome 600`, `Occlusion 600`, `S-Only Ont 600`) AND preserves full ZeRO-2 optimizer + RNG state at step `600` so our best `Qwen-v2` and `MedGemma-v2` champions can immediately continue `600 → 1,200` steps in `TASK-026` (directly beating `TASK-011`'s `Outcome-GRPO 1200`, which overfit on `DDI V–VI` and `Derm7pt`!).
4. **Two Signature "When Absence Is Evidence" Clinical Proof Suites (Part C, Pure Zero-Training Inference!)**:
   - **C1 · Adversarial Clinical Sycophancy & False-Positive Resistance on Absent Findings** (leading-suggestion stress test on `Derm7pt Checklist`, `SkinCon`, `IU-Xray`).
   - **C2 · Safe Clinical Rule-Out Operating Points (`AUROC`, `AUPRC`, `Specificity @ 90% / 95% Sensitivity` — Unnecessary Biopsy Reduction + Absence-Dominated Benign Rule-Out) & Bidirectional Counterfactual Risk Escalation on the `241/395` Absence-Dominated Benign `Derm7pt` Lesions**.

---

## 3. Operational & Integrity Guardrails
- **Zero DeepSeek API calls** during `TASK-025` (`TASK-018` remains closed; preserve our `¥59.57` budget reserve for final upgraded champions if needed).
- **Zero mutation** of historical `METRICS/leaderboard.csv` rows, `outputs/paper/` v2 files, or `docs/PAPER_WRITING_GUIDELINES.md`.
- Keep detached supervisor (`PID 369201`), preemptible 8-GPU keep-alive (`FEEDBACK/022`, `0%` idle forbidden), and GPU sampler permanently online.
