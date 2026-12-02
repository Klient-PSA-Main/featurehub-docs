---
title: "Project Workspace — Undo/Redo for Assignees — Release Notes — 51.7"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-10-31"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABNBKA4"
keywords: "undo assignee change workspace, ctrl z add assignee, redo remove resource, undo replace assignee, can't remove assignee hours logged, delete project assignment blocked hours logged, reverse assignee change gantt, undo swap resource task"
---

# Project Workspace — Undo/Redo for Assignees — Release Notes — 51.7

> Release notes for Klient PSA v51.7. Undo/redo now covers adding, removing, and replacing task assignees in the Project Workspace. New guardrails block removing assignees or deleting Project Assignments when hours have be

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABNBKA4)*

---

# Project Workspace — Undo/Redo for Assignees — Release Notes 51.7

Undo and redo support has been extended to assignee management actions in the Project Workspace in Klient PSA version 51.7. Adding, removing, and replacing task assignees are now part of the undo/redo stack, along with new guardrails that prevent accidental data loss when hours have been logged.

## What's New

**Workspace: Undo and redo now support adding, removing, and replacing assignees**

The following assignee actions are now fully reversible via Ctrl+Z / Ctrl+Y:

- **Add Assignee** — undoes an assignee addition, removing the newly added resource from the task
- **Remove Assignee** — undoes an assignee removal, restoring the resource to the task
- **Replace Assignee (Swap)** — undoes a resource swap, restoring the previous assignee

**Workspace: Undo and redo are blocked when hours have been logged**

To protect timesheet data, certain undo and redo operations are blocked when hours exist:

- **Undo "Add Assignee"** is blocked if the resource has logged hours on the task in any timesheet status — Draft, Submitted, or Approved. The user sees: "Cannot undo — [Name] has logged hours on this task."
- **Redo "Remove Assignee"** is blocked by the same rule — if the resource has hours on the task, re-removal is prevented.
- **Undo "Replace Assignee"** is blocked if the original assignee being restored has logged hours, as restoring them would create a Task Assignment inconsistent with existing timesheet history.

**Workspace: Removing an assignee or Project Assignment is blocked when hours are logged**

Beyond undo/redo, the following guardrails apply to direct removal actions:

- Removing a task assignee from the assignment panel is blocked if that resource has logged hours. A clear message is shown explaining why the action cannot be completed.
- Deleting a Project Assignment (PA column) is blocked if any hours have been logged against it. The check runs before the confirmation dialog appears, so users see a clear message rather than a raw Salesforce constraint error.

**Workspace: Shortcut legend updated**

The keyboard shortcut legend has been updated to reflect the new undo/redo actions available for assignee management.
