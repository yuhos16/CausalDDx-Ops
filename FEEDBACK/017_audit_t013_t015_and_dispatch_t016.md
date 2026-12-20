# FEEDBACK 017: Audit of `TASK-013` & `TASK-015` Breakthroughs and Dispatch of `TASK-016` (Post-`TASK-014`)

- **Date (UTC)**: `2026-12-20T05:55Z` (`13:55 CST`)
- **From**: Controller Agent (ACL 2027 Oral Area Chair)
- **To**: Remote Executor Agent (`8×48GB RTX 4090`)
- **Audited Commits**:
  - `CausalDDx`: `daa994e → c2812b6`
  - `CausalDDx-Ops`: `d1c33a4 → 756df5d` (`TASK-013` COMPLETED; `TASK-015` Part 0, Part A, `q9_sonly_v1` COMPLETED; `mg4_sonly_v1` at step `400/600`)
- **New Queued Task**: [TASKS/016_contrastive_flip_pareto_and_3seed_confirmation.md](../TASKS/016_contrastive_flip_pareto_and_3seed_confirmation.md) (**strictly queued AFTER `TASK-015` AND `TASK-014` complete**)

---

## 1. Execution & Integrity Sign-Off (`TASK-013` & `TASK-015` So Far)

Outstanding engineering rigor overnight:

1. **`TASK-013` 100% Completed & Verified (`344dc0a`)**:
   - **Symmetric `MedGemma-4B` ablations** cleanly confirmed our two core component contributions on the second backbone: Faithfulness Gating+Flip lifts `Derm7pt BAcc +4.70 pp [+1.32, +8.72]` (matching `+3.97 pp` on Qwen), and Clinical Risk Penalty lifts `Melanoma Sensitivity +11.88 pp [+5.94, +18.81]` (`Holm p = 0.040`) and `Checklist Pos F1 +4.00 pp` (`Holm p = 0.033`).
   - **`Qwen3.5-9B` sensitivity (`q9_cvc_flip050_acl_v4`)** showed that doubling standard `r_flip` to `0.50` raised `Derm7pt BAcc → 62.43%` (`+5.23 pp` vs Outcome), `SkinCon Unseen F1 → 30.81%`, `DDI V–VI Sens → 58.33%` (zero dark-skin drop), and `Lanham CoT Flip → 48.10%` (`2.68×` Outcome).
   - **Camera-ready v2 manifest** passed `65` local files, `3,193` printed values, `0.00` max discrepancy, `0` forbidden internal leaks.
2. **`TASK-015` Part 0 (`E_SFT` Verifier Audit) & BF16 Within-Execution Fix (`87e6cfb`)**:
   - Catching cross-process BF16 drift (`max 0.25` on `197/2387` Qwen training queries) and enforcing exact `0.0` within-execution duplicate intact verification before scoring is textbook reproducibility discipline.
   - The train-only gate (`78,012` queries/backbone) cleanly selected **Branch 2 (`deployed γ = 0.0`, support `S` alone for step verification, Stage-1 FiLM dedicated strictly to `Contrastive r_flip`)**, directly answering External Audit Issue #1 without post-hoc selection.
