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

Read the `subagents` skill (or user instructions) for the configured council
members, providers, and effort caps, and run those read-only delegates in
parallel, however many there are. Otherwise run three read-only delegates in
parallel (one flagship model from each of three different providers at high
reasoning effort, such as Claude Opus, GPT Sol, and Gemini Pro). If a named
member is unavailable, or without a named council you cannot reach three
providers, report it instead of substituting.

For code reviews or `council N`, ask each delegate for a score out of 10. Tell
them to flag low-value or redundant tests and not deduct points for missing
permanent tests on narrow fixes or UI polish when proof is provided.

## Running rounds

- Verify each delegate's findings against the code as results arrive, but do
  not edit files until all delegates finish the round.
- Fix real bugs and run fresh rounds until every delegate hits `N/10` (or is
  satisfied).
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
| GPT 6.3 Astra | 8/10 | 9/10 |
| GPT 6.1 Sol | 8/10 | 10/10 |
| Gemini 4 Neon | 7/10 | 9/10 |
```

Give every seated delegate a row, however many the council has. Write `no score`
if a delegate omits one; never invent a score.
