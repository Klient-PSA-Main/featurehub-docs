---
title: "Project Import - Quick Start Guide"
type: "Quick Start Guide"
feature: "Project Import"
category: "Project Management"
published: "2026-10-31"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092sDKAQ"
keywords: "project import quick start, create project from template, add tasks to project, import wizard tutorial, Klient PSA"
---

# Project Import - Quick Start Guide

> Get started with the Project Import Wizard in 5 minutes. Learn to create projects from templates, add tasks to existing projects, and reschedule task dates.

*Quick Start Guide · [Project Import](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092sDKAQ)*

---

Quick Start Guide

# Project Import

The Project Import Wizard lets you create new projects from templates or add tasks to existing projects in seconds. Follow these three tasks to get up and running.

### In This Guide

- [Task 1: Create a New Project from a Template](#task-1)
- [Task 2: Add Tasks to an Existing Project](#task-2)
- [Task 3: Reschedule Tasks After Import](#task-3)
- [Quick Reference](#quick-reference)
- [Next Steps](#next-steps)

---

## Task 1: Create a New Project from a Template

Start a new project pre-loaded with tasks, assignments, and structure from an existing template.

1. Click the **App Launcher** (grid icon) and search for **Klient PSA**.
2. Click **New Project** to open the New Project form.
3. Click the **Project Import Wizard** button on the form.
4. The Project Import Wizard opens with four tabs. Select the **Project Templates** tab.
5. Browse or search the list of available project templates.
6. Click a template to select it. You can preview the template's task structure before confirming.
7. Click **Apply to Project** to begin the import.
8. A progress wizard walks through the cloning steps: Project & Team, Tasks, Task Assignments, Project Sections & Checklists. Wait for each step to complete.
9. When the import finishes, your new project opens with all the template's tasks, assignments, and sections ready to go.

![Screenshot of the New Project creation form showing the Import button that opens the Project Import Wizard](https://klient.com/wp-content/uploads/2026/07/project-import-new-project-import-button-v2.png)

## Task 2: Add Tasks to an Existing Project

Already have a project in progress? Import additional tasks from a task template without starting over.

1. Open the existing project record in **Klient PSA**, or open the project's **Workspace**.
2. Open the **Project Import Wizard**: click the button on the project record page, choose **Project Import Wizard** from the Workspace **Action Menu**, or right-click a single task in the Workspace grid and choose **Project Import Wizard**.
3. The same four-tab Import Wizard opens. Select the **Task Templates** tab.
4. Browse or search for the task template you want to add.
5. Select the template and click **Apply to Project**.
6. The wizard imports the tasks into your existing project structure.
7. Review the imported tasks in the **Gantt** or task list view. You may need to adjust task order or WBS numbering after import.

![Screenshot showing the Project Import Wizard button location on an existing project record for adding tasks](https://klient.com/wp-content/uploads/2026/07/project-import-wizard-button-existing-project-v2.png)

#### Tips

- The right-click entry point only appears when exactly one task is selected, and inserts the imported tasks right after that task. The project record page button and the Workspace Action Menu both add imported tasks after the project's existing tasks instead.

## Task 3: Reschedule Tasks After Import

After importing, task dates may default to the project start date. Use **Reschedule Tasks** to recalculate all dates based on dependencies and durations.

1. Open the project that you just imported tasks into.
2. On the Project Workspace, open **Actions** and click **Reschedule Tasks**.
3. The system recalculates all task start and end dates based on:

  - **Project start date** — the anchor for all scheduling
  - **Task dependencies** — predecessor and successor relationships
  - **Task durations** — the planned effort for each task

4. Review the updated task dates in the **Gantt** view to confirm the schedule looks correct.

![Screenshot showing the Reschedule Tasks action being used to recalculate task dates after template import](https://klient.com/wp-content/uploads/2026/07/project-import-reschedule-tasks-v2-scaled.png)

## Quick Reference

| Action | How |
| --- | --- |
| Create project from template | **New Project > Project Import Wizard Button > Project Templates > Apply to Project** |
| Add tasks to existing project | **Project record (or Workspace Action Menu / right-click) > Project Import Wizard > Task Templates > Apply to Project** |
| Reschedule task dates | **Project record > Project Workspace > Actions > Reschedule Tasks** |
| Preview a template before import | **Select a template in the wizard to view its task structure** |

## Troubleshooting

### Common Issues

#### Issue: All imported tasks have the same date

**Cause:** Task dates default to the project start date when dependencies have not been recalculated.

**Solution:**

1. Open the project record.
2. Open the Workspace
3. Click the **Reschedule Tasks** action to recalculate dates based on dependencies and durations.

#### Issue: Template does not appear in the Import Wizard

**Cause:** The project is not marked as a template, or you do not have the required permission set.

**Solution:**

1. Ask your administrator to verify the **Project Template (Krow__Project_Template__c)** [XXX] checkbox is enabled on the template project.
2. Confirm you have the **Klient User**, **Klient Admin**, or **Krow User** permission set assigned.

#### Issue: Task order is different after import

**Cause:** WBS numbering may be resequenced during import.

**Solution:**

1. Open the **Gantt** view on the project.
2. Drag and drop tasks to rearrange them into the correct order.

## Next Steps

#### Feature Reference

Explore all Project Import Wizard capabilities, including all four import tabs and template preview options.

#### Admin Guide

Configure Clone Field Sets, permission sets, and custom settings to control import behavior for your team.

#### Gantt View

Learn to manage task schedules, dependencies, and WBS ordering in the Gantt chart after import.
