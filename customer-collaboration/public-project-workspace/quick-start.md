---
title: "Public Project Workspace - Quick Start Guide"
type: "Quick Start Guide"
feature: "Public Project Workspace"
category: "Customer Collaboration"
published: "2026-05-05"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008v17KAA"
keywords: "public project workspace, quick start, getting started, share project, workspace URL, external stakeholders"
---

# Public Project Workspace - Quick Start Guide

> Share live project visibility with external stakeholders in minutes. Select a preset, generate a workspace URL, and share it with clients or partners.

*Quick Start Guide · [Public Project Workspace](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008v17KAA)*

---

Quick Start Guide

# Public Project Workspace

Share live project visibility with external stakeholders in minutes. This guide walks you through selecting a preset, generating a workspace URL, and sharing it with clients or partners.

### In This Guide

- [1. Select a Public Project Preset](#select-preset)
- [2. Copy the Public Workspace URL](#copy-url)
- [3. Share the URL with External Stakeholders](#share-url)
- [4. What External Users See](#guest-view)
- [5. Key Features](#key-features)
- [6. Quick Reference](#quick-reference)
- [7. Troubleshooting](#troubleshooting)

---

## 1. Select a Public Project Preset

### Choose a Workspace Configuration

Before sharing a project workspace, you need to select which view configuration external users will see.

1. Open any **Project** record in Klient PSA
2. Navigate to the **Details** tab
3. Locate the **Public Project Preset** field
4. Click the lookup icon and select a preset from the list
5. Click **Save**

After saving, the **Public Project Workspace** field automatically generates a URL.

![Screenshot of Project record showing Public Project Preset lookup field with available presets and the Public Project Workspace hyperlink field displaying the generated URL](https://klient.com/wp-content/uploads/2026/07/public-project-workspace-a4-project-record-preset-selection.png)

**Tip:** Different presets control which columns and data are visible to external users. Ask your administrator which preset is appropriate for your audience.

## 2. Copy the Public Workspace URL

### Get the Shareable Link

1. On the **Project** record, locate the **Public Project Workspace** field
2. The field displays a hyperlink: **View Public Project Workspace**
3. Right-click the hyperlink and select **Copy link address**
4. The URL is now copied to your clipboard

**Tip:** Click the hyperlink to preview exactly what external stakeholders will see before sharing.

## 3. Share the URL with External Stakeholders

### Send the Link

- **Email** — Paste the URL into an email to clients, partners, or vendors
- **Chat or messaging** — Share via Slack, Teams, or other collaboration tools
- **Meeting invites** — Include the URL in calendar invitations for status reviews
- **Documentation** — Add the URL to project portals, SOWs, or stakeholder communications

The recipient opens the link in any web browser. No Salesforce account or login is required.

**Important:** Anyone with the URL can view the workspace. Share only with intended recipients.

## 4. What External Users See

### The Guest Workspace Experience

**What is visible:**

- Project Gantt chart with task timeline and dependencies
- Task names, status, and progress indicators
- Start dates, due dates, and milestones
- Additional columns defined by the preset configuration

**What external users cannot do:**

- Create, edit, or delete tasks
- Modify project settings or configurations
- Access other projects or Salesforce data
- View data not included in the preset or field sets

The workspace updates in real time. When project data changes in Klient PSA, external stakeholders see the updates by refreshing the page.

## 5. Key Features

#### Zero-License Access

External stakeholders view project data without Salesforce licenses via a public URL.

#### Live Project Data

The workspace shows current project data. Changes are reflected when stakeholders refresh.

#### Read-Only Security

Guest users can view but never modify project data. All editing controls are removed.

#### Configurable Visibility

Administrators control which data columns appear through Klient Presets and field sets.

## 6. Quick Reference

| Action | How |
| --- | --- |
| Select a preset | Project record → Details → **Public Project Preset** → Select → **Save** |
| Copy workspace URL | Right-click **View Public Project Workspace** → Copy link address |
| Preview as guest | Click **View Public Project Workspace** hyperlink |
| Change visible columns | Contact your Salesforce administrator to modify Klient Presets or field sets |

## 7. Troubleshooting

### Common Issues

#### Issue: Public Project Workspace field shows no URL

**Cause:** No Public Project Preset is selected, or the field is not visible on the page layout.

**Solution:**

1. Verify a preset is selected in the **Public Project Preset** field
2. If the field is not visible, contact your Salesforce administrator

#### Issue: "Authorization Required" error when opening the URL

**Cause:** The Salesforce Site is not properly configured for guest access.

**Solution:**

1. Contact your Salesforce administrator
2. They need to verify Site configuration, guest user license, and permission set assignments

#### Issue: Workspace shows too many or too few columns

**Cause:** The preset or field sets control which data is visible.

**Solution:**

1. Contact your Salesforce administrator to adjust Klient Preset configuration
2. Administrators can modify Guest User field sets to add or remove visible columns
