---
name: cross-platform-parity-gate
description: >-
  Audits feature parity across platforms before commits/releases, classifies
  OS-impossible limits into WARNINGS.md vs implementable gaps in
  MISSING_FEATURES.md, updates GitHub Issues continuously, and enforces pre-commit
  resolution.
---

# Cross-Platform Parity, Warnings Policy & Pre-Commit Gate

Use this skill across multi-platform repositories during implementation and before every commit/release.

## Mandatory Workflow

1. **Continuous Issue Updates:** Update GitHub Issues (`planned feature` → `on-going feature` → `solved`) immediately as each checklist step completes — never exposing private paths, keys, or personal emails publicly.
2. **Classify `MISSING_FEATURES.md` vs `WARNINGS.md`:**
   - **Implementable parity gaps** stay in `MISSING_FEATURES.md` until resolved across all target platforms.
   - **Genuinely OS/sandbox-impossible constraints** (e.g., unattended silent updates on mobile/desktop without Store sandboxes) are moved automatically into `WARNINGS.md` and displayed below `Purpose` in READMEs, at the top of full Changelogs, and in GitHub Releases (kept out of concise Update pop-ups / `See changes` diffs).
3. **Pre-Commit Parity Gate:** Before committing or releasing:
   - Verify every completed issue across all target platforms and languages.
   - Reconcile `MISSING_FEATURES.md` & `WARNINGS.md`, **implement every feasible gap** on lagging platforms, update all localized READMEs & Changelogs, run unit/static/UI checks, and only then commit and publish.
