# Project Transpose

**Category:** Project Management · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project%20Transpose)

> Project Transpose lets you shift all project task dates at once or selectively move specific tasks with their dependencies in Klient PSA for Salesforce.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 2 |
| [FAQ](#faq) | 7 |

## Feature Spotlight

- [Project Transpose](feature-spotlight.md) — Project Transpose lets you shift all project task dates at once or selectively move specific tasks with their dependencies in Klient PSA for Salesforce.

## Quick Start Guide

- [Project Transpose - Quick Start](quick-start.md)

## Feature Reference

- [Project Transpose - Feature Reference](feature-reference.md)

## Admin Guide

- [Project Transpose - Admin Guide](admin-guide.md)

## Release Notes

- [Project Transpose - Project Search in Global Workspace - Release Notes - 51.9](release-notes/project-transpose-project-search-in-global-workspace-release-notes-51.md) — Release 51.9: The Transpose Project dialog in the Global Workspace now features a type-ahead searchable project selector, replacing the static list.
- [Project Transpose](release-notes/project-transpose.md)

## FAQ

- [Can I transpose dates earlier (move a project forward in the schedule)?](faq/can-i-transpose-dates-earlier-move-a-project-forward-in-the-schedule.md) — Yes, when using **Transpose by Number of Days** you can choose either **Earlier** or **Later** as the direction. For example, selecting 2 Weeks Earlier moves al
- [Can I transpose project dates using a Salesforce Flow?](faq/can-i-transpose-project-dates-using-a-salesforce-flow.md) — Yes, the **Transpose Project Dates** invocable action is available in Flow Builder. You can automate date transpositions based on triggers — for example, automa
- [Does Project Transpose update both Start Date and Due Date on tasks?](faq/does-project-transpose-update-both-start-date-and-due-date-on-tasks.md) — Yes, both Start Date and Due Date are shifted by the same offset. The duration of each task remains the same — only the calendar position changes. For example, 
- [How does Project Transpose handle task dependencies and child tasks?](faq/how-does-project-transpose-handle-task-dependencies-and-child-tasks.md) — When transposing a specific task, all child tasks (subtasks) and dependent tasks are automatically included. The hierarchy is preserved — if a parent task moves
- [What happens to Task Assignment Schedules when I transpose project dates?](faq/what-happens-to-task-assignment-schedules-when-i-transpose-project-dat.md) — Task Assignment Schedules (TAS) are automatically recreated when tasks are transposed — Task Assignment dates sync to the new task dates, and hours are redistri
- [What is the difference between Transpose Entire Project and Transpose Specific Tasks?](faq/what-is-the-difference-between-transpose-entire-project-and-transpose.md) — **Transpose Entire Project** shifts all task dates in the project by the same amount, preserving task durations and relative spacing. **Transpose Specific Tasks
- [Where can I access Project Transpose in Klient PSA?](faq/where-can-i-access-project-transpose-in-klient-psa.md) — Project Transpose is available in three places: 1. The **Transpose Project** button on any Project record page 2. The transpose action in the **Project Workspac
