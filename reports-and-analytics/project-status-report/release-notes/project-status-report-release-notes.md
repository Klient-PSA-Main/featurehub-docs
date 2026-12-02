---
title: "Project Status Report - Release Notes"
type: "Release Notes"
feature: "Project Status Report"
category: "Reports & Analytics"
published: "2026-03-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008ucvKAA"
keywords: "project status report, Salesforce project reporting, PSA status reports, professional services reporting, client project updates, Salesforce PSA reports, PDF export, project updates"
---

# Project Status Report - Release Notes

> Project Status Report provides a formatted, client-ready document that combines project metrics, tasks, milestones, issues, and risks into a professional narrative format. Generate real-time reports with your company log

*Release Notes · [Project Status Report](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008ucvKAA)*

---

Q4 2025 Release

# Project Status Report

Professional Project Updates Made Simple

#### What's New

Project Status Report provides a formatted, client-ready document that combines project metrics, tasks, milestones, issues, and risks into a professional narrative format. Generate real-time reports with your company logo, export to PDF, and share with stakeholders—all from within Salesforce.

## Project Status Report: Professional Project Updates Made Simple

### Project Status Report: Generate Client-Ready Project Updates in Salesforce

**Description:** Project Status Report generates formatted, professional project status documents combining real-time data from Projects, Tasks, Milestones, Issues, and Risks into a single client-ready report. Access reports from any project record with a single click, customize which sections display based on project type, and distribute via email, Salesforce Files, or downloadable PDF with automatic company logo inclusion.

#### Key Capabilities

#### Real-Time Project Snapshots

Generate comprehensive project status reports showing progress, health indicators, upcoming tasks, and potential risks—all in a single, formatted document.

#### Multiple Distribution Options

Email reports directly to stakeholders, save to Salesforce Files with automatic timestamp naming, or download PDFs for offline distribution.

#### Customizable Templates

Configure which sections appear based on project type using Project Status Configuration records. Control field display through customizable field sets.

#### External Access Support

Share real-time web access to project status reports with clients via Site URLs, with proper guest user permissions and sharing rules.

#### Access

App Launcher → Klient Projects → Open Project Record → Click **Project Status Report** button in toolbar

![Screenshot of Project Status Report interface displaying progress bar at 80%, project status as In Progress, start and end dates, and four traffic light health indicators for project health, budget, schedule, and scope status](https://klient.com/wp-content/uploads/2026/03/R1-scaled.png)

Project Status Report showing project information header with health indicators

#### 🚨 Upgrade Considerations 🚨

- Rich text field images must be 700px width or less to display correctly in PDF exports. Resize images before inserting into Issue Detail (Krow__Issue_Detail__c) or Risk descriptions.
- Multiple Project Status Configuration records require users to select desired configuration when opening report. Create one default configuration to skip selection modal.
- External access via Site URL requires Klient PSA license assigned to Guest User Profile and **Klient Guest User** permission set.
- Task display logic changed: "This Week's Tasks" now includes both open tasks due this week AND tasks completed this week (previously only showed due tasks).

## Features by Category

### Report Generation & Viewing

| Feature | Description |
| --- | --- |
| **Project Status Report Button** | Quick access from project toolbar to generate real-time reports |
| **Project Information Header** | Customizable non-collapsible section showing progress, status, dates, and health indicators controlled by Project_Status_Report field set |
| **Collapsible Sections** | Organized display of This Week's Tasks, Last Week's Completed Tasks, Next Week's Tasks, Milestones, Issues, and Risks with count badges |

### Report Actions & Export

| Feature | Description |
| --- | --- |
| **Download PDF & Save to Files** | Save reports to local device or Salesforce Files with automatic timestamp naming |
| **Send Email** | Email reports directly to stakeholders with recipient selection and email template support |
| **PDF Generation with Logo** | Professional PDF output with company logo for client distribution |

### Email Composition

| Feature | Description |
| --- | --- |
| **Email Composition Dialog** | Select recipients from project contacts, add external email addresses, choose email templates, and send with PDF attachment |
| **Organization-Wide Address** | Auto-populated From field using organization-wide email addresses |

![Screenshot of PDF version of project status report showing formatted layout with company logo in header, project information section, and collapsible task sections with professional styling](https://klient.com/wp-content/uploads/2026/03/R2.png)

PDF export of project status report with company logo

### Configuration & Customization

| Feature | Description |
| --- | --- |
| **Project Status Configuration Object** | Define which sections display based on project type (This Week's Tasks, Last Week's Tasks, Next Week's Tasks, Milestones, Issues, Risks) |
| **Field Set Configuration** | Control which columns appear in each section through customizable field sets on Project, Task, Issue, and Risk objects |
| **Task Visibility Control** | Use Visibility (Krow__Visibility__c) picklist field to exclude internal tasks from external reports |

### Task Filtering & Display Logic

| Feature | Description |
| --- | --- |
| **Current Week Tasks** | Automatically displays open tasks due this week AND tasks completed this week |
| **Last Week Completed Tasks** | Shows tasks completed in the previous week |
| **Next Week Tasks** | Displays tasks due in the upcoming week |
| **Task Exclusion** | Use Visibility (Krow__Visibility__c) field to exclude internal tasks from external reports |

### Dynamic Field Display

| Feature | Description |
| --- | --- |
| **Support for All Field Types** | Display text, date, currency, picklist, lookup, boolean, and textarea fields via customizable field sets |
| **Textarea Fields** | Full-width display below table rows for long-form content |
| **Reference Fields as Hyperlinks** | Lookup fields render as clickable links |

![Screenshot of email composition modal showing recipient selection dropdown, email template selector, organization-wide from address, and PDF attachment link ready to send](https://klient.com/wp-content/uploads/2026/03/R3.png)

Email composition dialog for sending project status reports

## Documentation

The following documentation is available for Project Status Report:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation
- **Admin Guide** — Setup, permissions, and troubleshooting
