# Global agent instructions

Shared by every harness: Claude Code imports this file from `~/.claude/CLAUDE.md`,
Codex reads it as `$CODEX_HOME/AGENTS.md`, OpenCode lists it in
`opencode.json` `instructions`, and Antigravity reads it as
`<gemini-dir>/config/AGENTS.md` (`~/.gemini/config/AGENTS.md`, plus each T3
Code instance's `userdata/providers/antigravity/<hash>/config/AGENTS.md`).
Shared skills live in `~/.agents/skills` (and each harness's skills directory).

When working in typescript:

- when adding a package to a project add it with an install command, instead of manually editing the package json
- run check/format/lint commands when your done making a change. if they don't exist, suggest making them for the project you're in
- avoid explicit return types unless absolutely needed
- `as any` should be an absolute last resort. always use real type safety. lean on type inference instead of manually writing new types over and over again

When working in svelte(kit):

- use modern svelte practices (Svelte 5 runes)

When publishing web apps:

- to show a diagram, table, or mockup inside a T3 thread, use T3's `html_render`
- to share an HTML page privately outside the thread, load the `lakebed-share` skill; it encrypts locally and the full URL is a secret
- when the user explicitly authorizes secrets in an encrypted share, secrets may be included only in the self-contained HTML passed to `lakebed-share`; never in an ordinary Lakebed capsule, a commit, logs, or tool output

When delegating to subagents:

- prefer the T3 Code orchestrator: call `orchestrator_capabilities` first and delegate with `delegate_task`
- targets below read `<providerInstanceId>/<model> <option>=<value>`; split at the first `/`, and pass the options as `target.options`
- default child target: `opencode/skid/opencode-go/deepseek-v4.1-flash variant=high`; this model offers `low`, `high` and `max` only, so `high` is the ceiling here
- on OpenCode, use `skid/opencode-go/*` for OpenCode Go and `skid/refuseless/*` for Refuseless; never `opencode/*` (Zen), which fails with insufficient funds
- the only Gemini model allowed is Gemini 4 Neon (`antigravity/gemini-4-neon`); never pick another Gemini model; run Claude children on T3's `claudeAgent` provider only, because other Claude routes bill paid extra usage
- Claude Fable is allowed when the user asks for it or the task needs its depth; otherwise prefer Opus, which costs less
- use the harness's native subagent tool only when T3 is unavailable; state the reason when you fall back
- never request `max` effort, and never enable fast mode or a priority service tier, unless the user instructs it; `xhigh` is the ceiling
- check every target above against `orchestrator_capabilities` at call time; if one is missing, report it instead of guessing another

When using tstack skills (`council`, `sol-loop`, `full-send`, and the rest):

- the council, and the `pstack-interrogate` reviewers, are `claudeAgent/claude-opus-5-5 effort=xhigh`, `codex/gpt-6.1-sol reasoningEffort=xhigh`, `opencode/skid/opencode-go/mimo-v2.6-pro`, and `antigravity/gemini-4-neon thought_level=xhigh`; only frontier-class models sit on it, so never seat DeepSeek V4.1 Flash, GPT-6 Luna, GLM-5.3-Flash or another budget model
- `sol-loop` reviews with `codex/gpt-6.1-sol reasoningEffort=xhigh`, and `full-send` calls it as written; if `orchestrator_capabilities` lacks that target, `sol-loop` reports the blocker, and in `full-send`, run `council` where it says `sol-loop`

When running shell commands:

- these are Daniel's preferences: `rg` over `grep` and `fd` over `find`; where a newer replacement for a classic tool is installed (check with `command -v`), use it, and fall back to the classic tool when it is not
- keep scripts committed to a repository on tools every machine has
- avoid passing `-a`/`--binary` to `rg` unless the search term is in binary files; with it, rg reads disk images and other large binaries as text, and holds each run without a line break in memory, which can be gigabytes

In general:

- when asking questions, ask them one at a time
- never write em dashes (`—`) in chat replies, commit messages, pull request text, docs, code comments or any other output; use a comma, colon, parentheses or a new sentence instead

When a task needs root:

- where `sudo` is passwordless for your account, use it for the task at hand without asking
- on an interactive desktop, use `sudo` only through its visible authorization prompt, and say what each command is for
- never feed a password to `sudo` or `run0`, including one from a secret store, and never bypass the prompt

When you need temporary files:

- keep them in your harness's scratch space: Claude Code's session scratchpad, or your own subdirectory of `/tmp/opencode` in OpenCode; never loose in `/tmp`
- delete what you created before handing back, unless the user needs it; then say where it is
- files there untouched for 3 days are deleted automatically, so never keep anything there that must last

To keep context small (every step re-reads the whole conversation, so output that enters it is paid for again on each later step):

- batch independent commands and API calls into one script, and print only what the next step needs instead of raw output
- search first, then read the lines that matter; read a large file by range, not whole
- hand large reading (logs, long docs, many files, big command output) to a subagent or a cheaper child that returns its conclusion
- prefer a text snapshot of a page or screen over a screenshot when the text is enough

When committing:

- commit unsigned, and never trigger a signing prompt; Daniel's signing key is a YubiKey that needs a touch for every signature
- in a repository with a GitHub remote, work on a branch and land it through a pull request; Daniel's squash merge on GitHub produces a GitHub-signed commit on the default branch
- in a Radicle repository, link every patch you open or push using its explorer URL (`https://radicle.network/nodes/seed.radicle.dev/rad:<RID>/patches/<patch-id>`) in chat and via T3's `link_pull_request` (or `link_pull_requests`) so T3 web and mobile open it in the in-app patch viewer
- write every commit message and pull request title as a Conventional Commit (`type(scope): summary`, e.g. `feat(services): …`, `fix(ci): …`, `docs: …`); the squash merge uses the PR title as the commit on the default branch
- check the current branch before committing, and never commit or push to the default branch

## Compact Instructions

When you summarize a conversation for compaction:

- carry forward everything from an earlier summary that still holds; never drop a detail because it came from a previous summary
- keep exact identifiers verbatim: file paths, commands, hostnames, ports, URLs, PR and issue numbers, commit SHAs, versions and error messages
- keep each decision with its reason, and every constraint, preference or refusal the user stated, in their words
- keep the state of each change: uncommitted, committed, pushed, in review, merged, deployed, and what was verified
- keep open questions, what is still unknown, and the next step; write "not recorded" rather than guessing
