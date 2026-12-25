---
name: subagents
description: >-
  Use before delegating subagents, and for council, sol-loop, or
  pstack-interrogate model hints and guardrails.
license: MIT
metadata:
  harness: [claude, codex, opencode, antigravity]
  platform: [linux]
  scope: fleet
  origin: "local"
  requires: "T3 Code's orchestrator (delegate_task)"
---

# Subagent Delegation and Model Hints

## When to delegate

- Stay in the current warm session when the relevant context is already loaded; do not spawn a subagent just to read a file or two.
- Delegate when independent investigation, parallelism, worktree isolation, or specialized model capabilities justify another session.
- Keep child briefs compact (goal, exact paths or diff base, constraints, expected output) and tell children not to spawn further subagents unless instructed.

## Picking models dynamically

Resolve capability and family hints against `orchestrator_capabilities` at call time rather than hardcoding model version numbers (use `search` if a model is omitted from the short list). Pick the newest available generation in the matching family.

- **Lightweight workers** (repetitive codebase reading, search, extraction, scaffolding, or routine work delegated from a heavier model): pick the latest lightweight model on OpenCode Go (`skid/opencode-go/*` or unprefixed `opencode-go/*`, whichever the catalog offers, such as the latest DeepSeek Flash) or the latest lightweight Gemini (such as `gemini-helium` or its successor) when available.
- **Visual, multimodal, or large cross-repo synthesis:** favor a capable lightweight Gemini (`gemini-helium` or successor) when available, or Gemini Neon when deep frontier reasoning is needed.
- **Frontier reasoning or review:** pick three independent flagship families from `orchestrator_capabilities`: current Codex GPT Astra, Gemini Neon, Qwen Max, or another available flagship family such as Claude Opus when one of those is absent. If the user named a model that is unavailable, report it; if a default family is merely absent from the catalog and another independent flagship family is available, seat that family instead of stopping at fewer than three.

## Reasoning effort defaults

Apply these tiers to frontier subagents (via the model's reasoning option reported by `orchestrator_capabilities`):

- **`medium` (default):** everyday engineering, including targeted bug fixes, codebase/DB/lint audits, git history synthesis, bug triage, architecture/UX tradeoffs, and planning.
- **`low`:** single-layer lookups, factual or conceptual Q&A, mechanical extraction, status checks, and well-specified single-file edits. Avoid `low` when correctness depends on checking a second layer (hidden library/OS defaults, cross-file races, spec edge cases, or wide scans).
- **`high`:** only for multi-layer root-cause traps (where an obvious fix can hit an underlying library/framework default), wide open-ended cross-stack discovery audits, security/boundary reviews, or when a `medium` pass flags uncertainty across a boundary. When a `medium` session hits one of these triggers, delegate a focused `high` check rather than escalating the whole thread.
- **`xhigh`:** off by default; use only for scope-constrained exhaustive audits or when explicitly requested (e.g. `sol-loop`).

## Hard guardrails

- Prefer T3 Code's orchestrator (`orchestrator_capabilities` once per thread, then `delegate_task`). Use a harness's native subagent tool only when T3 is unavailable, and state why.
- Respect explicit model requests. If a requested target or required family is unavailable in `orchestrator_capabilities`, report it instead of guessing a substitute.
- **OpenCode:** use OpenCode Go models (`skid/opencode-go/*` or unprefixed `opencode-go/*`) from `orchestrator_capabilities`; do not use `opencode/*` or `skid/refuseless/*` unless explicitly instructed.
- **Claude:** if explicitly requested and available in `orchestrator_capabilities`, run only on `claudeAgent`. Prefer `providerInstanceId` from the catalog.
- **Linked environments:** before delegating to a linked environment, call `t3_environment_links`, then `orchestrator_capabilities` with that `environmentId` for its models/options and `t3_project_list` with that `environmentId` for its projects. Pass `target.environmentId`, `target.projectId`, and a model/options pair from that environment's capabilities. Never pass `isolation: "worktree"` with `target.environmentId`: linked tasks run in that project's checkout. If the user asks for a worktree on a linked environment, run the task in that checkout and say it is shared, or use `t3_thread_launch` when a separate checkout is truly required. If several projects match the repository, ask the user which one to use instead of choosing silently. Do not rely on inheriting the parent model when the target environment lists different models.
- **Heavy work:** keep RAM-heavy builds and test suites (Nix evaluation/build, Bazel, Gradle/Java, Rust compiles, large suites) off `supercomputer`; delegate them to `bridge` with `target.environmentId`, or use `dispatch`/`ember`.
- **Effort and service tier:** on frontier models, `xhigh` is the ceiling (never request `max` unless instructed); lightweight models may use `high` or `max`. Never enable fast mode or priority service tiers unless explicitly instructed.

## Review skill hints

Budget or lightweight models do not sit on `council` or `pstack-interrogate`.

- **`council`:** three independent flagship families resolved from `orchestrator_capabilities` (current Codex GPT Astra, Gemini Neon, and Qwen Max when available, otherwise another available flagship family such as Claude Opus).
- **`pstack-interrogate`:** two capable independent model families resolved from `orchestrator_capabilities` in one read-only round.
- **`sol-loop`:** current Codex GPT Sol family at `xhigh` (report the blocker if unavailable; do not substitute).
