---
title: "Project Workspace - Description Dialog Saving Fix - Release Notes - 51.14"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cxOr0AI"
keywords: "Project Workspace, task description, rich text dialog, description not saved, validation rule, paste image description, Salesforce project management"
---

# Project Workspace - Description Dialog Saving Fix - Release Notes - 51.14

> The Description dialog now always shows whether your text is saved. You can't close it while a save is in progress, and if Salesforce rejects the save, it tells you why and keeps your text.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cxOr0AI)*

---

Release 51.14 — Fix

# Project Workspace: Description Dialog Saving Fix

The Description dialog now always shows whether your text is saved. You can't close it while a save is in progress, and if Salesforce rejects the save, it tells you why and keeps your text.

- Before, a rejected save (for example, one blocked by a validation rule) looked like a success, and closing the dialog lost the text. Now the footer shows **Not saved**, and a message gives the reason so you can copy your text before closing.
- **Done** is disabled from your first keystroke until the save finishes.
- Pasting an image into a description no longer reloads the whole project.

Where to find it: double-click a task's **Description** cell in the Workspace grid.

*Learn more: [Project Workspace Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xXZKAY)*

*Release 51.14 — November 11, 2026*
