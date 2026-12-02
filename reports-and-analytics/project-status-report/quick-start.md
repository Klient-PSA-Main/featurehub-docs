---
title: "Project Status Report - Quick Start Guide"
type: "Quick Start Guide"
feature: "Project Status Report"
category: "Reports & Analytics"
published: "2026-03-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008ueXKAQ"
keywords: "project status report, quick start, getting started, Salesforce PSA, report generation, PDF export"
---

# Project Status Report - Quick Start Guide

> Get started with Project Status Report in 5 minutes. Generate professional project updates, export to PDF, and share with stakeholders directly from Salesforce.

*Quick Start Guide · [Project Status Report](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008ueXKAQ)*

---

Quick Start Guide

# Project Status Report

Learn how to generate, review, and share professional project status reports in 5 minutes.

### In This Guide

- [1. Access the Project Status Report](#getting-started)
- [2. Review Report Sections](#basic-usage)
- [3. Export or Share the Report](#key-features)
- [4. Quick Reference](#quick-reference)
- [5. Troubleshooting](#troubleshooting)

---

## 1. Access the Project Status Report

### Generate real-time project status reports from any project record

#### Access Project Status Report

1. Click the **App Launcher** (grid icon)
2. Search for **Klient Projects**
3. Select **Klient Projects** to open the app
4. Open any project record
5. Click the **Project Status Report** button in the toolbar

If multiple configurations exist for the project type, you'll see a selection modal. Select the desired configuration from the radio button list and click **Continue**.

![Screenshot of project record page with Project Status Report button highlighted in the toolbar, showing how to access the report generation feature](https://klient.com/wp-content/uploads/2026/03/Q1-scaled.png)

Accessing Project Status Report from project record toolbar

## 2. Review Report Sections

### Explore the report's collapsible sections to understand project health, tasks, milestones, issues, and risks

#### Review Project Information

The **Project Information** header appears at the top of the report (non-collapsible). Fields displayed are controlled by the Project_Status_Report field set. Default fields include:

- **Progress Bar** — Visual display of % Complete (Krow__Project_Complete__c)
- **Project Status** — Current status picklist (Krow__Project_Status__c)
- **Project Start Date** (Krow__Project_Start_Date__c)
- **Project End Date** (Krow__Project_End_Date__c)
- **Health Indicators** — Traffic light indicators:

  - Project Health Indicator (Krow__Project_Health_Indicator__c)
  - Budget Status Indicator (Krow__Budget_Status_Indicator__c)
  - Schedule Status Indicator (Krow__Schedule_Status_Indicator__c)
  - Scope Status Indicator (Krow__Scope_Status_Indicator__c)

- **Project Manager** — OwnerId field with custom label

These fields are customizable by administrators via field set configuration.

#### Expand/Collapse Sections

Click the section header or toggle button to expand or collapse sections:

- **This Week's Tasks** — Open tasks due this week AND tasks completed this week
- **Last Week's Completed Tasks** — Tasks completed in the previous week
- **Next Week's Tasks** — Tasks due in the upcoming week
- **Milestone Tasks** — Major deliverables with status tracking
- **Issues** — Active issues with severity color coding
- **Risks** — Potential threats with impact scores

Each section displays a count badge showing the number of items.

#### Refresh Data

Click the **Refresh** button at the top of the report to reload with the latest data.

![Screenshot showing project information header with progress bar and expanded This Week's Tasks section displaying task table with columns for task name, status, dates, and owner](https://klient.com/wp-content/uploads/2026/03/Q2-scaled.png)

Reviewing project information and collapsible task sections

## 3. Export or Share the Report

### Save or distribute the report to stakeholders via PDF download, Salesforce Files, or email

#### Download PDF

1. Click the **Download** button in the top-right toolbar
2. The PDF is saved to your local device with automatic timestamp naming

#### Save to Files

1. Click the **Save to Files** button in the top-right toolbar
2. The report is auto-saved to the project's Salesforce Files as a PDF
3. Filename format: `[Project Name] - [timestamp].pdf`

#### Email Report

1. Click the **Send Email** button in the top-right toolbar
2. The email composition dialog opens
3. Select recipients from the **Contacts** dropdown (project contacts)
4. Add external email addresses in the **Additional Email** field (comma-separated)
5. Choose an email template from the **Email Template** dropdown (templates from Project_Status_Report folder)
6. The **From** field auto-populates with organization-wide address
7. Review the PDF attachment link
8. Click **Send**

#### Share Site URL (For Real-Time Web Access)

1. Open the project record
2. Copy the value from the **Project Status Report** (Krow__Project_Status_Report__c) field (hyperlink)
3. Share the URL with external stakeholders who have guest user access

This requires Salesforce Site configuration and Klient Guest User permission set assignment.

![Screenshot highlighting the three export options with Download PDF button, Save to Files button, and Send Email button in the action toolbar](https://klient.com/wp-content/uploads/2026/03/Q3-scaled.png)

Export options showing Download PDF, Save to Files, and Send Email buttons

#### Real-Time Project Snapshots

Generate comprehensive reports combining project metrics, tasks, milestones, issues, and risks in a single formatted document.

#### Customizable Sections

Control which sections display based on project type using Project Status Configuration records.

#### Multiple Distribution Options

Email directly, save to Salesforce Files, download PDF, or share via Site URL.

#### Professional Formatting

Reports include your company logo and are client-ready without additional editing.

## 4. Quick Reference

| Action | How |
| --- | --- |
| Open report | Project record → **Project Status Report** button |
| Refresh data | Click **Refresh** button |
| Download PDF | Click **Download** button |
| Save to Files | Click **Save to Files** button |
| Email report | Click **Send Email** → Select recipients → Send |
| Expand section | Click section header or toggle button |
| Collapse section | Click section header or toggle button |

## 5. Troubleshooting

### Common Issues

#### Issue: PDF generation fails with markup error

**Cause:** Images in rich text fields exceed 700px width

**Solution:**

1. Edit Issue or Risk records containing images
2. Resize images to 700px width or less
3. Save records and regenerate report

#### Issue: Tasks missing from "This Week's Tasks"

**Cause:** Task due dates don't align with week boundaries or Visibility (Krow__Visibility__c) field set to "Internal"

**Solution:**

1. Check task Due Date (Krow__Due_Date__c) field (must be within current week Monday-Sunday)
2. Check task Visibility (Krow__Visibility__c) field (must not be "Internal" for external reports)

#### Issue: "Authorization Required" when accessing Site URL

**Cause:** Guest user missing Klient PSA license or Klient Guest User permission set

**Solution:**

1. Navigate to **Setup → Installed Packages → Klient PSA → Manage Licenses**
2. Assign license to Guest User Profile
3. Navigate to **Setup → Sites → [Site] → Public Access Settings**
4. Assign **Klient Guest User** permission set
5. Verify sharing rule allows project access
