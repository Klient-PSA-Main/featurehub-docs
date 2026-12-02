---
title: "Why does my project show that a user changed Scheduled Revenue when they did not edit it?"
type: "FAQ"
feature: ""
category: ""
published: "2026-10-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dPzR0AU"
keywords: ""
---

# Why does my project show that a user changed Scheduled Revenue when they did not edit it?

> Scheduled Revenue is recalculated from assigned hours x bill rate on billable tasks. The user whose save changed an assignment or task shows as the one who changed it.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dPzR0AU)*

---

## Question

Why does my project show that a user changed the Scheduled Revenue amount when they did not change it manually?

## Answer

Scheduled Revenue (`Krow__Estimated_Revenue_At_Completion__c`) is never typed in. Klient PSA calculates it: for each billable task, it adds up the assigned hours x bill rate of every resource assigned to the task, then totals the tasks on the project. When a user saves a change that feeds this calculation, Klient PSA recalculates the total in the same save. The project's history and Last Modified By then show that user as the one who changed Scheduled Revenue.

These changes recalculate it:

- Assigning a resource to a billable task, or removing one.
- Changing a resource's assigned hours on a billable task.
- Changing the bill rate on a resource's task assignment.
- Ticking or unticking **Billable** on a task: only billable tasks count.
- Deleting a task that has assigned resources.
- In a multi-currency org: a task assignment in another currency than its task is converted at today's rate each time the task is recalculated, so the total can move even when the hours and rates did not.

To find the change, open the project's tasks and look at the task assignments that user changed around the time shown in the history.

Full field reference: [Klient Project](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-project-object-reference).

Scheduled Revenue (`Krow__Estimated_Revenue_At_Completion__c`) is never typed in. Klient PSA calculates it: for each billable task, it adds up the assigned hours x bill rate of every resource assigned to the task, then totals the tasks on the project. When a user saves a change that feeds this calculation, Klient PSA recalculates the total in the same save. The project's history and Last Modified By then show that user as the one who changed Scheduled Revenue.

These changes recalculate it:

- Assigning a resource to a billable task, or removing one.
- Changing a resource's assigned hours on a billable task.
- Changing the bill rate on a resource's task assignment.
- Ticking or unticking **Billable** on a task: only billable tasks count.
- Deleting a task that has assigned resources.
- In a multi-currency org: a task assignment in another currency than its task is converted at today's rate each time the task is recalculated, so the total can move even when the hours and rates did not.

To find the change, open the project's tasks and look at the task assignments that user changed around the time shown in the history.

Full field reference: [Klient Project](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-project-object-reference).
