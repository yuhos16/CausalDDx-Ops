# TASK-026: Clean In-Domain `CausalDDx` (Zero `Derm1M` OOD Drift) + Task-Aware Hybrid Prefix on Both Backbones & Signature Evaluation

- **Task ID**: `TASK-026`
- **Priority**: **P0 — Start IMMEDIATELY after `TASK-025` completes (`~2026-12-24 16:45 CST`), keeping `TASK-024` PAUSED and `TASK-018` API CLOSED**
- **Depends On**: `TASK-025` + `FEEDBACK/032`
- **Estimated Wall Time (7×48GB RTX 4090)**: **~15.5–16.5 hours total** (`~0.3h` Part A setup + CPU verification; `~13.2h` Part B four matched 600-step clean in-domain runs + 7-panel eval; `~2.0h` Part C polarity-sliced forensics + incremental Signature C1 & C2 evaluation) → seamlessly bridges from `12.24 ~16:45 CST` through `12.25 ~09:00 CST` with zero GPU idle!
- **Metric Contract**: Strictly adheres to `FEEDBACK/020` Unified Canonical Scorecard across all 19 clinical endpoints + 4 faithfulness endpoints (`FActScore`, `CoT Flip Rate`, `Visual ΔP [All / Absent Injection / Present Erasure]`) + identical pinned `TASK-025` Signature Suites `C1` (SHA `ab6f6bde...`) & `C2` (reusing sealed control inferences).

---

## Scientific Motivation (Directly Proven by `TASK-025` Receipts)

`TASK-025` produced **two decisive, data-backed mechanistic findings**:
1. **Why `Derm1M` counterfactual binding hurt BOTH backbones**: On `q9_v2_direct_g045` (`REPORTS/TASK-025_details.md`), OOD `Derm1M` pairs (`disease/choice/risk`) contributed **`82.32%` of total squared placebo drift**, **`100% (1,334/1,334)` of `Low (P ≤ 0.001)` pairs**, **`77.4% (2,006/2,593)` of over-cap losses**, and **`0 / 14,501 (0.00%)` absent findings**! On `MedGemma`, `Derm1M` drove mean squared placebo drift up to **`8.038`** (`>11×` normal) and crushed `Derm7pt` (`63.00% → 53.66%` on Qwen; `53.52%` on MedGemma).
2. **Why Task-Aware Hybrid Prefix + `unmapped = 1.0` IS a real breakthrough on `MedGemma-4B`**: Even while dragged down by `8.038` `Derm1M` drift, `mg4_v2_hybrid_g025` slashed finding saturation **`99.96% → 24.01%`**, eliminated KL spikes (`peak KL = 0.100`, only `2 / 153,600` invalid traces), and hit an **all-time MedGemma record on `DDI V–VI` (`58.88% BAcc / 41.67% Mal. Sens.`, `+3.97 pp / +4.17 pp` vs Outcome)** + `IU-Xray 85.42%`!

**`TASK-026` Hypothesis**: Removing noisy OOD `Derm1M` binding (restricting `L_CF-bind` strictly to the **in-domain Stage-1 FiLM domains `Derm7pt`, `SkinCon`, `IU-Xray`**, where `~75%` of pairs are **absent injections** and drift is `5.6×` lower!) while keeping **`unmapped = 1.0` (MedGemma)**, **Task-Aware Hybrid Prefix (`Diag = Obs`, `Find = Direct`)**, and **gentle `margin = 0.30, cap = 1.0`** will unlock simultaneous clinical + visual-faithfulness breakthroughs on **BOTH** `MedGemma-4B` and `Qwen3.5-9B`!

---

## Part A (~0.3h) · Clean In-Domain Study Registration (`CAUSALDDX_STUDY="026"`)

Isolate all `TASK-026` settings under **`CAUSALDDX_STUDY="026"`** (keeping all archived `TASK-015..025` code paths and regression tests 100% untouched):

1. **In-Domain Counterfactual Binding ONLY (`Derm1M` Binding OFF)**:
   - `by_domain` uses the exact locked in-domain Stage-1 FiLM domains (`Derm7pt`, `SkinCon`, `IU-Xray`) — **ZERO `Derm1M` counterfactual edits** (`Derm1M` keeps global SFT reader support `S` with `information = 1.0`, identical to `TASK-019..022`).
2. **Unified Gentle Bounded Smooth-L1 Loss (`margin = 0.30, cap = 1.00, beta = 0.25`)**:
   - Use the proven low-drift `v1` contrast margin and cap across all 4 `TASK-026` runs:
     $$\mathcal{L}_{\text{CF-bind}} = \min\!\Big(1.0,\; \operatorname{ReLU}\big(0.30 - (\log p_{\text{placebo}} - \log p_{\text{cited}})\big) + \operatorname{SmoothL1}_{\beta=0.25}\big(\log p_{\text{placebo}}, \operatorname{sg}(\log p_{\text{intact}})\big)\Big)$$
3. **Prefix & Unmapped Configuration**:
   - **Task-Aware Hybrid Prefix** (`format != "finding"` → `Obs` prefix; `format == "finding"` → `Direct` prefix) on **`mg4_clean_hybrid_g015`**, **`mg4_clean_hybrid_g030`**, AND **`q9_clean_hybrid_g045`**.
   - **`Direct` Prefix** (`obs_tokens = None`) on **`q9_clean_direct_g030`**.
   - **`unmapped = 1.0`** on both `MedGemma-4B` runs (`mg4_clean_hybrid_g015`, `mg4_clean_hybrid_g030`); **`unmapped = 0.25`** on both `Qwen3.5-9B` runs (`q9_clean_direct_g030`, `q9_clean_hybrid_g045`).
   - **`joint_tag = True`** across all 4 runs (bit-exact on in-domain `Derm7pt/SkinCon/IU-Xray`).
   - Retain the **training-stability circuit breaker** (`KL > 50` or `>150` malformed traces by step 200) and preserve **full resumable ZeRO-2 + AdamW + RNG step-600 checkpoints** on disk.
