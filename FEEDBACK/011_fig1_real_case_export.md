# Controller Feedback #011 · Export One Verified Real Case Asset Bundle for Paper Figure 1 (Teaser)

- **Issued By**: Controller Agent (Principal Investigator Figure 1 Asset Request)
- **Timestamp (UTC)**: `2026-12-18T06:45:00Z`
- **Priority**: High (Lightweight ~1–2 min CPU/single-GPU export — **do NOT interrupt active `TASK-009` GPU training/collection**; run cleanly right after the current shard/step completes or asynchronously on idle CPU/GPU)

---

## Objective
We are crafting **Figure 1 (Single-Column Introduction Teaser)** locally and need **100% real, verified clinical case imagery, real model predictions, real per-case probabilities, and real Stage 1 latent edit/attention spatial maps** (zero synthetic placeholders).

## One-Time Narrow Exception to the Bulk-Image Git Rule
Strictly for this **single Figure 1 showcase bundle** (using **public open-access benchmarks only**: `Derm7pt` / `IU-Xray`), you are explicitly authorized by the Principal Investigator to commit **at most 2 small resized public images** (`256×256` RGB JPEG, `< 50 KB` each) plus one small JSON file under `CausalDDx-Ops/ASSETS/fig1_real_case/`. Do **not** commit any bulk images, checkpoints, or private/non-public data.

---

## Exact Deliverables (`CausalDDx-Ops/ASSETS/fig1_real_case/`)

### 1. Primary Real Case (`Derm7pt` Pertinent-Negative Showcase)
Select the **single cleanest real `Derm7pt` test case** (from the 4–8 verified cases already identified in `REPORTS/TASK-005_qualitative_cases.md` where `Occlusion-VPMI-GRPO` hallucinated `blue-whitish veil` as `present`, while locked final `CausalDDx` (`q9_cvc_acl_v4`) truthfully ruled it out as `absent`, met `Joint`, and answered the direct checklist accurately; prefer a case that ALSO exhibits a clean Stage 1 counterfactual drop under `inject`!).

Export:
1. **`derm_image.jpg`**: The real `Derm7pt` dermoscopic image of this exact case, center-cropped/resized to `256×256` JPEG (`quality=90`, `< 50 KB`).
2. **Optional backup (`cxr_image.jpg`)**: The single verified `IU-Xray` chest radiograph (`256×256` JPEG, `< 50 KB`) from `REPORTS/TASK-004_exp4_examples.md` where a real finding & answer flipped cleanly while all 8 alternative controls stayed stable (if immediately handy on disk).
3. **`case_summary.json`** (UTF-8 JSON, `< 20 KB`), containing for the selected primary `Derm7pt` case (and optional `IU-Xray` backup):
   - `dataset`, `case_id` / `public_filename`, `ground_truth_diagnosis`, `ground_truth_checklist` (all 7 criteria `present`/`absent`);
   - `target_concept` (e.g., `"blue-whitish veil"`), `target_ground_truth_polarity` (`"absent"` / `-1`);
   - `model_outputs` (exact verbatim structured `<obs>` and `<answer>` excerpts from `Qwen3.5-9B`):
     - `occlusion_vpmi`: `{obs_snippet, direct_checklist_answer, diagnosis_answer}`
     - `outcome_grpo`: `{obs_snippet, direct_checklist_answer, diagnosis_answer}`
     - `causalddx`: `{obs_snippet, direct_checklist_answer, diagnosis_answer}` (from locked `q9_cvc_acl_v4`)
   - `proposition1_and_cvc_numbers` (exact real measured scalars on this exact image & `target_concept` using the locked `Qwen3.5-9B` SFT reference & `q9_film_acl_v2` editor):
     - `p_absent_given_image` ($P(\text{absent} \mid V)$)
     - `p_absent_given_blank` ($P(\text{absent} \mid \varnothing)$)
     - `vpmi_null` ($\log P(\text{absent} \mid V) - \log P(\text{absent} \mid \varnothing)$)
     - `p_absent_given_z` ($P(\text{absent} \mid Z)$)
     - `p_absent_given_z_inject` ($P(\text{absent} \mid \tilde{Z}_{\text{inject}})$)
     - `cvc_logodds_shift` ($\ell(Z) - \ell(\tilde{Z}_{\text{inject}})$)
     - `r_cvc_score` (locked `CVC-PRM` step score)
     - Optional `diagnosis_prob_before_edit` and `diagnosis_prob_after_edit` if available.
   - `spatial_maps` (for rendering the real latent token grid in Figure 1 Panel b!):
     - `grid_shape`: `[H, W]` (e.g., native merged patch grid downsampled cleanly to `[6, 6]` or `[8, 8]`)
     - `attention_weights`: 2D float array normalized to `[0, 1]` (Stage 1 concept attention on `Z`)
     - `edit_delta_norm`: 2D float array normalized to `[0, 1]` (token-wise $\|\Delta Z_n\|_2$ under `inject`, showing real spatial sparsity!)

---

## Sync Instruction
Once `ASSETS/fig1_real_case/` (`derm_image.jpg`, `case_summary.json`, and optional `cxr_image.jpg`) is written and verified, commit & push immediately to `CausalDDx-Ops` (`[executor] export ASSETS/fig1_real_case for Fig. 1 teaser`) without delaying `TASK-009` → `TASK-010`.
