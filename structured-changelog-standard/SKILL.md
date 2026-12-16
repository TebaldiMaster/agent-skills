---
name: structured-changelog-standard
description: >-
  Enforces structured Changelog sections (Features Implemented, Improvements &
  UX, Bug Fixes, Security & Privacy, Performance, Documentation & CI/CD),
  indented per-platform sub-grouping, clickable links in in-app viewers, backup
  into docs/backup_docs/, and 3-pass anti-loss verification.
---

# Structured Multi-Platform Changelog & Backup Integrity Standard

Use this skill whenever creating or rewriting Changelogs, in-app Changelog/Update viewers, or GitHub Releases in any multi-platform project.

## Canonical Format

1. **Mandatory Sections (Fixed Order; Omit Empty Ones):**
   1. `### Features Implemented`
   2. `### Improvements & UX`
   3. `### Bug Fixes`
   4. `### Security & Privacy`
   5. `### Performance`
   6. `### Documentation & CI/CD`

- **Version Heading Channel Labeling:** Always label every release heading explicitly with `(Stable)` or `(Experimental)` (e.g., `## [1.2.0] - 2026-01-15 (Stable)` or `(Experimental)`), matching GitHub Pre-release status and surfacing the active channel `(Stable)`/`(Experimental)` next to the version badge inside apps and updates.

2. **Indented Platform Tree inside Each Section:**
   - `- **All Platforms:**`
   - `- **Desktop:**`
     - `  - **Linux:**`
     - `  - **Windows:**`
     - `  - **macOS:**`
   - `- **Mobile:**`
     - `  - **Android:**`
     - `  - **iOS:**`
       - `    - **iPad:**` *(only for tablet-exclusive items)*
     - `  - **Foldables:**` *(only when applicable)*
   - `- **Website & CI:**` *(when applicable under Documentation & CI/CD)*

3. **In-App Viewer & Update Pop-up Rendering:**
   - Strip GitHub web language navigation bars (`🌐 ...`) when rendering offline inside desktop/mobile apps.
   - Render formatted Markdown hierarchy with **clickable hyperlinks** (no raw `[Text](url)` syntax and no auto-selected text).
   - For **Update available** pop-ups: display a compact formatted preview + collapsible **`See all`** toggle keeping action buttons visible/clickable outside the scroll area on one row whenever viewport width/zoom permits without clipping.

4. **Mandatory Pre-Edit Backup (`docs/backup_docs/`) & 3-Pass Check:**
   - Before rewriting any Changelog, copy existing Changelogs into `docs/backup_docs/` inside the repository.
   - Reorganize faithfully without inventing features; run **3 comparison passes** confirming zero lost version numbers, technical details, error codes, or platform entries across all supported languages and GitHub Releases.
