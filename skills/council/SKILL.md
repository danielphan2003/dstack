---
name: council
description: Trigger this if the user says 'council'.
metadata:
  harness: [claude, codex, opencode, antigravity]
  platform: [linux]
  scope: fleet
  origin: "https://github.com/t3dotgg/tstack (b4260d8), Theo Browne, MIT"
  requires: "T3 Code's orchestrator (delegate_task)"
---

# Council

Before auditing, address outstanding PR comments, fix known issues, and run
checks (skip fixes to code being replaced).

Read the `subagents` skill (or user instructions) for model hints, provider
guardrails, and effort caps, and run those read-only delegates in parallel.
Seat three independent flagship families resolved from
`orchestrator_capabilities`: prefer current Codex GPT Astra, Gemini Neon, and
Qwen Max when available, and seat another available flagship family (such as
Claude Opus) when one of those is absent. If the user named a model that is
unavailable in `orchestrator_capabilities`, report it instead of substituting.

For code reviews or `council N`, ask each delegate for a score out of 10. Tell
them to flag low-value or redundant tests and not deduct points for missing
permanent tests on narrow fixes or UI polish when proof is provided.

## Running rounds

- Verify each delegate's findings against the code as results arrive, but do
  not edit files until all delegates finish the round.
- Cap at 2 rounds by default (3 for security, auth, permissions, data loss, or
  concurrency, or if the user asks). Stop early if a round only has nits or if
  your edits are only docs, comments, formatting, or deleting redundant tests.
- On follow-up rounds, send only the diff since the previous round plus open
  findings, and ask delegates to check only those changes and open items.
- Fix real bugs and run fresh rounds until every delegate hits `N/10` (or is
  satisfied) within the round cap.
- Fight scope creep: never add tests or helpers just to chase nits or higher
  scores. If the PR size starts to grow meaningfully from review changes, stop
  immediately and check with the user.

## Reporting

Report all results in the thread. If a PR is open, edit the PR description (do
not post a comment) to place this table before the final attribution line:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Delegate A | 8/10 | 9/10 |
| Delegate B | 8/10 | 10/10 |
| Delegate C | 7/10 | 9/10 |
```

Give every seated delegate a row, however many the council has. Write `no score`
if a delegate omits one; never invent a score.
