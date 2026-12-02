# Project Status Report

**Category:** Reports & Analytics · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project%20Status%20Report)

> Generate professional, client-ready project status reports in Salesforce with real-time data, customizable sections, and PDF export. Share via email or web access.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 2 |
| [FAQ](#faq) | 7 |

## Feature Spotlight

- [Project Status Report - Professional Project Updates for Salesforce PSA](feature-spotlight.md) — Generate professional, client-ready project status reports in Salesforce with real-time data, customizable sections, and PDF export. Share via email or web acce

## Quick Start Guide

- [Project Status Report - Quick Start Guide](quick-start.md) — Get started with Project Status Report in 5 minutes. Generate professional project updates, export to PDF, and share with stakeholders directly from Salesforce.

## Feature Reference

- [Project Status Report - Feature Reference](feature-reference.md) — Comprehensive documentation for all Project Status Report capabilities organized by category, including report generation, PDF export, email distribution, custo

## Admin Guide

- [Project Status Report - Admin Guide](admin-guide.md) — Complete administration guide for Project Status Report including setup, configuration, permissions, field sets, email templates, external access, and troublesh

## Release Notes

- [Project Status Report - Task Columns Field Set Fix - Release Notes - 51.11](release-notes/project-status-report-task-columns-field-set-fix-release-notes-51-11.md) — The Project Status Report now works even when "Due Date" is not in the "Project Status Report - Task Columns" field set.
- [Project Status Report - Release Notes](release-notes/project-status-report-release-notes.md) — Project Status Report provides a formatted, client-ready document that combines project metrics, tasks, milestones, issues, and risks into a professional narrat

## FAQ

- [Can I create different report templates for different project types?](faq/can-i-create-different-report-templates-for-different-project-types.md) — Yes, create multiple Project Status Configuration records assigned to different Project Types with custom sections and field sets.
- [Can I customize which fields and sections appear in the Project Status Report?](faq/can-i-customize-which-fields-and-sections-appear-in-the-project-status.md) — Yes, use Project Status Configuration objects and field sets to control which sections and columns appear in reports.
- [How do I control which tasks appear in This Weeks Tasks vs Last Weeks Tasks?](faq/how-do-i-control-which-tasks-appear-in-this-weeks-tasks-vs-last-weeks.md) — Task placement is automatic by due and completion dates. Use the Visibility picklist field to exclude internal tasks from external reports.
- [How do I share Project Status Reports with external clients or partners?](faq/how-do-i-share-project-status-reports-with-external-clients-or-partner.md) — Share reports via email, Salesforce Files, PDF download, or Site URL for guest access with four distribution options.
- [How is the Project Status Report different from standard Salesforce reports or dashboards?](faq/how-is-the-project-status-report-different-from-standard-salesforce-re.md) — Project Status Reports provide formatted, client-ready documents combining data from multiple objects into a professional narrative, unlike standard Salesforce 
- [What permissions do guest users need to view Project Status Reports?](faq/what-permissions-do-guest-users-need-to-view-project-status-reports.md) — Guest users need Klient PSA license, Klient Guest User permission set (v49.3+), and Site URL configured in Project Settings custom setting.
- [Why are images in my report appearing broken or truncated in the PDF?](faq/why-are-images-in-my-report-appearing-broken-or-truncated-in-the-pdf.md) — Images in rich text fields must be 700px width or less for correct PDF display. Resize images before inserting into Issue or Risk descriptions.
