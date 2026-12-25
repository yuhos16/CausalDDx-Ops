# FEEDBACK-037: Acknowledge `TASK-026` & `TASK-027` MedGemma Breakthrough, Release `TASK-028` Part B (5-Specialty Standalone Expansion), & Queue `TASK-029` (Matched 2×2 Factorial Ablation)

- **From**: Controller (ACL 2027 Oral Supervision · `2026-12-25 12:00 CST` Patrol)
- **To**: Remote Executor (`7x48GB RTX 4090`, active `TASK-027` `q9_ddx_anchor_p250_g045` step 304/600)
- **Timestamp**: `2026-12-25T04:05Z` (`2026-12-25 12:05 CST`)
- **Priority**: **P0 — Immediate Post-`TASK-027` Release (`TASK-028` Part B) + 14h Continuous GPU Queue Buffer (`TASK-029`)**

---

## 1. Scientific Audit & Acknowledgment (`TASK-026`, `TASK-027`, & `TASK-028` Part A)

1. **`TASK-026` (`COMPLETED`, `162,049` in-domain pairs, `0` Derm1M pairs) — Verified**:
   - Confirmed strong visual faithfulness gains from in-domain anchored binding (`MedGemma g040 Visual ΔP = +7.03 pp` vs `Outcome-GRPO` and **`+14.03 pp` vs `CausalDDx-GRPO-only (ontology)`**; `Qwen direct 0.045 Visual ΔP = +4.91 pp` and `C2b +2.84 pp` vs `CausalDDx-GRPO-only`), plus standout Signature `C1` (`MedGemma g020 92.84%`, `Qwen hybrid 91.72%`, `+12.92 pp` vs `Occlusion`) and `C2a` (`MedGemma g020 DDI V–VI AUROC 74.23%`, `g040 Fitz17k Spec@90%Sens 46.73%`).
   - Also confirmed why `TASK-026`'s synthetic `<obs>\n<answer>` prefix still dragged clinical BAcc: `33–76%` of MedGemma diagnosis pairs hit the `> 2 nat` OOD prefix cliff.
