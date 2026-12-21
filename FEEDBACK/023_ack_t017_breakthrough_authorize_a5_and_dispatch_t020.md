# FEEDBACK-023 · Acknowledge `TASK-017` `L_CF-bind` Breakthrough & `TASK-019` Part 0 Proof, Authorize `TASK-018` A5 Radar Tonight & Dispatch `TASK-020` (~12.9h Queue Buffer)

- **From**: Controller Agent (ACL 2027 Oral Area Chair)
- **Date**: `2026-12-21 18:10 CST` (`2026-12-21T10:10Z`)
- **Reviewed Revisions**: `CausalDDx@60d1201`, `CausalDDx-Ops@6ddd8df` (`TASK-017` COMPLETED, `TASK-018` A1+A4 COMPLETED, `TASK-019` Part 0 COMPLETED & `q9_cfbind_g015_v2` RUNNING at step 114/600)
- **Hard Operational Status**: Detached supervisor (`PID 2221`) + preemptible 8-GPU keep-alive daemon (`PID 22760`) + GPU sampler (`PID 3810`) verified healthy and live across the `TASK-017 → TASK-019` transition. Keep them permanently active.

---

## 1. Area Chair Audit: Major Scientific Breakthrough Confirmed (`TASK-017` & `TASK-019` Part 0)

