---
title: "How do I add custom fields to the My Timesheets grid?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-02-26"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000936jKAA"
keywords: "my timesheets custom fields, field set, timesheet detail fieldset, add fields"
---

# How do I add custom fields to the My Timesheets grid?

> Custom fields are added via the Krow__Timesheet_Detail_Fieldset field set on the Timesheet Detail object. Navigate to Setup, find the Krow__Timesheet_Detail__c object, edit the field set, and add your

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000936jKAA)*

---

## Question

How do I add custom fields to the My Timesheets grid?

## Answer

Custom fields are added via the Krow__Timesheet_Detail_Fieldset field set on the Timesheet Detail object. Navigate to Setup, find the Krow__Timesheet_Detail__c object, edit the field set, and add your desired fields. Note that this field set only controls the My Timesheets desktop grid, not Quick Time or the Task Side Panel.

Custom fields are added via the `Krow__Timesheet_Detail_Fieldset` field set on the Timesheet Detail object.

1. Navigate to **Setup → Object Manager → Krow__Timesheet_Detail__c**
2. Click **Field Sets**
3. Open **Krow__Timesheet_Detail_Fieldset**
4. Drag your desired custom fields into the field set
5. Click **SaveImportant:** This field set only controls the My Timesheets desktop grid. Fields added here do NOT appear on Quick Time or the Task Side Panel, which use separate field sets.
