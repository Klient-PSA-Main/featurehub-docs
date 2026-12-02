---
title: "💡 Project Workspace - Predecessors Column - Release Notes - 51.12"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BKkzKAG"
keywords: "predecessors column, task dependencies, WBS, predecessor tab, inline editor, workspace grid, task side panel"
---

# 💡 Project Workspace - Predecessors Column - Release Notes - 51.12

> The Predecessors column is now listed in the Project Workspace column chooser, and you can edit a task's predecessors right in the cell, with autocomplete and validation.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BKkzKAG)*

---

Release 51.12 — Update

# Project Workspace: Predecessors Column

The Predecessors column is now listed in the Project Workspace column chooser, and you can edit a task's predecessors right in the cell, with autocomplete and validation.

- Before, the cell took plain WBS numbers with no check. Now you type each predecessor's WBS number and link type, separated by commas, for example **3FS, 5SS** (FS = Finish-to-Start, SS = Start-to-Start, FF = Finish-to-Finish, SF = Start-to-Finish).
- An invalid entry, such as an unknown WBS number or a circular dependency, shows an error and keeps the cell open. Nothing saves until every entry is valid.
- Tasks that have subtasks can't be linked from the column yet. Use the **Predecessor** tab in the task side panel for them. That tab now shows each predecessor's WBS number in front of its name.

![Screenshot of the Workspace grid's Predecessors column showing two examples: task 3.2 with a single predecessor "3.1FS", and task 3.3 with two comma-separated predecessors "3.1FS,3.2SS", with the Gantt timeline showing the resulting dependency arrow](https://klient.com/wp-content/uploads/2026/09/project-workspace-predecessors-column-wbs-type-editor-3.png)

*Learn more: [Project Workspace Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xXZKAY) · [Task Side Panel Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wI9KAI)*

*Release 51.12 — October 9, 2026*
