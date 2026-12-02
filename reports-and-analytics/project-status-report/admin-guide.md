---
title: "Project Status Report - Admin Guide"
type: "Admin Guide"
feature: "Project Status Report"
category: "Reports & Analytics"
published: "2026-03-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008uLBKAY"
keywords: "project status report, admin guide, Salesforce configuration, field sets, permissions, guest user, email templates, PSA administration"
---

# Project Status Report - Admin Guide

> Complete administration guide for Project Status Report including setup, configuration, permissions, field sets, email templates, external access, and troubleshooting.

*Admin Guide · [Project Status Report](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008uLBKAY)*

---

Admin Guide

# Project Status Report

Setup, configuration, and troubleshooting guide for Salesforce administrators. Project Status Report generates professional, client-ready project updates combining real-time data from Projects, Tasks, Milestones, Issues, and Risks into formatted documents with PDF export and email distribution capabilities.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Permission Configuration](#permissions)
- [3. Flow Automation (Optional)](#automation)
- [4. Troubleshooting](#troubleshooting)
- [5. Deployment Checklist](#checklist)

---

## 1. Setup Steps

### Step 1: Configure Field Sets for Report Sections

▼

**Why:** Controls which columns appear in each section. Required for all implementations, including single configuration approach.

**Who Can Configure:** Users with System Administrator profile or Klient Admin permission set group.

#### Project Object - Header Fields

**Field Set:** Project_Status_Report

**Purpose:** Controls the Project Information header (non-collapsible section at top of report)

**Path:** Setup → Object Manager → Project → Field Sets → Project_Status_Report

**Out-of-the-Box Configuration (17 fields):**

1. % Complete (Krow__Project_Complete__c) — Progress bar display
2. Project Status (Krow__Project_Status__c)
3. Project Start Date (Krow__Project_Start_Date__c)
4. Project End Date (Krow__Project_End_Date__c)
5. Project Name (Name)
6. Project Manager (OwnerId) — Displays with label "Project Manager" instead of "Owner"
7. Account (Krow__Account__c)
8. Description (Krow__Description__c)
9. Billable Amount(Logged) (Krow__Billable_Amount_Logged__c)
10. Baseline Revenue (Krow__Baseline_Revenue__c)
11. Billable Hours (Krow__Billable_Hours__c)
12. Estimated Hours (Krow__Estimated_Hours__c)
13. Project Health Indicator (Krow__Project_Health_Indicator__c) — Traffic light
14. Budget Status Indicator (Krow__Budget_Status_Indicator__c) — Traffic light
15. Schedule Status Indicator (Krow__Schedule_Status_Indicator__c) — Traffic light
16. Scope Status Indicator (Krow__Scope_Status_Indicator__c) — Traffic light
17. Note (Krow__Note__c)

**How Indicator Fields Display:**

- **First field (% Complete):** Renders as visual progress bar
- **Indicator fields:** Render as color-coded traffic lights (Green/Yellow/Red)
- **OwnerId field:** Displays with label "Project Manager" instead of "Owner"
- **Other fields:** Standard field display based on field type

To customize: Add, remove, or reorder fields in the field set. Supports all field types: text, date, currency, picklist, lookup, boolean, textarea.

#### Task Object - Weekly Tasks

**Field Set:** Project_Status_Report_Task_Columns

**Purpose:** Columns for This Week's Tasks, Last Week's Tasks, Next Week's Tasks sections

**Path:** Setup → Object Manager → Task → Field Sets → Project_Status_Report_Task_Columns

**Out-of-the-Box Configuration (7 fields):**

1. Task Name (Name)
2. Status (Krow__Status__c)
3. Start Date (Krow__Start_Date__c)
4. Due Date (Krow__Due_Date__c)
5. % Complete (Krow__Percent_Complete__c)
6. Duration (Krow__Duration__c)
7. Owner (OwnerId)

#### Task Object - Milestones

**Field Set:** Project_Status_Report_Milestone_Columns

**Purpose:** Columns for Milestone Tasks section

**Out-of-the-Box Configuration (5 fields):**

1. Task Name (Name)
2. Status (Krow__Status__c)
3. Due Date (Krow__Due_Date__c)
4. % Complete (Krow__Percent_Complete__c)
5. Milestone Payment (Krow__Milestone_Payment__c)

#### Issue Object

**Field Set:** Project_Status_Report_Issue_Columns

**Purpose:** Columns for Issues section

**Out-of-the-Box Configuration (7 fields):**

1. Issue Name (Name)
2. Status (Krow__Status__c)
3. Type (Krow__Type__c)
4. Severity (Krow__Severity__c)
5. Issue Detail (Krow__Issue_Detail__c) — Rich text field
6. Resolution (Krow__Resolution__c) — Rich text field
7. Owner (OwnerId)

**Important:** Rich text fields (Issue Detail, Resolution) display full-width below table rows. Images in rich text must be 700px width or less to display in PDF exports.

#### Risk Object

**Field Set:** Project_Status_Report_Risk_Columns

**Purpose:** Columns for Risks section

**Out-of-the-Box Configuration (5 fields):**

1. Description (Krow__Risk_Description__c) — Displays as hyperlink
2. Likelihood (Krow__Likelihood__c)
3. Impact (Krow__Impact__c)
4. Risk Score (Krow__Risk_Score__c)
5. Owner (OwnerId)

**Tips:**

- Field sets support all field types: text, date, currency, picklist, lookup, boolean, textarea
- Textarea fields display full-width below table rows for long-form content
- Test with longest expected values to ensure proper display
- To revert to vanilla configuration, restore the OOTB field lists shown above

![Screenshot of Setup → Object Manager → Project → Field Sets showing Project_Status_Report field set configuration with fields being added, removed, and reordered for customizing report header display](https://klient.com/wp-content/uploads/2026/03/A1.png)

Configuring field sets in Setup for Project Status Report sections

### Step 2: Configure Project Status Configuration Records (Optional - Multiple Templates Only)

▼

**Why:** Only needed if you want different report templates for different project types. Skip this step if using one-size-fits-all approach.

**Who Can Configure:** Users with Klient Admin permission set group.

**Important:** This step involves creating CUSTOM field sets with unique names, then referencing those custom field set names in the configuration record. This allows different report templates to use different field sets per section.

**Process Overview:**

1. Create custom field sets (e.g., "External_Client_Task_Columns") for each section you want to customize
2. Configure which fields appear in those custom field sets
3. Create Project Status Configuration record
4. Reference your custom field set names in the configuration record
5. Users select which configuration to use when opening reports

**Procedure:1. Create Custom Field Sets (if customizing beyond OOTB):**

- Navigate to **Setup → Object Manager → Task → Field Sets**
- Click **New** to create custom field set
- Name: Use descriptive names (e.g., "External_Client_Task_Columns", "Executive_Summary_Fields")
- Add desired fields to the field set
- Save field set
- Repeat for other objects (Project, Issue, Risk) as needed

**2. Create Configuration Record:**

- Navigate to App Launcher → **Project Status Configuration**
- Click **New**
- Set **Project Type** field (links configuration to specific project types)

**3. Toggle Section Display:**

Check/uncheck which sections appear in this template:

- Display Current Week Tasks
- Display Last Week Tasks
- Display Next Week Tasks
- Display Milestones
- Display Issues
- Display Risks

**4. Specify Custom Field Set Names** (for each enabled section):

- Fieldset Current Week Tasks — Enter your custom field set API name
- Fieldset Last Week Tasks
- Fieldset Next Week Tasks
- Fieldset Milestones
- Fieldset Issues
- Fieldset Risks
- **Leave blank** to use global default field sets from Step 1

**5.** Save configuration

**6.** Repeat for each project type requiring different template

**Configuration Behavior:**

When users open a Project Status Report, the system determines which configuration to use:

- **0 configuration records exist:** Report uses global default field sets from Step 1 and displays all sections
- **1 configuration record exists (no Project Type specified):** Report automatically uses that configuration without showing selection modal
- **1 configuration record for specific Project Type:** Report automatically uses that configuration for projects of that type
- **2+ configuration records for the same Project Type:** Modal appears when opening report, showing radio buttons for each available configuration with section lists; user selects desired template and clicks Continue

**Tips:**

- Create "External" and "Internal" configurations for different audiences
- Use descriptive configuration names (shown in selection modal)
- External configurations typically hide Issues/Risks sections
- Internal configurations show all sections for team visibility
- Leave field set fields blank to use out-of-the-box field sets if no customization is needed for that section

![Screenshot of new Project Status Configuration record showing Project Type field selection, Display Section checkboxes being toggled on/off for Current Week Tasks, Milestones, Issues, Risks, and field set name inputs for customizing each section](https://klient.com/wp-content/uploads/2026/03/A2.png)

Creating Project Status Configuration record with section toggles

### Step 3: Configure External Access (Optional - For Real-Time Web Access Only)

▼

**Why:** Only needed if sharing real-time web access to project status reports with external clients via Site URL.

**Klient PSA Site Recommendation:**

Several Klient features require Salesforce Site configuration (Project Status Report, Public Project Workspace, Customer Surveys). Each site requires assigning a Klient PSA license to the site's guest user.

We recommend creating ONE shared "Klient PSA" site that can be reused across all features requiring guest access. This approach requires only one guest user license instead of one per site. Klient can provide a free guest user license if needed.

**Before proceeding:** Check if you already have a "Klient PSA" site configured. If so, reuse the existing site (skip to step 8 - Site URL configuration). Creating multiple sites will require using additional licenses.

**Procedure:**

1. Navigate to **Setup → Sites**
2. Check for existing "Klient PSA" site:

  - If site exists: Click the site name and proceed to step 8
  - If no site exists: Continue with step 3

3. Click **New** to create new Site
4. Configure site settings:

  - **Site Label:** "Klient PSA" (or descriptive name)
  - **Site Name:** klientpsa (URL-safe name)
  - **Default Web Address:** Enter a unique subdomain (e.g., "status", "klient", "psa")
  - **Active Site Home Page:** Select ProjectStatusReport from dropdown
  - **Active:** Check the Active checkbox
  - Click **Save**

5. Click the site name (site label) to open Site details
6. Click **Public Access Settings** button (opens Guest User Profile configuration)
7. Assign Klient PSA license and permission set to Guest User:

  - From Public Access Settings page, scroll to bottom
  - Click **View Users** button
  - Click the site guest user name (e.g., "Klient PSA Site Guest User")
  - Scroll to **Permission Set Assignments** section
  - Click **Edit Assignments**
  - Add **Klient Guest User** permission set
  - Click **Save**
  - Scroll to **Managed Packages** section
  - Locate and select **Klient PSA** in list

8. Configure Site URL in Project Settings:

  - Navigate to **Setup → Custom Settings**
  - Click **Manage** next to **Project Settings**
  - Click **Edit**
  - Locate **Site URL** field
  - Paste the site URL from step 4 (found in Setup → Sites → [Site Name] → Site URL field)
  - **CRITICAL:** URL must start with **https://** or external links won't work
  - Example: `https://klient-demo-klientpsa.my.site.com/klientpsa`
  - Click **Save**

9. Test external access:

  - Navigate to any project record
  - Locate the **Project Status Report** field (formula field containing hyperlink)
  - Click the URL link to test
  - Report should load for guest users with proper permissions
  - If "Authorization Required" error appears, verify steps 7-8

**Tips:**

- Project Status Report field on project record contains the shareable Site URL
- URL format: `https://[site-domain]/apex/Krow__ProjectStatusReport?id=[projectId]`
- Guest users see reports filtered by Visibility field (Internal tasks excluded)
- One "Klient PSA" site can support multiple features (Project Status Report, Public Workspace, Surveys)

![Screenshot of Setup → Sites → [Site Name] → Public Access Settings page showing Klient PSA license assignment to Guest User Profile and Klient Guest User permission set assignment for enabling external report access](https://klient.com/wp-content/uploads/2026/03/A3-scaled.png)

Guest user setup showing Site Public Access Settings and permission set assignment

## 4. Troubleshooting

### Common Issues

#### Issue 1: PDF Generation Fails with Markup Error

**Cause:** Images in rich text fields exceed 700px width or contain invalid HTML markup.

**Solution:**

1. Identify the record causing the failure (Issue or Risk with rich text description field)
2. Edit the record
3. Resize images to 700px width or less
4. Remove any invalid HTML markup (unclosed tags, special characters)
5. Save record
6. Regenerate report

**Prevention:**

- Document image size limit (700px) in internal procedures
- Use image editing tools to resize before inserting
- Test reports after adding images to rich text fields

#### Issue 2: "Authorization Required" Error When Accessing Site URL

**Cause:** Guest user missing Klient PSA license or Klient Guest User permission set.

**Solution:**

1. Verify license assignment: Navigate to **Setup → Installed Packages → Klient PSA → Manage Licenses**. Confirm Guest User Profile has license assigned. If not, click Add Assignments and assign.
2. Verify permission set assignment: Navigate to **Setup → Sites → [Site] → Public Access Settings**. Confirm Klient Guest User permission set is assigned. If not, add via Permission Sets section.
3. Verify Site URL configured in Project Settings: Navigate to **Setup → Custom Settings → Project Settings → Manage**. Confirm Site URL field contains correct URL starting with https://
4. Test by opening project record and clicking Project Status Report field hyperlink

#### Issue 3: Tasks Missing from Report Sections

**Cause:** Task due dates don't align with week boundaries or Visibility field set to "Internal".

**Solution:**

1. Check task Due Date field: "This Week's Tasks" shows tasks due Monday-Sunday of current week. Verify task due date falls within current week.
2. Check task Visibility field: the report excludes tasks with Visibility = "Internal", for every viewer. Change to blank or "Public" to include them.
3. Verify task type included in field set: Navigate to **Setup → Object Manager → Task → Field Sets → Project_Status_Report_Task_Columns**. Ensure field set includes relevant task fields.

**Understanding "This Week's Tasks" Logic:**

- Includes: Open tasks due this week OR tasks completed this week
- Tasks completed early appear in completion week, not due week
- Week boundaries: Monday 00:00 to Sunday 23:59

#### Issue 4: Logo Not Displaying in PDF

**Cause:** Project not linked to Organization record or logo not uploaded.

**Solution:**

1. Verify Organization link: Open project record. Check if Organization field populated. If blank, link to Organization record.
2. Verify logo uploaded: Navigate to Organization record. Confirm logo image uploaded. Logo should be in supported format (PNG, JPG).
3. Note: Logo automatically hides if project not linked to Organization (design feature, not bug)

#### Issue 5: Multiple Configuration Modal Appears Unexpectedly

**Cause:** More than one Project Status Configuration record exists for the project's type.

**Solution:**

1. Navigate to App Launcher → **Project Status Configuration**
2. Filter by Project Type = [project's type]
3. Review list of configurations
4. Options:

  - **Keep multiple:** Modal provides choice (working as designed)
  - **Delete extras:** Keep only one default configuration to skip modal
  - **Update Project Type:** Modify configuration records to apply to different types

**If only one configuration desired:**

- Delete all but one configuration record
- Or create single configuration without Project Type specified (applies to all types)

## 5. Deployment Checklist

### Pre-Deployment

- **Field sets configured** — Verify all required field sets exist and contain appropriate fields
- **Configuration records created** — Set up Project Status Configuration records if using multiple templates
- **External access configured** — Complete Site setup if sharing reports externally

### Testing

- **Test in sandbox** — Generate reports for multiple project types
- **Test PDF generation** — Download and review PDF formatting
- **Test email distribution** — Send test emails with attachments
- **Test external access** — Verify Site URL works for guest users

### Go-Live

- **Deploy to production** — Use change sets or metadata API for custom field sets
- **User training completed** — Project managers understand how to generate and share reports
- **Documentation shared** — Quick Start and Feature Reference available to users
