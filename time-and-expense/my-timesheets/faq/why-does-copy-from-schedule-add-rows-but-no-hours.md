---
title: "Why does Copy From Schedule add rows but no hours?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-10-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cXnl0AE"
keywords: "copy from schedule, copy from schedule no hours, copy from schedule zero hours, copy time entries, schedule hours not copied to timesheet, task assignment schedule hours timesheet, copy from previous week hours, timesheet rows with 0 hours, klient timesheet configuration copy time entries"
---

# Why does Copy From Schedule add rows but no hours?

> Copy From Schedule copies your scheduled hours only when Copy Time Entries (Krow__Copy_Time_Entries__c) is checked in the Klient Timesheet Configuration custom setting; when it is unchecked, the button adds the rows with

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cXnl0AE)*

---

## Question

Why does Copy From Schedule add rows but no hours?

## Answer

Copy From Schedule copies your scheduled hours only when **Copy Time Entries** (Krow__Copy_Time_Entries__c) is checked in the **Klient Timesheet Configuration** custom setting; when it is unchecked, the button adds the rows with 0 hours.

Copy From Schedule adds a row for each task you have a Task Assignment Schedule (Krow__Task_Assignment_Schedule__c) on in the week shown in **My Timesheets**. With **Copy Time Entries** checked, each row also gets the hours scheduled on each day of that week. For example, if you are scheduled 4 hours on Monday and 6 hours on Wednesday on the task Design, the Design row shows 4 on Monday and 6 on Wednesday. With the setting unchecked, the same row shows 0 on every day and you type the hours yourself.

The same setting controls **Copy From Previous Week**: checked, it copies last week’s hours as well as the rows; unchecked, it copies the rows only.

To turn it on, an administrator goes to Setup, opens **Custom Settings**, clicks **Manage** next to **Klient Timesheet Configuration** and checks **Copy Time Entries** for the whole organization, a profile or a user.

If the setting is already checked and a row still shows 0 on a day, check the hours on your Task Assignment Schedule for that week: the row takes the hours scheduled on each day. Copy From Schedule reads Task Assignment Schedules only, not Project Assignment Schedules. The copied rows are saved only when you click **Save**.

For more, see [Klient Timesheet Configuration Custom Setting](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-timesheet-configuration-custom-setting).

Question: Why does Copy From Schedule add rows but no hours? Answer:

Copy From Schedule copies your scheduled hours only when **Copy Time Entries** (Krow__Copy_Time_Entries__c) is checked in the **Klient Timesheet Configuration** custom setting; when it is unchecked, the button adds the rows with 0 hours.

Copy From Schedule adds a row for each task you have a Task Assignment Schedule (Krow__Task_Assignment_Schedule__c) on in the week shown in **My Timesheets**. With **Copy Time Entries** checked, each row also gets the hours scheduled on each day of that week. For example, if you are scheduled 4 hours on Monday and 6 hours on Wednesday on the task Design, the Design row shows 4 on Monday and 6 on Wednesday. With the setting unchecked, the same row shows 0 on every day and you type the hours yourself.

The same setting controls **Copy From Previous Week**: checked, it copies last week’s hours as well as the rows; unchecked, it copies the rows only.

To turn it on, an administrator goes to Setup, opens **Custom Settings**, clicks **Manage** next to **Klient Timesheet Configuration** and checks **Copy Time Entries** for the whole organization, a profile or a user.

If the setting is already checked and a row still shows 0 on a day, check the hours on your Task Assignment Schedule for that week: the row takes the hours scheduled on each day. Copy From Schedule reads Task Assignment Schedules only, not Project Assignment Schedules. The copied rows are saved only when you click **Save**.

For more, see [Klient Timesheet Configuration Custom Setting](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-timesheet-configuration-custom-setting).
