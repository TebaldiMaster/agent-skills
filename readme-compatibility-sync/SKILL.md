---
name: readme-compatibility-sync
description: >-
  Synchronizes multi-language READMEs directly from CHANGELOG.md, placing
  Warnings below Purpose, Compatibility & System Requirements tables above
  all-platform install guides, verifying instructions, and backing up to
  docs/backup_docs/.
---

# Multi-Language README Sync, Compatibility Table & Integrity Skill

Use this skill whenever adding relevant features, updating `CHANGELOG.md`, or preparing a release.

## Mandatory Rules

1. **Feature Sync from `CHANGELOG.md`:** Whenever a relevant feature ships, update the **Features** and **Tech Stack** sections across all localized READMEs directly from verified `CHANGELOG.md` entries (never duplicating platform tables inside Feature bullets).
2. **`Warnings` Placement & Release Channels:** Place any user-facing **Warnings** section immediately **below `Purpose`**, and include a clear non-technical **`Release Channels (Stable vs Experimental)`** explanation so users understand the difference between tested Stable builds and early-preview Experimental pre-releases.
3. **Compatibility & System Requirements Table:** Place a clear **Compatibility & System Requirements table** directly **above Installation** covering every target OS, minimum version, architecture, package format/UI, dependencies, disk space, and offline support.
4. **All-Platform Installation Guides + Real Verification:**
   - Provide concrete install instructions for **every platform** the project builds for (Linux, Windows, macOS, Android, iOS, etc.).
   - Verify exact package filenames, repository URLs, and published CI assets actually work; if anything is broken or missing, report it clearly and ask/provide steps to fix.
5. **Pre-Edit Backup (`docs/backup_docs/`) & 3-Pass Verification:** Copy original READMEs into `docs/backup_docs/` inside the repository before rewriting, then run 3 comparison passes ensuring zero lost shortcuts, privacy notices, links, or license references across all languages.
