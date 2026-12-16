---
name: ask-before-installing-missing-resource
description: >-
  Requires asking the user for explicit permission before installing any
  missing tool, package, CLI binary, library, Flatpak, runtime, or dependency
  not currently available in the environment. Always activate whenever a
  required resource is absent or needs installation.
---

# Ask Before Installing Missing Resources

Whenever a task requires a resource (package, CLI tool, Python/Node module, library, Flatpak app/runtime, browser, plugin, font, or system dependency) that is **not already installed or available** in the current environment:

1. **Do NOT install automatically:** Never run `apt install`, `pip install`, `npm install -g`, `flatpak install`, `snap install`, or download/install binaries on your own without prior approval.
2. **Check what is already available first:** Verify locally (`which`, `command -v`, `dpkg -l`, `flatpak list`, `python3 -c ...`, etc.) whether an already-installed alternative can fulfill the task.
3. **Ask the user clearly:** Before installing anything missing, explain to the user:
   - **What** resource is missing and **why** it is needed (what step it unlocks).
   - **How** it would be installed (package manager/command, e.g. `apt`, `pip`, `flatpak`) and whether it requires elevated privileges.
   - **Ask** explicitly whether they want to install it (or prefer an alternative approach).
4. **Wait for confirmation:** Only proceed with installation after the user explicitly approves.
