---
title: "Project Transpose - Admin Guide"
type: "Admin Guide"
feature: "Project Transpose"
category: "Project Management"
published: "2026-03-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009IddKAE"
keywords: "project transpose, admin guide, setup, permissions, scheduling mode, flow action, configuration, Klient PSA"
---

# Project Transpose - Admin Guide

*Admin Guide · [Project Transpose](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009IddKAE)*

---

Admin Guide

# Project Transpose

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Permission Configuration](#permissions)
- [3. Scheduling Mode Considerations](#scheduling-mode)
- [4. Flow Integration (Optional)](#automation)
- [5. Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

### Step 1: Add Transpose Project Quick Action to Project Page Layout

▼

**Why:** Only needed if upgrading from a prior version. New installs already include the Transpose Project action on the Krow Project Layout by default.

1. Navigate to **Setup → Object Manager → Project** (`Krow__Project__c`)
2. Click **Page Layouts** and open **Krow Project Layout**
3. In the layout editor, scroll to the **Salesforce Mobile and Lightning Experience Actions** section
4. If the section shows the default actions, click **override the predefined actions** link to customize it
5. From the palette at the top, select **Mobile & Lightning Actions**
6. Drag the **Transpose Project** quick action into the **Salesforce Mobile and Lightning Experience Actions** section
7. Click **Save**

![Screenshot of the Krow Project Layout editor showing Transpose Project action in the toolbar section](https://klient.com/wp-content/uploads/2026/07/project-transpose-a1-page-layout-action-scaled.png)

## 2. Permission Configuration

### Step 2: Permission Set (Informational)

▼

**Why:** Users need Apex class access to run the Transpose Project action. All standard Klient Permission Set Groups already include this access, so no action is needed for most orgs.

The **Klient All Apex Classes and VF Pages** permission set, which is included in all standard Klient permission set groups, grants access to the following Apex classes:

- `TransposeProjectController`
- `TransposeProjectDatesAction`

If your org uses custom permission set groups instead of the standard Klient ones, verify that the permission set groups assigned to your users include the **Klient All Apex Classes and VF Pages** permission set.

## 3. Scheduling Mode Considerations

The behavior of Task Assignment Schedules (TAS) after a transpose depends on the task's Scheduling Mode. This is important for resource managers who hand-tune schedules.

### Scheduling Mode is NOT Manual

When tasks are transposed and their Scheduling Mode is set to any value other than Manual:

- Task Assignment dates automatically sync to the new task dates
- TAS records are automatically recreated and redistributed based on the updated dates

### Scheduling Mode = Manual

When tasks are transposed and their Scheduling Mode is set to **Manual**:

- TAS records remain exactly where they were -- no rescheduling and no redistribution
- This preserves hand-tuned schedules that resource managers have carefully adjusted

## 4. Flow Integration (Optional)

### Step 3: Use the Transpose Project Dates Invocable Action in Flow

▼

**Why:** Allows you to automate project date transposition using Flow Builder, enabling scheduled or event-driven transpositions without manual user intervention.

The **Transpose Project Dates** invocable action is available in Flow Builder. Use it in Screen Flows, Autolaunched Flows, or Record-Triggered Flows.

#### Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | Text | Yes | The Salesforce ID of the `Krow__Project__c` record |
| `transposeType` | Text | Yes | Scope of the transpose: `entire` (all tasks) or `specific` (single task) |
| `taskId` | Text | No | The Salesforce ID of a specific `Krow__Task__c` record. Required when transposeType is `specific` |
| `dateMethod` | Text | Yes | How to calculate the new date: `specificDate` or `numberOfDays` |
| `newStartDate` | Date | No | The target start date. Required when dateMethod is `specificDate` |
| `timeValue` | Number | No | Number of time units to shift. Required when dateMethod is `numberOfDays` |
| `timeUnit` | Text | No | Unit of time for the shift (e.g., days, weeks). Required when dateMethod is `numberOfDays` |
| `direction` | Text | No | Direction of the shift (e.g., forward, backward). Required when dateMethod is `numberOfDays` |

#### Output Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `success` | Boolean | Whether the transpose completed successfully |
| `message` | Text | Status message with details about the result |
| `tasksUpdated` | Number | The number of tasks that were updated |

## 5. Troubleshooting

### Common Issues

#### Issue: Transpose Project button not visible

**Cause:** This typically occurs in orgs upgrading from a prior version. The Transpose Project quick action may not be included in the page layout automatically during the upgrade.

**Solution:**

1. Navigate to **Setup → Object Manager → Project** (`Krow__Project__c`) **→ Page Layouts → Krow Project Layout**
2. Add the **Transpose Project** quick action to the **Salesforce Mobile and Lightning Experience Actions** section (see Step 1 above)

#### Issue: Task dates not changing after transpose

**Cause:** The user may not have the correct permission set group assigned, which prevents the Apex classes from executing.

**Solution:**

1. Navigate to **Setup → Users** and select the affected user
2. Under **Permission Set Group Assignments**, verify that the user has a standard Klient permission set group assigned (which includes **Klient All Apex Classes and VF Pages**)

#### Issue: Task Assignment Schedules (TAS) not updating after transpose

**Cause:** The task's Scheduling Mode is set to **Manual**. When Scheduling Mode is Manual, TAS records are intentionally preserved and not redistributed. This is by design to protect hand-tuned schedules.

**Solution:**

1. Open the affected `Krow__Task__c` record
2. Check the **Scheduling Mode** field value
3. If the Scheduling Mode is **Manual** and you want TAS to update, change it to another mode before running the transpose