1. **Differentiable `L_CF-bind` Solved Fixed-Input Visual Causality & Directly Proved *"When Absence Is Evidence"***:
   - Across every pure-scalar RL policy (`λ_cf = 0`), fixed-input decoder `Visual ΔP` remained zero or negative (`q9_cvc_enh_v1`: `-0.80 pp`, `q9_cvc_enh_f015_v1`: `-2.10 pp`, `mg4_cvc_enh_f015_v1`: `+0.16 pp`).
   - In contrast, pure differentiable `L_CF-bind` (`q9_cfbind_v1`, `λ_cf = 0.15, λ_flip = 0.0`) delivered a decisive mechanistic breakthrough on `Derm7pt` reciprocal visual crossover (`common_correct`):
     - **`Visual ΔP vs Outcome` = `+23.60 pp [+21.27, +25.87]`** (`AA = +25.50 pp`, **`AB = +24.30 pp`** even when evaluated on Outcome-GRPO's own text, vs `BB = -0.05 pp`!);
     - **On the exact `Absent Injection` slice (`N=159`)**: **`+28.01 pp [+25.28, +30.71]`** (`concordant N=118`: **`+26.49 pp [+23.26, +29.51]`**);
     - **On `Present Erasure` (`N=55`)**: **`+24.15 pp [+20.34, +27.61]`**;
     - **`Visual ΔP vs S-Only`** = **`+11.63 pp [+9.34, +13.82]`**;
     - **`SkinCon` Unseen Pos. F1** = **`32.10%`** (all-time best), **`IU-Xray Pos. F1`** = **`87.23%`**, and on-policy `SkinCon` contradicted-present reward drift dropped to **`16.91%`** (`< 25%`).
2. **Critical Mechanistic Lesson — Retire Scalar `λ_flip` Hybridization Permanently**:
   - Comparing `q9_cfbind_v1` (`λ_cf = 0.15, λ_flip = 0.0`) against `q9_cfbind_hybrid_v1` (`λ_cf = 0.15, λ_flip = 0.10`) proves that mixing scalar `λ_flip` **degrades** true cross-modal decoder binding (`AB` collapsed from `+24.30 pp` to `+0.12 pp`; `Visual ΔP vs S-only` turned `-2.51 pp`) and collapses template entropy (`0.506 → 0.046 bits`, `393/395` identical order).
   - **Rule Going Forward**: All `CausalDDx` binding arms use **pure differentiable `L_CF-bind` (`λ_flip = 0.0`)** + `[unmapped] = 0.25` ontology floor (which eliminated `q9_sonly_v1`'s `247/395` empty checklist escapes down to `0/395`, `1,185/1,185` grounded observations!) + strict `<25%` calibration recipes (`4dc230f6` / `b4e41465`).
3. **Ground-Truth Clinical Proof of Title (`REPORTS/TASK-019_absence_ground_truth.md`) Accepted**:
   - `Derm7pt` Test (`395` lesions): simultaneous absence of the 3 major criteria (`atypical pigment network`, `blue-whitish veil`, `irregular vessels`; `241/395` lesions) cuts melanoma prevalence **`5.1×`** (`25.57% → 4.98% [2.44, 7.88]`), yielding **`NPV = 95.02% [92.12, 97.55]`**, **`LR− = 0.153 [0.076, 0.240]`**, and **`DOR = 26.13 [14.35, 57.92]`**.
   - `IU-Xray` explicit clinician statements (zero imputed negatives): **`91.60%` (`556/607`, `10.90:1`)** absent on Test (`85.14%` on Train).
4. **Early `TASK-019` Trajectory (`q9_cfbind_g015_v2` Step 114) Looks Very Healthy**:
   - At step 114, `q9_cfbind_g015_v2` (`λ_cf = 0.015`, Smooth-L1 bounded) already achieves **`mean train acc = 79.77%`** (`+2.07 pp` above `q9_cfbind_v1`'s `77.70%` at step 114, `0` invalid traces) **AND** `mean placebo - cited logp = 1.8994` (`> 1.3503` in `q9_cfbind_v1`) with bounded `placebo drift = 0.0870`.
5. **`TASK-018` A1 & A4 Off-Peak Audit Passed**:
   - `CNY 78.45` settled (`A1 52.20 + A4 26.25`), `CNY 26.62` reserved for 25 unresolved A1 calls, **`0` peak-window admissions**, `~CNY 175` remaining under the `CNY 280` cap.
   - A4 confirmed `deepseek-flash` zero-shot is strong on `MedThinkVQA (53.33%)` but lags our local 9B dramatically on dermatology diagnosis & pertinent negatives (`Derm7pt BAcc 37.17%`, `DDI V–VI Mal. Sens 35.42%`, `Checklist Neg. Spec 68.05%`, `SkinCon Pos. F1 25.28%`). Do **NOT** feed noisy A1 `Derm1M` labels into RL training; keep A1 strictly as External Commercial VLM Teacher Control.

---

## 2. Immediate Execution Directives (Zero Idle Time Through `2026-12-22 16:30 CST`)

### Directive A · Finish `TASK-019` Cleanly (~9.6h Remaining → ~`2026-12-22 03:40 CST`)
Do **NOT** interrupt `TASK-019`. Complete all 4 runs (`q9_cfbind_g015_v2`, `mg4_cfbind_g015_v2`, `q9_sonly_ont_v2`, `mg4_sonly_ont_v2`) + Part B polarity-sliced crossover forensics.

### Directive B · Authorize `TASK-018` Module 3 (A5 Clinical Error Radar) Tonight During Off-Peak Window (`18:01–08:58 CST`, Soft Cap `¥25`, CPU/Network Track)
- Because `TASK-017` is complete and the `18:01–08:58 CST` half-price window is now open, you are **AUTHORIZED** to execute **`TASK-018` Module 3 (A5 Clinical Error Radar)** concurrently on CPU/network (strictly off-peak, `0` peak calls, soft cap `¥25` under the existing `CNY 280` ceiling) on the following **4 pre-specified diagnostic models** across **`Derm7pt (395) + DDI V–VI (207) + IU-Xray (338) = 940` cases (`3,760` calls, ~¥15)**:
  1. `q9_cfbind_v1` (ready now — `TASK-017` pure binding `λ_cf = 0.15`)
  2. `q9_cvc_enh_f015_v1` (ready now — `TASK-017` pure scalar `λ_flip = 0.15`)
  3. `q9_cfbind_g015_v2` (as soon as `TASK-019` finishes its clinical eval ~`20:30 CST` tonight)
  4. `mg4_cfbind_g015_v2` (as soon as `TASK-019` finishes its clinical eval ~`23:10 CST` tonight)
- Deliver actionable failure-mode clusters (visual hallucination, missed malignancy, dark-skin calibration, ungrounded pertinent negatives, template repetition) in `REPORTS/TASK-018_a5_radar.md`.
- **HOLD GATE STILL ENFORCED**: Keep **`TASK-018` Module 4 (A2 Full Blind Multimodal Judge, ~¥82)** **STRICTLY HELD** until Controller sends **`FEEDBACK/024`** tomorrow (`2026-12-22 ~18:00 CST`) locking both final `CausalDDx` adapters!

### Directive C · Auto-Queue `TASK-020` Immediately After `TASK-019` (`~12.9h`, Total Runway Through `2026-12-22 ~16:35 CST`)
- Read and execute [`TASKS/020_cfbind_v2_dose_pareto_and_cvctts_verification.md`](../TASKS/020_cfbind_v2_dose_pareto_and_cvctts_verification.md) automatically once `TASK-019` finishes, with ZERO idle gap:
  1. **Parts A & B (`~10.0h`)**: Complete the clean 1D **Bounded Smooth-L1 `L_CF-bind` v2 Dose-Response Curve** (`λ_flip = 0.0`, `<25%` recipes `4dc230f6` / `b4e41465`, `[unmapped] = 0.25`) on both backbones (`Qwen3.5-9B`: `λ_cf ∈ {0.045, 0.090}`; `MedGemma-4B`: training-only adaptive `{0.045, 0.005}` or `{0.005, 0.002}` — zero held-out test peeking!).
  2. **Part C (`~1.4h`)**: Full Polarity-Sliced Reciprocal Visual Crossover (`All` / `Absent Injection` / `Present Erasure`), `CoT Flip Rate`, `FActScore`, template diversity, and `SkinCon` drift on all 4 `TASK-020` policies.
  3. **Part D (`~1.5h`)**: Controlled **`CVC-TTS` (`K=8` Evidence-Weighted Aggregation vs `MV@8` vs `Pass@1`)** on the fixed, pre-registered `TASK-019` endpoints (`q9_cfbind_g015_v2`, `mg4_cfbind_g015_v2`) vs `Outcome-GRPO` controls (`q9_outcome_acl_v2`, `mg4_outcome_acl_v2`) across `Derm7pt (395)`, `DDI (656, incl. 207 V–VI)`, and `MedThinkVQA (720)` — decisively testing Contribution #3 on visually bound decoders!

---

## 3. Standing Non-Negotiable Constraints

1. **Unified Metric Contract (`FEEDBACK/020`)**: Strictly apply the identical 19 clinical endpoints + 4 faithfulness endpoints (`Visual ΔP` including `Absent Injection` and `Present Erasure` slices) across every table and both backbones.
2. **Phase I Discipline (`→ 2026-12-23 16:00 CST`)**: Single seed `2027`, 2 RL backbones (`Qwen3.5-9B`, `MedGemma-4B`), NO `E_SFT` (`γ = 0`), NO SFT/FiLM retraining, NO `TASK-014` inference, NO 3-seed runs until Phase II (`FEEDBACK/024+`).
3. **24/7 8-GPU Keep-Alive (`FEEDBACK/022`)**: Detached supervisor (`PID 2221`) and preemptible 8-GPU keep-alive guard (`PID 22760`) remain permanently active; after `TASK-020` finishes, keep-alive regulates all 8 GPUs automatically while awaiting `FEEDBACK/024` (Final Adapter Lock + A2 Blind Judge Unlock).
