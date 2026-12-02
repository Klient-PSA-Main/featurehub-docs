# Project Workspace

**Category:** Project Management · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/feature-reference?featureName=Project%20Workspace)

> Manage projects, tasks, and resources from a single Salesforce-native workspace with Gantt charts, inline editing, keyboard shortcuts, and flexible data exports.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 27 |
| [FAQ](#faq) | 9 |

## Feature Spotlight

- [Project Workspace - Salesforce Project Management with Gantt Charts and Task Grids](feature-spotlight.md) — Manage projects, tasks, and resources from a single Salesforce-native workspace with Gantt charts, inline editing, keyboard shortcuts, and flexible data exports

## Quick Start Guide

- [Project Workspace - Quick Start Guide](quick-start.md) — Learn how to manage projects, tasks, and resources from the Project Workspace. This guide walks you through 9 tasks to get productive quickly.

## Feature Reference

- [Project Workspace - Feature Reference](feature-reference.md) — Comprehensive documentation for all 28 Project Workspace capabilities organized by category, including workspace views, task management, resource assignment, pr

## Admin Guide

- [Project Workspace - Admin Guide](admin-guide.md) — Setup, configuration, and troubleshooting guide for Salesforce administrators. Covers workspace access, field sets, custom settings, embedding the workspace LWC

## Release Notes

- [🔥💡 Project Workspace - Copy/Paste Includes Assignees & Checklists - Release Notes - 51.11](release-notes/project-workspace-copy-paste-includes-assignees-and-checklists-release.md) — Copy/pasting a task in Workspace now carries over its team assignees and checklist too, not just the task name.
- [Project Workspace — "Show Community Users" Filter Fix — Release Notes — 51.11](release-notes/project-workspace-show-community-users-filter-fix-release-notes-51-11.md) — Fixed: the "Show Community Users" filter in the Project Workspace task-assignment resource lookup is now reliable — always available when your org has community
- [Project Workspace - Zero-Duration Milestone Predecessor Lag Fix - Release Notes - 51.11](release-notes/project-workspace-zero-duration-milestone-predecessor-lag-fix-release.md) — Zero-duration milestones with an FF or SF predecessor now land on the correct date instead of one day late.
- [Project Workspace - Missing Task Grid Columns Fix - Release Notes - 51.11](release-notes/project-workspace-missing-task-grid-columns-fix-release-notes-51-11.md) — Percent Hours Spent and Billable Hours Logged from Subtasks are now available as task grid columns and on task detail.
- [Project Workspace - Mass Actions Grid Multi-Select Fix - Release Notes - 51.11](release-notes/project-workspace-mass-actions-grid-multi-select-fix-release-notes-51.md) — Mass actions in the Workspace grid now apply to your full multi-row selection instead of collapsing back to one row.
- [Project Workspace - Editable Workspace RTA Field Editor Fix - Release Notes - 51.11](release-notes/project-workspace-editable-workspace-rta-field-editor-fix-release-note.md) — Editing an empty rich text field like Description in the Editable Workspace grid now opens and closes cleanly, with no more errors.
- [Project Workspace - Ctrl+Delete Duplicate Confirmation Popup Fix - Release Notes - 51.11](release-notes/project-workspace-ctrl-delete-duplicate-confirmation-popup-fix-release.md) — Ctrl+Delete on a task now shows the delete confirmation popup once instead of twice.
- [Project Workspace — Task Status Color Mapping Fix — Release Notes — 51.9](release-notes/project-workspace-task-status-color-mapping-fix-release-notes-51-9.md) — Fixed: Custom task status color mappings configured by admins are now correctly applied to task rows in the Project Workspace.
- [Project Workspace — Task Side Panel Focus Preservation Fix — Release Notes — 51.9](release-notes/project-workspace-task-side-panel-focus-preservation-fix-release-notes.md) — Fixed: Opening or closing the Task Side Panel no longer loses the selected row highlight in the Workspace grid or scrolls the view away from the selected task. 
- [Project Workspace — TAS Transfer on Assignee Swap Fix — Release Notes — 51.9](release-notes/project-workspace-tas-transfer-on-assignee-swap-fix-release-notes-51-9.md) — Fixed: Task Assignment Schedules (TAS) now transfer correctly when swapping the task owner in the Choose Assignees modal. Contributor swaps show a warning befor
- [Project Workspace — Embed in LWR Communities — Release Notes — 51.9](release-notes/project-workspace-embed-in-lwr-communities-release-notes-51-9.md) — Release notes for Klient PSA v51.9. A new Public Workspace Community Lightning Web Component lets admins embed the public Project Workspace (Gantt) directly on 
- [Project Workspace — Chunked Task Loading for Large Projects — Release Notes — 51.9](release-notes/project-workspace-chunked-task-loading-for-large-projects-release-note.md) — Fixed: The Project Workspace now loads projects with thousands of tasks reliably. Tasks load in sequential 500-task batches when the project exceeds the configu
- [Project Workspace — Assignment UI Column Order Fix — Release Notes — 51.9](release-notes/project-workspace-assignment-ui-column-order-fix-release-notes-51-9.md) — Fixed: PA column order in the Workspace Assignment UI now persists correctly across sessions — drag-to-reorder and Move Left/Right changes are saved and restore
- [Project Workspace - Safari Display Fix - Release Notes - 51.9](release-notes/project-workspace-safari-display-fix-release-notes-51-9.md)
- [Project Workspace - Parent Task % Complete Rollup Fix - Release Notes - 51.9](release-notes/project-workspace-parent-task-complete-rollup-fix-release-notes-51-9.md) — Moving a task under a different parent now recalculates % Complete on both the new and old parent, so parent tasks no longer show stale completion values after 
- [Project Workspace - Assignment Grid Hours Entry Fix - Release Notes - 51.9](release-notes/project-workspace-assignment-grid-hours-entry-fix-release-notes-51-9.md) — Release 51.9 fix: Clicking on hours cells in the Workspace Assignment grid now consistently activates inline time entry instead of opening the Task Side Panel.
- [Project Workspace — Undo/Redo for Assignees — Task Owner Restore Fix — Release Notes — 51.7.1](release-notes/project-workspace-undo-redo-for-assignees-task-owner-restore-fix-relea.md)
- [Project Workspace — Undo/Redo for Assignees — Release Notes — 51.7](release-notes/project-workspace-undo-redo-for-assignees-release-notes-51-7.md) — Release notes for Klient PSA v51.7. Undo/redo now covers adding, removing, and replacing task assignees in the Project Workspace. New guardrails block removing 
- [Project Workspace — Point in Time Milestone Default Change — Release Notes — 51.7](release-notes/project-workspace-point-in-time-milestone-default-change-release-notes.md) — Release notes for Klient PSA v51.7. The Point in Time Milestone custom setting now defaults to ON for new installs, ensuring milestone tasks display as point-in
- [Project Workspace — Datetime Column Inline Editing — Release Notes — 51.7](release-notes/project-workspace-datetime-column-inline-editing-release-notes-51-7.md) — Release notes for Klient PSA v51.7. The Gantt grid now supports inline editing for custom datetime columns. Double-click a datetime cell to open a datetime pick
- [Project Workspace - Task Position Not Maintained on Creation - Release Notes - 51.7.1](release-notes/project-workspace-task-position-not-maintained-on-creation-release-not.md) — Fixed: New tasks created in the Workspace now appear in the correct position in the task list. Release 51.7.1.
- [Project Workspace - Non-Updateable Fields Inline Editor Fix - Release Notes - 51.7.1](release-notes/project-workspace-non-updateable-fields-inline-editor-fix-release-note.md) — Fixed an issue where system fields such as Created Date appeared editable in the Workspace grid, showing an inline editor and Mass Update option that silently d
- [Workspace — Assignment UI — Hours Disappearing Fix — Release Notes — 51.6.1](release-notes/workspace-assignment-ui-hours-disappearing-fix-release-notes-51-6-1.md) — Bug fix for the Workspace Assignment UI in Klient PSA v51.6.1. Entering hours for a new resource now correctly adds a Task Assignment rather than overwriting th
- [Project Workspace — Task Creation & Layout Fix After Upgrade — Release Notes — 51.6.2](release-notes/project-workspace-task-creation-and-layout-fix-after-upgrade-release-n.md) — Regression fix for Project Workspace in Klient PSA v51.6.2. An overly broad column guardrail introduced in v51.6 caused task creation failure and broken layouts
- [Project Workspace — Undo with Dependent Tasks Fix](release-notes/project-workspace-undo-with-dependent-tasks-fix.md) — Fixed: Undo operations in the Project Workspace timeline now correctly restore all linked dependent tasks alongside the moved task, preserving the full dependen
- [Project Workspace - Release Notes](release-notes/project-workspace-release-notes.md) — Project Workspace is a comprehensive project management interface in Klient PSA that brings together Gantt charts, task grids, resource assignments, and team co
- [Project Workspace - Milestone Duration - Release Notes](release-notes/project-workspace-milestone-duration-release-notes.md) — Release notes for Milestone Duration support in the Project Workspace. Covers the new Milestone Duration setting in Klient Configuration, 0-duration milestone b

## FAQ

- [Can I export my Project Workspace data to CSV, PDF, or Microsoft Project?](faq/can-i-export-my-project-workspace-data-to-csv-pdf-or-microsoft-project.md) — Yes, the Workspace supports CSV, PDF, PNG, and MS Project export. Click the Export button in the toolbar. The Allow Export custom setting must be enabled by you
- [How do I add a lag (delay) between dependent tasks?](faq/how-do-i-add-a-lag-delay-between-dependent-tasks.md) — Klient task dependencies support a lag (delay in days) and a dependency type. Set the lag on the Task Side Panel Predecessor tab or the Workspace Timeline (Gant
- [How do I control which columns appear in the Project Workspace grid?](faq/how-do-i-control-which-columns-appear-in-the-project-workspace-grid.md) — Columns are controlled by field sets (admin) and presets (user). Administrators configure available columns through the Grid Columns field set on Klient Task.
- [How does the Project Workspace handle projects with more than 1,000 tasks?](faq/how-does-the-project-workspace-handle-projects-with-more-than-1-000-ta.md) — Projects with 1,000+ tasks may cause loading delays. The Workspace prompts you to apply filters. Use predefined filters like Active Tasks or My Tasks.
- [How is the Project Workspace different from Salesforce standard reports and dashboards?](faq/how-is-the-project-workspace-different-from-salesforce-standard-report.md) — The Project Workspace is an interactive project management interface for real-time task management, while Salesforce reports and dashboards show static data vis
- [What is the difference between the Global Workspace and the Project Workspace in Klient PSA?](faq/what-is-the-difference-between-the-global-workspace-and-the-project-wo.md) — The Global Workspace shows all projects in a single view for portfolio management, while the Project Workspace focuses on a single project's tasks, timeline, an
- [What keyboard shortcuts are available in the Project Workspace?](faq/what-keyboard-shortcuts-are-available-in-the-project-workspace.md) — The Workspace includes comprehensive keyboard shortcuts for task creation, hierarchy management, multi-selection, deletion, and full screen. Right-click any tas
- [Why does the Global Workspace keep showing only one project when I open it?](faq/why-does-the-global-workspace-keep-showing-only-one-project-when-i-ope.md) — The Global Workspace remembers your last drill-down state. Click the backward arrow in the top-left to return to the full multi-project view.
- [Why is % Complete 100% but the Complete checkbox not checked?](faq/why-is-complete-100-but-the-complete-checkbox-not-checked.md) — On a Klient Task, the Complete checkbox follows the standard Completed status, not % Complete. Custom statuses leave it unchecked even at 100%.
