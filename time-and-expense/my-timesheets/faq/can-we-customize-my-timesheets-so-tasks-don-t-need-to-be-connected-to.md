---
title: "Can we customize My Timesheets so tasks don’t need to be connected to a project?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRSD0A2"
keywords: "task without project, non-project time, internal tasks, log time without project, timesheet tasks only, Disable Project, Project Required, admin time"
---

# Can we customize My Timesheets so tasks don’t need to be connected to a project?

> Yes: a Klient Task doesn’t have to belong to a Klient Project, and people can log time on My Timesheets to any project-less task they’re assigned to, as long as Project Required (Krow__Project_Required__c) is unchecked i

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRSD0A2)*

---

## Question

Can we customize My Timesheets so tasks don’t need to be connected to a project?

## Answer

Yes: a Klient Task doesn’t have to belong to a Klient Project, and people can log time on My Timesheets to any project-less task they’re assigned to, as long as **Project Required** (Krow__Project_Required__c) is unchecked in the Klient Timesheet Configuration custom setting.

For example, create a Klient Task called “Internal Admin”, leave its **Project** field blank, and give each person a Task Assignment on it with a **Role**. On My Timesheets, they click the **Project/Task** field, leave the project empty and pick Internal Admin from the task list. The line saves with no project.

- To offer only these tasks, check **Disable Project** (Krow__Disable_Project__c). The **Project/Task** column becomes **Task** and lists only the tasks with no project that the person is assigned to, so project tasks aren’t offered there.
- Create the task at the top level: a sub-task added under a project task takes its parent’s project.
- A task that belongs to a project can only be logged with that same project.

For every timesheet setting, see [Klient Timesheet Configuration Custom Setting](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-timesheet-configuration-custom-setting); for the task fields, see [Klient Task](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-task-object-reference).

Question: Can we customize My Timesheets so tasks don’t need to be connected to a project? Answer: Yes: a Klient Task doesn’t have to belong to a Klient Project, and people can log time on My Timesheets to any project-less task they’re assigned to, as long as Project Required (Krow__Project_Required__c) is unchecked in the Klient Timesheet Configuration custom setting. For example, create a Klient Task called “Internal Admin”, leave its Project field blank, and give each person a Task Assignment on it with a Role. On My Timesheets, they click the Project/Task field, leave the project empty and pick Internal Admin from the task list. The line saves with no project. - To offer only these tasks, check Disable Project (Krow__Disable_Project__c). The Project/Task column becomes Task and lists only the tasks with no project that the person is assigned to, so project tasks aren’t offered there. - Create the task at the top level: a sub-task added under a project task takes its parent’s project. - A task that belongs to a project can only be logged with that same project. For every timesheet setting, see Klient Timesheet Configuration Custom Setting (https://krowsoftware.my.site.com/featurehub/article?urlName=klient-timesheet-configuration-custom-setting); for the task fields, see Klient Task (https://krowsoftware.my.site.com/featurehub/article?urlName=klient-task-object-reference).
