---
title: "Project Import - Release Notes"
type: "Release Notes"
feature: "Project Import"
category: "Project Management"
published: "2026-06-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092U1KAI"
keywords: "project import, project template, task template, import wizard, clone project, Salesforce PSA, Klient PSA"
---

# Project Import - Release Notes

> Release notes for the Project Import Wizard feature in Klient PSA. Create projects from templates, add tasks to existing projects, and browse templates from a unified 4-tab interface.

*Release Notes · [Project Import](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092U1KAI)*

---

Baseline Release

# Project Import

Create projects from templates in seconds with the Project Import Wizard

#### What's New

The Project Import Wizard provides a unified interface for creating projects from templates, adding tasks to existing projects, and browsing reusable templates across your organization. Whether you are starting a new project from scratch or extending an active project with additional tasks, the wizard streamlines the entire process into a guided workflow.

4

Template Browsing Tabs

5

Step Import Process

2

Import Modes

## Project Import: Create Projects from Templates in Seconds

### Project Import Wizard: Template-Based Project and Task Creation

**Description:** The Project Import Wizard lets you create complete projects with tasks, assignments, sections, and checklists from reusable templates. Access the wizard from the New Project form to create a new project, or from an existing project record to add tasks. The wizard presents a 4-tab interface for browsing Project Templates, Task Templates, Existing Projects, and the Klient Marketplace, then guides you through a 5-step cloning process.

![Screenshot of Project Import Wizard with Project Templates, Task Templates, Existing Projects, and Marketplace tabs](https://klient.com/wp-content/uploads/2026/07/project-import-existing-projects-tab-v2.png)

#### Key Capabilities

#### Template-Based Project Creation

Create complete projects with tasks, assignments, sections, and checklists from reusable templates in one click. Select a project template, click **Apply to Project**, and the wizard clones the entire structure into your new project.

#### Add Tasks to Existing Projects

Import task templates into active projects to extend scope without starting from scratch. Click the **Project Import Wizard** button on any project record to add tasks from templates directly into your existing project structure.

#### 4-Tab Template Browser

Browse **Project Templates**, **Task Templates**, **Existing Projects**, and **Klient Marketplace** from a unified interface. Filter by project type and sort by recently viewed to quickly find the right template.

#### Import from Completed Projects

Import from completed projects for reference or re-use. The wizard now allows you to browse and clone from projects that have been marked as completed, expanding the pool of available templates.

![Screenshot of import progress indicator showing Project, Tasks, Assignments, Sections, and Completion steps](https://klient.com/wp-content/uploads/2026/07/project-import-s3-cloning-progress-steps-2026-07.png)

#### Access

**New Project:** App Launcher > Klient Projects > New > click the **Project Import Wizard** button

**Existing Project:** Open the project record > click the **Project Import Wizard** button

#### Upgrade Considerations

- 🚨 The **Insert Task Template** button on existing projects has been renamed to **Project Import Wizard**. If you have custom documentation, training materials, or automation referencing the old name, update them accordingly.
- 🚨 **Clone Field Sets** control which fields are copied during import. Review the Project Clone field set (on **Krow__Project__c**) and Task Clone field set (on **Krow__Task__c**) to ensure all desired custom fields are included. Fields not in these field sets are silently dropped during import.
- **Reschedule Tasks** is a critical post-import step. After importing, task dates may default to the project start date. Run the **Reschedule Tasks** action to recalculate all dates based on dependencies and durations.

## Features by Category

### Template Selection

| Feature | Description |
| --- | --- |
| **Project Import Wizard Button on New Project Form** | A button on the New Project form that opens the Project Import Wizard, providing immediate access to templates when creating a new project. |
| **4-Tab Import Interface** | Browse templates across four tabs: Project Templates, Task Templates, Existing Projects, and Klient Marketplace. |
| **Template Search and Filter** | Filter templates by project type and sort by recently viewed to quickly find the right template for your project. |
| **Template Preview** | Preview a template's task list and structure before importing, so you can confirm it meets your project requirements. |

### Import Process

| Feature | Description |
| --- | --- |
| **4-Step Cloning Progress** | A guided progress indicator tracks each stage of the import: Task(s), Task Parenting, Task Assignments and Task Sections. |
| **Clone Field Set Behavior** | The Project Clone field set (on **Krow__Project__c**) and Task Clone field set (on **Krow__Task__c**) control which fields are copied. Custom fields must be added to these field sets or values are silently dropped. |
| **Import from Completed Projects** | Clone from completed projects for reference or re-use, expanding the available template pool beyond active project templates. |
| **Reschedule Tasks After Import** | After importing, run the **Reschedule Tasks** action to recalculate all task dates based on the project start date, dependencies, and durations. |

### Add Tasks to Existing Projects

![Screenshot of Project Import Wizard button on an existing project record page for adding task templates](https://klient.com/wp-content/uploads/2026/07/project-import-existing-project-button-rn-v2-scaled.png)

| Feature | Description |
| --- | --- |
| **Project Import Wizard Button** | Click the **Project Import Wizard** button on an existing project record to add tasks from any template. Previously named "Insert Task Template," this button now opens the same unified wizard interface. |
| **Task Template Selection** | The same 4-tab browsing interface is available when adding tasks to an existing project, but the wizard skips the project creation step. |
| **Task Insertion** | Tasks from the selected template are cloned into the existing project structure. Task order is controlled by WBS numbering and may need manual adjustment after import. |

## Documentation

The following documentation is available for Project Import:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation
- **Admin Guide** — Setup, permissions, and troubleshooting