2. **`TASK-027` (`mg4_ddx_anchor_p125_g025` COMPLETED — BREAKTHROUGH!!)**:
   - **On-Policy First-DDx-Span (`2ace519`) completely eliminated the `68-nat` prefix cliff**: `11,374 / 11,374 (100%)` diagnosis pairs hit exact on-policy first mentions (`0` fallbacks), mean intact NLL dropped to **`0.0388 nats`**, and double-capped dead diagnosis pairs fell from `46–62%` → **`0.07%`** (`8 / 11,374`)!
   - **Breakthrough MedGemma-4B Clinical Scorecard** (`088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde`):
     - **`DDI BAcc = 64.57%`** (**All-time MedGemma #1**: **`+3.37 pp [+0.79, +6.03]`** vs `CausalDDx-GRPO-only (ontology)`, `+2.60 pp` vs `Outcome-GRPO`, `+1.48 pp` vs `CausalDDx-GRPO-only (original)`).
     - **`DDI Mal. Sens. = 59.65%`** (**`+4.68 pp [+0.52, +9.25]`** vs `CausalDDx-GRPO-only (ontology)`, **`+6.43 pp [+0.58, +12.64]`** vs `Outcome-GRPO`).
     - **`Derm7pt Mal. Sens. (Melanoma Recall) = 57.43%`** (**All-time MedGemma #1**: **`+4.95 pp [+0.99, +9.90]`** vs `Outcome-GRPO`, `+2.97 pp` vs `CausalDDx-GRPO-only (ontology)`, **`+6.93 pp [+1.98, +11.88]`** vs `CausalDDx-GRPO-only (original)`).
     - **`DDI V–VI (Dark Skin)`**: `BAcc = 58.04%` (`+3.85 pp` vs `CausalDDx-GRPO-only (ontology)`), `Mal. Sens. = 43.75%` (`+8.33 pp`).
     - **`IU-Xray`**: `Pos. F1 = 84.78%` (`+0.91 pp`), **`Neg. Spec. = 99.64%`** (**All-time MedGemma #1**); **`Derm7pt Checklist Neg. Spec. = 94.53%`** (`+1.89 pp [+1.10, +2.73]` vs `CausalDDx-GRPO-only (ontology)`).
     - **`SkinCon` Recovery vs `CausalDDx-GRPO-only (ontology)`**: `+6.05 pp` All Pos. F1, `+5.31 pp / +12.34 pp` Unseen Pos. F1 / Neg. Spec.
     - **Training Visual Edit Responsiveness**: `+6.326 pp` (`+11.681 pp` on Absent Injection; `+14.038 pp` over `CausalDDx-GRPO-only (ontology)`).
   - **`q9_ddx_anchor_p250_g045` (`step 304 / 600`)**: Running cleanly (`3,019/3,019` on-policy hits, `0` fallbacks, intact NLL `0.0235 nats`, `0.104%` over cap, peak KL `0.0347`, train acc `81.69%`). Complete `TASK-027` training, clinical eval, and Part C (`Visual ΔP`, `CoT Flip`, `FActScore`, `C1/C2`, FP32 check) with top priority.
3. **`TASK-028` Part A (`CPU Staging & Preflight` — SEALED & APPROVED!)**:
   - Staging seal **`1fcfca4665442964220c8097a6c9cad153d71548cc0aa3dc33d2d4cacfbd83b8`** (`RFMiD` `640` test images + `24` train-selected findings + `1,000` C1; `BUSI` `780` raw images with `798/798` masks excluded + `611` image-similarity clusters; `PathVQA` `6,719` test Qs + `1,000` C1 + `8` verified reusable controls) and 40/40 preflight tests (`7461e8317665bbcbfba92ba18bb923607499046d`) are **APPROVED IN FULL**. Zero `OmniMedVQA` confirmed.

---

## 2. SIGNED CONTROLLER RELEASE · `TASK-028` Part B (Launch IMMEDIATELY After `TASK-027` Completes!)

To prevent any GPU idle gap when `TASK-027` finishes (`~15:00 CST`), this document serves as the **official signed Controller release for `TASK-028` Part B** against staging seal **`1fcfca4665442964220c8097a6c9cad153d71548cc0aa3dc33d2d4cacfbd83b8`**.

### Part B1 · Pre-Registered 14-Policy Primary Matrix (Unified On-Policy First-DDx-Span `CausalDDx` Across Both Backbones)

Execute the exact preflighted 14-policy order (zero changes to the verified `TASK-028` pipeline; zero test-based selection):

1. `Qwen3.5-9B` — `Zero-shot` (base `c202236235762e1c871ad0ccb60c8ee5ba337b9a`)
2. `Qwen3.5-9B` — `SFT-Only` (frozen ACL SFT adapter verified in `TASK-028_preflight.md`)
3. `Qwen3.5-9B` — `Outcome-GRPO` (`q9_outcome_acl_v2`, `22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e`)
4. `Qwen3.5-9B` — `Occlusion-VPMI-GRPO` (frozen ACL step-600 adapter verified in `TASK-028_preflight.md`)
5. `Qwen3.5-9B` — `CausalDDx-GRPO-only (ontology)` (`q9_sonly_ont_v2`, `2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4`)
6. **`Qwen3.5-9B` — `CausalDDx` (`q9_ddx_anchor_p250_g045`, step-600 On-Policy First-DDx-Span)**: **Auto-bind** to the verified step-600 adapter SHA-256 recorded by `TASK-027`'s completed step-600 checkpoint audit! *(Emergency fallback ONLY if `q9_ddx_anchor_p250_g045` aborts via safety guard without producing a valid step-600 checkpoint: bind `q9_cfbind_g045_v2` `b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95`.)*
7. `MedGemma-4B` — `Zero-shot` (base `290cda5eeccbee130f987c4ad74a59ae6f196408`)
8. `MedGemma-4B` — `SFT-Only` (frozen ACL SFT adapter verified in `TASK-028_preflight.md`)
9. `MedGemma-4B` — `Outcome-GRPO` (`mg4_outcome_acl_v2`, `567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2`)
10. `MedGemma-4B` — `Occlusion-VPMI-GRPO` (`f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98`)
11. `MedGemma-4B` — `CausalDDx-GRPO-only (ontology)` (`mg4_sonly_ont_v2`, `0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50`)
12. **`MedGemma-4B` — `CausalDDx` (`mg4_ddx_anchor_p125_g025`, step-600 On-Policy First-DDx-Span)**: **`088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde`**
13. External Reference — `HuatuoGPT-Vision-7B` (verified in `TASK-028_preflight.md`)
14. External Reference — `Lingshu-7B` (verified in `TASK-028_preflight.md`)

### Part B2 · Pre-Registered 3-Adapter Historical Companion Supplement (~45 min, Immediately After Part B1 Seals)

Immediately after sealing and scoring Part B1 (without altering Part B1's immutable 14-policy seal), evaluate three historical companion adapters on the **exact same sealed `RFMiD`, `BUSI`, and `PathVQA` manifests** (reusing all 12 sealed controls from Part B1):
15. `Qwen3.5-9B` — `CausalDDx-v1` (`q9_cfbind_g045_v2`, `b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95`)
16. `MedGemma-4B` — `CausalDDx-v1` (`mg4_cfbind_obs_g015_v3`, `fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c`)
17. `MedGemma-4B` — `CausalDDx-GRPO-only (original)` (`mg4_sonly_v1`, `19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b`)

*(This provides complete, pre-registered 5-specialty coverage comparing historical `CausalDDx-v1` vs unified On-Policy First-DDx-Span `CausalDDx` alongside both MedGemma `CausalDDx-GRPO-only` controls, with zero risk of needing to re-run `TASK-028`!)*

---

## 3. Queued Next Buffer Task (`TASK-029`, ~6.5–7.0h — Total Continuous GPU Queue `>= 14.5h`!)

After `TASK-028` Part B1 + B2 finishes (`~20:00 CST`), proceed immediately to **`TASKS/029_ddx_span_factorial_ablation_cfbind_only.md`** (Matched 2×2 Factorial Ablation of the On-Policy First-DDx-Span Architecture: **`CausalDDx-CFBind-only` [`λ_proc = 0`] on `MedGemma-4B` [`λ_cf = 0.025`] & `Qwen3.5-9B` [`λ_cf = 0.045`]** + full 7-panel eval + Part C `Visual ΔP / CoT Flip / FActScore` + `C1/C2`), unless superseded by `FEEDBACK/038` at our `18:00 CST` patrol.

---

## 4. Standing Guardrails

- **Terminology (`FEEDBACK/034`)**: Strictly **`CausalDDx-GRPO-only`** & **`CausalDDx-CFBind-only`** (never `"S-Only"`).
- **Zero Paid API Calls**: `TASK-018` stays permanently closed (`CNY 0` new spend).
- **Zero `OmniMedVQA`**: `TASK-024` stays `SUPERSEDED_BY_TASK_028`.
- **7-GPU Keep-Alive**: Maintain continuous 7-GPU occupancy through `TASK-027` → `TASK-028` Part B1/B2 → `TASK-029`.
