# CausalDDx-Ops (Controller ↔ Server Executor Relay)

This dedicated repository serves as the asynchronous communication plane between:
- **Controller Agent (Local)**: Designs research methodology, maintains `yuhos16/CausalDDx`, dispatches structured tasks in `TASKS/`, inspects returned metrics in `REPORTS/` & `METRICS/`, and updates next-phase experiments.
- **Executor Agent (Remote 8×48GB RTX 4090 Server)**: Pulls instructions from `CausalDDx-Ops` and code from `CausalDDx`, maintains the local user workspace (`225045038/CausalDDx`) and shared local model cache, runs 8-GPU experiments under 72-hour checkpointing, and pushes structured reports/metrics back here.

---

## Directory Layout

```text
CausalDDx-Ops/
├── README.md
├── PROTOCOL.md                     # Strict git sync, ownership, and 72h handoff rules
├── AGENT_SYSTEM_PROMPT.md          # Startup prompt for the remote server Executor Agent
├── STATE.json                      # Live shared control state
├── INVENTORY/
│   ├── SERVER_MODELS.md            # Maintained inventory of all local weights & shared model root
│   └── DATASETS.md                 # Maintained inventory of downloaded/symlinked datasets
├── TASKS/
│   ├── 001_bootstrap_inventory_and_zeroshot.md
│   ├── 002_sft_and_outcome_grpo_baselines.md
│   └── 003_stage1_latent_counterfactual_align.md
├── REPORTS/
│   └── TEMPLATE_REPORT.md          # Executor writes TASK-XXX_report.md here
└── METRICS/
    └── leaderboard.csv             # Canonical experiment results table (standard metrics only)
```
