---
name: github-issue-lifecycle
description: >-
  Manages GitHub Issues throughout the software lifecycle for any project with
  a GitHub repository: creates "planned feature" issues for roadmapped work and
  "on-going feature" issues for active implementation, transitions labels from
  "planned feature" -> "on-going feature" -> "solved", posts concise
  security-safe progress comments, and closes resolved issues.
---

# GitHub Issue Lifecycle Automation

Use this skill for **any project** that already has a GitHub repository whenever planning, starting, updating, or finishing features or fixes. *(Ensure `github-issue-labels` is applied on the repository first.)*

## Core Lifecycle Rules

1. **Seed Planned vs Active Issues (`planned feature` / `on-going feature`):**
   - For every roadmapped / future planned feature not yet started, create a GitHub Issue labeled `"planned feature"` with a clear, public checklist.
   - For every action/feature currently being implemented, ensure an Issue exists labeled `"on-going feature"` (if a matching `"planned feature"` issue already exists, transition its label instead of creating a duplicate).
2. **Start of Execution (`planned feature` → `on-going feature`):**
   - Immediately before beginning implementation on a planned feature:
     ```bash
     gh issue edit <NUM> --repo <OWNER>/<REPO> --remove-label "planned feature" --add-label "on-going feature"
     ```
3. **Safe Progress Comments:**
   - Post concise step summaries as issue comments (`gh issue comment <NUM> --repo <OWNER>/<REPO> --body "..."`) recording high-level milestones (affected components, design choices implemented, and verification results).
   - **Strict Security & Privacy Hygiene (OWASP / OpSec):**
     - **NEVER** include API keys, tokens, keystore paths/passwords, SSH keys, private emails, local filesystem paths (`/home/...`, `/mnt/...`), internal/private docs contents (`private_docs/`), host usernames/IPs, internal stack traces, or unredacted environment variables in public issue titles, bodies, or comments.
4. **Completion & Closing (`on-going feature` → `solved`):**
   - Once the feature is implemented, verified, and tested:
     - Post a final concise completion comment noting which checks/tests passed and the version/commit tag where it landed.
     - Swap label and close the issue:
       ```bash
       gh issue edit <NUM> --repo <OWNER>/<REPO> --remove-label "on-going feature" --remove-label "planned feature" --add-label "solved"
       gh issue close <NUM> --repo <OWNER>/<REPO> --reason completed
       ```
5. **User-Submitted Issues (`report bug` / `suggest new features` / `feedback`):**
   - Preserve the original triage tag (`report bug`, `suggest new features`, or `feedback`) alongside `"on-going feature"` while working on it, and add `"solved"` when closing after resolution.
