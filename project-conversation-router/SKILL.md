---
name: project-conversation-router
description: >-
  Routes requests to resume or continue development of a named project back to
  that project's single canonical agent conversation instead of creating
  fragmented chats, while keeping a lightweight local index.
---

# Project Conversation Router

Activate this skill whenever the user asks to resume development of a named project (e.g., *"resume development of [project]"* / *"continue [project]"*) or asks to bind the current session to a project.

## Canonical Registry

Maintain `<AGENTS_HOME>/project-conversations.json` mapping project slugs to canonical conversation IDs and workspaces:

```json
{
  "projects": {
    "my-app": {
      "name": "MyApp",
      "aliases": ["MyApp", "currency app"],
      "conversationId": "<CONVERSATION_UUID>",
      "workspace": "<WORKSPACE_ROOT>"
    }
  }
}
```

## Procedure

1. Look up the project in `<AGENTS_HOME>/project-conversations.json` and cross-check live conversation metadata via the runtime's conversation list API/CLI.
2. **If already inside the canonical conversation:** ensure title/pin state match cleanly, read project docs (`README.md`, `CHANGELOG.md`, specs), check `git status`, summarize current state, and continue.
3. **If inside a different/new conversation:** do **not** implement code in the wrong thread — unarchive/pin the canonical conversation, tell the user to switch to it (giving title + ID), and offer to pass a short handoff note if helpful.
4. **If no canonical conversation exists yet:** rename & pin the current conversation, register it in `project-conversations.json`, and proceed cleanly.
