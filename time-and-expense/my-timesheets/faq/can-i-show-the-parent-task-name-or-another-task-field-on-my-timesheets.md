---
title: "Can I show the parent task name (or another task field) on My Timesheets?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-10-21"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dHNa0AM"
keywords: "parent task name on timesheet, show parent task, add column to my timesheets, extra timesheet column, task field on timesheet, Timesheet Detail Fieldset, formula field timesheet, customize timesheet columns"
---

# Can I show the parent task name (or another task field) on My Timesheets?

> Yes: create a Text formula field on Timesheet Detail (Krow__Timesheet_Detail__c) that pulls the value from the task, then add that formula field to the Timesheet Detail Fieldset (Krow__Timesheet_Detail_Fieldset).

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dHNa0AM)*

---

## Question

Can I show the parent task name (or another field from the task) on My Timesheets?

## Answer

Yes: create a Text formula field on Timesheet Detail (Krow__Timesheet_Detail__c) that pulls the value from the task, then add that formula field to the Timesheet Detail Fieldset (Krow__Timesheet_Detail_Fieldset).

My Timesheets shows extra columns only for fields that belong to the Timesheet Detail itself. If you pick a task field through the lookup in the field set editor, for example **Klient Task > Parent Task**, the column is not displayed.

### Steps

1. In Setup, open **Object Manager** and select **Timesheet Detail**.
2. Open **Fields & Relationships** and click **New**.
3. Select **Formula** as the data type and click **Next**.
4. Enter a label, for example Parent Task Name, select **Text** as the return type and click **Next**.
5. Enter the formula `Krow__Task__r.Krow__Parent_Task__r.Name` and click **Next**.
6. Make the field visible to the profiles of the people who use My Timesheets and click **Next**, then **Save**.
7. In **Object Manager** > **Timesheet Detail**, open **Field Sets** and click **Timesheet Detail Fieldset**.
8. Drag your new formula field into the field set and click **Save**.

- The new column is read-only, because it is a formula field.
- It is blank on lines whose task has no parent task.
- The same column also shows on the **Time** tab of the task side panel.
- To show another task field, use the same approach with a different formula, for example `Krow__Task__r.Name` for the task's own name.

For every field and field set on the object, see [Timesheet Detail](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-detail-object-reference).

**Question:** Can I show the parent task name (or another field from the task) on My Timesheets?

Yes: create a Text formula field on Timesheet Detail (Krow__Timesheet_Detail__c) that pulls the value from the task, then add that formula field to the Timesheet Detail Fieldset (Krow__Timesheet_Detail_Fieldset).

My Timesheets shows extra columns only for fields that belong to the Timesheet Detail itself. If you pick a task field through the lookup in the field set editor, for example **Klient Task > Parent Task**, the column is not displayed.

### Steps

1. In Setup, open **Object Manager** and select **Timesheet Detail**.
2. Open **Fields & Relationships** and click **New**.
3. Select **Formula** as the data type and click **Next**.
4. Enter a label, for example Parent Task Name, select **Text** as the return type and click **Next**.
5. Enter the formula `Krow__Task__r.Krow__Parent_Task__r.Name` and click **Next**.
6. Make the field visible to the profiles of the people who use My Timesheets and click **Next**, then **Save**.
7. In **Object Manager** > **Timesheet Detail**, open **Field Sets** and click **Timesheet Detail Fieldset**.
8. Drag your new formula field into the field set and click **Save**.

- The new column is read-only, because it is a formula field.
- It is blank on lines whose task has no parent task.
- The same column also shows on the **Time** tab of the task side panel.
- To show another task field, use the same approach with a different formula, for example `Krow__Task__r.Name` for the task's own name.

For every field and field set on the object, see [Timesheet Detail](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-detail-object-reference).
