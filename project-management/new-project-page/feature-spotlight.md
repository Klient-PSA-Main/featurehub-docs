---
title: "New Project Page - Feature Spotlight"
type: "Feature Spotlight"
feature: "New Project Page"
category: "Project Management"
published: "2026-08-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095QHKAY"
keywords: "Salesforce project creation, PSA new project form, Klient PSA project setup, project templates Salesforce"
---

# New Project Page - Feature Spotlight

> Feature Spotlight for the New Project Page in Klient PSA. Create projects with customizable fields, contributor assignment, and one-click template import.

*Feature Spotlight · [New Project Page](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095QHKAY)*

---

Klient Feature Spotlight

# Klient PSA - New Project Page: Create Projects in Seconds with Smart Defaults and Templates

A streamlined project creation form with customizable fields, contributor assignment, and one-click template import

Published on February 27, 2026

Project creation in Salesforce often involves navigating multiple screens, manually entering fields, and relying on tribal knowledge to ensure consistency. Teams without a standardized process end up with incomplete records, missing assignments, and duplicated effort when spinning up new engagements. The result is wasted time and unreliable project data from the very first step.

The **New Project Page** in Klient PSA replaces that scattered workflow with a single, centralized form. It combines smart field configuration, contributor assignment, and template import into one streamlined interface. Whether you are a project manager launching a new engagement or an operations lead standardizing delivery across teams, the New Project Page gives you a consistent starting point that adapts to your organization's setup.

## How It Works: From Click to Project in Under a Minute

The New Project Page is accessible from three locations across the application. Once opened, the form presents your configured fields, lets you assign contributors, and optionally imports a template to pre-populate project structure and settings. Fill in the details, click Save, and your new `Krow__Project__c` record is ready with all the data it needs.

### Access the New Project Page from Anywhere

Klient PSA provides three access points for creating a new project, each suited to a different workflow context:

- **Klient Projects Tab Button:** Navigate to the Klient Projects tab and click the **New Project** button. This is the primary access point when you are working from the project list view and want to create a project from scratch or from a template.
- **Global Quick Action:** Use the global action menu from any record in Salesforce to launch the New Project form without navigating away from your current context. This is ideal when a conversation on an Account or Opportunity triggers the need to spin up a project immediately.
- **Project Related List Button:** On any parent record (such as an Account or Opportunity) that displays a Projects related list, click the **New Project** button directly from that list. The new project is automatically associated with the parent record.

### Fill in Project Details with Smart Field Configuration

The form starts with a set of core fields that appear on every New Project Page:

- **Project Name** (required, max 70 characters): The display name for the project record.
- **Project Owner/Manager:** Assign the user responsible for the project.
- **Contributors:** A typeahead field that searches across Resources, Queues, and Teams. Add multiple contributors in a single step.
- **Show Community Users:** Toggle to include external community users in the contributor search.
- **Notify by Email:** Option to send email notifications to assigned contributors upon project creation.

Beyond the core fields, the form supports two configuration modes that determine which additional fields appear:

- **Field Set Mode (Default):** Fields are driven by the `Krow__Project__c` object's **Project_Details** field set. Every user sees the same uniform form, and administrators control which fields appear by editing the field set in Setup. This mode supports dependent picklists.
- **Record Type Mode (Advanced):** When enabled, fields are driven by the page layout assigned to each Record Type. Different Record Types can present different fields, making this mode suitable for organizations that manage multiple project types with distinct data requirements. Dependent picklists are also supported in this mode.

### Import from Templates with One Click

The New Project Page includes a **Project Import Wizard** button that connects project creation to your organization's template library. The import process works as follows:

1. Click the **Project Import Wizard** button on the New Project form.
2. Browse or search for an existing project template.
3. Select the template. Template values populate the form fields immediately.
4. Review and adjust any pre-filled values. Any field you modify on the form overrides the corresponding template value.
5. Click **Save** to create the project with the combined template and form data.

Fields that are not displayed on the New Project form but exist in the **Project_Clone** field set are still inherited from the template behind the scenes. This ensures that the new project receives a complete set of configuration values without requiring every field to be visible on the form.

For detailed information on configuring and using templates, see the [Project Import Quick Start Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project Import&tab=quickstart), [Feature Reference](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project Import&tab=reference), and [Admin Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project Import&tab=admin).

## Key Benefits for Project Managers and Teams

#### Consistent Project Setup

Every project starts with the same required fields and validation rules, regardless of who creates it. Field Sets and Record Types give administrators control over what information is captured, reducing incomplete records and data quality issues across the portfolio.

#### Flexible Form Configuration

Choose between Field Set mode for a uniform experience or Record Type mode for differentiated forms by project type. Both modes support dependent picklists, so teams can use guided data entry without sacrificing flexibility.

#### Fast Template-Based Creation

The integrated Project Import Wizard lets teams reuse proven project structures. Template values populate instantly, and the Project_Clone field set ensures inherited configuration travels with the new project, even for fields not shown on the form.

## How Teams Use the New Project Page

The shift from manual project creation to the New Project Page changes both the speed and reliability of project setup. Below is a comparison of the traditional workflow and the streamlined approach available in Klient PSA.

#### The Traditional Workflow

- Navigate to the Projects object and create a new record using the standard Salesforce form.
- Manually enter each field value with no guidance on which fields are required for your project type.
- Switch to a separate screen or record to look up and assign team members one at a time.
- Copy and paste values from a previous project or spreadsheet to replicate a template structure.
- Discover missing or inconsistent data weeks later when reporting breaks or milestones are incorrect.

#### With Klient PSA - New Project Page

- Open the New Project form from the Projects tab, a Global Quick Action, or a related list on any parent record.
- Optionally click the Project Import Wizard button to select a template and pre-fill fields instantly.
- Review the form, assign contributors using the typeahead search, and click Save to create a fully configured project in one step.

### What Changes

With the New Project Page, project creation moves from a multi-step, error-prone process to a guided, single-form experience. Teams no longer need to remember which fields to fill in or where to find template values. The form presents exactly the fields your administrator has configured, and the template import handles the rest.

Adoption is straightforward. Administrators configure the Project_Details field set or assign Record Types and page layouts once, and every user immediately sees the updated form. There is no per-user setup, and the three access points mean that project creation fits naturally into existing workflows, whether users start from the Projects tab, a Quick Action, or a related list.

The net result is faster project setup, cleaner data from day one, and a repeatable process that scales across teams and project types. Organizations that rely on templates gain additional efficiency, as the Project Import Wizard and Project_Clone field set ensure that institutional knowledge is baked into every new project automatically.

### Screenshots

![Klient PSA New Project page form fully filled in, showing Project Name, Project Owner, Project Team, Account, Project Type, Billing Type, Rate Card, Currency, dates, status, description and budget fields](https://klient.com/wp-content/uploads/2026/07/new-project-page-s1-new-project-form-populated-scaled.png) ![Klient PSA New Project Import dialog on the Task Templates tab, listing available templates with several added to the Selected Templates panel and an Apply to Project button](https://klient.com/wp-content/uploads/2026/07/new-project-page-s2-import-wizard-templates.png)

New Project Page Feature Spotlight — Klient PSA
