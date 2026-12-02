---
title: "Why does the % I enter for a resource on a task change, sometimes to more than 100%?"
type: "FAQ"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czP30AI"
keywords: "percentage changes after save task assignment, allocation over 100 percent, 40 percent shows 107 percent, % of work schedule wrong, task assignment percent recalculated, holiday changes allocation percent, over allocated resource task, percent vs estimated hours"
---

# Why does the % I enter for a resource on a task change, sometimes to more than 100%?

> On a task in Normal or Fixed Duration scheduling mode, % of Work Schedule is the assignment’s hours as a share of the resource’s working hours between its Start Date and End Date, so it goes above 100% when the hours don

*FAQ · [Task Side Panel](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000czP30AI)*

---

## Question

Why does the % I enter for a resource on a task change, sometimes to more than 100%?

## Answer

On a task in Normal or Fixed Duration scheduling mode, % of Work Schedule is the assignment’s hours as a share of the resource’s working hours between its Start Date and End Date, so it goes above 100% when the hours don’t fit those dates.

**% of Work Schedule** (Krow__Percentage_of_Work_Schedule__c) is not a share of the task’s Estimated Hours, except on tasks with **Split Across Team** (Krow__Split_Across_Team__c) or **Schedule All Resource** (Krow__Schedule_All_Resource__c) checked.

- Enter a %: the hours become that % of the resource’s Work Schedule hours for those dates.
- Enter hours: the % becomes those hours ÷ the Work Schedule hours for those dates.

After the save, Klient PSA builds the daily schedule and recalculates the %, this time subtracting holidays and approved time off. So the % can come back higher than you entered when a holiday or time off falls in the dates, and above 100% when the hours are more than the resource has available. In Normal mode the hours are still scheduled, with the extra on the last working day. If no hours are available at all in those dates, the hours and % are set to 0; see [Why can't I schedule a resource from the Workspace Assignment view?](https://krowsoftware.my.site.com/customer/s/article/Why-can-t-I-schedule-a-resource-from-the-Workspace-Assignment-view)

For example, Mia works 7 hours a day. Assigned at 100% from Monday to Wednesday, she gets 21 hours. Monday is a 7-hour holiday, so only 14 hours are available and the % is shown as 21 ÷ 14 = 150%. In the same way, 15 hours over two 7-hour days shows as 107.14%.

To bring it to 100% or less, widen the assignment dates or reduce the hours.

Question: Why does the % I enter for a resource on a task change, sometimes to more than 100%? Answer:

On a task in Normal or Fixed Duration scheduling mode, % of Work Schedule is the assignment’s hours as a share of the resource’s working hours between its Start Date and End Date, so it goes above 100% when the hours don’t fit those dates.

**% of Work Schedule** (Krow__Percentage_of_Work_Schedule__c) is not a share of the task’s Estimated Hours, except on tasks with **Split Across Team** (Krow__Split_Across_Team__c) or **Schedule All Resource** (Krow__Schedule_All_Resource__c) checked.

- Enter a %: the hours become that % of the resource’s Work Schedule hours for those dates.
- Enter hours: the % becomes those hours ÷ the Work Schedule hours for those dates.

After the save, Klient PSA builds the daily schedule and recalculates the %, this time subtracting holidays and approved time off. So the % can come back higher than you entered when a holiday or time off falls in the dates, and above 100% when the hours are more than the resource has available. In Normal mode the hours are still scheduled, with the extra on the last working day. If no hours are available at all in those dates, the hours and % are set to 0; see [Why can't I schedule a resource from the Workspace Assignment view?](https://krowsoftware.my.site.com/customer/s/article/Why-can-t-I-schedule-a-resource-from-the-Workspace-Assignment-view)

For example, Mia works 7 hours a day. Assigned at 100% from Monday to Wednesday, she gets 21 hours. Monday is a 7-hour holiday, so only 14 hours are available and the % is shown as 21 ÷ 14 = 150%. In the same way, 15 hours over two 7-hour days shows as 107.14%.

To bring it to 100% or less, widen the assignment dates or reduce the hours.
