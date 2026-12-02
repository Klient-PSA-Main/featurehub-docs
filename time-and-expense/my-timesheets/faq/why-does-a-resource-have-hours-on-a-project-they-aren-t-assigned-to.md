---
title: "Why does a resource have hours on a project they aren’t assigned to?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cyb30AA"
keywords: "hours on unassigned project, time logged without project assignment, resource not assigned but has hours, global project time entry, imported timesheet splits, who entered these hours, log time without assignment, assignment closed after hours logged, hours moved mass timesheet operations"
---

# Why does a resource have hours on a project they aren’t assigned to?

> Usually the project is a Global Project, the assignment was closed or removed after the hours were logged, or the hours were not entered through My Timesheets.

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cyb30AA)*

---

## Question

Why does a resource have hours on a project they aren’t assigned to?

## Answer

Usually the project is a Global Project, the assignment was closed or removed after the hours were logged, or the hours were not entered through My Timesheets.

My Timesheets offers a project only when the user has an open Project Assignment on it (status not Closed, Close Time Entry off), or when the project has **Global Project** (Krow__Global_Project__c) checked. A Global Project is offered to every timesheet user without an assignment. In both cases the project must not be archived, a template, or closed for time entry (**Close Time Entry** (Krow__Close_Time_Entry__c) unchecked), and must start on or before the end of the week.

If the project is not a Global Project and the assignment was never there, the hours were most likely added by an admin, a data import or an integration, because those paths do not go through this check. Moving time on the **Mass Timesheet Operations** tab does not explain it: a move to another project creates the missing Project Assignment or reopens a closed one. Look at **Created By** and **Last Modified By** on the Timesheet Split or Timesheet Detail records to see who added or last changed them.

For example, hours on Website Redesign for Ana, who has no assignment there, show Created By = an admin user: that admin added them, not Ana.

Question: Why does a resource have hours on a project they aren’t assigned to? Answer:

Usually the project is a Global Project, the assignment was closed or removed after the hours were logged, or the hours were not entered through My Timesheets.

My Timesheets offers a project only when the user has an open Project Assignment on it (status not Closed, Close Time Entry off), or when the project has **Global Project** (Krow__Global_Project__c) checked. A Global Project is offered to every timesheet user without an assignment. In both cases the project must not be archived, a template, or closed for time entry (**Close Time Entry** (Krow__Close_Time_Entry__c) unchecked), and must start on or before the end of the week.

If the project is not a Global Project and the assignment was never there, the hours were most likely added by an admin, a data import or an integration, because those paths do not go through this check. Moving time on the **Mass Timesheet Operations** tab does not explain it: a move to another project creates the missing Project Assignment or reopens a closed one. Look at **Created By** and **Last Modified By** on the Timesheet Split or Timesheet Detail records to see who added or last changed them.

For example, hours on Website Redesign for Ana, who has no assignment there, show Created By = an admin user: that admin added them, not Ana.
