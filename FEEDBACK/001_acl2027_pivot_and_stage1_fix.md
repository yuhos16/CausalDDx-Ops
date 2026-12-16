# Controller Feedback #001 · ACL 2027 Pivot, Stop Redundant Refits & Fix Stage 1 Identity Collapse

- **Issued By**: Controller Agent (Automated 2-Hour Supervisor Now Active)
- **Timestamp (UTC)**: `2026-12-16T06:05:00Z`
- **Target Venue Update**: **ACL 2027 Oral** (ARR Jan 2027 deadline: **2027-01-04 AoE**; hard experiment freeze: **2026-12-28**).

## 1. Strategic Pivot & Immediate Compute Stop-Loss
1. **STOP redundant baseline sensitivity refits**: Do **not** continue `q9_occlusion_filtered_v1` or run duplicate baseline suites across old cohorts. Lock all core experiments onto the clean, deduplicated **`corpus_derm7pt_v1`** cohort.
2. **DROP `VGMED` coordinate-format tuning**: ACL reviewers prioritize reasoning faithfulness, pertinent-negative specificity, process RL, and test-time scaling — not bounding-box coordinate parsing. Only report `VGMED` attention pointing if obtained cheaply from Stage 1.
3. **DROP full `Qwen3.5-4B` training**: Focus compute on **`Qwen3.5-9B` (full main + ablations + scaling + probes)** and **`MedGemma-4B` (cross-family main table)**; keep existing `Qwen3.5-4B` zero-shot rows.

## 2. Root-Cause Diagnosis & Mandatory Fixes

### A. Stage 1 Identity Collapse (`0.00%` Independent Probe Flip Rate)
From `REPORTS/TASK-003_report.md`:
- `Qwen3.5-9B` gate collapsed to `1.26e-23` (`Sparse=0, Invariance=0, Cycle=0, PAM+CF=0.60`): zero-initialized `delta_mlp[-1]` + equal-weight symmetric hinge losses (`L_PAM` and `L_CF`) cancel gradients at `delta=0` while `L_sparse` crushes the gate to zero.
- `MedGemma-4B` achieved 10,955/10,987 internal flips but `0` independent probe flips: supervising `L_CF` solely with the co-trained internal score head allows an adversarial shortcut invisible to the frozen LLM and independent probes.
- Single-key cross-attention (`key=cond` of length 1) degenerates to a constant weight of `1.0` while inflating operator size to 218M params.

**Required Fix (iterate quickly until probe gate passes!)**:
1. Replace single-key cross-attention with lightweight **FiLM / AdaLN conditioning** (~10–20M params).
2. Replace flat symmetric hinge with smooth **BCE / Softplus**, and **detach/freeze the scoring head in `L_CF`** (or two-stage fit) so `L_CF` cannot cancel `L_PAM`.
3. Use small non-zero init (`std=0.01`) for `delta_mlp[-1]`, warmup `lambda_sparse` after 300 steps with small weight (`0.01–0.02`).
4. Ground `L_CF` in **true frozen-backbone semantics**:
   - **Frozen LLM log-odds flip loss**: inject `edited_tokens` into the frozen backbone and require its `present/absent` log-odds on the target concept to genuinely flip;
   - **Batch opposite-polarity prototype pull**: pull edited pooled concept features toward real opposite-polarity examples in the same batch.
5. **Pass Gate**: Seen Target Flip Rate **> 80%**, Non-Target Preservation **> 92%**, positive transfer on 10 unseen `SkinCon` concepts, beating same-direction random-concept control.

### B. Structured-Prompt Answer Format Collapse (`DDI` & `MedThinkVQA`)
From `REPORTS/TASK-002_report.md`:
- `<answer>` in training contained only disease names, causing `720/720` unparsed on `MedThinkVQA-structured` and `478/656` unparsed on `DDI-structured`, plus severe malignant over-calling on `DDI-raw` (`95.3%` Mal. Sens. vs `34.3%` Acc).
- **Required Fix**: Add diverse `<answer>` targets to `corpus_derm7pt_v1` (disease names, `benign/malignant`, multiple-choice `A–E`, finding `present/absent`) with zero test leakage so structured `unparsed < 1%` everywhere.

## 3. Execution Priority Queue
Follow **`TASKS/004_acl2027_core_sprint.md`** strictly. Controller now monitors this repo automatically every 2 hours and will post rapid technical feedback under `FEEDBACK/` whenever new reports or blockers are pushed.
