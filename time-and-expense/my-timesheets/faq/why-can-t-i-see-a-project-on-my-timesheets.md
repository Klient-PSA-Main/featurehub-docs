---
title: "Why can’t I see a project on My Timesheets?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-11-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIUjCAO"
keywords: "project missing from my timesheets, can't log time on project, project not in timesheet dropdown, project not showing to log time, archived project timesheet, completed project timesheet, closed for time entry, future start date project, project template timesheet, not assigned to project, project assignment closed, log time before project start date, prep time before start date, pre-start time entry, time entry before start date, project start date changed, sync dates"
---

# Why can’t I see a project on My Timesheets?

> A Klient Project appears in the My Timesheets project list only when it passes all five checks below, so if a project is missing, check each one.

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIUjCAO)*

---

## Question

A specific Klient Project does not appear in the drop-down menu on My Timesheets. Why can’t I log time against this project?

## Answer

A Klient Project appears in the My Timesheets project list only when it passes all five checks below, so if a project is missing, check each one.

- **The project is not archived:** the **Archived** (Krow__Archived__c) field is unchecked. When **Disable Auto Archive** (Krow__Disable_Auto_Archive__c) in Klient Configuration is off, setting a project’s **Project Status** (Krow__Project_Status__c) to Complete, or its **% Complete** (Krow__Project_Complete__c) reaching 100%, checks Archived automatically.
- **The project is open for time entry:** the **Close Time Entry** (Krow__Close_Time_Entry__c) field is unchecked.
- **The project has started:** the **Project Start Date** (Krow__Project_Start_Date__c) is filled in and falls on or before the last day of the week you are viewing. When **Sync Dates** (Krow__Sync_Dates__c) is checked on the project, which is the default, the Project Start Date is set to the earliest task Start Date and a date typed on the project is replaced the next time a task changes. So if the first task moves later, the project drops out of the earlier weeks.
- **The project is not a template:Project Template** (Krow__Project_Template__c), **Public Project Template** (Krow__Public_Project_Template__c) and **Task Template** (Krow__Task_Template__c) are all unchecked.
- **You are assigned to the project:** the Project Resource linked to your user has a Project Assignment for the project whose **Status** (Krow__Status__c) is not Closed and whose **Close Time Entry** (Krow__Close_Time_Entry__c) field is unchecked.

Global Projects (projects with the **Global Project** (Krow__Global_Project__c) field checked) skip the last check: they appear for every project resource, with or without an open Project Assignment. All the other checks still apply.

A project’s Project Status does not hide it by itself: a Complete project still appears unless it is archived or closed for time entry. For example, a project whose Project Start Date is the 15th appears when you view the week that contains the 15th, but not the week before.

To log time before a project’s official start, for example preparation work, set the Project Start Date to the first day of that work. If Sync Dates is checked, add a task (for example “Project preparation”) whose Start Date is that day instead: the Project Start Date follows it automatically, and the project then appears on My Timesheets from that week.

Question: A specific Klient Project does not appear in the drop-down menu on My Timesheets. Why can’t I log time against this project? Answer:

A Klient Project appears in the My Timesheets project list only when it passes all five checks below, so if a project is missing, check each one.

- **The project is not archived:** the **Archived** (Krow__Archived__c) field is unchecked. When **Disable Auto Archive** (Krow__Disable_Auto_Archive__c) in Klient Configuration is off, setting a project’s **Project Status** (Krow__Project_Status__c) to Complete, or its **% Complete** (Krow__Project_Complete__c) reaching 100%, checks Archived automatically.
- **The project is open for time entry:** the **Close Time Entry** (Krow__Close_Time_Entry__c) field is unchecked.
- **The project has started:** the **Project Start Date** (Krow__Project_Start_Date__c) is filled in and falls on or before the last day of the week you are viewing. When **Sync Dates** (Krow__Sync_Dates__c) is checked on the project, which is the default, the Project Start Date is set to the earliest task Start Date and a date typed on the project is replaced the next time a task changes. So if the first task moves later, the project drops out of the earlier weeks.
- **The project is not a template:Project Template** (Krow__Project_Template__c), **Public Project Template** (Krow__Public_Project_Template__c) and **Task Template** (Krow__Task_Template__c) are all unchecked.
- **You are assigned to the project:** the Project Resource linked to your user has a Project Assignment for the project whose **Status** (Krow__Status__c) is not Closed and whose **Close Time Entry** (Krow__Close_Time_Entry__c) field is unchecked.

Global Projects (projects with the **Global Project** (Krow__Global_Project__c) field checked) skip the last check: they appear for every project resource, with or without an open Project Assignment. All the other checks still apply.

A project’s Project Status does not hide it by itself: a Complete project still appears unless it is archived or closed for time entry. For example, a project whose Project Start Date is the 15th appears when you view the week that contains the 15th, but not the week before.

To log time before a project’s official start, for example preparation work, set the Project Start Date to the first day of that work. If Sync Dates is checked, add a task (for example “Project preparation”) whose Start Date is that day instead: the Project Start Date follows it automatically, and the project then appears on My Timesheets from that week.
