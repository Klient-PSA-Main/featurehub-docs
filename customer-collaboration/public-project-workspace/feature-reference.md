---
title: "Public Project Workspace - Feature Reference"
type: "Feature Reference"
feature: "Public Project Workspace"
category: "Customer Collaboration"
published: "2026-05-05"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008v2jKAA"
keywords: "public project workspace, feature reference, site configuration, guest user, Klient Presets, permission set, field sets, Gantt chart, read-only workspace"
---

# Public Project Workspace - Feature Reference

> Comprehensive documentation for all Public Project Workspace capabilities: site configuration, guest user permissions, Klient Presets, URL generation, and guest workspace experience.

*Feature Reference · [Public Project Workspace](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008v2jKAA)*

---

Feature Reference

# Public Project Workspace

Comprehensive documentation for all Public Project Workspace capabilities organized by category.

Administration and Setup

[1.1 Site Configuration](#feature-1-1) [1.2 License Assignment](#feature-1-2) [1.3 Permission Configuration](#feature-1-3) [1.4 Guest User Field Sets](#feature-1-4) [1.5 Page Layout Fields](#feature-1-5)

Workspace Configuration

[2.1 Public Project Preset](#feature-2-1) [2.2 Klient Presets](#feature-2-2) [2.3 Formula Field](#feature-2-3)

Sharing and Access

[3.1 URL Generation](#feature-3-1) [3.2 PublicWorkspace Page](#feature-3-2)

Guest User Experience

[4.1 Workspace Interface](#feature-4-1) [4.2 View Modes](#feature-4-2) [4.3 Restricted Interface](#feature-4-3) [4.4 Data Visibility](#feature-4-4)

---

## 1. Administration and Setup

### 1.1 Klient PSA Site Configuration

A Salesforce Site that enables guest user access to public workspace pages.

#### What it does

Creates a Salesforce Site as the public entry point for external stakeholders. Hosts the PublicWorkspace Visualforce page.

#### Who it's for

Salesforce Administrators responsible for initial feature setup.

#### Why use it

Required foundation for all public workspace functionality.

#### How to Use It

1. Navigate to **Setup → Sites**
2. Check if a "Klient PSA" site already exists (if yes, reuse it)
3. Click **New** to create a new site
4. Set **Active Site Home Page** to **PublicWorkspace**
5. Check **Active** and click **Save**

### 1.2 Guest User License Assignment

Assigns a Klient PSA managed package license to the site guest user profile.

#### What it does

Grants guest user access to Klient PSA features. Without this license, "Authorization Required" errors occur.

#### Who it's for

Salesforce Administrators configuring guest user access.

#### Why use it

Prevents authorization errors for all external workspace visitors.

#### How to Use It

1. Navigate to **Setup → Sites** → click site name → **Public Access Settings**
2. Click **View Users** → click the guest user name
3. In **Managed Packages**, select **Klient PSA** → **Save**

### 1.3 Guest User Permission Configuration

Assigns the Klient Guest User (Krow_Guest_User) permission set and required object permissions.

#### What it does

Grants access to Apex classes, Visualforce pages, and object data. Rate Card and Account Read permissions prevent errors.

#### Who it's for

Salesforce Administrators.

#### Why use it

Without proper permissions, workspace fails to load project data.

#### How to Use It

1. Navigate to **Setup → Sites → click site name → Public Access Settings**
2. Add **Klient Guest User (Krow_Guest_User)** permission set
3. Enable **Read** for **Rate Card** and **Account** objects

### 1.4 Guest User Field Sets

Controls which data columns are visible to external users.

#### What it does

Gantt_Guest_User_Fields on Task controls task columns. GWorkspace_columns on Project controls project columns.

#### Who it's for

Salesforce Administrators controlling data visibility.

#### Why use it

Ensures external stakeholders see only relevant information.

#### How to Customize

1. **Setup → Object Manager → Task → Field Sets → Gantt_Guest_User_Fields**
2. **Setup → Object Manager → Project → Field Sets → GWorkspace_columns**

### 1.5 Page Layout Field Placement

Adds Public Project Preset and Public Project Workspace fields to Project page. Only needed when upgrading.

#### What it does

Places fields on the Project page layout for preset selection and URL display.

#### Who it's for

Salesforce Administrators upgrading. New installs include fields automatically.

#### Why use it

Users cannot access workspace URLs if fields are not visible.

## 2. Workspace Configuration

![Screenshot of Project record detail page with Public Project Preset lookup field showing selected preset and Public Project Workspace hyperlink field displaying generated URL](https://klient.com/wp-content/uploads/2026/07/public-project-workspace-s1-project-record-preset-workspace-url-scaled.png)

### 2.1 Public Project Preset Field

Lookup field linking Project to a Klient Preset for the public workspace.

#### What it does

Krow__Public_Project_Preset__c lookup to Klient Presets defines Gantt configuration for external viewers.

#### Who it's for

Project Managers and stakeholder communication owners.

#### Why use it

Controls guest display per project. Different projects can use different presets.

### 2.2 Klient Presets

Named view configurations defining columns, filters, and view types.

#### What it does

Stores workspace display configurations as JSON. Supports "Single Project Gantt" and "All Project Gantt" types.

#### Who it's for

Salesforce Administrators and power users.

#### Why use it

Create tailored views for different audiences.

#### Key Fields

- **Name**, **Type (Krow__Type__c)**, **Config (Krow__Config__c)**, **Default (Krow__Default__c)**, **Sharing Setting (Krow__Sharing_Setting__c)**

### 2.3 Public Project Workspace Formula Field

Formula field generating shareable URLs automatically.

#### What it does

Combines Site URL, project ID, and preset ID into a clickable "View Public Project Workspace" hyperlink.

#### Who it's for

All Klient PSA users sharing project visibility.

#### Why use it

Eliminates manual URL construction.

#### Prerequisites

- Site URL configured in Custom Settings (Krow__Project_Settings__c → Krow__Site_Url__c(Enter the Site URL))
- Public Project Preset selected on Project record
- URL must start with https://

## 3. Sharing and Access

### 3.1 URL Generation and Sharing

How workspace URLs are generated and shared.

#### What it does

Formula field generates unique URL. Shareable via email, chat, or any channel.

#### Who it's for

Project Managers and Account Managers.

#### Why use it

Persistent link to live project data.

### 3.2 PublicWorkspace Page Entry Point

Visualforce page serving as the public entry point.

#### What it does

Wraps Workspace page for public access. Detects guest users and enforces read-only mode.

#### Who it's for

Salesforce Administrators and all users.

#### Why use it

Handles guest user detection, read-only enforcement, and data filtering automatically.

## 4. Guest User Experience

### 4.1 Global Workspace Interface

Read-only workspace view for external stakeholders.

#### What it does

Displays Klient Global Workspace in restricted mode with task timelines and progress.

#### Who it's for

External stakeholders (clients, partners, vendors).

#### Why use it

Real-time project visibility without Salesforce access.

### 4.2 View Modes and Navigation

Gantt chart view with timeline navigation.

#### What it does

Supports Gantt view by default. Scroll timeline, browse tasks, zoom time scales.

#### Who it's for

External stakeholders navigating the workspace.

#### Why use it

Visual project tracking with timeline context.

### 4.3 Restricted Interface

Security restrictions enforced for guest users.

#### What it does

No task creation, editing, or deletion. Admin controls and filters hidden.

#### Who it's for

Salesforce Administrators and external stakeholders.

#### Why use it

Ensures data integrity and security.

### 4.4 Guest-Visible Data

Three-layer data visibility control for external stakeholders.

#### What it does

Klient Preset, Gantt_Guest_User_Fields field set, and field-level security control visibility.

#### Who it's for

Salesforce Administrators managing data governance.

#### Why use it

Granular control ensuring sensitive data is never exposed.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Site Configuration | Administration | Create Salesforce Site |
| 1.2 | License Assignment | Administration | Assign Klient PSA license |
| 1.3 | Permission Configuration | Administration | Set permissions and object access |
| 1.4 | Guest User Field Sets | Administration | Control visible columns |
| 1.5 | Page Layout Fields | Administration | Add fields to Project page |
| 2.1 | Public Project Preset | Configuration | Link project to preset |
| 2.2 | Klient Presets | Configuration | Define view configurations |
| 2.3 | Formula Field | Configuration | Generate shareable URLs |
| 3.1 | URL Generation | Sharing | Share workspace links |
| 3.2 | PublicWorkspace Page | Sharing | Guest access entry point |
| 4.1 | Workspace Interface | Guest Experience | Read-only workspace |
| 4.2 | View Modes | Guest Experience | Navigate timeline |
| 4.3 | Restricted Interface | Guest Experience | Security restrictions |
| 4.4 | Data Visibility | Guest Experience | Visibility controls |

**Total Features: 14**
