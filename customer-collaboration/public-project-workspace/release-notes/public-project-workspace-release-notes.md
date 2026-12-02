---
title: "Public Project Workspace - Release Notes"
type: "Release Notes"
feature: "Public Project Workspace"
category: "Customer Collaboration"
published: "2026-05-05"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008uxtKAA"
keywords: "public project workspace, external project collaboration, guest user project access, Salesforce project sharing, release notes"
---

# Public Project Workspace - Release Notes

> Public Project Workspace enables organizations to share live project data with external stakeholders through secure, read-only workspace URLs without requiring Salesforce licenses.

*Release Notes · [Public Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008uxtKAA)*

---

Baseline Release

# Public Project Workspace

Share real-time project visibility with external stakeholders through secure, read-only workspace URLs — no Salesforce licenses required.

#### What's New

Public Project Workspace enables organizations to share live project data with clients, partners, and vendors through secure, read-only workspace URLs. External stakeholders can view project Gantt charts, timelines, and task progress directly in their browser without requiring a Salesforce account or license.

0

Licenses Required for External Users

1

URL Per Project to Share

100%

Read-Only Secure Access

## Public Project Workspace: Secure External Project Visibility

### Public Project Workspace: Share Live Project Data with External Stakeholders

**Description:** Public Project Workspace is a new Klient PSA capability that allows project managers to share a live, read-only view of their project workspace with anyone outside the organization. By generating a unique URL per project, teams can provide real-time visibility into project timelines, task status, and milestones — all without provisioning Salesforce licenses for external viewers.

![Screenshot of Public Project Workspace displaying project Gantt chart with timeline, tasks, and progress indicators in secure read-only mode for guest users](https://klient.com/wp-content/uploads/2026/07/public-project-workspace-r1-readonly-gantt-view-external-stakeholders-scaled.png)

#### Key Capabilities

#### Zero-License External Access

Share project visibility with clients, partners, and vendors without consuming Salesforce user licenses. External stakeholders access the workspace through a public URL powered by Salesforce Sites.

#### Secure Read-Only Workspace

External users view project data through a controlled, read-only interface. Guest users cannot create, edit, or delete project tasks — they can only view the data you choose to share.

#### Configurable Guest Views

Customize exactly which data external stakeholders can see. Use Klient Presets to configure visible columns, filters, and view layouts per project. Different projects can use different presets for different audiences.

#### One-Click URL Sharing

A formula field on Project records automatically generates a shareable workspace URL. Once a Public Project Preset is selected, the URL is ready to copy and share immediately.

#### Access

Select a **Public Project Preset** on any Project record, then click the **View Public Project Workspace** hyperlink to open or share the workspace URL.

#### 🚨 Upgrade Considerations 🚨

- Add the **Public Project Preset** (Krow__Public_Project_Preset__c) and **Public Project Workspace** (Krow__Public_Project_Workspace__c) fields to your Project Lightning Record Pages if upgrading from a previous version
- Configure the Site URL in Custom Settings (Setup → Custom Settings → Project Settings → Site Url) before the formula field will generate valid URLs
- Review and customize the Guest_User field set on Task to control which columns external users can see in the workspace
- Assign a Klient PSA license to the Site Guest User and assign the **Klient Guest User** (Krow_Guest_User) permission set

## Features by Category

### Administration and Setup

| Feature | Description |
| --- | --- |
| **Klient PSA Site Configuration** | Create or reuse a Salesforce Site that enables guest user access to public workspace pages. |
| **Guest User Permissions** | Assign Klient PSA license and Klient Guest User (Krow_Guest_User) permission set to the site guest user. |
| **Site URL Configuration** | Set the Site URL in Project Settings custom settings for URL generation. |
| **Field Set Customization** | Customize Gantt_Guest_User_Fields and GWorkspace_columns field sets to control guest data visibility. |

### Workspace Configuration

| Feature | Description |
| --- | --- |
| **Public Project Preset** | Lookup field on Project linking to a Klient Preset for the public workspace view. |
| **Public Project Workspace** | Formula field generating shareable URLs from site domain, project ID, and preset. |
| **Klient Presets** | Named view configurations defining columns, filters, and view types. |

### Guest User Experience

| Feature | Description |
| --- | --- |
| **Global Workspace Interface** | Read-only workspace with navigation and editing controls removed. |
| **Configurable View Modes** | Gantt chart view with timeline visualization and progress tracking. |
| **Restricted Interface** | No create, edit, or delete capabilities for guest users. |
| **Controlled Data Visibility** | Visibility controlled by Klient Preset and Guest User field sets. |

## Documentation

The following documentation is available for Public Project Workspace:

- **Quick Start Guide** — Get started sharing project workspaces in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation of all capabilities
- **Admin Guide** — Setup, permissions, configuration, and troubleshooting
