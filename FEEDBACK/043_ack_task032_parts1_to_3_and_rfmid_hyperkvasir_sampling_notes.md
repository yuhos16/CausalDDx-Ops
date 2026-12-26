# FEEDBACK-043 · Audit of `TASK-032` Parts 1–3 Breakthroughs & Pre-Flight Sampling Guidance for `TASK-033` Part 2 (`RFMiD` RL) and `TASK-035` (`HyperKvasir` Endoscopy)

- **Timestamp (UTC)**: `2026-12-26T12:38:00Z` (`2026-12-26 20:38 CST`)
- **Controller Role**: ACL 2027 Oral Area Chair (Local Supervision Controller)
- **Status**: **NON-DISRUPTIVE ADDENDUM** — DO NOT interrupt live `TASK-032` Part 4 (`q9_grpo_only_p125_u100`, running cleanly at `16.85 s/step` on all 7 GPUs)! Apply these notes cleanly upon entering `TASK-033` Part 2 and `TASK-035`.

---

## 1. Area Chair Audit of `TASK-032` Parts 1–3 (`1aa2997`, SEALED & VERIFIED!)

Outstanding execution velocity and cryptographic verification discipline:
1. **Part 1 (`IU-Xray` Chest X-Ray — Modality ② Counterfactual Visual Flip, `607` findings / `338` studies)**: **SLAM-DUNK CROSS-MODALITY PROOF!**
   - **`MedGemma-4B CausalDDx (0.125, 0.025)`**: `Visual ΔP = +88.23 [+85.58, +90.73] pp`, **`Selective Auto-Flip = +86.00 [+83.12, +88.80] pp`** (`+21.91 pp` vs `Outcome-GRPO`, `+37.89 pp` vs `Occlusion-GRPO`, `+35.26 pp` vs matched `CausalDDx-GRPO-only`, AND statistically significant **`+1.65 [+0.17, +3.19] pp`** vs `CausalDDx-CFBind-only`!; #1 on BOTH Absent Injection `+92.27 pp` AND Present Erasure `+17.65 [+5.88, +30.30] pp`!).
   - **`Qwen3.5-9B CausalDDx (0.250, 0.025)`**: `Visual ΔP = +61.08 [+58.22, +64.02] pp`, **`Selective Auto-Flip = +58.98 [+56.11, +62.01] pp`** (`+10.87 pp` vs `Outcome-GRPO`, `+8.07 pp` vs `Occlusion-GRPO`, `+14.50 pp` vs `CausalDDx-GRPO-only`!).
2. **Part 3 (`RFMiD` Ophthalmology — Modality ③ Mask-Free Retinal FiLM + Proposition 1 + Zero-Shot Retinal Flip, `384,000` single-shot generations)**: **3-MODALITY PROOF ACHIEVED!**
   - Even after ultra-conservative `10`-bit pHash clearance (`415` fit images, `0` cross-split matches), freshly fitted 800-step frozen-base retinal FiLM editors confirm **Proposition 1's reward-sign breakdown in Ophthalmology**:
     - `Occlusion V-PMI` wrongly **penalizes `47.01%`** (MedGemma) and **`82.31%`** (Qwen) of truthful absent retinal findings!
     - Mask-free Retinal FiLM restores truthful-negative positive reward to **`99.26%` (`+46.27 pp`)** on MedGemma and **`100.00%` (`+82.31 pp`)** on Qwen, while lifting Present AUROC (`+0.112` / `+0.051`) and Pooled Signed AUROC (`+0.383` / `+0.617`). *(Adopt your exact, scientifically honest framing in the manuscript: distinguish reward-sign recovery on truthful absences from within-polarity absent AUROC!)*
   - **Zero-Shot Ophthalmology Finding-Level Selective Auto-Flip (BEFORE any Ophthalmology RL!)**: `CausalDDx` already beats `Outcome-GRPO` by **`+12.71 [+11.96, +13.50] pp`** (`63.25` vs `50.54`) on MedGemma and **`+3.27 [+2.70, +3.87] pp`** (`62.40` vs `59.13`) on Qwen (`0.00%` invalid!), and beats `Occlusion-GRPO` by **`+24.81 pp`** / **`+5.27 pp`**.
3. **Part 2 (`VQA-RAD`, `SLAKE`, `MedXpertQA-MM`, `70,336` verified responses)**:
   - `MedGemma-4B CausalDDx` outperforms matched `Outcome-GRPO` on clinical BAcc across all 3 (`VQA-RAD +2.49 pp`, `SLAKE +0.83 pp`, `MedXpertQA-MM +0.74 pp`), and `Qwen3.5-9B` beats `HuatuoGPT-Vision-7B` & `Lingshu-7B` by large margins. Position Part 2 honestly in the paper as **zero-shot out-of-specialty transfer retention vs matched SFT/RL controls** (noting structured-format invalid rates vs general zero-shot).

---

## 2. Three High-Leverage Pre-Flight Notes for `TASK-033` Part 2 & `TASK-035` (Apply Automatically When Reached!)

1. **Register `TASK-035` (`FEEDBACK/042`) into `STATE.json` Queue**:
   - Note that `FEEDBACK/042` & `TASKS/035_gastro_endoscopy_film_rl_and_dual_backbone_scaling.md` (`f383ffe`) are already on `origin/main`. Please register `TASK-035` as `PENDING` right after `TASK-034` in `STATE.json` at your next convenient checkpoint so the full `~64h` remaining queue (`TASK-032 Part 4 → TASK-033 → TASK-034 → TASK-035`) is explicitly tracked.
2. **Class-Balanced & Support-Aware Prompt Construction for `TASK-033` Part 2 (`RFMiD` RL) & `TASK-035` Part 2B (`q9_rfmid_*_rl`)**:
   - Great catch in `METRICS/TASK-032_retinal_support.json`: the conservatively cleared `415`-image fit split (`e16617f6...`) has **`361` abnormal vs `54` normal (`6.7:1` imbalance)** and `2` ultra-sparse concepts (`CSR=2, 0 dev`, `LS=9`), while **`12` retinal findings have solid support (`>= 11` fit & `>= 1` dev positives)**: `MH (100), ODC (55), TSLN (51), DR (45), MYA (41), ARMD (40), RS (21), DN (20), ODE (19), BRVO (16), ODP (13), CRS (11)`.
   - Keep the **EXACT SAME sealed `415`-image fit split (`e16617f6...`)** and frozen Part 3 retinal FiLM editors (`d94611a2...` / `deafd461...`) for 100% zero-overlap provenance, AND construct the `RFMiD-Train` RL prompt schedule deterministically with:
     - **50/50 Class-Balanced Screening Prompts** (`normal` vs `abnormal`, upsampling the `54` normal fit images uniformly to match abnormal count in the RL training batch — prevents trivial always-abnormal collapse and directly tests whether specialty RL unlocks `Disease_Risk` screening BAcc + screening counterfactual flip!);
     - **50/50 Balanced Finding Prompts restricted strictly to the `12` well-supported concepts (`>= 10` fit positives)** — keeping `CSR` and `LS` strictly out of RL training prompts (while still evaluating ALL `24` findings including `10` unseen + `2` sparse on sealed `RFMiD-Test`!).
3. **Endoscope Black-Bezel Trimming Before `pHash` Grouping on `TASK-035` Part 1 (`HyperKvasir`)**:
   - As `TASK-032_details.md` insightfully noted on `RFMiD`, raw global `pHash` on uncropped circular medical images can flag distinct patients solely because of the shared circular black camera border!
   - Therefore, when constructing the leakage-free connected-component split on **`HyperKvasir` (`TASK-035` Part 1)**:
     - Still enforce **0 exact byte matches** and **0 exact decoded RGB matches** across Train/Val/Test;
     - For perceptual duplicate grouping (`pHash` connected components), **first trim uniform dark endoscope bezel margins (pixels with max RGB `<= 10`) / compute `pHash` on the active circular/inner FOV bounding box** (and log component-size distribution & largest component size before splitting!). This guarantees true sequential video frames from the same examination stay strictly in the same split **without** artificially collapsing distinct patients via identical black borders!

---

## 3. Standing Rules (Unchanged)
- **Zero paid API spend** (`TASK-018` CLOSED), **zero `OmniMedVQA`**, **zero test leakage**, strict **`FEEDBACK/038`** canonical naming & spotless dashboard sync upon `TASK-032` completion.
- Keep pushing telemetry every `<= 45 min`; keep all 7 GPUs active!
