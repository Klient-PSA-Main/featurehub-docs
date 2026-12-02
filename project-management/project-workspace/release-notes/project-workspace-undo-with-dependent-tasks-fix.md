---
title: "Project Workspace — Undo with Dependent Tasks Fix"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-09-29"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N30000009iOPKAY"
keywords: "project workspace, undo, redo, dependent tasks, task dependencies, Gantt, timeline drag, Ctrl+Z, predecessor, successor, lag, bug fix"
---

# Project Workspace — Undo with Dependent Tasks Fix

> Fixed: Undo operations in the Project Workspace timeline now correctly restore all linked dependent tasks alongside the moved task, preserving the full dependency chain and lag values.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N30000009iOPKAY)*

---

v51.3.1

# Project Workspace: Undo with Dependent Tasks Fix

Undo operations now correctly restore all linked dependent tasks to their original positions.

#### What's Fixed

When moving a task on the timeline and then pressing Ctrl+Z to undo, the workspace now restores both the moved task and all linked dependent tasks to their original positions. Previously, only the moved task was restored while dependent tasks remained at their auto-scheduled positions, and lag values displayed as 0.

1

Bug Fixed

0

Upgrade Steps

## Project Workspace: Undo with Dependent Tasks

### Undo Now Restores the Full Dependency Chain

**Description:** In the Project Workspace timeline, dragging a task to a new date automatically repositions any dependent tasks based on the dependency and lag values. When pressing Ctrl+Z to undo, the workspace previously restored only the moved task while dependent tasks remained at their auto-adjusted positions. This caused the task dependency chain to appear broken and lag values to display as 0 after the undo.

The workspace now correctly restores the entire dependency chain on undo — both the moved task and all linked tasks return to their original positions, and lag values are preserved.

![Animated demonstration of undoing a task move in the Project Workspace Gantt timeline, showing both linked tasks returning to their original positions with the dependency link preserved](https://klient.com/wp-content/uploads/2026/08/project-workspace-undo-dependent-tasks.gif)

#### What Changed

#### Full Chain Restoration

Pressing Ctrl+Z after moving a task on the timeline now restores both the moved task and all linked dependent tasks to their original positions.

#### Lag Values Preserved

Lag values on task dependency links are correctly preserved after undo, no longer showing 0.

#### How to Undo a Task Move

**Keyboard:** Press **Ctrl+Z** (Windows) or **Cmd+Z** (Mac) immediately after moving a task on the timeline.

## Features by Category

### Timeline and Undo/Redo

| Fix | Description |
| --- | --- |
| **Undo Dependent Task Repositioning** | Undo now restores all linked dependent tasks alongside the moved task, keeping the full dependency chain intact. |
| **Lag Value Display After Undo** | Lag values on task links are no longer reset to 0 after an undo operation. |

## Documentation

The following documentation is available for Project Workspace:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation of all capabilities
- **Admin Guide** — Setup, permissions, and troubleshooting
