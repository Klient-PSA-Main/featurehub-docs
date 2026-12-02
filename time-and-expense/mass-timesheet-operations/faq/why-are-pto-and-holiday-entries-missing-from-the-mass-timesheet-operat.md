---
title: "Why are PTO and Holiday entries missing from the Mass Timesheet Operations grid?"
type: "FAQ"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ApvhKAC"
keywords: "PTO missing, holiday hours missing, time off not shown, mass timesheet operations grid, PTO excluded, holiday entries excluded, logged hours lower than expected, edit PTO in bulk, is from PTO, is from holidays"
---

# Why are PTO and Holiday entries missing from the Mass Timesheet Operations grid?

> They are left out by design: time off (PTO) and holiday entries belong to the leave and holiday process, so Mass Timesheet Operations never shows, edits, moves or deletes them.

*FAQ · [Mass Timesheet Operations](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ApvhKAC)*

---

## Question

Why are PTO and Holiday entries missing from the Mass Timesheet Operations grid?

## Answer

They are left out by design: time off (PTO) and holiday entries belong to the leave and holiday process, so Mass Timesheet Operations never shows, edits, moves or deletes them.

An entry is left out when its Timesheet Detail has **Is From PTO** (Krow__Is_From_PTO__c) or **Is From Holidays** (Krow__Is_From_Holidays__c) checked. These hours are not counted in the grid's **Logged** and **Total** hours, or by **Show only resources with logged hours**. Jira worklog entries that have no Timesheet Detail still show.

For example, if Ana logged 32 project hours and 8 holiday hours in a week, the grid shows 32 hours for her.

Question: Why are PTO and Holiday entries missing from the Mass Timesheet Operations grid? Answer:

They are left out by design: time off (PTO) and holiday entries belong to the leave and holiday process, so Mass Timesheet Operations never shows, edits, moves or deletes them.

An entry is left out when its Timesheet Detail has **Is From PTO** (Krow__Is_From_PTO__c) or **Is From Holidays** (Krow__Is_From_Holidays__c) checked. These hours are not counted in the grid's **Logged** and **Total** hours, or by **Show only resources with logged hours**. Jira worklog entries that have no Timesheet Detail still show.

For example, if Ana logged 32 project hours and 8 holiday hours in a week, the grid shows 32 hours for her.
