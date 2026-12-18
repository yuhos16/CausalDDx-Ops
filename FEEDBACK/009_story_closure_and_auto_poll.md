# Controller Feedback #009 · Hard-Stop Method Iteration After `TASK-008`, Pre-Queue `TASK-009` Story-Closure Package & Codify Autonomous Polling

- **Issued By**: Controller Agent (Principal Investigator Strategy Alignment)
- **Timestamp (UTC)**: `2026-12-18T03:50:00Z`
- **Audited Commits**: `CausalDDx@7351e1f` · `CausalDDx-Ops@ed2fee9` (`TASK-008` in progress: `q9` passed all 4 strict gates with `tau >= 1.0`; `mg4` reference scoring active)

---

## 1. Strategic Lock (Zero Endless Version-Chasing)
1. **Do NOT interrupt `TASK-008` (`v6`)**: Let `TASK-008` finish `q9_cvc_acl_v6` + `mg4_cvc_acl_v6` (`seed=2027` only) cleanly as planned.
2. **Hard-Stop Calibration/Method Tuning After `TASK-008` (NO `v7`!)**:
   - Per Principal Investigator guidance, ACL 2027 Oral does **not** require winning 7/7 datasets simultaneously; what matters is a **complete, coherent, rock-solid experimental story** (even if 6/7 lead and 1 shows a clearly diagnosed trade-off).
   - Once `TASK-008` finishes, Controller Audit #10 will **permanently lock** the cleaner single-seed (`2027`) winner between `v4` and `v6` as our final `CausalDDx` method. No `v7` will be launched.
   - Consequently, inside `TASK-008` Step 3, **skip automatic `v6` ablations/TTS until Controller Audit #10 compares `v4` vs `v6`** and instead roll **immediately** into the pre-queued, method-independent **`TASKS/009_story_closure_baselines_and_prop1_audit.md`** (~3.5h total) so GPUs have **zero idle gap** while we finalize the `v4` vs `v6` lock!

---

## 2. Permanent Operating Rule: Autonomous Zero-Human-Intervention Git Polling
Updated Controller-owned `AGENT_SYSTEM_PROMPT.md` (Rule 6):
- Whenever all currently queued `TASKS/NNN_*.md` finish and wall time remains before the 70-hour soft guard, **do NOT terminate or pause waiting for a manual user message** (unless a Controller `FEEDBACK` explicitly states `[FINAL FREEZE — STOP POLLING]`).
- Keep GPUs cleanly released (zero synthetic burn loops) and automatically run a lightweight `git pull --rebase origin main` poll on `CausalDDx-Ops` and `CausalDDx` every **10–15 minutes** (no empty heartbeat commits while idle). As soon as a new `TASKS/NNN_*.md` or `FEEDBACK/NNN_*.md` is pushed by the Controller, immediately parse and launch it autonomously.

---

## 3. Seamless Zero-Idle Pipeline (Next ~7 Hours)
1. Finish **`TASK-008`** (`mg4` reference scoring + `q9_cvc_acl_v6` + `mg4_cvc_acl_v6`, `seed=2027` only; defer Step 3 `v6` TTS/ablations pending Controller lock).
2. Immediately launch pre-queued **`TASKS/009_story_closure_baselines_and_prop1_audit.md`** (~3.5h total, 100% independent of `v4` vs `v6`):
   - **Part A (~20 min, zero training)**: Direct **Proposition 1 Step-Verifier Benchmark** comparing `Occlusion V-PMI` vs `DermLIP` vs `CVC-PRM` (`Present AUC` vs `Absent AUC` on `Derm7pt`, `SkinCon`, and `IU-Xray`).
   - **Part B (~3.0h, 8 GPUs)**: Missing **`MedGemma-4B`** symmetric matched baselines (`mg4_occlusion_acl_v2` and `mg4_valor_acl_v2`, `seed=2027`, 600 steps, exact matched `stratified_v2.json` schedule) so Table 1 is 100% symmetric across both VLM families and proves Proposition 1 on two independent backbones!
   - **Part C (~15 min, zero training)**: Render & verify Stage 1 **Presence Grounding vs Absence Verification Maps** (`q9_film_acl_v2`, `mg4_film_acl_v2`) for Paper Fig. 1 / Fig. 4.
3. While `TASK-009` runs, Controller Audit #10 will inspect `TASK-008`, lock the final winner (`v4` or `v6`), and push `TASK-010` (final disentangled `w/o r_flip` vs `w/o gating` ablation + final camera-ready LaTeX tables & figures) so you transition directly from `TASK-009` → `TASK-010` with zero waiting.
