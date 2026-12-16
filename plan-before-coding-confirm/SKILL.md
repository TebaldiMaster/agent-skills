---
name: plan-before-coding-confirm
description: >-
  Summarizes a clear step-by-step implementation plan (affected files, target
  platforms, and verification checks) and obtains explicit user approval before
  editing application code.
---

# Plan & Confirm Before Coding

Use this skill **before** editing code whenever a request introduces new features, architectural refactors, or multi-step bug fixes.

## Procedure

1. Read the repository's specification, architecture notes, and `CHANGELOG.md` / `README.md` to confirm existing invariants will not be broken.
2. Present a concise, scannable implementation plan covering:
   - Each requested change mapped to affected files and target platforms.
   - How data parity, localization, and error handling are preserved.
   - Exact verification steps (`unittest`, builds, static analyzers, visual/UI checks).
3. Wait for explicit user approval before modifying source code (unless the user explicitly authorized immediate edits for trivial/single-step tweaks).
