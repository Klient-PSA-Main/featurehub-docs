---
title: "Why do I get “You have assignments for multiple roles” on My Timesheets?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-10-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dNRN0A2"
keywords: "You have assignments for multiple roles associated with this Klient Task, multiple roles associated with this Klient Project, please specify the role, role selection picklist, Project Role column, timesheet error, cannot save timesheet row, Enable Multiple Project Roles, two task assignments same task, assigned twice to task"
---

# Why do I get “You have assignments for multiple roles” on My Timesheets?

> You are assigned to the task (or project) more than once, usually once per role, and the row has no role. Pick the role, or remove the extra assignment.

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dNRN0A2)*

---

## Question

Why do I get “You have assignments for multiple roles associated with this Klient Task” on My Timesheets?

## Answer

You are assigned to that task more than once, usually once per role, and the timesheet row does not say which role the hours are for. Klient PSA cannot tell which assignment to log the time against, so it does not save that row. Your other rows are not affected.

The message ending in "…associated with this Klient Project" is the same thing at project level: the row has no task (or a task you are not assigned to), and you have more than one project assignment on that project.

To fix it, an administrator can do either of the following:

- **Let users choose the role:** turn on **Enable Multiple Project Roles** (`Krow__Enable_Multiple_Project_Roles__c`) on Klient Timesheet Configuration. A **Project Role** column then appears on My Timesheets and fills in the role for you. On a task where you hold more than one role, it picks the first one in the list, so check that it is the role you worked as before saving. See [My Timesheets - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009357KAA), Step 10.
- **Remove the extra assignment:** if the second assignment was not intended, delete it from the task's **Task Assignments**. If time has already been logged under that role, keep it and tick **Close Time Entry** (`Krow__Closed_for_Time_Entry__c`) on it instead. For project-level time, tick **Close Time Entry** (`Krow__Close_Time_Entry__c`) on the project assignment you should not log time against. The row then saves with the remaining role.

**Question:** Why do I get "You have assignments for multiple roles associated with this Klient Task" on My Timesheets?

You are assigned to that task more than once, usually once per role, and the timesheet row does not say which role the hours are for. Klient PSA cannot tell which assignment to log the time against, so it does not save that row. Your other rows are not affected.

The message ending in "…associated with this Klient Project" is the same thing at project level: the row has no task (or a task you are not assigned to), and you have more than one project assignment on that project.

To fix it, an administrator can do either of the following:

- **Let users choose the role:** turn on **Enable Multiple Project Roles** (`Krow__Enable_Multiple_Project_Roles__c`) on Klient Timesheet Configuration. A **Project Role** column then appears on My Timesheets and fills in the role for you. On a task where you hold more than one role, it picks the first one in the list, so check that it is the role you worked as before saving. See [My Timesheets - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009357KAA), Step 10.
- **Remove the extra assignment:** if the second assignment was not intended, delete it from the task's **Task Assignments**. If time has already been logged under that role, keep it and tick **Close Time Entry** (`Krow__Closed_for_Time_Entry__c`) on it instead. For project-level time, tick **Close Time Entry** (`Krow__Close_Time_Entry__c`) on the project assignment you should not log time against. The row then saves with the remaining role.
