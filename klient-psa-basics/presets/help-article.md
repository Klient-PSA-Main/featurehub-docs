---
title: "Presets"
type: "Help Article"
feature: "Presets"
category: "Klient PSA Basics"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000090wrKAA"
keywords: "save view configuration preset, save filters and columns, create a preset, share preset with team, default preset, sticky preset behavior, saved views workspace kanban planner, restore column layout, my deadlines preset"
---

# Presets

> Learn how presets save your view configuration across Klient PSA interfaces including Workspace, Kanban, Resource Planner, Request Planner, and My Deadlines.

*Help Article · [Presets](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000090wrKAA)*

---

##### Table Of Contents

- [Overview](#overview)

  - [Good to Know](#good-to-know)

- [Manage Your Presets](#manage-presets)

  - [Create a Preset](#create-preset)
  - [Save Changes](#save-changes)
  - [Rename a Preset](#rename-preset)
  - [Delete a Preset](#delete-preset)
  - [Share a Preset](#share-preset)
  - [Default Preset](#default-preset)

- [Supported Interfaces](#supported-interfaces)
- [What Gets Saved in a Preset](#what-gets-saved)
- [Preset Behavior](#preset-behavior)

  - [Sticky Presets](#sticky-presets)
  - [Out-of-the-Box Presets](#ootb-presets)
  - [First-Visit Defaults](#first-visit)

- [Related Articles](#related-articles)

---

# Overview

Presets allow you to save and restore your preferred view configuration in Klient PSA interfaces. A preset captures your current filters, column layout, sort order, grouping, and display settings so you can switch between different views with a single click.

You can create multiple presets for different workflows. For example, a project manager might have a "Sprint Review" preset with specific columns and filters for sprint meetings, and a "Budget Tracking" preset configured for financial oversight — each applied instantly from the Presets dropdown.

Presets are available across seven Klient PSA interfaces: Project Workspace, Global Workspace, Global Kanban, Project Kanban, Resource Planner, Request Planner, and My Deadlines.

​

## Good to Know

- The Presets dropdown appears in the toolbar of each supported interface. Click it to see all your presets and manage them.
- Each interface maintains its own set of presets. A preset created in the Global Kanban is only available in the Global Kanban.
- Presets you create are private by default. Use the **Share** feature to make them visible to others (see [Share a Preset](#share-preset) below).
- An asterisk (*) appears next to the preset name when your current view has unsaved changes.
- Preset names must be unique within an interface. Duplicate names are blocked during both Save As and Rename operations.
- When a custom filter referenced by a preset is deleted, the preset detects this and falls back to Preset (Default) while preserving other saved configurations.
- **My Deadlines** presets are personal only and do not support sharing.

​

---

# Manage Your Presets

The Presets dropdown in the interface toolbar provides all preset management actions: **Save**, **Save As**, **Rename**, **Share**, and **Delete**.

​

## Create a Preset

To create a new preset:

1. Configure the view with your desired filters, columns, sorting, and display settings.
2. Click the **Presets** dropdown in the toolbar.
3. Click **Save As**.
4. Enter a name in the **Enter a Name** field.
5. Click **Save**.

The new preset becomes your active preset immediately. You can create as many presets as needed.

​

## Save Changes

To update an existing preset with your current view configuration:

1. Select the preset you want to update from the **Presets** dropdown.
2. Make changes to your view (adjust filters, columns, sorting, etc.).
3. Click the **Presets** dropdown.
4. Click **Save**.

**Save** is disabled for the Default Preset and for presets shared with you. Use **Save As** instead to create your own copy.

​

## Rename a Preset

1. Select the preset you want to rename from the **Presets** dropdown.
2. Click the **Presets** dropdown.
3. Click **Rename**.
4. Enter the new name.
5. Click **Save**.

Rename is disabled for the Default Preset and for presets shared with you. The new name must be unique.

​

## Delete a Preset

1. Select the preset you want to delete from the **Presets** dropdown.
2. Click the **Presets** dropdown.
3. Click **Delete**.
4. Confirm the deletion when prompted.

After deletion, the system falls back to the Default Preset or the next available preset. You cannot delete a preset that was shared with you, and you cannot delete the Default Preset.

​

## Share a Preset

You can share any preset you own so it appears in other users' Presets dropdowns. Shared presets are read-only for recipients — they can apply the preset but cannot modify, rename, or delete it. Recipients can use **Save As** to create their own editable copy.

To share a preset:

1. Click the **Presets** dropdown and ensure the preset you want to share is selected.
2. Click **Share**.
3. In the Sharing Settings modal, select one of the five sharing options.
4. If sharing with specific resources, use the search field to find and select them.
5. Click **Save**.

​

**Sharing Options**

| Option | Who Can See the Preset |
| --- | --- |
| **Only I can see this preset** | Private. No one else can see or use this preset. |
| **All Project Resources can see this preset** | Everyone assigned as a project resource. New resources added to a project automatically receive access. |
| **Only Internal Project Resources can see this preset** | Only internal team members (not external or community users). |
| **Only External Project Resources can see this preset** | Only external collaborators and community users. |
| **Share preset with list of Project Resources** | Specific individuals you select by searching for their name. |

​

Shared presets appear with a user icon and "Shared by [Name]" in the recipient's Presets dropdown, after their own presets. Share is disabled for the Default Preset and for presets shared with you.

​

> **Administrator Note:** Preset sharing requires the Organization-Wide Default (OWD) for the Klient Preset (`Krow__Klient_Presets__c`) object to be set to **Private**. If the OWD is set to Public Read/Write (the Salesforce default), sharing operations fail with a "field integrity exception" error. To configure this, navigate to **Setup** > **Sharing Settings**, find Klient Preset in the Organization-Wide Sharing Defaults table, and change the default access to **Private**. This is a one-time configuration step and does not affect personal preset creation or editing.

​

## Default Preset

Every interface starts with a **Preset (Default)** that contains the standard view settings for that interface. This preset is system-generated and cannot be renamed, deleted, or shared.

The Default Preset serves as the baseline configuration. To return to default settings at any time, select **Preset (Default)** from the Presets dropdown. Only **Save As** is available for the Default Preset, allowing you to use it as a starting point for a new custom preset.

​

---

# Supported Interfaces

Presets are available in the following Klient PSA interfaces:

| Interface | Preset Type Value | Description |
| --- | --- | --- |
| [Project Workspace](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=New-Project-Workspace-Overview) | Single Project Gantt | Save your Gantt chart configuration including timeline scale, visible columns, column order, and applied filters for a single project. |
| [Global Workspace](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Global-Workspace-Overview) | All Project Gantt | Save your cross-project Workspace view for portfolio-level management. |
| [Global Kanban](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Global-Kanban-Overview) | Board | Save Group By, Sort By, compact view, hide empty columns, and filter settings across all projects. |
| [Project Kanban](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Project-Kanban-Overview) | Project Board | Same options as Global Kanban, scoped to a single project. |
| [Resource Planner](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Resource-Planner-Overview) | Resource Planner | Save resource allocation views, date scale, summary ranges, and display preferences. |
| Request Planner | Request Planner | Save request planning views and filter criteria. |
| My Deadlines | My Deadline | Save your personal deadline view including filter criteria, section toggles, and calendar view settings. My Deadlines presets are personal only and do not support sharing. |

​

---

# What Gets Saved in a Preset

Presets capture the following view configuration settings. The exact options vary by interface:

| Setting | Description | Available In |
| --- | --- | --- |
| **Filter Criteria** | Both standard and custom filters currently applied to the view. | All interfaces |
| **Sort Order** | The field and direction (ascending/descending) used to sort records. | All interfaces |
| **Group By** | The field used to group records (e.g., Group By Status on Kanban). | Kanban, Resource Planner |
| **Grid Columns** | Which columns are visible and their arrangement in grid or table views. | Workspace, Resource Planner |
| **Display Density** | Row spacing and size (compact, comfortable, or standard). | Workspace, Kanban |
| **Compact View** | Enables or disables the compact card layout. | Kanban |
| **Hide Empty Columns** | Enables or disables hiding columns with no records. | Kanban |

​

The following view settings are **not** saved in presets:

- **Workspace:** Row expand/collapse status, Baseline toggle, Slack Time toggle, Full Screen mode.
- **Resource Planner:** Row expand/collapse status, Load More view state, date range.

​

---

# Preset Behavior

​

## Sticky Presets

When you select a custom preset and navigate away from an interface, Klient PSA remembers your selection. The next time you return, your last custom preset is automatically re-applied so you start exactly where you left off.

This applies only to custom presets (ones you create). If you select an out-of-the-box preset, it will not be remembered on your next visit.

​

## Out-of-the-Box Presets

Klient PSA provides pre-configured presets as useful starting points. Out-of-the-box (OOTB) presets are available to all users without needing to create them.

- OOTB presets are **not** sticky — selecting one does not make it your default on the next visit.
- OOTB presets cannot be modified, renamed, or deleted.
- Use **Save As** on an OOTB preset to create a custom copy you can modify.

​

## First-Visit Defaults

When you open an interface for the first time with no custom presets, the system automatically creates a **Preset (Default)** with standard settings for that interface. Each interface has its own defaults:

- **Kanban Board:** Group By Status, Sort by Created Date descending, all tasks visible, compact view off, hide empty columns off.
- **My Deadlines:** "My Work" standard filter active.
- **Other interfaces:** Interface-specific default column and filter configurations.

​

---

# Related Articles

[Presets - Feature Reference](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Presets&tab=reference)

[Presets - Quick Start Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Presets&tab=quickstart)

[Presets - Admin Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Presets&tab=admin)

[Filters and Presets](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Filters-and-Presets)

[Project Workspace](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=New-Project-Workspace-Overview)

[Global Workspace](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Global-Workspace-Overview)

[Global Kanban](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Global-Kanban-Overview)

[Project Kanban](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Project-Kanban-Overview)

[Resource Planner](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Resource-Planner-Overview)

​