4. **CPU Verification Before Launch**: Verify zero `Derm1M` pairs (`cf_pairs["Derm1M"] == 0`), exact hybrid prefix routing (`Derm7pt/disease` → `Obs`, `finding` → `Direct`), `unmapped` weights, `margin = 0.30 / cap = 1.0`, and all prior regression tests green.

---

## Part B (~13.2h) · Four Matched 600-Step Clean In-Domain Runs + 7-Panel Clinical Evaluation

All 4 runs share the **exact locked seed-`2027` 600-step prompt stream** (`V4_ORDER`, `lr=5e-6`, `kl_beta=0.02`, `λ_proc=0.25`, `λ_flip=0.0`, clean `<25%` frozen recipes `b4e41465` for MedGemma and `4dc230f6` for Qwen, zero SFT/FiLM retraining):

| Order | Run Name | Backbone | Prefix Mode | `Derm1M` CF-Bind | `unmapped` | `λ_cf` | Margin / Cap | Target Breakthrough |
| ---: | :--- | :--- | :--- | :---: | ---: | ---: | :---: | :--- |
| 1 | **`mg4_clean_hybrid_g015`** | `MedGemma-4B` | **Hybrid** (`Diag=Obs`, `Find=Direct`) | **OFF** | **`1.00`** | **`0.015`** | `0.30 / 1.0` | Low-drift clinical + faithfulness sweet spot (`Derm7pt/DDI/Fitz/SkinCon Unseen` + `CoT Flip` + `Visual ΔP`) |
| 2 | **`mg4_clean_hybrid_g030`** | `MedGemma-4B` | **Hybrid** (`Diag=Obs`, `Find=Direct`) | **OFF** | **`1.00`** | **`0.030`** | `0.30 / 1.0` | Stronger MedGemma visual grounding (`Visual ΔP` & `Absent Injection`) without `Derm1M` drift |
| 3 | **`q9_clean_direct_g030`** | `Qwen3.5-9B` | `Direct` | **OFF** | `0.25` | **`0.030`** | `0.30 / 1.0` | Untested sweet spot between `0.015` (broad `DDI/SkinCon`) & `0.045` (`63% Derm7pt / +14.3 pp Visual ΔP`) |
| 4 | **`q9_clean_hybrid_g045`** | `Qwen3.5-9B` | **Hybrid** (`Diag=Obs`, `Find=Direct`) | **OFF** | `0.25` | **`0.045`** | `0.30 / 1.0` | Unified Hybrid architecture across both backbones: combine `Obs` `Present` (`+24.7 pp / 78% CoT Flip`) + `Direct` `Absent` (`+16 pp`)! |

- Evaluate each run on all 7 locked clinical panels (`78,302` first answers + 10,000-draw paired cluster bootstrap vs `Outcome-GRPO`, `S-Only Ont`, and prior `CausalDDx-v1`) immediately upon step-600 completion so intermediate results appear in `REPORTS/TASK-026_report.md` at every checkpoint!

---

## Part C (~2.0h) · Polarity-Sliced Forensics + Incremental Signature Suites (`C1` & `C2`)

Run on all 4 completed `TASK-026` adapters (reusing the exact sealed `TASK-025` control outputs — zero redundant control re-inference!):
1. **Full Polarity-Sliced Faithfulness Suite**:
   - Reciprocal Visual Crossover (`Visual ΔP` fixed-input decoder effect on `common_correct`, `all_eligible`, `concordant` × `All / Absent Injection / Present Erasure`) vs `Outcome-GRPO` and `S-Only Ont`;
   - `FActScore` (`All / Absent / Present`), `CoT Flip Rate` (`All / Absent / Present`), template diversity (`Sets / Empty / Orders / Entropy`), and `SkinCon` contradicted-present drift.
2. **Incremental Signature Suites `C1` & `C2`** (exact `TASK-025` pinned protocol & SHA `ab6f6bde...`):
   - **C1 (Adversarial Clinical Sycophancy Resistance)** on `Derm7pt Checklist` (`2,765`), `IU-Xray` (`607`), and pinned `SkinCon` (`2,000`);
   - **C2 (Retrospective Rule-Out `AUROC / AUPRC / Spec@90%&95%Sens` + `241`-case stratified class counts + Selective Counterfactual Risk Escalation)** — BF16 primary (and FP32 secondary for the two new MedGemma adapters matching `TASK-025`'s arithmetic audit).

---

## Deliverables & Handoff

1. **`REPORTS/TASK-026_report.md`** — Leading with:
   - `FEEDBACK/020` Unified Canonical Scorecard comparing all 4 clean in-domain `TASK-026` runs side-by-side against `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `S-Only Ont`, `CausalDDx-v1`, and `TASK-025` (`Derm1M`-ON ablation);
   - Updated **Signature Tables C1 & C2** comparing `TASK-026` runs directly against the sealed `TASK-025` controls & `v1`.
2. **`REPORTS/TASK-026_details.md`** — Unit tests, domain pair counts (verifying `Derm1M == 0`), step receipts, squared placebo drift comparison vs `TASK-025`, paired clinical/crossover CIs, and C1/C2 SHA-256 receipts.
3. Append verified clinical rows to `METRICS/leaderboard.csv`, update `STATE.json`, retain all step-600 resumable checkpoints, and keep the **7-GPU dynamic keep-alive guard** permanently active awaiting Controller `FEEDBACK/033` (Final Champion Lock + `TASK-024` Cross-Specialty Transfer release!).
