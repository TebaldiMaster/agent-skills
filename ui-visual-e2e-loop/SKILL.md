---
name: ui-visual-e2e-loop
description: >-
  Runs an autonomous multi-state UI verification, screenshot capture, vision
  inspection, and bug-fix loop after implementing changes on Desktop, Web, or
  Mobile apps without installing unapproved external tools.
---

# Automated Multi-State UI Verification & Visual Bug-Fix Loop

Activate this skill **after completing implementation on each platform** (and before committing/releasing) so visual defects, broken icons, layout collisions, wrong labels, or broken state transitions are caught and repaired in an automated loop.

## Tooling & Consent Policy

- Use already-available local test runners and headless framebuffers first (e.g., `xvfb-run`, Playwright/Chromium for Web E2E when available, Maestro CLI for mobile flows when device/emulator is available). When both web (`webapp-testing`) and mobile (`maestro-mobile-testing`) visual harnesses are installed, run both consistently across UI changes.
- Never install external test browsers or mobile harnesses (`playwright`, Chromium, `maestro`, emulators) without checking free disk space and asking explicit developer consent first.

## Live Android Emulator Notes (Maestro)

- Install the SDK command-line tools, `platform-tools` (ADB), `emulator` and one `x86_64` system image in user space (no root); put the SDK and AVD on a drive with enough free space (an emulator needs several GB). Check free disk space before installing and use hardware acceleration (`/dev/kvm`) when available.
- Boot headless (`-no-window -no-audio -no-snapshot -gpu swiftshader_indirect`), wait for `sys.boot_completed=1`, install the APK with `adb install -r`, then run `maestro test`.
- Maestro text selectors are full-match regular expressions (use `".*Label.*"` for partial text); `takeScreenshot` takes a relative name saved under `--test-output-dir`.
- Always shut the emulator down after the run (`adb emu kill`).

## Closed-Loop Workflow

1. **Map the Multi-State Test Matrix:**
   - Startup / default layout & first-run prompts
   - Primary workspace modes (compact vs chart/expanded, Light vs Dark themes, edge contrast colors)
   - Interactive inputs (inline math/keypads, column swaps, fee/tax toggles)
   - Responsive breakpoints (narrow portrait vs wide landscape, UI zoom scaling)
   - Modals & popovers (opaque dropdowns, links, error/crash recovery modals)
2. **Capture Visual Artifacts & Runtime Logs:**
   - Run automated unit/integration tests and capture PNG screenshots per state, recording any toolkit layout/console warnings.
3. **Vision Inspection Checklist (`read_file` on Screenshots):**
   - Zero broken/missing icon triangles or unregistered asset glyphs
   - Zero clipped labels, occluded buttons, or overflowing toolbars across breakpoints/zoom
   - Clean opacity & contrast across translucent themes and opaque popovers
   - Accurate live computed text matching the tested state
4. **Autonomous Self-Healing Loop:**
   - If any functional, log, or visual defect is detected: diagnose root cause, patch cleanly, re-run tests, re-capture screenshots, and visually re-verify before completing the task.
