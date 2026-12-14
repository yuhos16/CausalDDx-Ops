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
