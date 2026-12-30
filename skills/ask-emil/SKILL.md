---
name: ask-emil
description: >-
  Use for UI design, web animations, gestures, layout shift, mobile feel, or
  routing to Emil Kowalski specialist guides.
metadata:
  harness: [claude, codex, opencode, antigravity]
  platform: [linux]
  scope: fleet
  origin: "https://github.com/emilkowalski/skills (8191efe18fc813cc77854c0b7dc10960d18130fa), Emil Kowalski, MIT"
  requires: "none"
---

# Ask Emil

Before applying or recommending a specialist skill, read its `SKILL.md` on demand (the summaries below are orientation only): check `~/.agents/skill-library/<skill>/SKILL.md`, `~/.gemini/config/skill-library/<skill>/SKILL.md`, or sibling `../<skill>/SKILL.md` (resolving symlinks to the canonical directory first), and follow relative `../<other>/SKILL.md` links inside that same directory. For actionable implementation, debugging, or review requests, load the matching specialist guide and execute it directly rather than telling the user to invoke a hidden slash command. When the user is explicitly asking which skill or workflow to pick, recommend **one** skill (or one short sequence), say why in a sentence, and name what to reach for next without dumping the whole map.

A **flow** is a path through the skills. Most UI work travels one **main flow**, from idea to shipped. Some skills are **upkeep** you run on a codebase that already exists, some are **references** that sit underneath everything, and a few stand alone.

## The main flow: idea → ship

1. **Build it.** Pick the builder by what's moving:
   - **`/pick-ui-library`** first if the task needs a dependency (dropdown, dialog, toast, drawer, command menu, drag and drop, charts). Don't let the agent hand-roll a toast.
   - **`/animate`** for one animation on the web: whether to animate at all, then tool, properties, curve, duration, interruption, exit.
   - **`/choreograph`** when several elements move together: staggers, hero entrances, view swaps, an item leaving while siblings close the gap.
   - **`/gestures`** when the user's finger drives it: drag, swipe, sheets, snap points, swipe-to-dismiss.

2. **Try to break it.** Before calling it done:
   - **`/review-animations`** reviews the motion in the diff against a strict bar. Default to flagging; approval is earned.
   - **`/mobile-native`** if it runs on a phone as a web app: sticky hover, the 100vh bug, inputs that zoom, safe areas.
   - **`/animation-performance`** if anything drops frames.
   - **`/fix-layout-shift`** if anything jumps while the page loads or after a click: late fonts, images, data, banners, buttons that move right before you tap them. It records a before and after video of every fix.
   - **`/interrupt-ui`** if anything opens and closes: it interrupts every animation halfway and fixes the ones that jump, restart, or ignore clicks.

## Upkeep: a codebase that already exists

Not feature work. Run these when you have a spare moment, or when the app "feels off".

- **The motion needs work across the app** → **`/improve-animations`**. Read-only: it audits every animation and writes prioritized, self-contained plans another agent (or a cheaper model) can execute.

## References underneath

Model-invoked skills the others lean on. Reach for them directly when the **knowledge**, not a process, is what's missing.

- **`/emil-design-eng`**: the core philosophy for UI polish, component interactions, and the invisible details. The fallback when no narrower skill fits.
- **`/apple-design`**: Apple's principles for interface design and fluid, physical motion, translated for the web.

## Standalone

- **`/write-swift`**: modern Swift, Swift 6 concurrency, and native iOS code. Off the web flow entirely.

## Common situations

| You say | Reach for |
| --- | --- |
| "Animate this" | `/animate` |
| "These should come in one after another" | `/choreograph` |
| "It doesn't follow my finger" | `/gestures` |
| "It stutters" / "it's janky" | `/animation-performance` |
| "Does this animation feel right?" | `/review-animations` |
| "Make the app feel better" | `/improve-animations` |
| "Which library should I use?" | `/pick-ui-library` |
| "Works in Chrome, feels wrong on my phone" | `/mobile-native` |
| "The page jumps while it loads" / "the button moved as I clicked" | `/fix-layout-shift` |
| "It jumps when I click quickly" | `/interrupt-ui` |
