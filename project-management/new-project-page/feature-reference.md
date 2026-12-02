---
title: "New Project Page - Feature Reference"
type: "Feature Reference"
feature: "New Project Page"
category: "Project Management"
published: "2026-11-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095RtKAI"
keywords: "new project page, project creation, field set, record type, contributors, project template, Klient PSA, Salesforce PSA"
---

# New Project Page - Feature Reference

> Complete Feature Reference for the New Project Page in Klient PSA. Covers all 17 capabilities across project access, form fields, dynamic configuration, template import, and admin settings.

*Feature Reference · [New Project Page](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095RtKAI)*

---

Feature Reference

# New Project Page

Comprehensive documentation for all New Project Page capabilities in Klient PSA, organized by workflow category. Covers 17 sub-features across project access, form fields, dynamic configuration, template import, and admin settings.

Accessing the New Project Page

[1.1 Klient Projects Tab](#feature-1-1) [1.2 Global Quick Action](#feature-1-2) [1.3 Related List Button](#feature-1-3)

Core Fields

[2.1 Project Name](#feature-2-1) [2.2 Project Owner](#feature-2-2) [2.3 Contributors Typeahead](#feature-2-3) [2.4 Show Community Users](#feature-2-4) [2.5 Notify by Email](#feature-2-5) [2.6 Save and Cancel](#feature-2-6)

Dynamic Fields

[3.1 Field Set Mode](#feature-3-1) [3.2 Record Type Mode](#feature-3-2) [3.3 Enable Record Types Toggle](#feature-3-3) [3.4 Picklist Handling](#feature-3-4)

Project Import Wizard

[4.1 Import Wizard Button](#feature-4-1) [4.2 Template Selection](#feature-4-2) [4.3 Form Value Override](#feature-4-3)

Configuration and Admin

[5.1 Project_Details Field Set](#feature-5-1) [5.2 Project_Clone Field Set](#feature-5-2) [5.3 Muting Permission Sets](#feature-5-3) [5.4 Organization on Project Resource](#feature-5-4)

---

## 1. Accessing the New Project Page

### 1.1 Klient Projects Tab - New Project Button

The primary entry point for creating a new project in Klient PSA, accessible from the Klient Projects list view.

#### What it does

Opens the New Project Page directly from the Klient Projects tab. The **New Project** button appears at the top of the project list view and launches the full project creation form.

#### Who it's for

Project Managers and team leads who regularly create projects and prefer working from the centralized project list view.

#### Why use it

Provides the most direct and familiar path to project creation. The project list view gives context on existing projects before creating a new one.

![Klient Projects tab list view in Klient PSA with the New button highlighted at the top right of the project list](https://klient.com/wp-content/uploads/2026/07/new-project-page-f1-klient-projects-new-button-scaled.png)

#### How to Use It

1. Open the **App Launcher** and search for **Klient PSA**.
2. Select the **Klient PSA** app to open it.
3. Click the **Klient Projects** tab in the navigation bar.
4. Click the **New Project** button at the top of the list view.
5. The New Project Page opens with all available form fields.

#### Tips

- The **New Project** button is available on all project list views, not just the default view.
- If you do not see the button, confirm your user has Create permission on the `Krow__Project__c` object.

### 1.2 Global Quick Action - New Project

Create a project from anywhere in Salesforce using the global action menu.

#### What it does

Provides a global quick action accessible from the **+** icon in the Salesforce header. Launches the New Project form in a new browser tab, allowing you to keep your current page open.

#### Who it's for

Users who need to create projects quickly while working in other parts of Salesforce, such as reviewing an Account or Opportunity.

#### Why use it

Eliminates context switching. You can create a project without leaving the record you are currently viewing.

#### How to Use It

1. From any Salesforce page, click the **+** (Global Actions) icon in the top navigation bar.
2. Select **New Project** from the list of available actions.
3. The New Project form opens in a new browser tab.
4. Complete the form fields and click **Save**.

#### Tips

- The global quick action must be added to the Global Actions layout by a Salesforce Administrator for it to appear.
- The modal form displays the same fields as the full New Project Page.

### 1.3 Project Related List - New Project Button

Create a project directly from a parent record's related list, such as an Account.

#### What it does

Opens the New Project Page from the **Klient Projects** related list on a parent record (for example, an Account record). The parent record's relationship field is automatically populated on the new project.

#### Who it's for

Account managers and delivery leads who want to create projects in the context of a specific Account or parent record.

#### Why use it

Saves time by auto-populating the parent relationship. Ensures projects are associated with the correct Account from the start.

#### How to Use It

1. Navigate to a parent record (for example, an Account record).
2. Scroll to the **Klient Projects** related list.
3. Click the **New Project** button on the related list.
4. The New Project form opens with the **Account** field pre-populated.
5. Complete the remaining fields and click **Save**.

#### Tips

- The related list button is available on any object that has a relationship to `Krow__Project__c`.
- Pre-populated fields from the parent record can be overwritten if needed.

## 2. New Project Form - Core Fields

### 2.1 Project Name Field

The required project name field that identifies the project throughout Klient PSA.

#### What it does

Captures the name of the project. This is a required field with a maximum length of 70 characters. The project name is displayed across all Klient views including Gantt charts, boards, timesheets, and reports.

#### Who it's for

All users creating a project. Every project must have a name.

#### Why use it

Provides the primary identifier for the project. A clear, descriptive name helps team members find and reference the project quickly.

#### How to Use It

1. Click into the **Project Name** field at the top of the New Project form.
2. Enter a descriptive project name (maximum 70 characters).
3. The field is required. You cannot save the project without a name.

#### Tips

- Use a consistent naming convention across your organization (for example, "Client Name - Project Type - Year").
- Keep names concise. Long names may be truncated in list views and the Gantt chart.
- The 70-character limit is enforced by the form. Characters beyond the limit are not accepted.

### 2.2 Project Owner / Project Manager

Assign the primary owner and manager of the project at creation time.

#### What it does

Sets the **Project Owner** field on the `Krow__Project__c` record. By default, this is set to the user creating the project. You can change it to any active user with access to the Klient app. The Project Owner is automatically added as a project contributor.

#### Who it's for

Project Managers, PMO leads, and anyone responsible for assigning project ownership.

#### Why use it

Establishes clear project ownership from the start. The Project Owner has full access to manage the project, assign resources, and track progress.

#### How to Use It

1. The **Project Owner** field defaults to the current logged-in user.
2. To change the owner, clear the field and begin typing a user name.
3. Select the desired user from the search results.
4. The selected user becomes the Project Owner and is automatically added as a `Krow__Project_Resources__c` record for the project.

#### Tips

- The Project Owner must have an active `Krow__Project_Resources__c` record to appear in the lookup.
- Changing the Project Owner after creation updates the ownership but does not remove the original owner from the contributors list.

### 2.3 Contributors Typeahead - Resources, Queues, and Teams

Add project team members at creation time using a unified typeahead search across resources, queues, and teams.

#### What it does

Provides a typeahead search field that searches across three entity types simultaneously: individual `Krow__Project_Resources__c` records, Salesforce Queues, and Klient Teams. Selected contributors are added as project team members when the project is saved.

#### Who it's for

Project Managers who want to assemble the project team during initial project setup.

#### Why use it

Eliminates the need to navigate to the project record after creation to add team members. Adding contributors upfront ensures the team has immediate access to the project.

#### How to Use It

1. Click into the **Contributors** field on the New Project form.
2. Begin typing a name. The typeahead searches across Resources, Queues, and Teams.
3. Select one or more results. Each selection appears as a pill below the field.
4. To remove a contributor, click the **X** on the pill.
5. When you save the project, all selected contributors are created as `Krow__Project_Resources__c` records linked to the new project.

#### Tips

- The typeahead requires at least two characters before displaying results.
- Queues and Teams expand to their individual members when saved, creating one `Krow__Project_Resources__c` record per member.
- The Project Owner is automatically added as a contributor. You do not need to add them separately.

### 2.4 Show Community Users Checkbox

Toggle the visibility of Experience Cloud community users in the contributors typeahead.

#### What it does

When checked, the **Show Community Users** checkbox expands the contributors typeahead to include Experience Cloud (Community) users in addition to internal users. By default, only internal users are shown.

#### Who it's for

Project Managers who work with external consultants, contractors, or client-facing community users that need project access.

#### Why use it

Allows adding external collaborators to a project during creation without switching to a separate workflow.

#### How to Use It

1. On the New Project form, locate the **Show Community Users** checkbox near the Contributors field.
2. Check the box to include community users in the typeahead search results.
3. Type in the Contributors field. Community users now appear alongside internal users in the results.

#### Tips

- Community users must have an active `Krow__Project_Resources__c` record to appear in the typeahead.
- This checkbox only affects the contributors search. It does not change any project sharing or visibility settings.

### 2.5 Notify by Email Checkbox

Send an email notification to contributors when they are added to the project.

#### What it does

When checked, the **Notify by Email** checkbox sends an email notification to each contributor added to the project upon save. The email informs team members that they have been added to a new project.

#### Who it's for

Project Managers who want to ensure team members are immediately aware of their new project assignment.

#### Why use it

Keeps team members informed without requiring a separate communication step. Reduces the risk of contributors missing their project assignment.

#### How to Use It

1. Add one or more contributors to the project using the Contributors typeahead.
2. Check the **Notify by Email** checkbox.
3. Click **Save**. Each selected contributor receives an email notification about their assignment.

#### Tips

- If no contributors are added, the checkbox has no effect.
- The email notification is sent only at creation time. Adding contributors later uses a separate notification process.

### 2.6 Save and Cancel Buttons

Commit or discard the new project form data.

#### What it does

**Save** validates all required fields, creates the `Krow__Project__c` record, creates `Krow__Project_Resources__c` records for each contributor, and redirects to the new project detail page. **Cancel** discards all entered data and returns to the previous page.

#### Who it's for

All users creating a project.

#### Why use it

Save commits the project and all associated data in a single action. Cancel provides a safe exit without creating any records.

#### How to Use It

1. Complete all required fields on the New Project form.
2. Click **Save** to create the project. You are redirected to the new project detail page.
3. Alternatively, click **Cancel** to discard all entered data and return to the previous page.

#### Tips

- If a required field is missing, the form highlights the field and displays a validation message. The project is not created until all required fields are completed.
- After a successful save, you can immediately begin adding tasks, scheduling resources, or configuring project details on the project record.

## 3. New Project Form - Dynamic Fields

### 3.1 Field Set Mode - Project_Details Field Set

The default mode that displays project fields based on the Project_Details field set configuration.

#### What it does

When the `Krow__Krow_Configuration__c.Krow__Enable_Record_Types__c` setting is unchecked (the default), the New Project form displays fields defined in the `Krow__Project__c.Project_Details` field set. Administrators control which fields appear on the form by adding or removing fields from this field set.

#### Who it's for

All users creating projects in organizations that use a single, consistent project form layout.

#### Why use it

Field Set mode provides a simple, centralized way to control the project creation form. It is the default configuration and works well for organizations that do not require different forms for different project types.

#### How to Use It

1. Open the New Project Page using any access method (tab, quick action, or related list).
2. The form displays all fields from the `Project_Details` field set in the order they are defined.
3. Complete the displayed fields and click **Save**.

#### Tips

- The default `Project_Details` field set includes fields such as **Account**, **Project Type**, **Billing Type**, **Billable**, **Rate Card**, **Currency**, **Project Start Date**, **Project End Date**, **Project Status**, **Description**, **Estimated Project Hours**, **Expected Revenue**, **Project Budget**, **Default Scheduling Mode**, **Global Project**, **Completion Method**, and **Bottom Up Planning**.
- Administrators can add custom fields to this field set to capture additional data at project creation time.
- Field Set mode is the default. No additional configuration is needed beyond managing the field set.

### 3.2 Record Type Mode - Page Layout Driven

An optional mode where the New Project form layout is driven by the selected Record Type and its associated page layout.

#### What it does

When `Krow__Krow_Configuration__c.Krow__Enable_Record_Types__c` is checked, the New Project form first prompts the user to select a Record Type. The form then displays fields based on the page layout assigned to the selected Record Type, instead of the `Project_Details` field set.

#### Who it's for

Organizations that manage different project types (for example, Internal, Client, and Fixed Fee) and need different form layouts for each type.

#### Why use it

Record Type mode allows different project types to show only the relevant fields, reducing form clutter and guiding users through the correct data entry for each project type.

#### How to Use It

1. An administrator enables Record Type mode by checking the `Krow__Enable_Record_Types__c` setting (see sub-feature 3.3).
2. Open the New Project Page. A Record Type selector appears at the top of the form.
3. Select the appropriate Record Type from the dropdown.
4. The form refreshes to display fields based on the page layout assigned to that Record Type.
5. Complete the displayed fields and click **Save**.

#### Tips

- Record Types must be configured on the `Krow__Project__c` object before enabling this mode.
- Each Record Type should have an assigned page layout in Salesforce Setup to control which fields appear.
- If only one Record Type is available to the user, that Record Type is automatically selected and the selector may not appear.

### 3.3 Enable Record Types Configuration Toggle

The configuration setting that switches the New Project form between Field Set mode and Record Type mode.

#### What it does

The `Krow__Krow_Configuration__c.Krow__Enable_Record_Types__c` checkbox controls how the New Project form determines its field layout. When unchecked (default), the form uses the `Project_Details` field set. When checked, the form uses Record Type page layouts.

#### Who it's for

Salesforce Administrators who need to configure how the New Project form behaves for their organization.

#### Why use it

Provides organizational flexibility. Simple organizations can use the default field set approach. Organizations with multiple project types can enable Record Type mode for customized form layouts per project type.

#### How to Use It

1. Navigate to **Setup** and search for **Custom Settings**.
2. Find and click **Krow Configuration** (`Krow__Krow_Configuration__c`).
3. Click **Manage**, then edit the organization-level record.
4. Check or uncheck the **Enable Project Record Types** (`Krow__Enable_Record_Types__c`) checkbox.
5. Click **Save**. The New Project form behavior changes immediately for all users.

#### Tips

- Before enabling Record Type mode, ensure Record Types and corresponding page layouts are configured on `Krow__Project__c`.
- Switching modes does not affect existing projects. It only changes the form experience for new project creation and project editing.
- This setting is a global toggle. It applies to all users in the organization.

### 3.4 Picklist Handling - Dependent Fields and Multi-Select

How picklist fields behave on the New Project form: dependent picklists filter to valid values, and multi-select picklists render as searchable checkbox groups.

#### What it does

Covers two picklist behaviours. **Dependent picklists** update automatically when a controlling field value changes, showing only the relevant values. **Multi-select picklists** render as a group of checkboxes inside a bordered box rather than a native multi-select list, with an adaptive column layout, a search box on longer fields, and removable pills summarising the current selection. Both apply in Field Set mode and Record Type mode.

#### Who it's for

Organizations that use dependent picklists on `Krow__Project__c` to enforce data quality (for example, a **Project Sub-Type** field dependent on **Project Type**), and anyone completing a form that includes multi-select picklist fields added by an administrator.

#### Why use it

Dependent picklists ensure users can only select valid field combinations, reducing data entry errors at the point of project creation. The checkbox group makes selecting several values a single click each - the native multi-select list required Ctrl or Cmd + click, and a plain click silently cleared every prior selection.

![New Project form in Klient PSA showing a Service Lines multi-select picklist as a checkbox group, with a Search values box above fifteen values laid out three across, three values ticked and repeated as removable pills under a Selected (3): caption, and a required Delivery Regions group below marked with a red asterisk](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000018IJTn&d=%2Fa%2FN300000PrpsP%2F57l81C0MLYzc_eGI_1.5o0A13f7Y0PHStpteDMPsHmQ&asPdf=false)

#### How to Use It - Dependent Picklists

1. On the New Project form, select a value in a controlling picklist field.
2. The dependent picklist automatically updates to show only the options that correspond to the selected controlling value.
3. Select the appropriate value from the filtered dependent picklist.

#### How to Use It - Multi-Select Checkbox Groups

1. Locate the multi-select field. Its values appear as a group of checkboxes, laid out in **1 column** up to 4 values, **2 columns** up to 12, and **3 columns** above 12.
2. Tick each value you want. No Ctrl or Cmd key is needed, and ticking one value never clears the others.
3. On a field with more than 12 values, type in the **Search values...** box to narrow the list. A **Showing n of m** count appears while a filter is active.
4. Review your picks in the **Selected (n):** pill row below the values.
5. Remove a value by clicking the **×** on its pill, or by unticking it in the grid.
6. Required multi-selects are marked with a red asterisk. Leaving one empty blocks **Save** with the message *"<Field Label> is required."*

#### Tips

- Dependent picklists are configured in Salesforce Setup on the `Krow__Project__c` object, not in Klient settings.
- If the controlling field has no value selected, the dependent picklist shows no options or all options, depending on your Salesforce configuration.
- Both standard Salesforce dependent picklists and custom lookup filters are supported.
- When a controlling field filters a dependent multi-select down to no available values, the checkbox group shows *"No values available for the current selection"* instead of an empty box.
- Searching a multi-select only hides values on screen. A ticked value is still saved even while the search filter is hiding it.
- Checkbox grids taller than 8 rows scroll inside the field instead of pushing the rest of the form off screen.
- Switching project templates **replaces** the previous multi-select selection rather than adding to it, and a template default holding several values (for example `A;B`) pre-ticks every one of them.
- The checkbox group is used on the New Project form. New Task and Project Detail still use the native multi-select list.

## 4. Project Import Wizard (Reference Only)

The Project Import Wizard is accessible from the New Project form and enables you to create a project from a pre-configured template. This section provides a brief reference. For complete documentation, see the dedicated Project Import Wizard articles linked below.

### 4.1 Project Import Wizard Button on Form

Launches the Project Import Wizard directly from the New Project form.

#### What it does

The **Project Import Wizard** button on the New Project form opens the template-based project creation workflow. It allows you to select a project template and import its tasks, sections, and structure into the new project.

#### Who it's for

Project Managers who want to create standardized projects from reusable templates.

#### Why use it

Saves significant setup time by importing an entire project structure (tasks, sections, assignments) from a template instead of building from scratch.

#### How to Use It

1. On the New Project form, click the **Project Import Wizard** button.
2. The import wizard opens and displays available project templates.
3. Follow the wizard steps to select and import a template.

#### Tips

- For complete step-by-step instructions, see the [Project Import Wizard - Quick Start Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project Import Wizard&tab=quickstart).

### 4.2 Template Selection and Import

Select a project template and import its structure into the new project.

#### What it does

The template selection step displays all available project templates, including organizational templates (marked with the `Krow__Project_Template__c` flag) and public templates. Selecting a template imports its tasks, sections, task assignments, and other configured items into the new project.

#### Who it's for

Project Managers creating projects that follow a repeatable structure.

#### Why use it

Ensures consistency across similar projects and eliminates manual recreation of common project structures.

#### How to Use It

1. In the Project Import Wizard, browse or search for the desired template.
2. Select the template and review the items to be imported.
3. Confirm the import. The template structure is applied to the new project.

#### Tips

- For detailed template selection options and filtering, see the [Project Import Wizard - Feature Reference](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project Import Wizard&tab=reference).

### 4.3 Form Values Override Template - Project_Clone Field Set

Values entered on the New Project form take priority over template values, with inheritance controlled by the Project_Clone field set.

#### What it does

When importing from a template, any values you have already entered on the New Project form (such as Project Name, Account, or Start Date) override the corresponding template values. Fields not entered on the form inherit their values from the template, but only for fields included in the `Krow__Project__c.Project_Clone` field set.

#### Who it's for

Project Managers and Administrators who need to understand how form data and template data are merged.

#### Why use it

Provides predictable behavior when combining manual data entry with template import. Ensures user-entered values are never overwritten by template defaults.

#### How to Use It

1. Enter values on the New Project form (for example, Project Name, Account).
2. Click **Project Import Wizard** and select a template.
3. The form values you entered take priority. Template values populate only the fields you left blank, and only for fields in the `Project_Clone` field set.

#### Tips

- The `Project_Clone` field set controls which fields are inherited from the template. By default, it includes `Krow__Project_Type__c`. Administrators can add more fields to this field set.
- Fields not in the `Project_Clone` field set are never copied from the template, even if they have values.
- For admin configuration of the Project_Clone field set, see the [Project Import Wizard - Admin Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project Import Wizard&tab=admin).

## 5. Configuration and Admin

### 5.1 Project_Details Field Set Configuration

Configure which fields appear on the New Project form in Field Set mode.

#### What it does

The `Krow__Project__c.Project_Details` field set controls the fields displayed on the New Project form when Record Type mode is disabled (the default). Administrators add or remove fields from this field set to customize the project creation form. The field set also controls the project edit form.

#### Who it's for

Salesforce Administrators who need to customize the New Project form layout.

#### Why use it

Provides a no-code method to control the project creation form. Add fields to capture data your organization needs. Remove fields to simplify the form and reduce unnecessary data entry.

#### How to Use It

1. Navigate to **Setup** and go to **Object Manager**.
2. Search for and select **Project** (`Krow__Project__c`).
3. Click **Field Sets** in the left sidebar.
4. Click **Project Details** (`Project_Details`).
5. Drag fields from the available fields palette into the field set. Reorder fields by dragging them within the set.
6. Click **Save**. The New Project form updates immediately.

#### Tips

- Fields in the "Displayed" section of the field set appear on the form. Fields in the "Available" section are configured but not shown.
- Required fields added to the field set are enforced on the form. Users cannot save without completing them.
- The same field set is used for both project creation and project editing.
- Custom fields added to `Krow__Project__c` can be included in this field set.

### 5.2 Project_Clone Field Set Configuration

Configure which fields are inherited from a template when importing a project.

#### What it does

The `Krow__Project__c.Project_Clone` field set defines which fields are copied from a template project to the new project during the Project Import Wizard workflow. Only fields in this field set are inherited from the template. All other fields retain whatever value the user entered on the form (or are left blank).

#### Who it's for

Salesforce Administrators who want to control template inheritance behavior.

#### Why use it

Gives precise control over which template values are carried forward. Prevents unwanted data from being copied (for example, preventing a template's Account or Budget from overwriting the user's intended values).

#### How to Use It

1. Navigate to **Setup** and go to **Object Manager**.
2. Search for and select **Project** (`Krow__Project__c`).
3. Click **Field Sets** in the left sidebar.
4. Click **Project Clone** (`Project_Clone`).
5. Add fields that should be copied from templates. Remove fields that should not be inherited.
6. Click **Save**.

#### Tips

- By default, the `Project_Clone` field set includes `Krow__Project_Type__c`.
- Adding more fields (for example, `Krow__Billing_Type__c`, `Krow__Currency__c`) means those values are copied from the template when the user has not entered a value on the form.
- Form values always take priority over template values. The `Project_Clone` field set only fills in fields the user left blank.

### 5.3 Permission Control via Muting Permission Sets

Control who can create projects by using Muting Permission Sets within a Permission Set Group.

#### What it does

Klient PSA ships with out-of-the-box (OOTB) permission sets that grant Create access to `Krow__Project__c`. To restrict project creation for certain users, you create a custom Permission Set Group (PSG) that includes the Klient OOTB permission sets, then add a Muting Permission Set that mutes the Create permission on `Krow__Project__c`. Users assigned to this PSG retain all other Klient permissions but cannot create projects.

#### Who it's for

Salesforce Administrators who need to restrict project creation to specific roles or users while keeping other Klient permissions intact.

#### Why use it

Provides granular permission control without modifying the Klient managed package permission sets. The Muting Permission Set approach is the Salesforce-recommended method for restricting permissions within a Permission Set Group.

#### How to Use It

1. Navigate to **Setup** and search for **Permission Set Groups**.
2. Click **New Permission Set Group** and give it a descriptive name (for example, "Klient - No Project Create").
3. Add the Klient OOTB permission sets to the group (for example, **Klient Project Manager** or the appropriate Klient permission set for your users).
4. In the Permission Set Group detail, click **Muting Permission Sets in Group**.
5. Click **New** to create a Muting Permission Set.
6. In the Muting Permission Set, navigate to **Object Settings** and find **Projects** (`Krow__Project__c`).
7. Check the **Create** permission to mute it. Leave all other permissions unchanged.
8. Save the Muting Permission Set.
9. Assign the Permission Set Group to users who should not be able to create projects.

**Important:** Only mute permissions explicitly instructed. Muting other object or field permissions can break Klient functionality.

#### Tips

- Muting Permission Sets only work within Permission Set Groups. They do not affect permissions granted by Profiles or standalone Permission Sets assigned directly to the user.
- Test the Muting Permission Set in a sandbox before applying it in production.
- Users affected by the muting will not see the **New Project** button on the Klient Projects tab or in related lists.

### 5.4 Organization on Project Resource - Template Visibility

The Organization field on a Project Resource record controls which templates a user can see in the Project Import Wizard.

#### What it does

The Project Import Wizard lists a project as a template when **Project Template** is checked and either you own the project or **Public Project Template** is checked. A public template whose `Krow__Organization__c` field on the Klient Project is blank is listed for every user. A public template with an Organization is listed only for users whose `Krow__Project_Resources__c` record has the same Organization.

#### Who it's for

Administrators in multi-division organizations where different business units maintain separate project templates.

#### Why use it

Reduces clutter in the template picker by showing only templates relevant to the user's organization. Prevents users from accidentally selecting templates intended for another division.

#### How to Use It

1. Ensure the `Krow__Organization__c` field is populated on each user's `Krow__Project_Resources__c` record.
2. On each template project, check **Public Project Template**, then set the project's `Krow__Organization__c` field to the organization that should see it. Leave it blank to show the template to every user.
3. When a user opens the Project Import Wizard, the template list is filtered based on their organization.

#### Tips

- Template visibility does not depend on your sharing settings. A public template with a blank Organization is listed for every user.
- A public template with an Organization is not listed for users whose Project Resource has a different Organization or none. To show it to everyone, clear the Organization on the template's Klient Project, not on a Project Resource.
- A template with **Public Project Template** unchecked is listed only for its owner.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Klient Projects Tab - New Project Button | Accessing the New Project Page | Primary entry point for project creation from the project list view |
| 1.2 | Global Quick Action - New Project | Accessing the New Project Page | Create a project from anywhere in Salesforce in a new browser tab |
| 1.3 | Project Related List - New Project Button | Accessing the New Project Page | Create a project from a parent record with auto-populated relationship |
| 2.1 | Project Name Field | Core Fields | Required project identifier (max 70 characters) |
| 2.2 | Project Owner / Project Manager | Core Fields | Assign project ownership at creation time |
| 2.3 | Contributors Typeahead | Core Fields | Add team members (Resources, Queues, Teams) during project creation |
| 2.4 | Show Community Users Checkbox | Core Fields | Include Experience Cloud users in the contributors search |
| 2.5 | Notify by Email Checkbox | Core Fields | Send email notifications to contributors upon project creation |
| 2.6 | Save and Cancel Buttons | Core Fields | Commit or discard the new project form data |
| 3.1 | Field Set Mode - Project_Details | Dynamic Fields | Default form layout driven by the Project_Details field set |
| 3.2 | Record Type Mode | Dynamic Fields | Form layout driven by Record Type page layouts |
| 3.3 | Enable Record Types Toggle | Dynamic Fields | Switch between Field Set mode and Record Type mode |
| 3.4 | Picklist Handling - Dependent Fields and Multi-Select | Dynamic Fields | Dependent picklist filtering, and multi-select fields as searchable checkbox groups |
| 4.1 | Project Import Wizard Button | Project Import Wizard | Launch the template import workflow from the form |
| 4.2 | Template Selection and Import | Project Import Wizard | Browse and import project templates |
| 4.3 | Form Value Override via Project_Clone | Project Import Wizard | Control how form values and template values merge |
| 5.1 | Project_Details Field Set Configuration | Configuration and Admin | Customize which fields appear on the project creation form |
| 5.2 | Project_Clone Field Set Configuration | Configuration and Admin | Control which template fields are inherited during import |
| 5.3 | Muting Permission Sets | Configuration and Admin | Restrict project creation access using Permission Set Groups |
| 5.4 | Organization on Project Resource | Configuration and Admin | Filter template visibility by organization |

**Total Features: 17**
