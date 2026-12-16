---
name: github-issue-labels
description: >-
  Defines and enforces a standardized 6-label taxonomy for GitHub Issues
  ("feedback", "report bug", "suggest new features", "planned feature",
  "on-going feature", and "solved") across any repository. Activate whenever
  creating, organizing, auditing, or triaging GitHub labels or issues.
---

# GitHub Issue Standardized Labels

Use this skill whenever configuring, creating, or triaging GitHub Issues in **any** project repository that has a GitHub remote.

## Mandatory 6-Label Taxonomy

Every managed repository MUST define these exact six labels:

| Exact Label Name | Purpose | Recommended Hex Color |
| :--- | :--- | :--- |
| `feedback` | General user feedback, usability comments, and impressions | `1D76DB` |
| `report bug` | Reproducible defects, crashes, visual glitches, or regressions | `D93F0B` |
| `suggest new features` | External feature requests or ideas suggested by users | `A2EEEF` |
| `planned feature` | Approved or roadmapped feature scheduled for future work | `FBCA04` |
| `on-going feature` | Feature or task currently under active implementation | `5319E7` |
| `solved` | Completed and verified feature or resolved bug | `0E8A16` |

## Setup Procedure

Whenever onboarding or syncing labels on `<OWNER>/<REPO>`:

```bash
gh label create "feedback" --repo <OWNER>/<REPO> --color 1D76DB --description "General user feedback and experience notes" --force
gh label create "report bug" --repo <OWNER>/<REPO> --color D93F0B --description "Bug report or unexpected behavior" --force
gh label create "suggest new features" --repo <OWNER>/<REPO> --color A2EEEF --description "New feature idea or enhancement suggested by users" --force
gh label create "planned feature" --repo <OWNER>/<REPO> --color FBCA04 --description "Planned feature scheduled on the roadmap" --force
gh label create "on-going feature" --repo <OWNER>/<REPO> --color 5319E7 --description "Feature currently being implemented" --force
gh label create "solved" --repo <OWNER>/<REPO> --color 0E8A16 --description "Completed and verified feature or resolved bug" --force
```

Verify with:

```bash
gh label list --repo <OWNER>/<REPO>
```
