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
3. **Asynchronous Per-Platform Release Size Sync:** As soon as each OS release CI job finishes compiling (`gh release view <tag> --json assets`), immediately synchronize only the completed platform's download file sizes on the website without blocking on slower runners, then update remaining OSes as they complete.
4. **Live Deploy Verification:** Watch GitHub Pages deployment until `completed` and verify the live URL serves updated scripts and styles with strict CSP hygiene.
