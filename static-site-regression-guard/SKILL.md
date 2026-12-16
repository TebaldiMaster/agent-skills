---
name: static-site-regression-guard
description: >-
  Guards static project websites against accidental rollbacks, removed UI
  buttons/translations, broken asset download sizes, or CSP regressions by
  comparing against a documented baseline before/after edits and checking live
  deploys.
---

# Static Website Regression & Asset Sizes Guard

Use whenever editing static documentation/landing websites or GitHub Pages workflows.

## Procedure

1. **Snapshot Baseline First:** Keep a documented spec + known-good baseline copy before refactors.
2. **Post-Edit Regression Check:** Diff current site files against the baseline and confirm zero unintended removal of download links, compatibility sections, interactive forms, CSP headers, or i18n keys.
3. **Release Size Sync:** After release CI workflows compile binaries (`gh release view <tag> --json assets`), synchronize displayed approximate asset file sizes and storage requirements on the site.
4. **Live Deploy Verification:** Watch GitHub Pages deployment until `completed` and verify the live URL serves updated scripts and styles with strict CSP hygiene.
