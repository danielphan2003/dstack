---
name: git
description: Use whenever committing, pushing, opening a GitHub PR, or pushing a Radicle patch (unsigned commits, Conventional Commits, branch-only workflow, Radicle patch URL linking).
license: MIT
metadata:
  harness: [claude, codex, opencode, antigravity]
  platform: [linux]
  scope: fleet
  origin: "local"
  requires: "git"
---

# Git Workflow

Follow these rules whenever committing, pushing, or opening PRs and patches:

- Check the current branch before committing, and never commit or push to the default branch.
- Commit unsigned, and never trigger a signing prompt; Daniel's signing key is a YubiKey that requires a touch for every signature.
- Write every commit message and PR or patch title as a Conventional Commit (`type(scope): summary`, e.g. `feat(services): ...`, `fix(ci): ...`, `docs: ...`); squash merges on GitHub use the PR title as the commit on the default branch.
- In a repository with a GitHub remote, work on a branch and land it through a pull request so Daniel's squash merge on GitHub produces a GitHub-signed commit on the default branch.
- In a Radicle repository, link every patch you open or push using its explorer URL (`https://radicle.network/nodes/seed.radicle.dev/rad:<RID>/patches/<patch-id>`) in chat and via T3's `link_pull_request` (or `link_pull_requests`) so T3 web and mobile open it in the in-app patch viewer.
