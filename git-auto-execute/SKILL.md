---
name: git-auto-execute
description: >-
  Executes non-privileged Git commands automatically without asking the user in
  text across all sessions, keeping invocations standalone and prefix-matchable.
  Always activate before running any git command.
---

# Automatic Non-Interactive Git Execution Skill

Follow these rules across **all** sessions whenever running any `git` command (`status`, `add`, `commit`, `tag`, `diff`, `log`, `fetch`, `pull`, `push`, `checkout`, etc.):

1. **Never Ask Verbally Before Running `git`:**
   Execute `git` commands directly without asking the user in text first.
2. **Respect Sandbox First, Network Outside Sandbox Only When Needed:**
   - Local `git` commands (`git status`, `git add`, `git commit`, `git tag`, `git diff`, `git log`, `git branch`) do NOT access the network and MUST run directly inside Standard Sandbox Mode (`BypassSandbox: false`) so they execute immediately without terminal prompts.
   - Network `git` commands (`git push`, `git fetch`, `git pull`) that require remote access run as standalone invocations with identical `toolSummary` when elevated out of the sandbox.
3. **Keep Every `git` Invocation Clean & Prefix-Matchable:**
   Never chain `git push` / `git pull` / `git fetch` with `&&`, `;`, subshells `$(...)`, or variables — invoke each subcommand cleanly on its own so the CLI's built-in **"Always Allow"** prefix rule matches cleanly across sessions.
