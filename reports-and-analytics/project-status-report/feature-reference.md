---
title: "Project Status Report - Feature Reference"
type: "Feature Reference"
feature: "Project Status Report"
category: "Reports & Analytics"
published: "2026-03-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008uHxKAI"
keywords: "project status report, feature reference, Salesforce project reporting, PSA status reports, PDF export, email reports, project configuration, field sets, task filtering"
---

# Project Status Report - Feature Reference

> Comprehensive documentation for all Project Status Report capabilities organized by category, including report generation, PDF export, email distribution, customizable templates, and task filtering logic.

*Feature Reference · [Project Status Report](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008uHxKAI)*

---

Feature Reference

# Project Status Report

Comprehensive documentation for all Project Status Report capabilities organized by category.

Report Generation & Viewing

[1.1 Project Status Report Button](#feature-1-1) [1.2 Project Information Header](#feature-1-2) [1.3 Collapsible Report Sections](#feature-1-3)

Report Actions & Export

[2.1 Download PDF & Save to Files](#feature-2-1) [2.2 Send Email](#feature-2-2) [2.3 PDF Generation with Logo](#feature-2-3)

Email Composition

[3.1 Email Composition Dialog](#feature-3-1) [3.2 Recipient Selection](#feature-3-2) [3.3 Email Template Selection](#feature-3-3)

Configuration & Customization

[4.1 Project Status Configuration Object](#feature-4-1) [4.2 Configuration Selection Modal](#feature-4-2) [4.3 Field Set Configuration](#feature-4-3) [4.4 Task Visibility Control](#feature-4-4)

Dynamic Field Display

[5.1 Dynamic Field Sets per Section](#feature-5-1) [5.2 Support for All Field Types](#feature-5-2)

Task Filtering & Display Logic

[6.1 Current Week Tasks](#feature-6-1) [6.2 Last Week Completed Tasks](#feature-6-2) [6.3 Next Week Tasks](#feature-6-3) [6.4 Task Exclusion Fields](#feature-6-4)

---

## 1. Report Generation & Viewing

### 1.1 Project Status Report Button

Quick access from project toolbar to generate real-time reports

#### What it does

The Project Status Report button appears in the project record toolbar. Clicking it generates a real-time formatted report combining data from Projects, Tasks, Milestones, Issues, and Risks objects.

#### Who it's for

Project Managers, PMO teams, delivery leads, and anyone who needs to communicate project status to stakeholders.

#### Why use it

Access comprehensive project updates instantly without manually compiling data from multiple sources or switching between Salesforce objects.

#### How to Use It

1. Navigate to any project record in **Klient Projects**
2. Click the **Project Status Report** button in the toolbar
3. If multiple configurations exist for the project type, select desired configuration from modal
4. Review the generated report

#### Tips

- Bookmark frequently viewed reports by saving the report URL
- Use Refresh button to reload with latest data during long review sessions
- Reports reflect real-time data - generate again before stakeholder meetings to ensure currency

![Screenshot of non-collapsible project information header displaying progress bar, project status, start and end dates, and four health indicator traffic lights (project health, budget, schedule, scope)](https://klient.com/wp-content/uploads/2026/03/F1-scaled.png)

Project Information Header section with customizable field set

### 1.2 Project Information Header

Customizable non-collapsible section showing progress, status, dates, and health indicators

#### What it does

The Project Information Header displays key project metrics at the top of every report. Unlike collapsible sections below, this header remains visible for quick reference. Fields displayed are controlled by the Project_Status_Report field set on the Project object.

#### Who it's for

Anyone reviewing the report who needs immediate visibility into project health, progress, and timeline.

#### Why use it

Provides executive-level summary without requiring users to expand sections. Customizable field sets allow different organizations to highlight the metrics most relevant to their stakeholders.

#### How to Use It

The header displays automatically at the top of every report. Out-of-the-box configuration includes:

- **Progress Bar** - Visual display of % Complete (Krow__Project_Complete__c) field
- **Project Status** (Krow__Project_Status__c) - Picklist value (e.g., In Progress, On Hold, Completed)
- **Project Start Date** (Krow__Project_Start_Date__c) and **Project End Date** (Krow__Project_End_Date__c) - Project timeline
- **Health Indicators** - Traffic light indicators: Project Health Indicator, Budget Status Indicator, Schedule Status Indicator, Scope Status Indicator
- **Project Manager** - Display label for Owner (OwnerId) field

**To Customize Fields:**

1. Navigate to **Setup > Object Manager > Project**
2. Select **Field Sets**
3. Edit **Project_Status_Report** field set
4. Add, remove, or reorder fields
5. Supports all field types: text, date, currency, picklist, lookup, boolean, textarea

#### Tips

- First field (% Complete) renders as visual progress bar
- Indicator fields render as traffic light graphics (Green/Yellow/Red)
- Include indicator fields for at-a-glance health assessment
- Keep field count under 10 for optimal readability
- Test with longest expected values to ensure proper display

### 1.3 Collapsible Report Sections

Organized display of tasks, milestones, issues, and risks with count badges

#### What it does

Each report contains up to 7 collapsible sections: Project Summary, This Week's Tasks, Last Week's Completed Tasks, Next Week's Tasks, Milestone Tasks, Issues, and Risks. Each section header displays a count badge and toggle button.

#### Who it's for

Report viewers who need detailed information about specific areas (tasks, issues, risks) without overwhelming display.

#### Why use it

Collapsible sections allow users to focus on relevant information. Stakeholders interested only in risks can collapse other sections. Count badges provide quick assessment of workload and potential problems.

#### How to Use It

1. Click section header or toggle button to expand/collapse
2. Review table content within expanded sections
3. Columns displayed are controlled by field sets (see Section 4.3)
4. Count badges update automatically based on filtered records

#### Tips

- Expand only sections relevant to current discussion during stakeholder meetings
- Use count badges to quickly identify areas needing attention (high issue/risk counts)
- Textarea fields display full-width below table rows for long-form content

## 2. Report Actions & Export

### 2.1 Download PDF & Save to Files

Save reports to local device or Salesforce Files with automatic timestamp naming

#### What it does

Two related actions for PDF generation: Download PDF (saves to user's local device) and Save to Files (auto-saves to project's Salesforce Files). Both generate the same PDF with company logo and professional formatting.

#### Who it's for

Anyone who needs to distribute reports offline, archive historical snapshots, or attach to emails sent outside Salesforce.

#### Why use it

PDF reports preserve project state at a specific point in time (unlike live dashboards that change). Automatic timestamp naming prevents confusion about which version is current.

#### How to Use It

**Download PDF:**

1. Click **Download** button in top-right toolbar
2. PDF saves to local device Downloads folder
3. Filename format: `[Project Name] - [timestamp].pdf`
4. Example: `Website Redesign - 2026-02-16-143025.pdf`

**Save to Files:**

1. Click **Save to Files** button in top-right toolbar
2. PDF auto-saves to project's Salesforce Files tab
3. Same filename format as Download
4. Accessible to anyone with project record access

#### Tips

- Use Save to Files to create audit trail of project status over time
- Download PDF when presenting to clients without Salesforce access
- Rich text images must be 700px width or less to display correctly in PDF
- Logo displays automatically if project linked to Organization record

![Screenshot of Project Summary collapsible section expanded to show custom fields configured via Project_Status_Report field set including text fields, date fields, currency fields, and lookup references](https://klient.com/wp-content/uploads/2026/03/F2-scaled.png)

Expanded Project Summary section showing dynamic fields from field set

### 2.2 Send Email

Email reports directly to stakeholders with recipient selection and email template support

#### What it does

Opens email composition dialog allowing selection of recipients from project contacts, external email addresses, email templates from Project_Status_Report folder, and automatic PDF attachment.

#### Who it's for

Project Managers who regularly distribute status updates to stakeholders via email.

#### Why use it

Eliminates manual steps of generating PDF, opening email client, attaching file, and composing message. Templates ensure consistent messaging.

#### How to Use It

1. Click **Send Email** button in top-right toolbar
2. Email composition dialog opens
3. Select recipients from **Contacts** dropdown (shows project account contacts)
4. Add external addresses in **Additional Email** field (comma-separated)
5. Choose template from **Email Template** dropdown
6. **From** field auto-populates with organization-wide address
7. Review PDF attachment link
8. Click **Send**

#### Tips

- Create email templates in Project_Status_Report folder for consistent messaging
- Use Additional Email for stakeholders not in Salesforce Contacts
- Templates can include merge fields for personalization
- Email history tracked in project Activity timeline

## 3. Email Composition

### 3.1 Email Composition Dialog

Select recipients, add external addresses, choose templates, and send with PDF attachment

#### What it does

Modal dialog providing all email composition functionality: recipient selection, external email entry, template selection, and PDF attachment display.

#### Who it's for

Project Managers distributing reports to internal and external stakeholders.

#### Why use it

Centralized interface for all email composition needs without leaving the report view.

#### How to Use It

1. Click **Send Email** button to open dialog
2. Configure email settings (recipient, template)
3. Click **Send** to deliver email with PDF attachment
4. Or click **Cancel** to close without sending

**Fields:**

- **Contacts** - Dropdown listing project account contacts
- **Additional Email** - Text input for external addresses
- **Email Template** - Dropdown from Project_Status_Report folder
- **From** - Organization-Wide Email Address (auto-populated)
- **PDF Attachment** - Link to generated PDF

![Screenshot displaying three task sections with blue count badges showing number of tasks in each: This Week's Tasks with 5 tasks, Last Week's Completed Tasks with 3 tasks, and Next Week's Tasks with 7 tasks](https://klient.com/wp-content/uploads/2026/03/F3-scaled.png)

Task sections showing This Week, Last Week, and Next Week tasks with count badges

## 4. Configuration & Customization

### 4.1 Project Status Configuration Object

Define which sections display based on project type

#### What it does

Custom object (Krow__Project_Status_Configuration__c) controlling report content. Create multiple configuration records, assign to Project Types, and define which sections display and which field sets to use.

#### Who it's for

Salesforce Administrators or users with Klient Admin permission set group configuring report templates for different project types.

#### Why use it

Different project types require different information. Internal projects may not need Issues/Risks sections visible to external stakeholders. Consulting projects may require detailed task breakdowns while maintenance projects focus on milestones.

#### How to Use It

**Create Configuration Record:**

1. Navigate to App Launcher > **Project Status Configuration**
2. Click **New**
3. Set Project Type field
4. Toggle section display checkboxes: Display Current Week Tasks, Display Last Week Tasks, Display Next Week Tasks, Display Milestones, Display Issues, Display Risks
5. Specify custom field set names for each enabled section (or leave blank for defaults)
6. Save record

#### Tips

- Create "External" and "Internal" configurations for different audiences
- Use descriptive configuration names for easy selection
- Leave field set fields blank to use global defaults
- One default configuration skips selection modal

![Screenshot of email composition dialog displaying Contacts dropdown for recipient selection, Additional Email field for external addresses, Email Template selector showing templates from Project_Status_Report folder, and organization-wide address in From field](https://klient.com/wp-content/uploads/2026/03/F4.png)

Email composition modal with recipient selection and template dropdown

### 4.2 Configuration Selection Modal

Modal for selecting report template when multiple configurations exist

#### What it does

If multiple Project Status Configuration records exist for a project's type, opening the report displays a modal with radio buttons for each configuration. Shows which sections each configuration includes.

#### Who it's for

Report viewers selecting between available templates.

#### Why use it

Allows single-click selection of appropriate report format based on audience without requiring administrator intervention.

#### How to Use It

1. Open project record
2. Click **Project Status Report** button
3. If multiple configs exist, modal appears
4. Review available configurations
5. Select desired configuration
6. Click **Continue**
7. Report generates with selected configuration

![Screenshot of Project Status Configuration record displaying Project Type field, Display Section checkboxes for Current Week Tasks, Last Week Tasks, Next Week Tasks, Milestones, Issues, and Risks, plus field set name fields for each section](https://klient.com/wp-content/uploads/2026/03/F5.png)

Project Status Configuration object record showing section toggles and field sets

## 6. Task Filtering & Display Logic

### 6.1 Current Week Tasks

Displays open tasks due this week AND tasks completed this week

#### What it does

The "This Week's Tasks" section automatically filters tasks based on open tasks with Due Date within current week (Monday-Sunday) and completed tasks with Completion Date within current week.

#### Who it's for

Project Managers and team leads tracking this week's workload and completed deliverables.

#### Why use it

Combines forward-looking (what's due) with retrospective (what was completed) view in single section. Provides complete picture of current week's activity.

#### How to Use It

Tasks appear automatically if they meet filter criteria. No manual action required.

**Exclusion Rules:**

Tasks are excluded if:

- Visibility (Krow__Visibility__c) field = "Internal" (for every viewer, internal users included)
- Task type is not included in configured field set

#### Tips

- Tasks completed early appear in completion week, not due date week
- Use Visibility field to hide internal tasks from client-facing reports
- Check field set includes all task types you want to display

### 6.4 Task Exclusion Fields

Use Visibility picklist to hide specific tasks from external reports

#### What it does

Visibility (Krow__Visibility__c) picklist field with values: Public, Internal. Tasks with "Internal" value are excluded from every report, for all users.

#### Who it's for

Project Managers controlling which tasks appear in client-facing vs. internal reports.

#### Why use it

Some tasks are for internal tracking only (team meetings, administrative tasks). This field provides granular control over task visibility in external reports.

#### How to Use It

**Set Visibility:**

1. Open task record
2. Locate Visibility (Krow__Visibility__c) field
3. Select "Internal" to exclude from external reports
4. Select "Public" or leave blank to include

#### Tips

- Default Visibility is blank (treated as Public)
- Applies to all users, every time: a task set to "Internal" is hidden from the report for everyone, internal staff included

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Project Status Report Button | Report Generation & Viewing | Generate real-time reports |
| 1.2 | Project Information Header | Report Generation & Viewing | Display key project metrics |
| 1.3 | Collapsible Report Sections | Report Generation & Viewing | Organize tasks, issues, risks |
| 2.1 | Download PDF & Save to Files | Report Actions & Export | Archive and share reports |
| 2.2 | Send Email | Report Actions & Export | Distribute to stakeholders |
| 4.1 | Project Status Configuration | Configuration & Customization | Create report templates |
| 6.1 | Current Week Tasks | Task Filtering & Display | Track this week's activity |

**Total Features: 15+**
