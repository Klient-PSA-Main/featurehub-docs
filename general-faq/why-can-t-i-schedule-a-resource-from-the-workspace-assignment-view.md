---
title: "Why can't I schedule a resource from the Workspace Assignment view?"
type: "FAQ"
feature: ""
category: ""
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxG3CAK"
keywords: "cant assign hours in workspace, hours disappear when saving assignment, task side panel not saving, resource missing work schedule, planned hours wont stick, create a work schedule for resource, scheduling number resets, project resource no schedule, cannot schedule resource, hours reset to 0, entered hours go back to zero, work schedule zero hours, holiday wipes out hours, placeholder 0.10 hours work schedule, no error hours disappear, available hours zero, hours revert to 0, hours revert to zero, typed hours revert to 00, cannot add working hours, working hours revert, scheduled hours revert to zero"
---

# Why can't I schedule a resource from the Workspace Assignment view?

> The Project Resource you are trying to schedule most likely has no Work Schedule, or their Work Schedule has no hours available between the assignment’s dates.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxG3CAK)*

---

## Question

When assigning hours to a Project Resource using the Task Side Panel of the Project Workspace, the number I enter automatically disappears when I try to save the changes. How can I fix this?

## Answer

The Project Resource you are trying to schedule most likely has no Work Schedule, or their Work Schedule has no hours available between the assignment’s dates.

Here is how you can create a Work Schedule:

1. Navigate to the relevant **Project Resource** record.
2. Hover over the **Work Schedule** related list to view related records.
3. If no Work Schedule exists for the resource, click **New **and fill out the required fields such as Holiday Schedule, hours per day, and Target Utilization.
4. Click **Save**.

As of version **43.5.1**, an error message has been added to inform the user that hours cannot be scheduled because the project resource does not have a Work Schedule.

**The Work Schedule has no available hours**

For tasks in Normal or Fixed Duration scheduling mode, or with Split Across Team or Schedule All Resource checked, hours are scheduled against the resource’s availability: the Work Schedule’s day hours (Mon to Sun), or a Resource Schedule’s hours on dates it covers, between the dates, minus holiday hours and approved time off. If that comes to 0 or less, Klient PSA sets the assignment’s hours and % of Work Schedule to 0 and shows no message. This happens when every day on the Work Schedule is blank or 0, or when holidays and time off use up the hours. Each holiday’s full **Hours Worked** value from the Holiday Dates of the Work Schedule’s Holiday Schedule is subtracted, even when it is more than that day’s hours. If a resource has several Work Schedules, the most recently created one is used.

To fix it, enter realistic hours in the day fields of the resource’s Work Schedule (**Total Hours** is calculated from them and can’t be edited), check the holidays and time off in the dates, then enter the hours again. Check other resources, such as placeholders, that were set up the same way.

For example, a placeholder with 0.10 hours a day has 0.50 hours in a 5-day week. One 8-hour holiday in the task dates leaves no available hours, so the 20 hours you enter go back to 0. Setting the Work Schedule to 8 hours a day fixes it.

On a Project Assignment, Project Hours is recalculated from its schedules, so it can also return to 0 when no hours could be scheduled; see [Why does Project Hours on a Project Assignment keep changing, and can I stop it?](https://krowsoftware.my.site.com/customer/s/article/project-assignment-project-hours-recalculated)
