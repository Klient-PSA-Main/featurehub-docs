---
title: "Can I stop users from adding time to a week after they submit it?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cyXp0AI"
keywords: "block new rows after submit, prevent adding time after submission, lock week after submit, allow new time entry after submit, hide add row after submit, stop users adding time to submitted week, timesheet locked after submit, add row missing after submit, quick time entry after submit, recall submitted timesheet, edit approved time"
---

# Can I stop users from adding time to a week after they submit it?

> Yes, on My Timesheets: uncheck Allow New Time Entry After Submit (Krow__Allow_New_Time_Entry_After_Submit__c) in Setup > Custom Settings > Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c) > Manage.

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cyXp0AI)*

---

## Question

Can I stop users from adding time to a week after they submit it?

## Answer

Yes, on My Timesheets: uncheck **Allow New Time Entry After Submit** (Krow__Allow_New_Time_Entry_After_Submit__c) in **Setup > Custom Settings > Klient Timesheet Configuration** (Krow__Krow_Timesheet_Configuration__c) > **Manage**. It is checked by default and can be set for the whole org, a profile or a user.

With it unchecked, once every row in a week is Submitted or Approved, My Timesheets hides **Add Row**, **Copy From Previous Week**, **Copy From Schedule**, **Save** and **Submit** for that week. Weeks with no time, or with a row that is not Submitted or Approved (for example Rejected or recalled), can still be edited.

The setting controls My Timesheets only. Quick Time Entry does not check it, so time can still be logged for a submitted week from Quick Time Entry.

On My Timesheets, submitted and approved rows are read-only. To change a submitted row before it is approved, recall it (needs **Enable Timesheet Recall** (Krow__Enable_Timesheet_Recall__c)) or ask the approver to reject it. Approved entries that are not invoiced can be edited on the **Mass Timesheet Operations** tab.

For example, Ana submits 40 hours for the week of October 5. With the setting unchecked, she cannot add a row for that week afterwards. If **Enable Timesheet Split By Month** (Krow__Enable_Timesheet_Split_By_Month__c, in Klient Configuration) is on, this also removes Add Row for the new month’s days in a month-end week once the month-end rows are submitted or approved.

Question: Can I stop users from adding time to a week after they submit it? Answer:

Yes, on My Timesheets: uncheck **Allow New Time Entry After Submit** (Krow__Allow_New_Time_Entry_After_Submit__c) in **Setup > Custom Settings > Klient Timesheet Configuration** (Krow__Krow_Timesheet_Configuration__c) > **Manage**. It is checked by default and can be set for the whole org, a profile or a user.

With it unchecked, once every row in a week is Submitted or Approved, My Timesheets hides **Add Row**, **Copy From Previous Week**, **Copy From Schedule**, **Save** and **Submit** for that week. Weeks with no time, or with a row that is not Submitted or Approved (for example Rejected or recalled), can still be edited.

The setting controls My Timesheets only. Quick Time Entry does not check it, so time can still be logged for a submitted week from Quick Time Entry.

On My Timesheets, submitted and approved rows are read-only. To change a submitted row before it is approved, recall it (needs **Enable Timesheet Recall** (Krow__Enable_Timesheet_Recall__c)) or ask the approver to reject it. Approved entries that are not invoiced can be edited on the **Mass Timesheet Operations** tab.

For example, Ana submits 40 hours for the week of October 5. With the setting unchecked, she cannot add a row for that week afterwards. If **Enable Timesheet Split By Month** (Krow__Enable_Timesheet_Split_By_Month__c, in Klient Configuration) is on, this also removes Add Row for the new month’s days in a month-end week once the month-end rows are submitted or approved.
