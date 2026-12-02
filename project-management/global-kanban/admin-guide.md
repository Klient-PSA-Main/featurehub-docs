---
title: "Global Kanban - Admin Guide"
type: "Admin Guide"
feature: "Global Kanban"
category: "Project Management"
published: "2026-06-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092c5KAA"
keywords: "Global Kanban admin, field sets, Kanban configuration, Kanban Grouping Options, card fields, Salesforce Setup, Klient PSA admin"
---

# Global Kanban - Admin Guide

> Setup, configuration, and troubleshooting guide for Salesforce administrators managing the Global Kanban in Klient PSA.

*Admin Guide · [Global Kanban](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092c5KAA)*

---

Admin Guide

# Global Kanban

Setup, configuration, and troubleshooting guide for Salesforce administrators managing the Global Kanban in Klient PSA.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Permission Configuration](#permissions)
- [3. Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

### Step 1: Configure Global Kanban Card Fields Field Set

▼

**Why:** Controls which fields display on each task card in the Global Kanban board. Changes affect all users immediately.

1. Navigate to **Setup → Object Manager → `Krow__Task__c` → Field Sets → Global Kanban Card Fields**
2. Review the default displayed fields:

  - `Krow__Project__c`
  - `Krow__Priority__c`
  - `Krow__Due_Date__c`

3. Drag fields from the **Available** column to the **Displayed** column to add them to Kanban cards
4. Drag fields out of **Displayed** to remove them
5. Click **Save**

![Screenshot of the Salesforce Setup field set editor showing Global Kanban Card Fields on Klient Task with available and selected fields](https://klient.com/wp-content/uploads/2026/06/global-kanban-a1-card-fields-field-set-editor.png)

### Step 2: Configure Project Kanban Card Fields Field Set

▼

**Why:** Controls which fields display on task cards in the Project-level Kanban board. This is a separate field set from Global Kanban Card Fields.

1. Navigate to **Setup → Object Manager → `Krow__Task__c` → Field Sets → Project Kanban Card Fields**
2. Drag fields from the **Available** column to the **Displayed** column to customize Project Kanban cards
3. Click **Save**

### Step 3: Configure Kanban Grouping Options Field Set

▼

**Why:** Determines which fields appear in the **Group By** menu. The selected grouping field defines the Kanban columns.

**Important:** Only **picklist** and **lookup** field types are supported.

1. Navigate to **Setup → Object Manager → `Krow__Task__c` → Field Sets → Kanban Grouping Options**
2. Add custom picklist or lookup fields from **Available** to **Displayed** as needed
3. Click **Save**

![Screenshot of the Kanban Grouping Options field set editor showing picklist and lookup fields for Group By](https://klient.com/wp-content/uploads/2026/06/global-kanban-a2-grouping-options-field-set.png)

### Step 4: Configure Kanban Sorting Fields Field Set

▼

**Why:** Determines which fields appear in the **Sort By** menu, allowing users to control the order of cards within each column.

1. Navigate to **Setup → Object Manager → `Krow__Task__c` → Field Sets → Kanban Sorting Fields**
2. Add or remove fields as needed
3. Click **Save**

### Step 5: Configure Kanban New Task Form Fields Field Set

▼

**Why:** Controls which fields appear on the Create New Task form when users create a task directly from the Kanban board via the **+** icon in column headers.

1. Navigate to **Setup → Object Manager → `Krow__Task__c` → Field Sets → Kanban New Task Form Fields**
2. Add or remove fields to match your organization's task creation workflow
3. Click **Save**

![Screenshot of the Kanban New Task Form Fields field set editor showing fields in the Kanban task creation form](https://klient.com/wp-content/uploads/2026/06/global-kanban-a3-new-task-form-fields-field-set.png)

## 2. Permission Configuration

### Kanban Board Tab Visibility

All seven Klient Permission Set Groups grant **Kanban Board** tab visibility by default. No additional permission configuration is required for standard access.

| Permission Set Group | Kanban Access |
| --- | --- |
| Klient Admin | Included |
| Klient Finance Manager | Included |
| Klient Project Manager | Included |
| Klient Resource Manager | Included |
| Klient Resource | Included |
| Klient Executive | Included |
| Klient External Resource | Included |

## 3. Troubleshooting

### Common Issues

#### Issue: "There are no grouping options configured" error

**Cause:** The Kanban Grouping Options field set on `Krow__Task__c` is empty or contains no valid fields.

**Solution:** Add one or more **picklist** or **lookup** fields to the **Displayed** column in the Kanban Grouping Options field set.

#### Issue: Custom field not appearing in Group By menu

**Cause:** Only picklist and lookup field types are supported for grouping.

**Solution:** Verify the field type is **Picklist** or **Lookup Relationship** in Setup → Object Manager → Krow__Task__c → Fields and Relationships.

#### Issue: Tasks appearing in "NONE" column

**Cause:** Tasks that have no value for the active grouping field are placed in a column labeled **NONE**.

**Solution:** Populate the grouping field on those tasks, or use task filters to exclude tasks with blank values for the grouping field.