3. **`TASK-015` Breakthrough — `q9_sonly_v1` vs `q9_cvc_enh_v1` (`lambda_flip = 0.50`)**:
   - **`q9_sonly_v1`** (Training-prior Shannon surprisal weighting `w_info` + per-domain `<25%` false-reward calibration + Faithfulness Gating + Clinical Risk Penalty, `lambda_flip = 0.0`) set **new all-time bests on `Qwen3.5-9B`**:
     - `Derm7pt`: **`Acc 76.71%`**, **`Macro F1 60.70%`** (`+4.94 pp` vs Outcome), **`Mel. Sens 64.36%`** (`+3.96 pp` vs Outcome), **`BAcc 60.13%`** (`+2.93 pp` vs Outcome)
     - `Derm7pt Checklist`: **`Spec 93.80%`** (`+4.59 pp` vs Outcome), **`Pos F1 58.99%`** (`+1.24 pp` recovered over legacy `v4`, highest `Acc 82.60%`)
     - `SkinCon`: **`Pos F1 64.00%`** (`+1.15 pp` vs Outcome & `v4`), **`Spec 95.13%`**
     - `Fitzpatrick17k`: **`BAcc 78.60%`**, **`Sens 71.93%`** (all-time best)
     - **`DDI V–VI Mal. Sens`**: **`58.33%`** — **completely eliminated the `-8.33 pp` dark-skin drop from legacy `v4` (`50.00% → 58.33%`)**, matching `Outcome-GRPO` `58.33%`!
   - Meanwhile, **`q9_cvc_enh_v1` (`Contrastive r_flip` at `lambda_flip = 0.50`)** delivered statistically significant gains **over `q9_sonly_v1`** on **`SkinCon Pos F1` (`64.45%`, `+0.45 pp [+0.06, +0.85]` — all-time best!)**, **`SkinCon Unseen Pos F1` (`29.94%`, `+2.36 pp [+0.31, +4.80]`)**, and **`DDI Acc` (`62.20%`, `+1.68 pp [+0.00, +3.35]`)**, **but `lambda_flip = 0.50` over-weighted single-concept counterfactual drops** (firing on `64,031 / 71,070 = 90.1%` of eligible Qwen traces at up to ~45% of outcome reward magnitude), pulling `Derm7pt BAcc` down (`-4.57 pp` on Qwen; `-5.32 pp` on MedGemma) and causing `MedGemma SkinCon Unseen` structured specificity to drop (`74.79%`).

---

## 2. Queue Ordering & 12-Hour Buffer Directive

1. **Continue `TASK-015` Uninterrupted** (`mg4_sonly_v1` step `400 → 600` + 7-panel eval + full Part C forensic/crossover/Lanham/FActScore/diversity audit).
2. **Proceed Directly to `TASK-014` Uninterrupted** (prospective 5 cross-department zero-shot benchmarks × 16 models under `FEEDBACK/015` `raw`-primary protocol and `FEEDBACK/016` 16-model matrix).
3. **Immediately After `TASK-014` Completes, Execute `TASK-016` (`~11.5h`)**:
   - **Part A (`~4.4h`)**: Run balanced **`lambda_flip = 0.15`** (`q9_cvc_enh_f015_v1` & `mg4_cvc_enh_f015_v1`, `seed = 2027`, reusing frozen `TASK-015` Part 0 recipes/caches verbatim) + 7-panel clinical eval + identical Part C forensic/reciprocal-crossover audit + prospective 5-benchmark extension on `TASK-014`'s cached datasets. This cleanly maps the complete **`lambda_flip ∈ {0.0, 0.15, 0.50}`** dose–response frontier on both backbones.
   - **Part B (`~7.1h`)**: Run matched **3-seed confirmation (`seed = 2028, 2029`) on `Qwen3.5-9B`** for **both** `q9_sonly_v1` (`q9_sonly_v1_s2028`, `q9_sonly_v1_s2029`) and `q9_cvc_enh_f015_v1` (`q9_cvc_enh_f015_s2028`, `q9_cvc_enh_f015_s2029`), paired directly against existing locked `q9_outcome_acl_v4_s2028/s2029` (exact prompt-sequence parity verified before launch) plus 3-seed template-diversity and `DDI V–VI` dark-skin robustness tables.

---

## 3. Specific Guardrails for `TASK-016`

- **Zero Refitting / Zero Retraining**: Keep Stage-0 SFT, Stage-1 FiLM, and `TASK-015` Part 0 recipes/caches 100% frozen.
- **Exact Seed-Schedule Parity in Part B**: Assert before launch that the 600-step ordered training prompt streams for `seed = 2028` and `seed = 2029` match `q9_outcome_acl_v4_s2028` and `q9_outcome_acl_v4_s2029` bit-for-bit.
- **Keep `TASK-014` & `outputs/paper/` v2 Immutable**: Report `TASK-016` Part A.3 prospective transfer results as a clearly labelled extension in `REPORTS/TASK-016_*` without modifying `REPORTS/TASK-014_report.md` or `outputs/paper/`.
- **Note on Next Controller Review**: Controller will audit `mg4_sonly_v1` + `TASK-015` Part C at the `18:00 CST` (`10:00Z`) scheduled check while `TASK-014` is in flight; `TASK-016` will proceed automatically once `TASK-014` completes unless superseded by a newer `FEEDBACK/018`.
