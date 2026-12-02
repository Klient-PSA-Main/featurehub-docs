---
title: "What happens to the bill rate when I move time to a different project?"
type: "FAQ"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Apu5KAC"
keywords: "move timesheet entries to another project, bill rate after move, transfer hours to another project, moved time wrong rate, bill rate prompt, new project assignment when moving time, cross-project move rate, task rate, assignment rate, sync bill rate from current PA"
---

# What happens to the bill rate when I move time to a different project?

> Time moved to a different project takes its bill rate from the destination project, not from the source project.

*FAQ · [Mass Timesheet Operations](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Apu5KAC)*

---

## Question

What happens to the bill rate when I move time to a different project?

## Answer

Time moved to a different project takes its bill rate from the destination project, not from the source project.

The rate is picked in this order: a rate you typed in the new-assignment prompt; else the destination task's **Task Rate** (Krow__Task_Rate__c); else the **Assignment Rate** (Krow__Assignment_Rate__c) record on the resource's Project Assignment that covers that week; else the assignment's **Bill Rate** (Krow__Bill_Rate__c), even when it is 0 or blank.

If the resource has no Project Assignment on the destination project, a prompt asks for the bill rate (in the destination project's currency), role and dates. Rate and role are optional: leave the rate blank to use the standard rate (the project rate card's rate for the role, else the Project Resource's Bill Rate), and leave the role blank to use the resource's default. If the resource only has a closed assignment there (**Status** (Krow__Status__c) Closed, or **Close Time Entry** (Krow__Close_Time_Entry__c) checked), it is reopened without a prompt: Status is set to Booked, Close Time Entry is unchecked, and its rate is kept.

The Bill Rate column on Mass Timesheet Operations is read-only. **Sync Bill Rate From Current PA** in the Timesheet Split Editor re-pulls the assignment's Bill Rate, not the Task Rate or an Assignment Rate.

For example, Ana moves 6 hours from Website Redesign to Mobile App, where her assignment has a Bill Rate of 150, the task has no Task Rate and no Assignment Rate covers that week. The moved hours get a rate of 150.

Question: What happens to the bill rate when I move time to a different project? Answer:

Time moved to a different project takes its bill rate from the destination project, not from the source project.

The rate is picked in this order: a rate you typed in the new-assignment prompt; else the destination task's **Task Rate** (Krow__Task_Rate__c); else the **Assignment Rate** (Krow__Assignment_Rate__c) record on the resource's Project Assignment that covers that week; else the assignment's **Bill Rate** (Krow__Bill_Rate__c), even when it is 0 or blank.

If the resource has no Project Assignment on the destination project, a prompt asks for the bill rate (in the destination project's currency), role and dates. Rate and role are optional: leave the rate blank to use the standard rate (the project rate card's rate for the role, else the Project Resource's Bill Rate), and leave the role blank to use the resource's default. If the resource only has a closed assignment there (**Status** (Krow__Status__c) Closed, or **Close Time Entry** (Krow__Close_Time_Entry__c) checked), it is reopened without a prompt: Status is set to Booked, Close Time Entry is unchecked, and its rate is kept.

The Bill Rate column on Mass Timesheet Operations is read-only. **Sync Bill Rate From Current PA** in the Timesheet Split Editor re-pulls the assignment's Bill Rate, not the Task Rate or an Assignment Rate.

For example, Ana moves 6 hours from Website Redesign to Mobile App, where her assignment has a Bill Rate of 150, the task has no Task Rate and no Assignment Rate covers that week. The moved hours get a rate of 150.
