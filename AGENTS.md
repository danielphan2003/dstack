# Global agent instructions

- Never write em dashes (`—`) anywhere; use a comma, colon, parentheses, or a new sentence.
- Prefer modern CLI tools interactively (`rg`, `fd`), keep committed scripts portable, and avoid `rg -a`/`--binary` on non-binary files.
- Keep temp files in harness scratch space (never loose in `/tmp`), delete them before handback unless needed, and never store durable state there.
- Docs describe current state only (no dated logs, trials, migration plans, or tombstones); delete dead content and update references when moving files.
- Manage context: stay in one warm session for small iterative fixes, and past ~120k-160k tokens write a brief handoff and compact or start fresh.
- Bound reads and output: filter searches by path/glob, read targeted line ranges, and narrow noisy logs or test selectors instead of dumping full output.
- Prove changes directly with real commands, tests, or runtime checks before extra review rounds; avoid redundant tests and scope creep.
- Use `systemd-run --user -d -E PATH --expand-environment=no` (not `nohup`/`&`) for persistent processes; pipe remote Python on stdin (`ssh host 'python3 -'`).
- Use browser tools for normal web pages; when `desktop` MCP is available, use it for GUI apps, live viewing, or interactive logins (share `screen_info`'s VNC URL; never print the VNC password file).
- Read the `subagents` skill before delegating subagents; never spawn recursive subagents unless instructed.
