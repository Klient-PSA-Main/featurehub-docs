---
title: "Project Workspace - Admin Guide"
type: "Admin Guide"
feature: "Project Workspace"
category: "Project Management"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xZBKAY"
keywords: "project workspace admin guide, field sets, custom settings, workspace LWC, Lightning App Builder, Experience Cloud, read only mode, allow export, grid columns, task details, deployment checklist, assignment view field set, AssignmentUI_Fields"
---

# Project Workspace - Admin Guide

> Setup, configuration, and troubleshooting guide for Salesforce administrators. Covers workspace access, field sets, custom settings, embedding the workspace LWC, and deployment checklist.

*Admin Guide · [Project Workspace](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xZBKAY)*

---

Admin Guide

# Project Workspace

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)
- [3. Deployment Checklist](#checklist)

---

## 1. Setup Steps

### Step 1: Workspace Access Overview

↓

**Why:** Understand who can access the workspace — no additional setup required for basic access.

The Project Workspace is available to any user who has access to Klient Projects and is assigned a Klient Permission Set Group (PSG). The Global Workspace tab is included in the default Klient permission sets (**Klient User**, **Klient User No Currency**, **Klient Admin**), so most users already have access.

No additional permission set assignment is required for basic workspace access.

### Step 2: Configure Field Sets

↓

**Why:** Field sets control which columns and fields are available in the workspace grid, project list, Task Side Panel, and Assignment view column headers.

Four field sets control the workspace display:

#### Field Set 1: Grid Columns (Krow__Grid_Columns) on Klient Task (Krow__Task__c)

Controls which task fields appear as available columns in the Grid View for both Project Workspace and Global Workspace.

1. Navigate to **Setup → Object Manager → Klient Task** (Krow__Task__c)
2. Click **Field Sets** in the left sidebar
3. Click **Grid Columns** (Krow__Grid_Columns)
4. Drag fields from **Available Fields** to **In the Field Set**
5. Click **Save**

![Screenshot of the Field Set editor in Salesforce Setup showing the Grid Columns field set with fields being dragged from available to selected](https://klient.com/wp-content/uploads/2026/07/project-workspace-grid-columns-field-set-scaled.png)

#### Field Set 2: Task Details (Krow__Task_Details) on Klient Task (Krow__Task__c)

Controls which fields appear in the Task Side Panel Details tab.

1. Navigate to **Setup → Object Manager → Klient Task** (Krow__Task__c)
2. Click **Field Sets** in the left sidebar
3. Click **Task Details** (Krow__Task_Details)
4. Drag fields from **Available Fields** to **In the Field Set**
5. Click **SaveImportant:** If you have validation rules that require specific fields (e.g., Non-Billable Work Category when Billable is unchecked), make sure those fields are included in this field set. Otherwise, users will encounter validation errors when editing tasks from the side panel and will need to navigate to the full task record to complete the edit.

For complete Task Side Panel configuration, see the Task Side Panel Admin Guide.

#### Field Set 3: GWorkspace Project Columns (Krow__GWorkspace_Project_Columns) on Klient Project (Krow__Project__c)

Controls which project-level columns appear in the Global Workspace project list.

1. Navigate to **Setup → Object Manager → Klient Project** (Krow__Project__c)
2. Click **Field Sets** in the left sidebar
3. Click **GWorkspace Project Columns** (Krow__GWorkspace_Project_Columns)
4. Drag fields from **Available Fields** to **In the Field Set**
5. Click **Save**

Default displayed fields include: Name, Project Complete %, Billable, Billing Type, Rate Card, Project Status, Total Hours Logged, Estimated Hours, Invoiced Amount, Expected Revenue, Next Step, and Owner.

Over 700 fields are available for the GWorkspace Project Columns field set.

![Screenshot of the Field Set editor showing the GWorkspace Project Columns field set on Klient Project with default fields like Name, Project Status, and Estimated Hours](https://klient.com/wp-content/uploads/2026/07/project-workspace-gworkspace-project-columns-field-set-scaled.png)

#### Field Set 4: AssignmentUI Fields (Krow__AssignmentUI_Fields) on Project Assignment (Krow__Project_Assignment__c)

Controls which Project Assignment fields appear in the header of each column in the Project Workspace Assignment view.

1. Navigate to **Setup → Object Manager → Project Assignment** (Krow__Project_Assignment__c)
2. Click **Field Sets** in the left sidebar
3. Click **AssignmentUI_Fields** (Krow__AssignmentUI_Fields)
4. Drag fields from **Available Fields** to **In the Field Set**
5. Click **SaveTip:** Keep it to 3 to 5 fields; every field is added to each column header.

### Step 3: Configure Custom Settings

↓

**Why:** Custom settings control workspace behavior such as read-only mode, default columns, and export availability.

#### Klient User Configuration (Krow__Krow_User_Configuration__c) — Per-User Settings

**Enable Read Only Mode Gantt (Krow__Enable_Read_Only_Mode_Gantt__c)**

- **Type:** Checkbox
- **Default:** Unchecked (editing enabled)
- **Effect:** When checked, the workspace becomes read-only for this user.
- **Use case:** Set this for stakeholders or executives who should view project plans without accidentally modifying data.

1. Navigate to **Setup → Custom Settings**
2. Click **Manage** next to **Klient User Configuration**
3. Click **New** or **Edit** on an existing record
4. Check **Enable Read Only Mode Gantt**
5. Click **SaveGantt Columns (Krow__Gantt_Columns__c)**

- **Type:** Text
- **Effect:** Sets the default columns displayed in the Grid View when no preset is applied.

1. In the same Klient User Configuration record
2. Enter column configuration in the **Gantt Columns** field [XXX - Verify exact format: comma-separated field names or JSON]
3. Click **Save**

#### Klient Configuration (Krow__Krow_Configuration__c) — Org-Wide Settings

**Allow Export (Krow__Allow_Gantt_Export__c)**

- **Type:** Checkbox
- **Default:** Unchecked
- **Effect:** When checked, the Export button appears in the workspace toolbar.
- **Note:** Exporting shares data with a third-party service for processing. Review your organization's data policy before enabling.

1. Navigate to **Setup → Custom Settings**
2. Click **Manage** next to **Klient Configuration**
3. Click **Edit** next to the **Default** record
4. Check **Allow Export**
5. Click **Save**

![Screenshot of Salesforce Custom Settings page showing Klient User Configuration with the Enable Read Only Mode Gantt checkbox and Klient Configuration with Allow Export](https://klient.com/wp-content/uploads/2026/07/project-workspace-custom-settings-readonly-export-scaled.png)

### Step 4: Embed Workspace LWC on Lightning Pages

↓

**Why:** Allows you to add the Project Workspace to any Lightning Record Page, App Page, or Home Page.

1. Navigate to **Setup → Lightning App Builder**
2. Open the page where you want to add the workspace
3. Search for **workspaceLWC** in the component panel [XXX - Verify exact component name]
4. Drag the component onto the desired region
5. Click **Save** and then **Activate**

#### Tips

- The workspace component adapts to the available space — give it a full-width region
- On Record Pages, the workspace automatically displays data for the current project

![Screenshot of the Lightning App Builder showing the workspaceLWC component dragged onto a Project Record Page layout](https://klient.com/wp-content/uploads/2026/07/project-workspace-lightning-app-builder-workspacelwc-scaled.png)

### Step 5: Embed Workspace on Experience Cloud (Community) Pages

↓

**Why:** Enables project workspace access for community and portal users.

1. Open **Experience Builder** for your Experience Cloud site
2. Navigate to the page where you want to add the workspace
3. Search for **workspaceLWC** in the component panel [XXX - Verify exact component name]
4. Drag the component onto the page layout
5. Click **Publish**

#### Important Considerations

- Community users must have appropriate Klient permission sets and licenses
- Field set configuration may differ from internal users
- For guest user access, see the Public Project Workspace Admin Guide

![Screenshot of the Experience Builder showing the workspaceLWC component on a community page layout](https://klient.com/wp-content/uploads/2026/07/project-workspace-experience-builder-workspacelwc-scaled.png)

### Step 6: Large Project Performance Configuration

↓

**Why:** Projects with more than 1,000 tasks may experience loading delays.

No administrator action is required. Starting with version 50.11, the workspace automatically detects large projects and displays a toast message prompting the user to apply filters.

#### Best Practices for Large Projects

- Advise project managers to use filters (Active Tasks, My Tasks, Sprints)
- Create pre-configured presets with appropriate filters for large project teams
- See the Project Task Filters documentation for creating custom filters

---

## 2. Troubleshooting

### Common Issues

#### Issue: Global Workspace only shows one project

**Cause:** The workspace remembers the last drill-down state.

**Solution:**

1. Look for the **backward arrow** in the top-left corner
2. Click it to return to the full multi-project view
3. This is expected behavior, not a bug

#### Issue: CSV export includes unexpected columns

**Cause:** Column history may persist from a previous preset.

**Solution:**

1. Clear the current preset and create a new one with only the desired columns
2. Verify visible columns match what you want to export

#### Issue: Workspace shows an error on large projects

**Cause:** Projects with more than 1,000 tasks may exceed browser rendering limits.

**Solution:**

1. Upgrade to version 50.11 or later
2. Apply filters to reduce the visible task count

#### Issue: Task Side Panel missing required fields for validation rules

**Cause:** The Task Details field set does not include a required field.

**Solution:**

1. Navigate to **Setup → Object Manager → Klient Task → Field Sets**
2. Edit the **Task Details** field set
3. Add the missing required field(s)
4. Save

#### Issue: Export button not visible in the toolbar

**Cause:** The Allow Export custom setting is not enabled.

**Solution:**

1. Navigate to **Setup → Custom Settings → Klient Configuration**
2. Edit the organization default
3. Check **Allow Export**
4. Save

---

## 3. Deployment Checklist

### Pre-Deployment

- **Field sets configured** — Grid Columns, Task Details, and GWorkspace Project Columns updated
- **Custom settings reviewed** — Read Only Mode, Gantt Columns, and Allow Export configured
- **Workspace LWC placed** — Components added and activated on Lightning/Experience pages

### Testing

- **Test workspace access** — Verify users with Klient PSGs can open Global Workspace
- **Test field editing** — Confirm inline editing works (unless Read Only Mode enabled)
- **Test export** — Verify Export button appears and generates expected output
- **Test on different profiles** — Verify Admin, User, and Read-Only behaviors

### Go-Live

- **User training completed** — Share the Quick Start Guide with all workspace users
- **Presets created** — Create starter presets for common views and share with teams
- **Documentation shared** — Quick Start Guide and Feature Reference available to users
