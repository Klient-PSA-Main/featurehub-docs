---
title: "Project Transpose"
type: "Release Notes"
feature: "Project Transpose"
category: "Project Management"
published: "2026-03-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009IaPKAU"
keywords: "project transpose, transpose dates, shift project dates, reschedule tasks, Klient PSA, Salesforce project management"
---

# Project Transpose

*Release Notes · [Project Transpose](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009IaPKAU)*

---

FEATURE CATEGORY: Project Management

# Project Transpose

Shift all or selected task dates across your project in a single action.

#### What's New

Project Transpose lets project managers reschedule entire projects or specific tasks by shifting dates forward or backward. Choose a target date or specify a relative offset in days, weeks, or months. Available from the Project record, Project Workspace, and Global Workspace.

3

Access Points

2

Transpose Methods

1

Flow Action

## Project Transpose: Reschedule Projects Instantly

### Project Transpose: Shift Task Dates Across Your Project

**Description:** Project Transpose provides a unified interface for shifting task dates across an entire project or a selected subset of tasks. Project managers can transpose to a specific date or by a relative offset (days, weeks, or months, earlier or later). The feature preserves task hierarchies and dependencies, and automatically redistributes Task Assignment Schedules for non-Manual scheduling modes.

![Screenshot of the Transpose Project modal with Transpose Entire Project selected and Specific Date method chosen](https://klient.com/wp-content/uploads/2026/07/project-transpose-r1-entire-project-specific-date-scaled.png)

#### Key Capabilities

#### Multiple Access Points

Launch Project Transpose from the Project record toolbar, Project Workspace, or Global Workspace. A Flow Action is also available for automation scenarios.

#### Flexible Scope Selection

Transpose the entire project at once, or use the hierarchical Task Selection Tree to pick specific parent tasks along with their children and dependent tasks.

#### Two Transpose Methods

Choose Transpose to a Specific Date with a date picker, or Transpose by Number of Days using a time value, unit (Days/Weeks/Months), and direction (Earlier/Later).

#### Automatic Schedule Redistribution

When tasks are transposed, Task Assignment Schedules are automatically redistributed for non-Manual scheduling modes. Manual mode schedules remain unchanged.

#### Invocable Flow Action

Use the Transpose Project Dates flow action to incorporate date transposition into automated workflows and scheduled processes.

#### Access

Project record toolbar (Transpose Project quick action), Project Workspace, or Global Workspace.

#### 🚨 Upgrade Considerations 🚨

- Task Assignment Schedules for non-Manual scheduling modes are automatically redistributed when tasks are transposed. Review any existing schedules after transposing.
- Manual mode Task Assignment Schedules are not affected by transpose operations and must be updated separately if needed.
- The Transpose Project Dates flow action is available for automation but should be tested in a sandbox before deploying to production.

## Features by Category

### Accessing Project Transpose

| Feature | Description |
| --- | --- |
| **Transpose Project Quick Action** | Launch transpose directly from the Project record toolbar. |
| **Transpose in Project Workspace** | Access transpose from within the Project Workspace, skipping project selection. |
| **Transpose in Global Workspace** | Access transpose from the Global Workspace with a project selector. |
| **Flow Action: Transpose Project Dates** | Invocable action for incorporating transpose into automated workflows. |

### Scope and Method

| Feature | Description |
| --- | --- |
| **Transpose Entire Project** | Shift all task dates across the entire project in one operation. |
| **Transpose Specific Tasks** | Select individual parent tasks along with their children and dependent tasks for transposition. |
| **Task Selection Tree** | Hierarchical, expandable tree view with chevrons for selecting specific tasks to transpose. |
| **Transpose to a Specific Date** | Pick an exact target date using a date picker to anchor the transpose. |
| **Transpose by Number of Days** | Specify a time value, unit (Days/Weeks/Months), and direction (Earlier/Later) for relative transposition. |

## Documentation

The following documentation is available for Project Transpose:

- **Quick Start Guide** -- Get started in 5 minutes
- **Feature Reference Guide** -- Comprehensive documentation
- **Admin Guide** -- Setup, permissions, and troubleshooting
