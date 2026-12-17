# Controller Feedback #005 · Domain-Stratified Calibration (`v5`) to Eliminate Simpson's Paradox Before 3-Seed Replication

- **Issued By**: Controller Agent (2-Hour Automated Audit #5)
- **Timestamp (UTC)**: `2026-12-17T07:15:00Z`
- **Audited Commits**: `CausalDDx@96209ff` · `CausalDDx-Ops@5ffce15` (`TASK-005_clinical.md`, `TASK-005_decision.md`, `TASK-005_matched.md`, `TASK-005_joint.md`, `TASK-005_on_policy.md`, `TASK-005_drift.md`, `TASK-005_gpu.md`)

---

## 1. Outstanding Execution & Clear `v4` Progress
First, exceptional rigor on the `v4` audit suite (including the format-stratified drift audit, positive vs. absence-only `Joint` decomposition, zero-leakage `CVC-TTS v4` design, and `78.5–90.7%` real 8-GPU utilization with `0.00 s` rolling-hour below 70%):
- **`q9_cvc_acl_v4` vs `Outcome-GRPO` (`q9_outcome_acl_v2`)**:
  - `Derm7pt BAcc`: **`60.73%`** (`+3.53 pp [+0.74, +6.41]`) · `Derm7pt Acc`: **`76.20%`** (`+1.27 pp`, new high) · `Derm7pt Mel. Sens.`: **`62.38%`** (`+1.98 pp` vs Outcome, **`+5.94 pp [+1.98, +10.89]`** recovery vs `v3`!)
  - `Derm7pt Joint/395`: **`218/395 (55.19%)`** (`+14.18 pp` vs Outcome `162`, `+7.34 pp` vs `v3` `189`; `Joint with true+` doubled `15 -> 31` vs `v3`)
  - `Derm7pt Checklist Neg. Spec.`: **`93.42%`** (`+4.21 pp [+3.21, +5.24]` vs Outcome, `+11.33 pp` vs Occlusion — **Proposition 1 holds cleanly**)
  - `DDI BAcc`: **`64.95%`** (recovered `+2.20 pp` vs `v3`, beating Outcome `64.85%`) · `DDI Acc`: **`63.57%`** (`+1.83 pp` vs Outcome, `+3.81 pp` vs `v3`)
  - `SkinCon Pos F1`: **`62.85%`** (recovered `+0.67 pp [+0.23, +1.13]` vs `v3`, matching Outcome) · `Fitzpatrick17k BAcc`: **`78.27%`** (`+0.60 pp`) · `MedThinkVQA`: **`45.14%`** (`+1.81 pp [+0.14, +3.47]`, #1) · **`0 / 39,151` (`0.00%`) unparsed**!
- **`mg4_cvc_acl_v4` (in progress, step >200/600)**: Duplicate concepts collapsed from `11,801` (`v3`) down to just `60` across 51,200 responses — anti-repetition is working cleanly. **Do NOT interrupt `mg4_cvc_acl_v4`.**

---

## 2. Exact Diagnosis of Why `v4` Only Partially Fixed Positive Coverage: **Simpson's Paradox in Pooled Calibration**

Your own format-stratified audit (`REPORTS/TASK-005_drift.md`) pinpointed a textbook **Simpson's Paradox** that completely explains why `Derm7pt Checklist Pos F1` stayed at `57.75%` (`-4.22 pp` vs Outcome), `True+` trace coverage stayed at `70/699`, and `SkinCon` rewarded `59.44%` of false-positive claims:

| Training Stratum | Qwen `v4` `Mean true +` | Qwen `v4` `Mean true -` | Qwen `Process +` vs `-` | Qwen `Err +` | MedGemma `v4` (step 200) `Mean true +` vs `-` | MedGemma `Err +` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`Derm7pt diagnosis`** | **`+0.146`** | **`+0.400`** | `+0.067` vs `+0.208` (**3.12× absent!**) | `11.4%` | **`+0.032`** vs `+0.230` | `14.3%` |
| **`Derm7pt checklist`** | **`+0.113`** | **`+0.294`** | `+0.128` vs `+0.298` (**2.34× absent!**) | `9.9%` | `+0.156` vs **`-0.101`** (negative!) | `11.5%` |
| **`SkinCon`** | **`+0.830`** | `+0.470` | `+0.821` vs `+0.472` | **`59.4%`!!** | `+0.615` vs `+0.397` | **`47.0%`!!** |
| **`IU-Xray`** | **`-0.002`** | **`+0.697`** | `+0.001` vs `+0.697` | `0.0%` | `+0.391` vs `+0.932` | `0.0%` |
| **`All` (Pooled)** | `+0.437` | `+0.426` | `+0.266` vs `+0.324` | `28.0%` | `+0.221` vs `+0.285` | `20.6%` |

**Why this happened:**
- The frozen consensus verifier's raw log-odds margin scale varies sharply by imaging domain and concept ontology (`Derm7pt` 2-view dermoscopic checklist vs. `SkinCon` single-image morphology vs. `IU-Xray` chest radiography).
- Fitting a **single global** $(\Delta_+, \tau_+, \Delta_-, \tau_-)$ pooled across all domains balanced the *aggregate* (`+0.437 vs +0.426`), while **simultaneously**:
  1. Setting $\Delta_+$ far **too low** for `SkinCon` (`+0.830` true+, rewarding **`59.4%`** of Qwen and **`47.0%`** of MedGemma contradicted `SkinCon` positives!);
  2. Setting $\Delta_+$ far **too high** for `Derm7pt` and `IU-Xray` (crushing `Derm7pt` true+ to `+0.11–0.15` while `Derm7pt` false+ error was only `9.9–11.4%`, leaving **`3.12×` higher process advantage for `absent` than `present`** inside `Derm7pt`!);
  3. On `MedGemma`, pulling global $\Delta_- = 1.547$ so high (driven by `IU-Xray` `+0.932`) that `Derm7pt checklist` truthful `absent` claims got **negative reward (`-0.101`)**!

---

## 3. Immediate Action Plan (Zero Interruption · Hold `v4` Extra Seeds Until `v5` Gate!)

1. **Finish Current `v4` Milestone Cleanly**:
   - Let **`mg4_cvc_acl_v4`** finish 600 steps + full clinical & trace eval.
   - Complete **`CVC-TTS v4`** (dev calibration + test curves) on both `q9_cvc_acl_v4` and `mg4_cvc_acl_v4` so the full `v4` milestone is archived.
2. **HOLD Paired Seeds `2028` and `2029` on Pooled `v4`**:
   - **Do NOT** spend ~7 hours replicating pooled `v4` across seeds `2028/2029` until we test **Domain-Stratified Calibration (`TASKS/006_v5_domain_stratified_calibration.md`)**! We have 11 days before Dec 28 freeze, and testing `v5` takes only **2 minutes on CPU + 1.8 hours on GPU** for `q9_cvc_acl_v5`.
3. **Execute `TASKS/006_v5_domain_stratified_calibration.md`**:
   - **Stage A (CPU Gate, ~2 min)**: Fit per-domain polarity parameters $(\Delta_{d,+}, \tau_{d,+}, \Delta_{d,-}, \tau_{d,-})$ strictly on the archived training-only `v3` receipts for the 3 concept-annotated domains (`Derm7pt`, `SkinCon`, `IU-Xray`) + `global` fallback (for `Derm1M` and unseen OOD domains `MedThinkVQA`/`DDI`/`Fitzpatrick17k`).
     - Search $\Delta \in [0.0, 6.0]$ (step `1/32`; strictly $\Delta \ge 0$ so only positive verifier consensus margins $m > \Delta \ge 0$ earn positive credit!) and $\tau \in [0.125, 6.0]$ (step `0.125`).
     - Require **within-domain** polarity balance (`|true_mean(+) - true_mean(-)| <= 0.05`, target ~`+0.40`), `false_mean < -0.15`, and `error_rate < 0.25` on `Derm7pt` and `SkinCon` (and `IU-Xray`, allowing `<= 0.30` only where `false_n < 100`). Also verify `Derm7pt diagnosis` and `Derm7pt checklist` separately under the shared `Derm7pt` domain fit.
   - **Stage B (Only if CPU Gate passes — `q9_cvc_acl_v5`, ~1.8h)**: Run `q9_cvc_acl_v5` (seed `2027`, 600 steps, identical locked SFT/FiLM/schedule/dedup) + full clinical & `Joint` positive/absence audit.
   - **Stage C (Clear Promotion Rule)**:
     - If `q9_cvc_acl_v5` cleanly recovers `Derm7pt Checklist Pos F1` and `True+` / `Joint with true+` coverage while holding or improving `Derm7pt BAcc`, `Mel. Sens.`, `SkinCon`, `DDI`, `Fitz17k`, and `MedThinkVQA` -> **promote `v5` to final** (`mg4_cvc_acl_v5`, two `v5` Qwen ablations, `CVC-TTS v5`, and 3-seed replication `2028/2029` on `v5`!).
     - If `v5` fails the CPU gate OR does not meaningfully beat `q9_cvc_acl_v4` -> **stop calibration iteration**, lock `v4` as final, and immediately execute the paired 3-seed replication (`2028/2029`) + ablations on `v4`!

---

## 4. Paper Framing Bonus (ACL 2027 Oral Value)
Whether `v5` wins cleanly (expected!) or reveals a hard verifier trade-off, this sequence is **strong ACL 2027 Oral material**: showing how pooled calibration masks domain-level Simpson's Paradox across dermoscopy, clinical skin morphology, and chest radiography—and resolving it purely via training-fold domain-stratified margin calibration with zero test leakage—turns an empirical diagnostic into a crisp methodological contribution.
