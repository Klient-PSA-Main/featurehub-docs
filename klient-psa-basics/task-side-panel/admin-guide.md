---
title: "Task Side Panel - Admin Guide"
type: "Admin Guide"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-02-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wJlKAI"
keywords: "task side panel, admin guide, setup, configuration, tab visibility, field sets, permissions, project admin, troubleshooting, klient psa"
---

# Task Side Panel - Admin Guide

> Setup, configuration, and troubleshooting guide for Salesforce administrators managing the Task Side Panel in Klient PSA.

*Admin Guide · [Task Side Panel](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wJlKAI)*

---

Admin Guide

# Task Side Panel

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Permission Configuration](#permissions)
- [3. Troubleshooting](#troubleshooting)
- [4. Deployment Checklist](#checklist)

---

## 1. Setup Steps

Step 1: Configure Tab Visibility

**Why:** Controls which tabs each user sees in the Task Side Panel.

1. Navigate to **Setup → Custom Settings**.
2. Find **Klient User Configuration** (Krow__Krow_User_Configuration__c) and click **Manage**.
3. Configure at Organization, Profile, or User level.
4. Check boxes for tabs you want to **hide**: Disable Detail Display, Disable Schedule Display, Disable Spend Display, Disable Sub Task Display, Disable Predecessor Display, Disable Repeat Display, Disable Notes Display, Disable Files Display, Disable Chatter Display, Disable Checklist Display, Disable Time Display.
5. Click **Save**.

![Screenshot of the Klient User Configuration custom setting edit page in Salesforce Setup showing checkbox fields for disabling individual tabs](https://klient.com/wp-content/uploads/2026/07/task-side-panel-klient-user-configuration-tab-toggles-scaled.png)

**Note:** User-level overrides Profile-level, which overrides Organization-level. All checkboxes default to unchecked (all tabs visible).

Step 2: Set Default Tab

**Why:** Choose which tab opens first when a user opens the side panel.

1. Navigate to **Setup → Custom Settings → Klient User Configuration → Manage**.
2. Check **Default to Task Time Tab** or **Default to Task Schedule Tab**.
3. Click **Save**.

**Note:** If both checked, Time takes precedence. If neither, DETAILS opens by default.

Step 3: Customize Task Detail Field Set

**Why:** Controls which fields appear on the Details tab.

1. Navigate to **Setup → Object Manager → Klient Task (Krow__Task__c) → Field Sets → Task Detail**.
2. Drag fields to add, reorder, or remove.
3. Click **Save**.

![Screenshot of the Salesforce field set editor for Task Detail on the Klient Task object showing available and selected fields](https://klient.com/wp-content/uploads/2026/07/task-side-panel-task-detail-field-set-editor-scaled.png)

Steps 4-6: Customize Additional Field Sets

- **Task Financials** (Krow__Task_Financials) — Controls the Spend tab
- **Subtask Details** (Krow__Subtask_Details) — Controls the Subtasks tab
- **Timesheet Detail** — Controls the Time tab columns

Step 7: Configure Scheduling Mode

Available modes: Normal, Fixed Effort, Fixed Duration, % Actual Workday, Manual. Manual mode requires project-level Manual scheduling.

Step 8: Configure Over-Scheduling Warnings

Enable the **Warn on Over-Scheduling** custom setting to alert users when scheduled hours exceed available capacity.

## 2. Permission Configuration

### Project Admin Setting

The Project Admin (Krow__Project_Admin__c) checkbox grants elevated permissions across ALL projects:

- Delete button always visible in Task Side Panel
- Delete any project or task (bypass ownership)
- Edit any task on Kanban Board
- Full Resource Planner access
- Edit other users' timesheet entries (except Approved/Submitted)

![Screenshot of the Klient User Configuration custom setting showing the Project Admin checkbox](https://klient.com/wp-content/uploads/2026/07/task-side-panel-project-admin-checkbox-scaled.png)

### Delete Button Visibility

- **Project Admin** = true → Always visible
- **Task Owner** → Visible (unless "Enable Task Status Updates Only" enabled)
- **Project Owner** → Visible (unless "Enable Task Status Updates Only" enabled)
- **All others** → Hidden

### Timesheet Protection

Submitted, Approved, and Invoiced timesheet entries are protected from editing and deletion. Enabled by default — no configuration required.

## 3. Troubleshooting

#### Tab not appearing despite correct configuration

Check User-level settings (override Profile/Org). Verify context-specific tabs (PREDECESSOR = Workspace only, FILES/SUBTASKS = Kanban only).

#### Field set changes not taking effect

Clear browser cache, hard-refresh (Ctrl+Shift+R), log out and back in. Verify field-level security.

#### Validation rule blocks save

Add the required field to the Task Detail field set, or modify the validation rule.

#### Ctrl+Delete triggers task deletion while editing text

Known behavior. Advise users to use Backspace instead. Delete confirmation dialog prevents accidental deletion.

## 4. Deployment Checklist

### Pre-Deployment

- Tab visibility configured at Organization, Profile, or User level
- Default tab selected (Time or Schedule if needed)
- Field sets customized (Task Detail, Task Financials, Subtask Details, Timesheet Detail)
- Project Admin assigned for elevated permissions
- Scheduling mode verified at project level

### Testing

- Test in sandbox for each user profile
- Verify field sets display correctly
- Test delete permissions with different user roles
- Test across Workspace, Kanban, and Resource Planner views

### Go-Live

- User training completed (share Quick Start Guide)
- Admin documentation available (this guide)
- Field set changes deployed via change sets or metadata API
