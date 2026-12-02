---
title: "Why do the hours I enter for a resource revert to zero?"
type: "FAQ"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d04z0AA"
keywords: "hours revert to zero, hours revert to 0, typed hours revert to 00, cannot add working hours, hours reset to 0, entered hours disappear when saving, scheduled hours go back to zero, resource has no work schedule, work schedule zero hours, holidays and time off use up hours, task assignment schedule cannot be created, project resource not having a work schedule"
---

# Why do the hours I enter for a resource revert to zero?

> Hours you enter for a resource on a task revert to 0 when the resource has no working hours available between the assignment’s dates.

*FAQ · [Task Side Panel](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d04z0AA)*

---

## Question

Why do the hours I enter for a resource revert to zero?

## Answer

Hours you enter for a resource on a task revert to 0 when the resource has no working hours available between the assignment’s dates. On tasks in Normal or Fixed Duration scheduling mode, or with **Split Across Team** (Krow__Split_Across_Team__c) or **Schedule All Resource** (Krow__Schedule_All_Resource__c) checked, Klient PSA schedules the hours against the resource’s availability: the day hours (Mon to Sun) on the resource’s **Work Schedule**, or a Resource Schedule’s hours on dates it covers, minus holiday hours and approved time off. If that comes to 0 or less, the Task Assignment’s **Hour** (Krow__Hour__c) and **% of Work Schedule** (Krow__Percentage_of_Work_Schedule__c) are set to 0 and no message is shown. This happens when every day on the Work Schedule is blank or 0, or when holidays and time off use up the hours.

If the resource has no Work Schedule at all, the **SCHEDULE** tab of the task side panel shows “Task assignment schedule cannot be created due to the project resource not having a work schedule set up.” and doesn’t save the hours you type; an assignment saved another way gets 0 hours.

To fix it, open the resource’s **Project Resource** record and check the **Work Schedule** related list: create a Work Schedule if there is none, or enter realistic hours in its day fields (**Total Hours** (Krow__Total_Hours__c) is calculated from them and can’t be edited). Check the holidays and time off in the dates, then enter the hours again. If the resource has several Work Schedules, the most recently created one is used.

This is about hours scheduled for a resource, not time logged on timesheets. For the full explanation and an example, see [Why can’t I schedule a resource from the Workspace Assignment view?](https://krowsoftware.my.site.com/customer/s/article/Why-can-t-I-schedule-a-resource-from-the-Workspace-Assignment-view)

Question: Why do the hours I enter for a resource revert to zero? Answer:

Hours you enter for a resource on a task revert to 0 when the resource has no working hours available between the assignment’s dates. On tasks in Normal or Fixed Duration scheduling mode, or with **Split Across Team** (Krow__Split_Across_Team__c) or **Schedule All Resource** (Krow__Schedule_All_Resource__c) checked, Klient PSA schedules the hours against the resource’s availability: the day hours (Mon to Sun) on the resource’s **Work Schedule**, or a Resource Schedule’s hours on dates it covers, minus holiday hours and approved time off. If that comes to 0 or less, the Task Assignment’s **Hour** (Krow__Hour__c) and **% of Work Schedule** (Krow__Percentage_of_Work_Schedule__c) are set to 0 and no message is shown. This happens when every day on the Work Schedule is blank or 0, or when holidays and time off use up the hours.

If the resource has no Work Schedule at all, the **SCHEDULE** tab of the task side panel shows “Task assignment schedule cannot be created due to the project resource not having a work schedule set up.” and doesn’t save the hours you type; an assignment saved another way gets 0 hours.

To fix it, open the resource’s **Project Resource** record and check the **Work Schedule** related list: create a Work Schedule if there is none, or enter realistic hours in its day fields (**Total Hours** (Krow__Total_Hours__c) is calculated from them and can’t be edited). Check the holidays and time off in the dates, then enter the hours again. If the resource has several Work Schedules, the most recently created one is used.

This is about hours scheduled for a resource, not time logged on timesheets. For the full explanation and an example, see [Why can’t I schedule a resource from the Workspace Assignment view?](https://krowsoftware.my.site.com/customer/s/article/Why-can-t-I-schedule-a-resource-from-the-Workspace-Assignment-view)
