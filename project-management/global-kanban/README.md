# Global Kanban

**Category:** Project Management · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Global%20Kanban)

> Klient PSA Global Kanban gives teams a visual cross-project task board inside Salesforce. Drag-and-drop tasks, filter by project, and save presets for instant views.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 3 |
| [FAQ](#faq) | 7 |

## Feature Spotlight

- [Global Kanban - Feature Spotlight](feature-spotlight.md) — Klient PSA Global Kanban gives teams a visual cross-project task board inside Salesforce. Drag-and-drop tasks, filter by project, and save presets for instant v

## Quick Start Guide

- [Global Kanban - Quick Start Guide](quick-start.md) — Get started with the Global Kanban in Klient PSA. Learn to view tasks across projects, drag-and-drop between columns, customize your view, and save presets.

## Feature Reference

- [Global Kanban - Feature Reference](feature-reference.md) — Comprehensive documentation for all Global Kanban capabilities organized by category, covering Board Core, Task Management, View Configuration, Filtering, Prese

## Admin Guide

- [Global Kanban - Admin Guide](admin-guide.md) — Setup, configuration, and troubleshooting guide for Salesforce administrators managing the Global Kanban in Klient PSA.

## Release Notes

- [🔥 Global Kanban - Hide Specific Columns - Release Notes - 51.11](release-notes/global-kanban-hide-specific-columns-release-notes-51-11.md) — Hide specific Kanban board columns and restore them anytime; hidden columns are excluded from search, counts, and drag-and-drop.
- [💡 Global Kanban — Assignee Filter — Release Notes — 51.11](release-notes/global-kanban-assignee-filter-release-notes-51-11.md) — The Kanban board now has an Assignees filter — select one or more people to show only the tasks they own or are assigned to, on both the Global and Project Kanb
- [Global Kanban - Release Notes](release-notes/global-kanban-release-notes.md)

## FAQ

- [Can I create tasks directly from the Global Kanban board?](faq/can-i-create-tasks-directly-from-the-global-kanban-board.md) — Yes, there are two ways. Use the Quick Add bar at the top to type a task name and press Enter for fast creation. Or click the + icon in any column header to ope
- [Can I share my Kanban presets with other team members?](faq/can-i-share-my-kanban-presets-with-other-team-members.md) — Yes, starting with the latest Klient version, you can share saved presets directly from the Kanban board. Open the Presets dropdown, select a preset, and click 
- [How do I control which fields appear on Kanban task cards?](faq/how-do-i-control-which-fields-appear-on-kanban-task-cards.md) — Card fields are controlled by field sets on the Klient Task object. For Global Kanban, edit the Global Kanban Card Fields field set in Setup (Object Manager, Kl
- [How do I customize which columns appear on the Kanban board?](faq/how-do-i-customize-which-columns-appear-on-the-kanban-board.md) — Columns are determined by the Group By field. To add custom columns, create a picklist field on the Klient Task object and add it to the Kanban Grouping Options
- [Is there a limit to how many tasks the Kanban board can display?](faq/is-there-a-limit-to-how-many-tasks-the-kanban-board-can-display.md) — Yes, the Kanban board loads a maximum of 25 cards per column on initial load. You can click Load More at the bottom of each column to reveal additional cards. T
- [What is the difference between the Global Kanban and the Project Kanban in Klient PSA?](faq/what-is-the-difference-between-the-global-kanban-and-the-project-kanba.md) — Global Kanban shows tasks across all projects in a single board, while Project Kanban is scoped to a single project. Both share the same filters, presets, and c
- [Why do some tasks appear in a NONE column on the Kanban board?](faq/why-do-some-tasks-appear-in-a-none-column-on-the-kanban-board.md) — Tasks without a value in the active Group By field are placed in the NONE column. For example, if you group by Sprint and a task has no Sprint assigned, it appe
