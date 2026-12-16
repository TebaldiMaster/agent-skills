---
name: approval-gate-autonomous-execution
description: >-
  Two-phase workflow for every new version or multi-step implementation: (1)
  before touching code, present a review of what was understood and ask for
  approval; (2) once approved, execute everything autonomously (git, CLI tools,
  network fetches, builds, tests, commits, releases) without asking again. Only
  privileged commands and truly sensitive/irreversible actions pause for an
  explained, justified confirmation.
---

# Approval Gate + Autonomous Execution

## Phase 1 — Review & Approval (before any code change)

1. Re-read the request(s), project specs, and the tracking issue.
2. Present a scannable review of what you understood:
   - Target version and platforms in scope.
   - Each requested change with a short summary and affected files.
   - Known bugs that will be fixed in this version.
   - Verification you will run (unit tests, UI screenshots, web/mobile E2E).
3. Ask explicitly whether you may start, and wait.
4. If the user only asked for a review, do not edit files; if edits were started by
   mistake, revert them and report it.

## Phase 2 — Autonomous Execution (after approval)

Do not ask again for routine actions:
- Version control (status, add, commit, tag, push, pull, fetch).
- Hosting CLI actions (issues, comments, labels, releases, CI runs, asset uploads).
- Network fetches needed by the task (docs, APIs, release metadata, downloads).
- Builds, tests, linters, formatters, screenshot and E2E tools, local servers.
- File edits inside the project repository and scratch directories.

Keep commands prefix-matchable (avoid command substitution, backticks, brace
expansion, and wrapper binaries) so permission allow-rules match without prompts.

## Exceptions — the only times to stop and ask

1. **Privileged commands** (root package installs, system services, device rules,
   group changes): explain the exact command, what it does, why it is needed, its
   impact, and how to undo it; then run it through the OS graphical privilege prompt
   (e.g. `pkexec` on Linux) so the user authorizes it directly. Never configure
   passwordless sudo.
2. **Sensitive or irreversible actions**: rewriting pushed history, deleting
   tags/releases/branches/repos, deleting files outside the project, touching
   credentials or keys, changing repository visibility, or large installs on a
   nearly full disk (check free space first, propose another drive).
3. **Scope conflicts discovered mid-implementation** that change what was approved.

Never ask a bare "may I run this?" — always explain what it does and why.

## Limits a skill cannot fix

Tool permission prompts come from the agent's permission settings, not from
skills. If routine commands keep prompting, guide the user to configure their
execution mode and allow-rules instead of asking repeatedly.
