---
title: "My Deadlines - Admin Guide"
type: "Admin Guide"
feature: "My Deadlines"
category: "Project Management"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABF7KAO"
keywords: "My Deadlines admin, FieldSet configuration, column picker setup, Klient PSA admin, task management configuration"
---

# My Deadlines - Admin Guide

> Administrator guide for My Deadlines in Klient PSA: configure the column picker FieldSet, understand access and data scope, manage stored filters and presets, and troubleshoot common issues.

*Admin Guide · [My Deadlines](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABF7KAO)*

---

Admin Guide

# My Deadlines

Setup, configuration, data model, and troubleshooting guide for Salesforce administrators deploying and maintaining My Deadlines in Klient PSA.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Access & Data Scope](#permissions)
- [3. Data Model & Stored Settings](#data-model)
- [4. Architecture Notes](#architecture)
- [5. Deployment Checklist](#checklist)
- [6. Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

### Step 1: Deploy the My Deadline Columns FieldSet

▼

**Why:** The column picker in My Deadlines reads field definitions from the My Deadline Columns (`Krow__My_Deadline_Columns`) FieldSet on the Task (`Krow__Task__c`) object. This FieldSet is included in the Klient PSA package and deploys automatically during the package upgrade — no manual action is required for initial deployment.

The FieldSet ships with 11 fields pre-configured:

- Priority (`Krow__Priority__c`)
- Status (`Krow__Status__c`)
- Project (`Krow__Project__c`)
- Due Date (`Krow__Due_Date__c`)
- Start Date (`Krow__Start_Date__c`)
- Percent Complete (`Krow__Percent_Complete__c`)
- Estimated Hours (`Krow__Estimated_Hours__c`)
- Total Hours Logged (`Krow__Total_Hours_Logged__c`)
- Sprint (`Krow__Sprint__c`)
- Task Type (`Krow__Task_Type__c`)
- Milestone (`Krow__Milestone__c`)

To verify the FieldSet is present after a package upgrade, navigate to **Setup → Object Manager → Task → Field Sets → My Deadline Columns (`Krow__My_Deadline_Columns`)**.

### Step 2: Add Custom Fields to the Column Picker (Optional)

▼

**Why:** Admins can extend the column picker by adding fields to the My Deadline Columns (`Krow__My_Deadline_Columns`) FieldSet. Any field added appears as an option in the column picker for all users.

1. Navigate to **Setup → Object Manager → Task**.
2. Click **Field Sets**.
3. Click **My Deadline Columns (`Krow__My_Deadline_Columns`)**.
4. Drag fields from the *Available Fields* list to the *In the Field Set* list.
5. Click **Save**.

**Note:** Only fields on the `Krow__Task__c` object can be added. The picker supports a wide range of Task fields — including rich text, date, number, and picklist types — which My Deadlines renders appropriately (for example, Priority and Status display as color-coded badges, and the Due Date is color-coded by urgency).

![Salesforce Setup Object Manager Task FieldSets page showing My Deadline Columns fieldset with available and selected fields](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000011Kjw1&d=%2Fa%2FN300000PxePd%2FrE3gZfk1oIuPL3qqDtwsf0rfcRDcafFvHpt4_dU2QhU&asPdf=false) Salesforce Setup showing My Deadline Columns FieldSet configuration for Task object

### Step 3: Verify User Permissions

▼

**Why:** Users need appropriate access to `Krow__Task__c` records to see and interact with tasks in My Deadlines. Standard Klient PSA permission sets already include the necessary access — no additional configuration is required for most users.

My Deadlines respects task-level record access and field-level security. Users see only tasks where they have a Task Assignment (`Krow__Task_Assignment__c`). The feature automatically excludes tasks from archived projects, project templates, and task templates.

### Step 4: Choose the Task Details Shown on Calendar View (Optional)

▼

**Why:** Calendar View shows each task's details from a field set, so you decide which fields users see there.

**Where:** Salesforce Setup, signed in as a System Administrator.

The My Deadline Calendar Fields (`Krow__My_Deadline_Calendar_Fields`) field set on Klient Task (`Krow__Task__c`) ships with Project (`Krow__Project__c`), Status (`Krow__Status__c`), Priority (`Krow__Priority__c`), Start Date (`Krow__Start_Date__c`) and Estimated Hours (`Krow__Estimated_Hours__c`). Leave it as it is, or change it:

1. Click the **gear icon** (top right) → **Setup**.
2. Click **Object Manager**, then open **Klient Task**.
3. Click **Field Sets**, then **My Deadline Calendar Fields**.
4. Drag fields into or out of **In the Field Set**, and into the order you want them shown.
5. Click **Save**.

![Salesforce Setup field set editor for My Deadline Calendar Fields on Klient Task, with Project, Status, Priority, Start Date and Estimated Hours in the In the Field Set list](https://klient.com/wp-content/uploads/2026/11/my-deadlines-admin-calendar-fields-fieldset-setup-scaled.png)

**How Calendar View uses the field set:**

- It shows the first eight fields the user can read, in field-set order.
- Long text fields are never shown. A lookup shows its record's name, and only when the user can read that name.
- A field a user can't read is left out for that user, and the calendar still loads.
- Due Date isn't offered: the calendar day is the due date.
- With an empty field set, tasks show their name and project color only.
- When a user's current filter returns more than 2,500 tasks, the calendar shows names and project colors only, to stay fast.

## 2. Access & Data Scope

### How Access Is Governed

▼

**Why:** Understanding how access is governed helps administrators troubleshoot visibility issues without creating unnecessary configuration overhead.

There is no dedicated permission set for My Deadlines. Access is governed by existing Klient PSA task permissions, and all data queries run with field-level security enforced.

- Users must have read access to `Krow__Task__c` records, granted by the standard Klient PSA permission set.
- Users see a task only when they have an active Task Assignment (`Krow__Task_Assignment__c`) on it.
- Editing, bulk status changes, and bulk delete respect the user's field-level security and object permissions on Task — actions a user is not permitted to perform are blocked server-side.

### What Data Appears (and What Is Excluded)

▼

**Why:** Knowing the built-in data scope explains why certain tasks do or do not appear, before assuming a configuration problem.

Across every pill and filter, My Deadlines applies these scope rules automatically:

- **Assignment-based:** only tasks assigned to the current user are returned.
- **Templates excluded:** tasks belonging to projects flagged as a project template (`Krow__Project_Template__c`) or task template (`Krow__Task_Template__c`) are filtered out at the query level.
- **Archived projects excluded:** tasks on archived projects do not appear.
- **Recency window:** the task list focuses on recent and active work rather than the user's entire history.
- **Absences on the calendar:** Calendar View additionally draws approved time off and company holidays for whoever the page is showing. Only Time Off (`Krow__Time_Off__c`) with Approval Status (`Krow__Approval_Status__c`) of **Approved** is drawn — submitted, recalled and rejected requests are excluded, matching how the Resource Planner and utilization treat time off. Holidays reach a resource through the same chain scheduling uses: Project Resource (`Krow__Project_Resources__c`) → most recent Work Schedule (`Krow__Work_Schedule__c`) → Holiday Schedule (`Krow__Holiday_Schedule__c`) → Holiday Dates (`Krow__Holiday_Dates__c`). A resource whose latest work schedule has no holiday schedule shows no holidays.

In Manager View, absences follow the selected scope. Viewing one team member shows that person's absences; **My Team (incl. me)** combines every team member and prefixes each bar with the resource name. Time Off is a private object and Klient only shares a time-off record with the resource's own Salesforce manager, so a sharing-bound read would return absences for direct reports and silently omit the rest of the team. The calendar therefore authorises which resources the viewer may see first, and reads time off for exactly that set — field-level security is still enforced, so a user without read access to the time-off fields sees no time-off bars.

### How Shared Presets Behave

▼

**Why:** Explains what each person sees in a shared preset, so a different task list is not mistaken for a fault.

Users share their own presets from the preset dropdown → **Share**. There is nothing to set up: sharing uses the same Sharing Settings and Project Resource records as preset sharing on the Global Workspace, Kanban and Resource Planner.

- **Who can receive a preset:** the named list finds only active Project Resources (`Krow__Project_Resources__c`) with an active Salesforce user. **All Project Resources** covers every project resource with an active user, including resources created later. **Only External Project Resources** reaches users with a Customer Community Plus licence only.
- **Read-only for recipients:** My Deadlines opens a shared preset in read-only mode. Recipients copy it with **Save As**; opening it never changes the owner's preset or anyone's default.
- **Standard filters follow the viewer:** a preset that uses a standard filter, such as **My Work**, shows each recipient their own tasks in the owner's columns and layout.
- **Custom filters do not:** a preset that uses a custom filter shows every recipient the filter's task set, the same as a saved report. The filter record stays private to its owner; recipients see its name and a tooltip explaining the behaviour.
- **Record access still applies:** each recipient sees only tasks they already have access to, so two people can see different results from the same custom-filter preset.
- **Manager View:** the custom-filter task set is narrowed to the viewed resource only when Manager View is active, so a manager and a non-manager can get different results from the same shared custom-filter preset. A Manager View selection saved in a preset applies only if the recipient can view that resource.

## 3. Data Model & Stored Settings

### Where User Customizations Are Stored

▼

**Why:** Custom filters and presets are per-user records. Knowing where they live helps when auditing, migrating, or troubleshooting a specific user's saved views.

| What | Stored In | Notes |
| --- | --- | --- |
| **Presets** (filter + columns + view mode) | Klient Preset (`Krow__Klient_Presets__c`) records | One record per preset, owned by the user who created it. Holds the saved view configuration (`Krow__Config__c`): the active filter, column selection, order and widths, section states, calendar mode and any Manager View selection. One preset is flagged as the user's default (`Krow__Default__c`). Klient Preset is private; a shared preset is made visible to recipients through the Preset Contributor sharing reason. **Preset (Default)** is system-provided and cannot be edited, renamed, or deleted. |
| **Custom Filters** | `Krow__Klient_Filter_Settings__c` | Per-user filter definitions, scoped to the Task object. These are the same filter-settings records used by other Klient PSA filtered views. |

These records are created and maintained automatically as users save filters and presets in the UI — admins do not need to provision them.

## 4. Architecture Notes

### Apex Controller & Components

▼

**Why:** Administrators and developers occasionally need to understand the internal architecture when reviewing package contents or investigating an issue. This is reference information — none of these methods are intended for direct admin configuration.

My Deadlines is built from a set of Lightning Web Components (the main `myWork` container, the `customTableMyWork` grid, a calendar view, and a bulk-action side panel) backed by an Apex controller. The controller exposes `@AuraEnabled` methods that the components call directly — for example, methods that load each due-date bucket, return the column configuration from the FieldSet, search projects for the quick-add typeahead, and perform bulk status updates and deletes.

**Note:** These are `@AuraEnabled` controller methods used internally by the Lightning Web Components. They are *not* exposed as Flow-invocable actions and will not appear in Flow Builder's Apex Action list. There is no supported configuration for calling them from Flows.

## 5. Deployment Checklist

### Pre-Deployment

- **Klient PSA package deployed** — includes the My Deadline Columns (`Krow__My_Deadline_Columns`) FieldSet and the supporting Apex controller and components
- **FieldSet reviewed** — optionally add org-specific fields to the FieldSet before go-live

### Testing

- **Open My Deadlines as a standard user** — verify pill navigation and the task table load correctly, opening on the **Today** pill
- **Open the Column Picker** — verify available columns match the FieldSet configuration
- **Test the quick-add task form** — verify the project typeahead returns results and the new task is created on the right project
- **Test bulk actions** — select a few tasks and confirm Set Status and Delete behave as expected
- **Save a preset** — confirm filter, columns, and view mode persist on reload
- **Open Calendar View** — confirm each task shows its project color, and Week layout lists the fields from My Deadline Calendar Fields

### Go-Live

- **Share the Quick Start Guide with users** — available in the Klient PSA Help Center
- **Update the FieldSet if needed** — add org-specific fields post-deployment to tailor the column picker

## 6. Troubleshooting

### Common Issues

#### Issue: Column Picker shows no fields

**Cause:** The My Deadline Columns (`Krow__My_Deadline_Columns`) FieldSet may not have deployed correctly, or the running user lacks field-level access to the configured fields.

**Solution:**

1. Navigate to **Setup → Object Manager → Task → Field Sets** and verify that **My Deadline Columns (`Krow__My_Deadline_Columns`)** exists and contains fields.
2. If missing, re-deploy the Klient PSA package to restore it.
3. Confirm the user's profile/permission set grants read access to the fields in the FieldSet.

#### Issue: Tasks from project templates still appear

**Cause:** Template exclusion requires the current package version; or the project's template flags are not set as expected.

**Solution:**

1. Verify the Klient PSA package is at the latest version.
2. Check that the project's `Krow__Project_Template__c` and `Krow__Task_Template__c` fields are set correctly on the affected records.

#### Issue: A user's saved preset or custom filter is missing

**Cause:** Presets live in Klient Preset (`Krow__Klient_Presets__c`) records and custom filters in `Krow__Klient_Filter_Settings__c`, both owned by the user who created them. They do not transfer between users or sandboxes automatically.

**Solution:**

1. Confirm you are inspecting the records owned by the affected user.
2. Have the user re-save the preset or filter if the record was lost during a refresh or migration.

#### Issue: A shared preset shows a different task list for the recipient

**Cause:** This is expected. A standard filter shows each person their own tasks; a custom filter shows the filter's task set, limited by each person's record access and narrowed further under Manager View.

**Solution:**

1. Hover the recipient's filter button: the tooltip states when data comes from the custom filter in the shared preset.
2. If each person should see only their own tasks, have the owner switch the preset to a standard filter such as **My Work** and save it.
3. If a recipient is missing tasks the owner sees, check the recipient's access to those tasks and their projects.

#### Issue: A person cannot be found when sharing a preset with a list

**Cause:** The search returns only active Project Resources (`Krow__Project_Resources__c`) whose Salesforce user is active.

**Solution:**

1. Open the person's Project Resource and confirm **Active** (`Krow__Active__c`) is checked and the related user is active.
2. If the person has no Project Resource, create one before sharing.

#### Issue: PTO or holidays do not appear on the Calendar View

Check in this order:

1. **Time off status** — only Approved time off is drawn. Confirm the record's Approval Status (`Krow__Approval_Status__c`) is **Approved**, not Submitted or Recalled.
2. **Holiday chain** — open the user's Project Resource (`Krow__Project_Resources__c`), find its most recently created Work Schedule (`Krow__Work_Schedule__c`), and confirm that schedule points at a Holiday Schedule (`Krow__Holiday_Schedule__c`) which has Holiday Dates (`Krow__Holiday_Dates__c`) in the period being viewed. Only the most recent work schedule is consulted.
3. **Field-level security** — a user with no read access to the Time Off fields sees no time-off bars. Assign the standard Klient permission set that grants Time Off access.
4. **Date range** — absences are loaded for the period on screen plus a surrounding buffer. Navigating far into the past or future reloads them; if nothing appears, confirm records exist in that period.

A failure to read absences never takes the calendar down — tasks still render, and only the absence bars are missing.

#### Issue: Calendar View shows task names without details

Check in this order:

1. **Task count** — when the user's current filter returns more than 2,500 tasks, the calendar shows names and project colors only, with the message **Showing task names only**. Ask the user to apply a filter that returns fewer tasks.
2. **Field set** — confirm My Deadline Calendar Fields (`Krow__My_Deadline_Calendar_Fields`) on Klient Task (`Krow__Task__c`) has fields in it.
3. **Field-level security** — a field the user can't read is left out for that user. Check their access to that field.
4. **Layout** — Month layout shows names only. The details appear under each name in Week and Day, and on hover in every layout.

#### Issue: Quick-add project search returns no projects

**Cause:** The user typed fewer than 2 characters, has no access to matching projects, or all matches are archived/template projects (which are excluded).

**Solution:**

1. Type at least 2 characters of the project name.
2. Verify the user has read access to the intended project and that it is not archived or a template.
