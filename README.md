# Agent Skills — Public Community Collection

Curated, project-agnostic workflow **Skills (`SKILL.md`)** for Antigravity CLI (`agy`) and compatible AI coding agents — covering safe non-interactive Git execution, dependency consent, GitHub Issue lifecycle automation, structured Changelogs, README compatibility sync, cross-platform parity gates, i18n audits, and static website guards.

> **Security & Privacy:** Every skill in this public repository is sanitized and generalized with zero hardcoded local filesystem paths, personal credentials, or private project data.

---

## Available Skills (`15`)

### Git, Safety & Agent Workflow
| Skill | What It Does |
| :--- | :--- |
| [`git-auto-execute`](git-auto-execute/SKILL.md) | Runs non-privileged `git` commands directly using clean, standalone, prefix-matchable invocations so CLI allowlists work reliably. |
| [`ask-before-installing-missing-resource`](ask-before-installing-missing-resource/SKILL.md) | Checks existing local packages first and requires explicit user consent before installing any missing OS tool, runtime, or dependency. |
| [`error-code-taxonomy`](error-code-taxonomy/SKILL.md) | Enforces readable `<APP>-<MOD>-<NNN> <SHORT_NAME>` error codes, Wide Event report formatting, next-launch crash capture, anti-injection sanitization, and `ERRORS_GUIDE.md` audits. |
| [`feedback-email-github-workflow`](feedback-email-github-workflow/SKILL.md) | Guides developers to configure an HTTPS email form provider to their inbox and standardize feedback, crash recovery prompts, 7-day log cleanup, and external GitHub Issues fallbacks. |
| [`ui-visual-e2e-loop`](ui-visual-e2e-loop/SKILL.md) | Runs an autonomous multi-state UI verification, screenshot capture, vision inspection, and bug-fix loop across Desktop, Web, and Mobile. |
| [`approval-gate-autonomous-execution`](approval-gate-autonomous-execution/SKILL.md) | Reviews understanding and asks approval before a new version; after approval runs everything autonomously, pausing only for privileged or irreversible actions with a clear explanation. |
| [`plan-before-coding-confirm`](plan-before-coding-confirm/SKILL.md) | Presents a clear implementation & verification plan and waits for confirmation before editing application code. |
| [`project-conversation-router`](project-conversation-router/SKILL.md) | Keeps work on each project anchored to one canonical conversation instead of fragmenting across scattered chats. |

### GitHub Issues Automation
| Skill | What It Does |
| :--- | :--- |
| [`github-issue-labels`](github-issue-labels/SKILL.md) | Sets up a standardized 6-label taxonomy (`feedback`, `report bug`, `suggest new features`, `planned feature`, `on-going feature`, `solved`). |
| [`github-issue-lifecycle`](github-issue-lifecycle/SKILL.md) | Tracks issues through `planned feature` → `on-going feature` → `solved` with privacy-safe progress comments. |
| [`github-issue-plan-audit`](github-issue-plan-audit/SKILL.md) | Cross-checks open/planned issues against the approved implementation plan at every milestone before closing. |

### Documentation, Multiplatform & Releases
| Skill | What It Does |
| :--- | :--- |
| [`structured-changelog-standard`](structured-changelog-standard/SKILL.md) | Enforces categorized Changelogs (`Features Implemented`, `Improvements & UX`, `Bug Fixes`, `Security & Privacy`, `Performance`, `Documentation & CI/CD`), indented platform trees, clickable links, `docs/backup_docs/`, and 3-pass anti-loss verification. |
| [`readme-compatibility-sync`](readme-compatibility-sync/SKILL.md) | Syncs multi-language READMEs from `CHANGELOG.md`, places `Warnings` below `Purpose`, adds Compatibility tables above all-platform install guides, verifies instructions, and enforces `docs/backup_docs/` backups. |
| [`cross-platform-parity-gate`](cross-platform-parity-gate/SKILL.md) | Separates OS-impossible limits (`WARNINGS.md`) from implementable parity gaps (`MISSING_FEATURES.md`), updates issues continuously, and runs a pre-commit parity gate. |
| [`i18n-completeness-audit`](i18n-completeness-audit/SKILL.md) | Audits 100% translation completeness across apps, websites, Changelogs, and READMEs. |
| [`static-site-regression-guard`](static-site-regression-guard/SKILL.md) | Prevents unintended rollbacks, CSP breaks, or stale asset sizes on GitHub Pages websites. |

---

## How to Use

Copy any skill directory into your workspace or user skills folder:

```bash
cp -r <skill-name> ~/.agents/skills/
```

Antigravity (`agy`) discovers `SKILL.md` files automatically via progressive disclosure.
