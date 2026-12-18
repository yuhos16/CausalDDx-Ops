# Controller ↔ Executor Asynchronous GitHub Protocol

## 1. File Ownership (Zero Merge Conflicts)
- **Controller-owned (read-only for Executor)**: `TASKS/*.md`, `PROTOCOL.md`, `AGENT_SYSTEM_PROMPT.md`.
- **Executor-owned (write & push by Executor)**: `REPORTS/*.md`, `INVENTORY/*.md`, `METRICS/leaderboard.csv`, `LOGS/*.txt` (tail logs <200KB only).
- **Shared state (`STATE.json`)**: Always `git pull --rebase origin main` immediately before updating and pushing `STATE.json`.

## 2. Task Lifecycle State Machine
`PENDING` → `IN_PROGRESS` → (`NEEDS_RESUME_72H` | `BLOCKED` | `COMPLETED`) → `VERIFIED` (marked by Controller)

## 3. Sync & Commit Conventions
- Controller commits: `[controller] dispatch TASK-XXX: <summary>`
- Executor heartbeat/checkpoint commits: `[executor] checkpoint TASK-XXX: step=<N> elapsed=<H>h`
- Executor completion commits: `[executor] complete TASK-XXX: <headline metric>`
- Executor blocker commits: `[executor] blocked TASK-XXX: <exact error>`

## 4. Hard Rules on Git Artifacts
- **NEVER** commit model weights, `.safetensors`, `.bin`, `.pt`, raw images, datasets, or multi-MB logs.
- Only commit Markdown reports, JSON summaries, YAML inventories, CSV metric rows, and concise stderr/stdout excerpts (<500 lines).

## 5. 72-Hour Restart & Auto-Resume Protocol
1. Wrap every training job in `python scripts/checkpoint_guard.py --run_name <run> --max_hours 70.0 -- <cmd>`.
2. When a job hits the 70h soft deadline (or finishes early), the executor immediately:
   - Verifies the latest checkpoint exists on disk;
   - Updates `STATE.json` (`status: "NEEDS_RESUME_72H"` or `"COMPLETED"`, `resume_checkpoint_path`, `last_step`);
   - Appends an update to `REPORTS/TASK-XXX_report.md`;
   - Commits & pushes `CausalDDx-Ops` (and any updated `configs/models_inventory.yaml` in `CausalDDx`).
3. After server restart, the executor pulls both repos, reads `STATE.json`, and immediately resumes the interrupted run before starting the next queued task.

## 6. Paper Writing & Camera-Ready Export Discipline (ACL 2027)
All publication-facing exports (LaTeX tables, vector figures in `outputs/paper/`, review PDFs, and manuscript text) must obey `CausalDDx/docs/PAPER_WRITING_GUIDELINES.md`:
1. **Single Best Final Method Only (No Exploration History / No Self-Version Comparisons)**: Present only the single locked final `CausalDDx` method against external/controlled baselines (`Zero-shot`, `SFT-Only`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `VALOR`, `VGRefine`) and principled single-component ablations of that same final `CausalDDx`. Never include internal version comparisons (e.g., `v6 vs v5`, `v5 vs v4`, `v4 vs v3`) or internal version tags (`v1`–`v6`, `pilot_a/b`, `TASK-00X`) in paper tables, figures, legends, or manuscript prose. Keep internal version comparisons strictly inside `REPORTS/TASK-*.md` for engineering provenance.
2. **Concise Rigorous Theory (5–6 Core Equations Max)**: Preserve rigorous theoretical grounding (Proposition 1 and core formalizations), while strictly capping the main manuscript at **5–6 core numbered display equations** total (avoid formula stacking; express auxiliary regularizers, calibration details, and standard boilerplate in concise prose or Appendix).
