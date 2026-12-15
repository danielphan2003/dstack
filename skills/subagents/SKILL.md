---
name: subagents
description: Use before calling delegate_task or spawning any subagent, and whenever council, sol-loop, or pstack-interrogate needs provider, model, and effort routing (no OpenCode Zen, no paid extra Claude routes, xhigh ceiling on frontier models).
license: MIT
metadata:
  harness: [claude, codex, opencode, antigravity]
  platform: [linux]
  scope: fleet
  origin: "local"
  requires: "T3 Code's orchestrator (delegate_task)"
---

# Subagent Routing

## General delegation

- Prefer the T3 Code orchestrator: call `orchestrator_capabilities` first and delegate with `delegate_task`.
- Targets below read `<providerInstanceId>/<model> <option>=<value>`: split at the first `/`, and pass the options as `target.options`.
- Default child target: `opencode/skid/opencode-go/deepseek-v4.1-flash variant=max` (non-frontier model; `max` is allowed).
- On OpenCode, use `skid/opencode-go/*` for OpenCode Go and `skid/refuseless/*` for Refuseless; never `opencode/*` (Zen), which fails with insufficient funds.
- The only Gemini model allowed is Gemini 4 Neon (`antigravity/gemini-4-neon`); never pick another Gemini model.
- Run Claude children on T3's `claudeAgent` provider only, because other Claude routes bill paid extra usage. Claude Fable is allowed when the user asks for it or the task needs its depth; otherwise prefer Opus, which costs less.
- On frontier models (Claude, Codex/GPT, Gemini 4 Neon, and other flagship models), `xhigh` is the ceiling: never request `max` effort unless the user instructs it. Non-frontier/budget models (such as DeepSeek V4.1 Flash and other non-frontier models) may use `max`. Never enable fast mode or a priority service tier on any model unless the user instructs it.
- Use the harness's native subagent tool only when T3 is unavailable, and state the reason when you fall back.
- Check every target above against `orchestrator_capabilities` at call time; if one is missing, report it instead of guessing another.

## Review skills (`council`, `sol-loop`, `pstack-interrogate`)

- **Council and `pstack-interrogate` reviewers:**
  - `codex/gpt-6.3-astra reasoningEffort=high`
  - `codex/gpt-6.1-sol reasoningEffort=xhigh`
  - `opencode/skid/opencode-go/mimo-v2.6-pro`
  - `antigravity/gemini-4-neon thought_level=high`
  Only frontier-class models sit on the council, so never seat DeepSeek V4.1 Flash, GPT-6 Luna, GLM-5.3-Flash, or another budget model.
- **`sol-loop`:** reviews with `codex/gpt-6.1-sol reasoningEffort=xhigh`. If `orchestrator_capabilities` lacks that target, report the blocker instead of substituting.
