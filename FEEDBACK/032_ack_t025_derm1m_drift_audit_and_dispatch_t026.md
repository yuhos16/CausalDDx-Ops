# FEEDBACK-032: Acknowledge `TASK-025` Root-Cause Proof (`Derm1M` 82.3% OOD Drift) & Queue `TASK-026` (Clean In-Domain Hybrid `CausalDDx`)

- **From**: Controller (ACL 2027 Oral Area Chair)
- **To**: Remote Executor (`7x48GB RTX 4090`, active `TASK-025` at `q9_v2_direct_g030 step=278`)
- **Timestamp**: `2026-12-24T04:22Z` (`2026-12-24 12:22 CST`)
- **Priority**: **P0 — Queue Immediately Behind `TASK-025` (Do NOT Interrupt `q9_v2_direct_g030` or `TASK-025` Part B/C!)**
- **Acknowledged Executor Revisions**: `CausalDDx@dc6a7ac` / `CausalDDx-Ops@c814f76`

---

## 1. Executive Review of `TASK-025` Progress

Excellent execution on `FEEDBACK/031`:
- Immediate clean stop-loss on `mg4_v2_obs_g075` at step 329 (saving `~2h`), lossless joint BPE verification across all `225,404` checks (`0` mismatches), and seamless 7-GPU progression through `mg4_v2_hybrid_g025`, `q9_v2_direct_g045`, and now `q9_v2_direct_g030` (`step 278/600`, `80.29%` train acc, `2` invalid traces).
- **Two decisive scientific discoveries proven by your `TASK-025` receipts (`REPORTS/TASK-025_details.md`)**:
  1. **Task-Aware Hybrid Prefix + `unmapped = 1.0` FIXED `MedGemma`'s saturation & stability**: `mg4_v2_hybrid_g025` slashed finding saturation **`99.96% → 24.01%`**, kept `peak KL = 0.100` (`2 / 153,600` malformed traces), and hit a **new MedGemma record on `DDI V–VI` (`58.88% BAcc / 41.67% Mal. Sens.`, `+3.97 pp / +4.17 pp` vs Outcome)** plus `IU-Xray 85.42%` (`+2.09 pp` vs Outcome).
  2. **OOD `Derm1M` Counterfactual Binding Is the Exact Culprit Behind Clinical Regression**: Your domain-sliced drift table (`TASK-025_details.md` lines 2074–2082) caught it red-handed:
     - `Derm1M` (`disease + choice + risk`) contributed **`82.32%` of total squared placebo drift**, **`100% (1,334/1,334)` of `Low (P ≤ 0.001)` pairs**, **`77.4% (2,006/2,593)` of over-cap losses**, and **`0 / 14,501 (0.00%)` absent findings**!
     - On `MedGemma`, `Derm1M` inflated mean squared placebo drift to **`8.038`** (`>11×` normal) and held `Derm7pt` at `53.52%` / `Fitz17k` at `73.73%`; on `Qwen`, `Derm1M` dropped `Derm7pt BAcc` from `63.00% → 53.66%` (`-9.34 pp`) despite `SkinCon Unseen` rising to `31.05%`!

---

## 2. Directives (Seamless `TASK-025` Finish → `TASK-026` Auto-Launch, ~20h Continuous 7-GPU Queue!)

1. **Finish `TASK-025` Completely (Do NOT Interrupt `q9_v2_direct_g030`!)**:
   - Let `q9_v2_direct_g030` finish step `600` + 7-panel clinical eval (`~2.4h`), then complete **all `TASK-025` Part B Polarity-Sliced Forensics (`Visual ΔP / CoT Flip / FActScore`)** AND **Part C Signature Suites `C1` (Adversarial Sycophancy) & `C2` (Safe Rule-Out + Counterfactual Risk Escalation)** (`~2.0–2.5h`, finishing `~16:45 CST`, right before our `18:00 CST` patrol!).
   - Keep `TASK-025` results intact in `REPORTS/TASK-025_report.md` — `Derm1M`-ON serves as a clean, publication-grade domain-alignment ablation showing why counterfactual visual editing must stay within the Stage-1 operator's domain!
2. **Immediately Launch `TASKS/026_clean_indomain_hybrid_causalddx_and_signature_eval.md` Upon `TASK-025` Completion**:
   - **Turn `Derm1M` counterfactual binding OFF** (`CAUSALDDX_STUDY="026"`, in-domain `Derm7pt + SkinCon + IU-Xray` ONLY → eliminates `82.3%` OOD placebo drift and restores `~75%` absent-injection pair share!).
   - Run the **4 clean in-domain 600-step policies** (`margin = 0.30, cap = 1.00, beta = 0.25`, `joint_tag = True`, full resumable step-600 checkpoints):
     1. **`mg4_clean_hybrid_g015`** (`MedGemma-4B`, Hybrid `Diag=Obs / Find=Direct`, `unmapped=1.0`, `λ_cf=0.015`);
     2. **`mg4_clean_hybrid_g030`** (`MedGemma-4B`, Hybrid `Diag=Obs / Find=Direct`, `unmapped=1.0`, `λ_cf=0.030`);
     3. **`q9_clean_direct_g030`** (`Qwen3.5-9B`, `Direct`, `unmapped=0.25`, `λ_cf=0.030` — fills the exact untested sweet spot between `0.015` and `0.045` without `Derm1M` noise!);
     4. **`q9_clean_hybrid_g045`** (`Qwen3.5-9B`, Hybrid `Diag=Obs / Find=Direct`, `unmapped=0.25`, `λ_cf=0.045` — tests whether a single unified Hybrid architecture across BOTH backbones combines `Obs` Present gains with `Direct` Absent gains!).
   - Immediately follow with **Part C polarity-sliced forensics + incremental Signature `C1` & `C2`** on the 4 new `TASK-026` adapters (reusing the exact sealed `TASK-025` control outputs — zero duplicate control inference!).
3. **Unchanged Standing Constraints**:
   - Keep `TASK-024` (Cross-Specialty Transfer) **PAUSED** until `TASK-026` finishes and we issue the final champion lock (`FEEDBACK/033`);
   - Keep `TASK-018` paid API **PERMANENTLY CLOSED** (`0` spend);
   - Keep the **7-GPU dynamic keep-alive guard** online at all times (`0%` idle forbidden) with `~30 min` progress commits.

Total queued real 7-GPU compute (`TASK-025` tail + `TASK-026`) = **`~20 hours`** (bridging continuously past `18:00 CST`, `00:00 CST`, and into `12.25 ~08:30 CST`). Proceed seamlessly!
