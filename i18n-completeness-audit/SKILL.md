---
name: i18n-completeness-audit
description: >-
  Audits 100% localization completeness across desktop/mobile app strings,
  websites, Changelogs, READMEs, and Release translation bars after any UI or
  documentation change.
---

# Multi-Language i18n Completeness Audit

Activate after adding or modifying any user-facing UI string, validation error, placeholder, Changelog entry, README, or website text.

## Audit Checklist

1. **App Strings Parity:** Compare all translation maps across every platform (`Python`/`GTK`, `Flutter`/`Dart`, `Android`/`Kotlin`, `Web JS`) so zero keys are missing or left untranslated in any supported language.
2. **Untranslated Copy & Placeholders:** Inspect UI hints, dialog buttons, tooltips, and placeholders (in screenshots or source) to verify localized grammar matches the active locale.
3. **Documentation Hierarchy:** Confirm every localized README and Changelog mirrors 1:1 the canonical source structure and top translation bar without condensed or skipped sections.
