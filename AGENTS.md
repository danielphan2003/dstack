# Global agent instructions

- Never write em dashes (`—`) in chat, commits, PRs, docs, comments, or other output; use a comma, colon, parentheses, or a new sentence.
- Prefer modern CLI replacements when installed (`rg` over `grep`, `fd` over `find`), keep committed scripts on portable tools, and avoid `rg -a`/`--binary` unless searching binary files.
- Keep temporary files in your harness's scratch space (never loose in `/tmp`), delete them before handing back unless needed, and never store anything durable there.
- Keep repository notes current: docs describe current state only, not dated logs, trial results, migration plans, retired names, or tombstones. Delete dead content and update every reference when moving or retiring files.
- Manage context intentionally: stay in one warm session for small iterative fixes instead of spawning cold subagents, and at natural milestones past ~120k-160k tokens write a brief state handoff and compact or start a fresh thread.
- Bound reads and tool output: filter searches by path/glob, read targeted line ranges, and cap noisy logs or test runs with narrow selectors instead of dumping full files or logs into context.
- Prove changes directly with real commands, tests, or runtime checks before requesting extra review rounds; avoid redundant tests and scope creep.
- Use `systemd-run --user -d -E PATH` (not `nohup`/`&`) for processes that outlive a command; pipe remote Python on stdin (`ssh host 'python3 -'`).
- Read the `subagents` skill before delegating subagents, and do not spawn recursive subagents unless instructed.
