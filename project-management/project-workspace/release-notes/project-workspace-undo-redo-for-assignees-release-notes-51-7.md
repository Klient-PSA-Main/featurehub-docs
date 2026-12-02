---
title: "Project Workspace — Undo/Redo for Assignees — Release Notes — 51.7"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-06-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000ABNBKA4"
keywords: "undo assignee change workspace, ctrl z add assignee, redo remove resource, undo replace assignee, can't remove assignee hours logged, delete project assignment blocked hours logged, reverse assignee change gantt, undo swap resource task"
---

# Project Workspace — Undo/Redo for Assignees — Release Notes — 51.7

> Release notes for Klient PSA v51.7. Undo/redo now covers adding, removing, and replacing task assignees in the Project Workspace. New guardrails block removing assignees or deleting Project Assignments when hours have been logged.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000ABNBKA4)*

---

# Project Workspace — Undo/Redo for Assignees — Release Notes 51.7

Undo and redo support has been extended to assignee management actions in the Project Workspace in Klient PSA version 51.7. Adding, removing, and replacing task assignees are now part of the undo/redo stack, along with new guardrails that prevent accidental data loss when hours have been logged.

## What's New

**Workspace: Undo and redo now support adding, removing, and replacing assignees**

The following assignee actions are now fully reversible via Ctrl+Z / Ctrl+Y:

- **Add Assignee** — undoes an assignee addition, removing the newly added resource from the task
- **Remove Assignee** — undoes an assignee removal, restoring the resource to the task
- **Replace Assignee (Swap)** — undoes a resource swap, restoring the previous assignee

**Workspace: Removing an assignee or Project Assignment is blocked when hours are logged**

To prevent accidental data loss, the Workspace now enforces the following guardrails:

- Removing a task assignee is blocked if that resource has logged hours against the task. A clear message is shown explaining why the action cannot be completed.
- Deleting a Project Assignment (PA column) is blocked if any hours have been logged against it.

**Workspace: Shortcut legend updated**

The keyboard shortcut legend has been updated to reflect the new undo/redo actions available for assignee management.
