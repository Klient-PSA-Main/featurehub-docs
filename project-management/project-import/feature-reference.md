---
title: "Project Import - Feature Reference"
type: "Feature Reference"
feature: "Project Import"
category: "Project Management"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092XFKAY"
keywords: "project import wizard, project template, task template, clone project, import tasks, existing project, reschedule tasks, WBS, field set, Klient PSA, Salesforce PSA"
---

# Project Import - Feature Reference

> Comprehensive feature reference for the Project Import Wizard in Klient PSA. Documents all 28 sub-features across template selection, cloning process, adding tasks to existing projects, and configuration.

*Feature Reference · [Project Import](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092XFKAY)*

---

Feature Reference

# Project Import

Comprehensive documentation for all Project Import capabilities organized by category.

Template Selection

[1.1 Import Button](#feature-1-1) [1.2 4-Tab Import Interface](#feature-1-2) [1.3 Project Templates Tab](#feature-1-3) [1.4 Task Templates Tab](#feature-1-4) [1.5 Existing Projects Tab](#feature-1-5) [1.6 Klient Marketplace Tab](#feature-1-6) [1.7 Search & Filter](#feature-1-7) [1.8 Template Preview](#feature-1-8)

Cloning Process

[2.1 Apply to Project](#feature-2-1) [2.2 Progress Wizard](#feature-2-2) [2.3 Clone Field Sets](#feature-2-3) [2.4 Placeholder Resource Handling](#feature-2-4) [2.5 Import Completed Projects](#feature-2-5) [2.6 Reschedule Tasks](#feature-2-6)

Add Tasks to Existing Project

[3.1 Project Import Wizard Button](#feature-3-1) [3.2 Task Template Selection](#feature-3-2) [3.3 Task Insertion](#feature-3-3) [3.4 Task Order / WBS](#feature-3-4) [3.5 Task Date Recalculation](#feature-3-5) [3.6 Launch from Workspace](#feature-3-6)

Templates & Configuration

[4.1 Project Template Checkbox](#feature-4-1) [4.2 Task Template Checkbox](#feature-4-2) [4.3 Public Template Flag](#feature-4-3) [4.4 Project Clone Field Set](#feature-4-4) [4.5 Task Clone Field Set](#feature-4-5) [4.6 Disable Default Task Owner Assignment](#feature-4-6) [4.7 Permission Sets](#feature-4-7)

---

## 1. Template Selection

### 1.1 Import Button

The entry point for the Project Import Wizard, located on the New Project form.

#### What it does

Provides a button on the New Project creation form that opens the Project Import Wizard. Clicking this button launches the template browsing interface where you can select a project template, task template, existing project, or marketplace template to use as the foundation for your new project.

#### Who it's for

Project Managers and team leads who create new projects and want to start from a proven template rather than building project structures from scratch.

#### Why use it

Eliminates repetitive project setup by allowing you to clone a complete project structure — including tasks, assignments, sections, and checklists — in seconds instead of hours.

![Screenshot of Import button on the New Project creation form that launches the Project Import Wizard](https://klient.com/wp-content/uploads/2026/07/project-import-new-project-import-button-v2.png)

#### How to Use It

1. Navigate to the **Klient Projects** tab and click **New** to open the New Project form.
2. Click the **Project Import Wizard** button on the form. The Project Import Wizard opens.
3. Browse the available tabs to find the template or project you want to clone.

#### Tips

- The **Project Import Wizard** button is available on the standard New Project form. If you do not see it, confirm that your user has the appropriate permission set assigned.
- You can still fill in project details (name, account, dates) before or after importing a template.

### 1.2 4-Tab Import Interface

The Project Import Wizard presents four tabs for browsing different template sources.

#### What it does

Organizes template browsing into four distinct tabs: **Project Templates**, **Task Templates**, **Existing Projects**, and **Klient Marketplace**. Each tab provides a different source of templates or projects to clone from.

#### Who it's for

All users who create projects from templates, whether using pre-built templates, task-only structures, copies of past projects, or marketplace recipes.

#### Why use it

Provides a single, unified interface for all template sources, making it easy to find the right starting point for any new project regardless of where the template originates.

![Screenshot of the full Import interface with Project Templates, Task Templates, Existing Projects, and Klient Marketplace tabs](https://klient.com/wp-content/uploads/2026/07/project-import-s1-wizard-four-tabs-2026-07.png)

#### How to Use It

1. Open the Project Import Wizard by clicking **Project Import Wizard button** on the New Project form.
2. Click the tab that matches the type of template you want to use:

  - **Project Templates** — Full project structures marked as templates
  - **Task Templates** — Task-only structures without project-level settings
  - **Existing Projects** — Clone from any existing project in your org
  - **Klient Marketplace** — Browse pre-built templates from the Klient Recipe Marketplace

3. Browse the listed items and select the one you want to use.

#### Tips

- The **Project Templates** tab is the most commonly used starting point for standardized project creation.
- Use **Existing Projects** when you want to replicate a past project that was not set up as a formal template.

### 1.3 Project Templates Tab

Browse and select full project templates that include project settings, tasks, and structure.

#### What it does

Displays all projects that have the **Project Template** (`Krow__Project_Template__c`) checkbox enabled. These templates include the full project structure — tasks, assignments, sections, checklists, and project-level field values defined in the clone field set.

#### Who it's for

Project Managers who need to create projects using standardized, pre-approved templates maintained by their organization.

#### Why use it

Ensures consistency across projects by starting from vetted templates that include the correct task structure, assignments, and project settings.

#### How to Use It

1. In the Project Import Wizard, click the **Project Templates** tab.
2. Browse the list of available templates. Templates are sorted by recently viewed.
3. Click on a template to view its details in the preview panel.
4. Click **Apply to Project** to begin the cloning process.

#### Tips

- Only projects with the **Project Template** checkbox enabled appear on this tab. If a template is missing, verify that the checkbox is checked on the source project.
- Archived templates are excluded by default.

### 1.4 Task Templates Tab

Browse task-only templates for importing task structures without project-level settings.

#### What it does

Displays projects marked with the **Task Template** (`Krow__Task_Template__c`) checkbox. Unlike project templates, task templates focus on the task hierarchy — tasks, dependencies, durations, and assignments — without copying project-level field values.

#### Who it's for

Project Managers who want to import a standard set of tasks into a new project while maintaining their own project-level settings.

#### Why use it

Allows you to reuse proven task structures across different project types without overwriting project-level configuration.

#### How to Use It

1. In the Project Import Wizard, click the **Task Templates** tab.
2. Browse the available task templates.
3. Select a template and review its task list in the preview panel.
4. Click **Apply to Project** to import the tasks.

#### Tips

- Task templates are ideal when you have a standard set of deliverable tasks (e.g., onboarding checklist, audit steps) that apply across multiple project types.
- A project can be marked as both a Project Template and a Task Template simultaneously.

### 1.5 Existing Projects Tab

Clone from any existing project in your org, including completed projects.

#### What it does

Displays existing projects that can be used as the basis for a new project. This includes active and completed projects. You can clone the full project structure even from projects that were never formally set up as templates.

#### Who it's for

Project Managers who want to replicate a successful past project or use a completed project as the starting point for a similar engagement.

#### Why use it

Enables rapid project creation from real-world examples without requiring template setup. Particularly useful for repeating similar projects for different clients.

#### How to Use It

1. In the Project Import Wizard, click the **Existing Projects** tab.
2. Browse the list of projects. Use the filter dialog to locate the specific project you want to clone.
3. Select the project and review the preview panel.
4. Click **Apply to Project** to clone the project structure into your new project.

#### Tips

- Completed projects can be imported. Use the filter dialog to include completed projects in the list.
- Only fields included in the Clone Field Sets are copied. Custom field values are silently dropped if not in the field set.

### 1.6 Klient Marketplace Tab

Browse pre-built templates from the Klient Recipe Marketplace.

#### What it does

Provides access to the Klient Recipe Marketplace, where you can browse and import professionally designed project templates created by Klient. These templates offer industry-standard project structures and best practices.

#### Who it's for

Organizations looking for ready-made project templates that follow industry best practices, especially teams that are new to Klient PSA or setting up new project types.

#### Why use it

Accelerates adoption by providing professionally curated templates that can be used as-is or customized to fit your organization's needs.

#### How to Use It

1. In the Project Import Wizard, click the **Klient Marketplace** tab.
2. Browse the available marketplace templates.
3. Select a template to preview its structure and details.
4. Click **Apply to Project** to import the marketplace template.

#### Tips

- Marketplace templates can serve as a starting point that you customize after import to match your specific workflows.

### 1.7 Search & Filter

Filter and search templates within the Project Import Wizard to quickly find the right one.

#### What it does

Provides a filter dialog within the Project Import Wizard that lets you narrow down templates by project type. Templates are also sorted by recently viewed to surface the most relevant options first.

#### Who it's for

Users in organizations with many templates who need to quickly locate the correct one without scrolling through a long list.

#### Why use it

Saves time when your organization maintains a large library of templates by allowing you to filter by type and leveraging your recent activity to surface relevant templates.

![Screenshot of the filter dialog in the Project Import Wizard showing project type filter options](https://klient.com/wp-content/uploads/2026/07/project-import-search-filter-dialog-v2.png)

#### How to Use It

1. In any tab of the Project Import Wizard, use the filter options to narrow down the displayed templates.
2. Filter by project type to show only templates matching your desired category.
3. Recently viewed templates appear at the top of the list for quick access.

#### Tips

- If you frequently use the same templates, they will appear near the top thanks to the recently viewed sorting.
- Archived templates are excluded by default and do not appear in filter results.

### 1.8 Template Preview

View template details and task hierarchy before committing to an import.

#### What it does

Displays a details panel that shows the template's task list and hierarchy structure before you import it. This preview allows you to verify the template contains the tasks, sections, and structure you need before committing to the import.

#### Who it's for

Project Managers who want to confirm a template's contents before applying it, especially when choosing between multiple similar templates.

#### Why use it

Prevents importing the wrong template by giving you a clear view of what will be created, saving time on potential rollbacks or manual corrections.

![Annotated Klient PSA Project Import Wizard walkthrough showing the template details panel with task and checklist counts, category, typical duration and estimated effort before applying the template](https://klient.com/wp-content/uploads/2026/07/project-import-s2-template-details-panel-2026-07.png)

#### How to Use It

1. In the Project Import Wizard, click on any template in the list.
2. The details panel opens, showing the template's task hierarchy, assignments, and structure.
3. Review the contents to verify it matches your needs.
4. Click **Apply to Project** to proceed, or select a different template.

#### Tips

- Use the preview panel to compare templates side by side before making a selection.
- The preview shows the task structure as it exists in the template. After import, you can modify tasks as needed.

## 2. Cloning Process

### 2.1 Apply to Project

Initiates the cloning process after selecting a template or project to import.

#### What it does

The **Apply to Project** action starts the cloning operation. It copies the selected template's structure — including project fields, tasks, assignments, sections, and checklists — into your new project. The process is tracked via a progress wizard.

#### Who it's for

Project Managers who have selected a template and are ready to create their project from it.

#### Why use it

Performs the actual import operation, transforming a template selection into a fully populated project with all associated records.

#### How to Use It

1. After selecting and previewing a template, click the **Apply to Project** button.
2. The cloning process begins and the progress wizard displays.
3. Wait for all steps to complete. The wizard shows real-time progress through each phase.
4. Once complete, your project is populated with the template's structure.

#### Tips

- Do not navigate away from the page while the cloning process is running.
- After the import completes, always run **Reschedule Tasks** from the project Workspace interface to recalculate task dates based on your project start date and dependencies between tasks.

### 2.2 Progress Wizard

A 4-step progress indicator that tracks the cloning operation in real time.

#### What it does

Displays a four-step progress indicator during the clone process: **Task(s)**, **Task Parenting**, **Task assignment(s)**, and **Task Sections(s)**. Each step lights up as it completes, giving you visibility into the clone progress.

#### Who it's for

All users performing a project import who want to understand the status and progress of the cloning operation.

#### Why use it

Provides transparency into what the system is doing during import, so you know when each phase is complete and when the project is ready to use.

![Screenshot of the lightning-progress-indicator showing Project, Tasks, Assignments, Sections, and Completion steps](https://klient.com/wp-content/uploads/2026/07/project-import-s3-cloning-progress-steps-2026-07.png)

#### How to Use It

1. After clicking **Apply to Project**, the progress wizard appears automatically.
2. Watch as each step completes:

  - **Step 1:** Task(s) — Clones every task from the source project
  - **Step 2:** Task Parenting — Rebuilds the parent/child task hierarchy on the cloned tasks
  - **Step 3:** Task assignment(s) — Copies the resource assignments onto the cloned tasks
  - **Step 4:** Task Sections(s) — Recreates the task sections and checklist items on the new project
  - **Step 5:** Update Proposal — Updates the linked proposal (if applicable)

3. Once all steps are complete, the wizard closes and your project is ready.

#### Tips

- The **Update Proposal** step only appears when importing within a proposal workflow. For standard project creation, only the first four steps display.
- Large templates with many tasks may take longer. The progress indicator updates in real time so you can monitor the process.

### 2.3 Clone Field Sets

Field sets that control which project and task fields are copied during import.

#### What it does

Two field sets control the cloning behavior: the **Project Clone** field set on Project (`Krow__Project__c`) and the **Task Clone** field set on Task (`Krow__Task__c`). Klient PSA copies a fixed list of fields automatically (see **What is copied from the template** below). Every other field, standard Klient fields included, is copied only if it is in the matching field set; otherwise it is silently left blank on the new project or task.

#### Who it's for

Salesforce Administrators who need to configure which data is preserved when projects are cloned from templates.

#### Why use it

Ensures that important custom field values are carried over during import. Without adding custom fields to these field sets, their values will be lost in the cloning process.

#### How to Use It

1. Navigate to **Setup** > **Object Manager** > **Project** (`Krow__Project__c`) > **Field Sets**.
2. Open the **Project Clone** field set and add any custom fields that should be copied during project import.
3. Navigate to **Setup** > **Object Manager** > **Task** (`Krow__Task__c`) > **Field Sets**.
4. Open the **Task Clone** field set and add any custom task fields that should be copied.
5. Save both field sets.

#### Tips

- If custom field values are not appearing after import, check that those fields have been added to the appropriate Clone field set. This is the most common cause of missing data after import.
- Standard Klient fields are **not** all copied by default. Out of the box, the Project Clone field set contains only Project Type. Check the list below and add any standard or custom field you need carried over.

#### What is copied from the template

**Project fields copied automatically:** Billable (`Krow__Billable__c`), Billing Type (`Krow__Billing_Type__c`), Rate Card (`Krow__Rate_Card__c`), Currency (`Krow__Currency__c`), Project Budget (`Krow__Project_Budget__c`), Estimated Project Hours (`Krow__Estimated_Project_Hours__c`), Expected Revenue (`Krow__Expected_Revenue__c`), Bottom Up Planning (`Krow__Bottom_Up_Planning__c`), Color (`Krow__Color__c`), Organization (`Krow__Organization__c`), Sync Dates (`Krow__Sync_Dates__c`), Default Duration Scale (`Krow__Default_Duration_Scale__c`), Default Scheduling Mode (`Krow__Default_Scheduling_Mode__c`), Resource Manager (`Krow__Resource_Manager__c`), Resource Owner (`Krow__Resource_Owner__c`), Include Weekend (`Krow__Include_Weekend__c`), and the record type.

**Project fields NOT copied unless you add them to the Project Clone field set:** every other field, including standard Klient fields such as Practice (`Krow__Practice__c`), Region (`Krow__Region__c`), Department (`Krow__Department__c`), Location (`Krow__Location__c`), Description (`Krow__Description__c`), Primary Contact (`Krow__Primary_Contact__c`) and PO Number (`Krow__PO_Number__c`), and all of your custom fields.

**Never taken from the template:** Project Name, Owner, Account, Project Start Date and Project End Date. These come from the New Project form or from the Apex action; a blank start date becomes today. Project Status starts at its default value.

**Task fields copied automatically:** Name, Description, Task Type, Role, Priority, Billable, Milestone, Estimated Hours, Duration Scale, Scheduling Mode, Project Phase, Relative Start Days, Task Rate, Number of Resources, Visibility and the checklist settings. Dates are recalculated from the new project's start date, and Status is reset to its default value.

**Task fields NOT copied unless you add them to the Task Clone field set:** your custom task fields, and any other Klient task field not listed above.

**Also copied:** the project team, task assignments, dependencies, sections, checklists and project files. Files attached to individual tasks are not copied.

#### Warnings

- **Validation rules can block the new project.** If one of your validation rules requires a field that is not copied (for example, Practice on billable projects), the new project cannot be saved. Through the **CloneTemplateProjectAPI** Apex action this happens silently: no error is shown and no project is created. Add the required field to the Project Clone field set.
- **Checklist items keep their status.** Checklist items that are ticked in the template arrive already ticked in the new project. Keep checklist items unticked in your templates.
- **Some template values always win.** Default Scheduling Mode, Resource Manager and Resource Owner are always taken from the template when it has a value, even if a different value was entered on the New Project form.

### 2.4 Placeholder Resource Handling

Known behavior when importing templates with placeholder resource assignments.

#### What it does

When a template contains tasks assigned to placeholder resources (resources that do not have a linked User record), the import process may reassign those tasks to the project owner. This is a known behavior that occurs because the system cannot resolve the placeholder to a valid user in the target project.

#### Who it's for

Project Managers and Administrators who use placeholder resources in templates to represent roles (e.g., "Senior Developer", "QA Lead") rather than specific people.

#### Why use it

Understanding this behavior helps you plan for post-import task reassignment and ensures placeholder-based templates work as expected.

![Screenshot showing how placeholder resources are handled during template import with task ownership changes](https://klient.com/wp-content/uploads/2026/07/project-import-placeholder-resource-handling-v2.png)

#### How to Use It

1. If your template uses placeholder resources, be aware that task assignments may change during import.
2. After importing, review task assignments on the new project.
3. Reassign any tasks that were moved to the project owner back to the appropriate team members.

#### Tips

- To avoid this behavior, ensure all placeholder resources in your templates have linked User records.
- Consider using the **Disable Default Task Owner Assignment** (`Krow__Klient_Settings__c`) custom setting to control task ownership behavior during import.

### 2.5 Import Completed Projects

Import from projects that have a completed status.

#### What it does

Allows you to import from projects that have been marked as completed. Previously, only active projects and templates appeared in the import wizard. This capability lets you clone completed projects via the **Existing Projects** tab, making past successes reusable as starting points for new work.

#### Who it's for

Project Managers who want to replicate a completed project for a new client or engagement without having to keep the original project in an active state.

#### Why use it

Enables knowledge reuse from completed work. Teams can use their best past projects as templates without maintaining them in an active or template state.

#### How to Use It

1. Open the Project Import Wizard and navigate to the **Existing Projects** tab.
2. Use the filter dialog to include completed projects in the results.
3. Select the completed project you want to clone.
4. Click **Apply to Project** to import the structure into your new project.

#### Tips

- Archived templates remain excluded by default. This capability specifically applies to completed (not archived) projects.
- After importing from a completed project, remember to run **Reschedule Tasks**, from the project Workspace, to update all task dates for your new project timeline.

### 2.6 Reschedule Tasks

Critical post-import step that recalculates task dates based on the new project's start date and dependencies.

#### What it does

After importing a template, all task dates may default to the project start date because the template's original scheduling has not been recalculated for the new project context. The **Reschedule Tasks** action recalculates all task start and end dates based on the project start date, task dependencies, and durations.

#### Who it's for

All Project Managers who import projects from templates. This is a required post-import step for accurate scheduling.

#### Why use it

Without rescheduling, all imported tasks may show the same date, making the project timeline unusable. Rescheduling correctly spreads tasks across the timeline based on their dependencies and durations.

#### How to Use It

1. After the import process completes, navigate to the project record.
2. Verify that the **Project Start Date** is set correctly.
3. Click the **Reschedule Tasks** action (available on the project workspace).
4. The system recalculates all task dates based on dependencies and durations.
5. Review the Gantt view to confirm the schedule looks correct.

#### Tips

- Always run **Reschedule Tasks** immediately after every import. This is the most common step users miss, resulting in all tasks showing the same date.
- Ensure your project start date is set before rescheduling. The system uses this date as the anchor for all task date calculations.
- If task dates still look incorrect after rescheduling, verify that task dependencies and durations are properly configured in the template.

## 3. Add Tasks to Existing Project

### 3.1 Project Import Wizard Button

A button on existing project records that opens the import wizard for adding tasks.

#### What it does

The **Project Import Wizard** button appears on existing project record pages and opens the same 4-tab import wizard used for new projects. When used on an existing project, the wizard skips project creation and instead imports tasks directly into the current project's structure. This button was previously named **Insert Task Template**.

#### Who it's for

Project Managers who need to add additional task structures to an existing, in-progress project — for example, adding a new phase or a standard set of deliverable tasks.

#### Why use it

Eliminates the need to manually create tasks when adding a new phase or work stream to an existing project. Import a proven task structure in seconds.

![Screenshot of the Project Import Wizard button on an existing project record page for adding task templates](https://klient.com/wp-content/uploads/2026/07/project-import-wizard-button-existing-project-v2-scaled.png)

#### How to Use It

1. Navigate to an existing project record page.
2. Click the **Project Import Wizard** button.
3. The 4-tab import wizard opens, allowing you to browse templates and projects.
4. Select a template and click **Apply to Project** to add tasks to the current project.

#### Tips

- This button was previously labeled **Insert Task Template**. If you see references to "Insert Task Template" in older documentation or custom configurations, they refer to the same feature.
- When importing into an existing project, only the task structure is added. Project-level fields on the existing project are not overwritten.

### 3.2 Task Template Selection

Browse and select templates when adding tasks to an existing project.

#### What it does

Presents the same 4-tab import interface (Project Templates, Task Templates, Existing Projects, Klient Marketplace) when adding tasks to an existing project. The key difference is that the wizard skips the project creation step and focuses on importing the task structure only.

#### Who it's for

Project Managers adding new phases, work streams, or standardized task sets to their existing projects.

#### Why use it

Provides the same powerful template browsing experience for adding tasks to existing projects as for creating new ones.

#### How to Use It

1. Click the **Project Import Wizard** button on an existing project.
2. Browse the available tabs to find the template containing the tasks you want to add.
3. Select the template and review the preview panel to confirm the task structure.
4. Click **Apply to Project** to import the tasks into the existing project.

#### Tips

- The **Task Templates** tab is particularly useful here, as these templates are designed specifically for task-level imports.
- You can import tasks from any source tab, including from completed projects on the **Existing Projects** tab.

### 3.3 Task Insertion

Tasks from the selected template are cloned into the existing project structure.

#### What it does

Clones all tasks from the selected template and inserts them into the existing project. The cloned tasks include their hierarchy, dependencies, durations, assignments, sections, and checklists as defined in the template and controlled by the Task Clone field set.

#### Who it's for

Project Managers expanding an existing project with additional task structures.

#### Why use it

Automates the creation of complex task hierarchies within existing projects, maintaining consistency with template-defined structures.

#### How to Use It

1. After selecting a template in the import wizard (from an existing project), click **Apply to Project**.
2. The system clones the tasks and inserts them into the project.
3. Once complete, the imported tasks appear in the project's task list.
4. Review the task list and adjust order or assignments as needed.

#### Tips

- Imported tasks are added to the existing project structure. They do not replace or modify existing tasks.
- Custom task fields are only copied if they are included in the **Task Clone** field set on Task (`Krow__Task__c`).

### 3.4 Task Order / WBS

WBS numbering controls task order after import, which may need adjustment.

#### What it does

Task order in Klient PSA is controlled by WBS (Work Breakdown Structure) numbering. When tasks are imported from a template into an existing project, the WBS numbers determine where imported tasks appear in the project's task list. The numbering may need to be adjusted after import to achieve the desired task sequence.

#### Who it's for

Project Managers who need precise control over task ordering after importing tasks from a template into an existing project.

#### Why use it

Ensures that imported tasks appear in the correct position within the project's task structure, maintaining a logical workflow sequence.

![Screenshot showing task WBS numbering and order in the Gantt view after importing tasks from a template](https://klient.com/wp-content/uploads/2026/07/project-import-task-order-wbs-v2-scaled.png)

#### How to Use It

1. After importing tasks, open the project's **Gantt** view to review the task order.
2. Check the WBS numbers to see where imported tasks were placed.
3. Use drag-and-drop in the Gantt view to reorder tasks as needed.
4. Run **Reschedule Tasks** after reordering to recalculate dates based on the new sequence.

#### Tips

- If imported tasks do not appear in the expected position, use the Gantt view's drag-and-drop capability to rearrange them.
- WBS numbers are automatically recalculated when you reorder tasks in the Gantt view.

### 3.5 Task Date Recalculation

Recalculate task dates after adding tasks to an existing project.

#### What it does

When tasks are added to an existing project from a template, their dates may default to the same date (typically the project start date). The **Reschedule Tasks** action recalculates all task dates — including newly imported tasks — based on the project start date, task dependencies, and durations.

#### Who it's for

Project Managers who have added tasks to an existing project and need the new tasks to fit properly into the project timeline.

#### Why use it

Ensures that newly imported tasks are properly scheduled within the context of the existing project timeline and dependencies.

#### How to Use It

1. After importing tasks into an existing project, verify that task dependencies are set correctly between the new and existing tasks.
2. Click the **Reschedule Tasks** action on the project workspace.
3. The system recalculates all task dates, including the newly imported tasks.
4. Review the Gantt view to confirm the updated schedule.

#### Tips

- Before rescheduling, set up any dependencies between existing tasks and the newly imported tasks so the recalculation produces the correct timeline.
- This is the same **Reschedule Tasks** action used after new project creation — it works for both scenarios.

### 3.6 Launch from Workspace

Start the Project Import Wizard directly from the Workspace grid, without navigating to the project record page.

#### What it does

Opens the same four-tab Project Import Wizard used elsewhere (Project Templates, Task Templates, Existing Projects, Klient Marketplace) from two places inside the Workspace grid: the toolbar's **Action Menu** and the task row **right-click** menu.

#### Who it's for

Project Managers who are already working in the Workspace and want to add tasks from a template without leaving the grid.

#### Why use it

Skips the trip to the project record page — start the import wizard from wherever you're already working, and control exactly where the imported tasks land relative to your existing tasks.

#### How to Use It

**From the Action Menu:** Open the Action Menu dropdown in the Workspace toolbar and select **Project Import Wizard** (listed between Outdent and Reschedule Tasks). Imported tasks are appended after the project's existing tasks, the same as the project-record-page entry point.

![Screenshot of the Workspace toolbar Action Menu open with the cursor hovering the highlighted Project Import Wizard option, listed between Outdent Tasks and Reschedule Tasks](https://klient.com/wp-content/uploads/2026/09/project-import-workspace-action-menu-launch-1-scaled.png)

**From the right-click menu:** Select a single task, right-click it, and choose **Project Import Wizard** (listed between Move Task and Copy Task(s) — only shown when exactly one task is selected). Imported tasks are inserted at the same level immediately after the task you right-clicked.

![Screenshot of the Workspace grid right-click context menu with the cursor hovering the highlighted Project Import Wizard option, listed between Move Task and Copy Task(s)](https://klient.com/wp-content/uploads/2026/09/project-import-workspace-right-click-launch-1-scaled.png)

#### Tips

- The right-click entry point is only available when exactly one task is selected — with multiple tasks selected, use the Action Menu instead.
- All four tabs, including **Klient Marketplace** (see 1.6), are available from both Workspace entry points.

## 4. Templates & Configuration

### 4.1 Project Template Checkbox

Marks a project as available as a template in the Project Import Wizard.

#### What it does

The **Project Template** (`Krow__Project_Template__c`) checkbox on the Project (`Krow__Project__c`) record controls whether a project appears on the **Project Templates** tab of the Project Import Wizard. When enabled, the project becomes a selectable template for new project creation.

#### Who it's for

Salesforce Administrators and PMO leads who maintain the organization's library of project templates.

#### Why use it

Provides a simple toggle to control which projects are available as templates, making it easy to manage the template library without deleting or archiving projects.

#### How to Use It

1. Navigate to the project record you want to use as a template.
2. Edit the record and check the **Project Template** (`Krow__Project_Template__c`) checkbox.
3. Save the record.
4. The project now appears on the **Project Templates** tab in the Project Import Wizard.

#### Tips

- A project can be both a Project Template and a Task Template simultaneously.
- To remove a project from the template library, uncheck the **Project Template** checkbox.

### 4.2 Task Template Checkbox

Marks a project as a task template, making its task structure available for import.

#### What it does

The **Task Template** (`Krow__Task_Template__c`) checkbox on the Project (`Krow__Project__c`) record controls whether a project appears on the **Task Templates** tab of the Project Import Wizard. Task templates focus on providing reusable task structures.

#### Who it's for

Administrators and PMO leads who want to create reusable task structures that can be added to any project.

#### Why use it

Creates a library of reusable task structures (e.g., onboarding checklists, audit procedures, deployment steps) that can be applied to any project type.

#### How to Use It

1. Navigate to the project record containing the task structure you want to reuse.
2. Edit the record and check the **Task Template** (`Krow__Task_Template__c`) checkbox.
3. Save the record.
4. The project now appears on the **Task Templates** tab in the Project Import Wizard.

#### Tips

- Task templates are ideal for standardized work phases that apply across different project types.
- You can enable both **Project Template** and **Task Template** on the same project so it appears on both tabs.

### 4.3 Public Template Flag

Controls whether a template is visible to all users or only to the template owner.

#### What it does

The **Public Project Template** (`Krow__Public_Project_Template__c`) flag on the Project (`Krow__Project__c`) record determines template visibility. When enabled, the template is available to all users in the Project Import Wizard. When disabled, only the template owner (and users with appropriate sharing access) can see and use the template.

#### Who it's for

Administrators who manage template access and want to control which templates are available organization-wide versus limited to specific users or teams.

#### Why use it

Allows you to maintain both organization-wide standard templates and department-specific templates, controlling visibility as needed.

#### How to Use It

1. Navigate to the project template record.
2. Edit the record and check the **Public Project Template** (`Krow__Public_Project_Template__c`) checkbox to make it visible to all users.
3. Leave unchecked to restrict visibility to the template owner and users with sharing access.
4. Save the record.

#### Tips

- Use the public flag for organization-wide standard templates that all project managers should use.
- Keep department-specific templates private by leaving the public flag unchecked and using Salesforce sharing to control access.

### 4.4 Project Clone Field Set

Controls which project-level fields are copied during the import process.

#### What it does

The **Project Clone** field set on Project (`Krow__Project__c`) defines which project-level fields are copied from the template to the new project during import. Out of the box it contains only Project Type. Apart from the fields Klient PSA copies automatically, any field you want carried over, standard Klient fields such as Practice included, must be added to this field set. See [2.3 Clone Field Sets](#feature-2-3) for the full list.

#### Who it's for

Salesforce Administrators responsible for configuring the import behavior and ensuring all required project data is preserved during cloning.

#### Why use it

Prevents data loss during import by ensuring all important custom fields are included in the cloning operation. Fields not in this field set are silently dropped.

#### How to Use It

1. Navigate to **Setup** > **Object Manager** > **Project** (`Krow__Project__c`).
2. Click **Field Sets** in the left sidebar.
3. Open the **Project Clone** field set.
4. Drag custom fields from the available fields list into the field set.
5. Click **Save**.

#### Tips

- Test the import after modifying the field set to verify that custom field values are copying correctly.
- If users report missing field values after import, check this field set first — it is the most common cause.

### 4.5 Task Clone Field Set

Controls which task-level fields are copied during the import process.

#### What it does

The **Task Clone** field set on Task (`Krow__Task__c`) defines which task-level fields are copied from the template's tasks to the new project's tasks during import. Similar to the Project Clone field set, custom task fields must be added here to be preserved during cloning.

#### Who it's for

Salesforce Administrators configuring task-level cloning behavior for the import process.

#### Why use it

Ensures that task-level custom field values (such as custom categories, priority flags, or billing codes) are carried over when tasks are cloned from templates.

#### How to Use It

1. Navigate to **Setup** > **Object Manager** > **Task** (`Krow__Task__c`).
2. Click **Field Sets** in the left sidebar.
3. Open the **Task Clone** field set.
4. Drag custom task fields from the available fields list into the field set.
5. Click **Save**.

#### Tips

- This field set applies to all task cloning — whether creating a new project from a template or adding tasks to an existing project.
- Review this field set whenever new custom task fields are added to your org to decide if they should be included in the clone operation.

### 4.6 Disable Default Task Owner Assignment

Custom setting that controls task ownership behavior during import.

#### What it does

The **Disable Default Task Owner Assignment** setting in Klient Settings (`Krow__Klient_Settings__c`) controls whether imported tasks are automatically assigned to the project owner when the original assignment cannot be resolved. When enabled, tasks retain their template assignments without falling back to the project owner.

#### Who it's for

Salesforce Administrators who want to fine-tune task ownership behavior during the import process, particularly in organizations that use placeholder resources.

#### Why use it

Prevents unwanted automatic reassignment of tasks to the project owner, giving administrators more control over how task ownership is handled during import.

#### How to Use It

1. Navigate to **Setup** and search for **Custom Settings**.
2. Find **Klient Settings** (`Krow__Klient_Settings__c`) in the list and click **Manage**.
3. Edit the organization-level default or the appropriate hierarchy setting.
4. Enable the **Disable Default Task Owner Assignment** option.
5. Click **Save**.

#### Tips

- Use this setting in combination with placeholder resource management to control exactly how task assignments are handled during import.
- Test with a sample import after changing this setting to verify the behavior matches your expectations.

### 4.7 Permission Sets

Required permission sets for accessing the Project Import Wizard.

#### What it does

Access to the Project Import Wizard requires one of the following permission sets: **Klient User**, **Klient Admin**, or **Krow User**. These permission sets grant the necessary access to the import wizard components, project records, and task records needed for the cloning process.

#### Who it's for

Salesforce Administrators responsible for granting users access to project import functionality.

#### Why use it

Ensures that only authorized users can create projects from templates and import tasks, maintaining proper access control in your organization.

#### How to Use It

1. Navigate to **Setup** > **Permission Sets**.
2. Locate the appropriate permission set:

  - **Klient User** — For standard project team members who need import access
  - **Klient Admin** — For administrators who also manage templates and configuration
  - **Krow User** — Alternative permission set providing import access

3. Click the permission set name, then click **Manage Assignments**.
4. Click **Add Assignment** and select the users who need access.
5. Click **Assign**.

#### Tips

- If a user cannot see the **Import** button or the **Project Import Wizard** button, verify they have one of these permission sets assigned.
- You can combine Klient permission sets into Permission Set Groups for easier management across your user base.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Import Button | Template Selection | Open the Project Import Wizard from the New Project form |
| 1.2 | 4-Tab Import Interface | Template Selection | Browse templates from four different sources |
| 1.3 | Project Templates Tab | Template Selection | Select full project templates with project settings and tasks |
| 1.4 | Task Templates Tab | Template Selection | Select task-only structures for import |
| 1.5 | Existing Projects Tab | Template Selection | Clone from existing projects including completed ones |
| 1.6 | Klient Marketplace Tab | Template Selection | Browse pre-built marketplace templates |
| 1.7 | Search & Filter | Template Selection | Filter templates by type and sort by recently viewed |
| 1.8 | Template Preview | Template Selection | Review template task hierarchy before importing |
| 2.1 | Apply to Project | Cloning Process | Initiate the cloning operation |
| 2.2 | Progress Wizard | Cloning Process | Track import progress through 4 steps |
| 2.3 | Clone Field Sets | Cloning Process | Control which project and task fields are copied |
| 2.4 | Placeholder Resource Handling | Cloning Process | Understand placeholder assignment behavior during import |
| 2.5 | Import Completed Projects | Cloning Process | Import from projects with completed status |
| 2.6 | Reschedule Tasks | Cloning Process | Recalculate task dates after import (critical step) |
| 3.1 | Project Import Wizard Button | Add Tasks to Existing Project | Open import wizard on existing project |
| 3.2 | Task Template Selection | Add Tasks to Existing Project | Browse templates for task-only import |
| 3.3 | Task Insertion | Add Tasks to Existing Project | Clone tasks into existing project structure |
| 3.4 | Task Order / WBS | Add Tasks to Existing Project | Manage WBS numbering and task sequence after import |
| 3.5 | Task Date Recalculation | Add Tasks to Existing Project | Reschedule tasks after adding to existing project |
| 3.6 | Launch from Workspace | Add Tasks to Existing Project | Start the import wizard from the Workspace Action Menu or right-click menu |
| 4.1 | Project Template Checkbox | Templates & Configuration | Mark a project as a project template |
| 4.2 | Task Template Checkbox | Templates & Configuration | Mark a project as a task template |
| 4.3 | Public Template Flag | Templates & Configuration | Control template visibility for all users |
| 4.4 | Project Clone Field Set | Templates & Configuration | Configure project field cloning |
| 4.5 | Task Clone Field Set | Templates & Configuration | Configure task field cloning |
| 4.6 | Disable Default Task Owner Assignment | Templates & Configuration | Control task ownership behavior during import |
| 4.7 | Permission Sets | Templates & Configuration | Grant user access to the Project Import Wizard |

**Total Features: 29**
