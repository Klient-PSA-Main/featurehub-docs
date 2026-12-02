---
title: "Can I add custom fields to the Quick Time Entry form?"
type: "FAQ"
feature: "Quick Time Entry Component"
category: "Time & Expense"
published: "2026-10-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Q4vKAE"
keywords: "custom fields, field set, timesheet detail, configuration, admin"
---

# Can I add custom fields to the Quick Time Entry form?

> Can I add custom fields to the Quick Time Entry form?

*FAQ · [Quick Time Entry Component](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009Q4vKAE)*

---

## Question

Can I add custom fields to the Quick Time Entry form?

## Answer

Yes, by adding fields to the Krow__Timesheet_Detail_Fieldset field set on the Krow__Timesheet_Detail__c object in Salesforce Setup. This field set supports all field types including lookups, picklists, and text fields. Note that this is the same field set used by My Timesheets, so any changes will apply to both interfaces. The Task Side Panel Time tab does not currently use this field set, so custom fields will not appear there.

Yes, by adding fields to the **Krow__Timesheet_Detail_Fieldset** field set on the Krow__Timesheet_Detail__c object in Salesforce Setup.

This field set supports all field types including lookups, picklists, and text fields.

**Important notes:**

- This is the **same field set** used by My Timesheets and the Task Side Panel Time tab, so any changes apply to all three interfaces.

**How to add fields:** Navigate to Setup → Object Manager → Krow__Timesheet_Detail__c → Field Sets → Krow__Timesheet_Detail_Fieldset, then drag the desired fields into the field set and save.
