# TASK-001 · Bootstrap blocked

2026-12-14 06:01 UTC. Initial Ops base d895d4e. Workspace /225045038, Git 2.34.1, eight RTX 4090s reporting 49140 MiB each and 2 MiB in use. No Git HTTPS credential helper available. Code repo and docs/SERVER_RULES.md returned HTTP 404 anonymously. The initial IN_PROGRESS commit could not be published. Please confirm repository visibility and enable server read/write access to both repositories.

## Exact Git errors

```text
$ GIT_TERMINAL_PROMPT=0 git clone https://github.com/yuhos16/CausalDDx.git
Cloning into 'CausalDDx'...
fatal: could not read Username for 'https://github.com': terminal prompts disabled

$ ssh -T git@github.com
ssh: connect to host github.com port 22: Connection timed out

$ git clone ssh://git@ssh.github.com:443/yuhos16/CausalDDx.git
Cloning into 'CausalDDx'...
git@ssh.github.com: Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

$ GIT_TERMINAL_PROMPT=0 git push origin main
fatal: could not read Username for 'https://github.com': terminal prompts disabled
```

Official discovery, core tests, model downloads and guarded evaluation await code access. No metrics or checkpoints yet. TASK-002 depends on TASK-001.
