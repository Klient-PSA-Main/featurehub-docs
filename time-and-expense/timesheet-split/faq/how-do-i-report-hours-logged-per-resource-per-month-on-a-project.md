---
title: "How do I report hours logged per resource per month on a project?"
type: "FAQ"
feature: "Timesheet Split"
category: "Time & Expense"
published: "2026-11-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dy4L0AQ"
keywords: ""
---

# How do I report hours logged per resource per month on a project?

> Build a Salesforce report on Timesheet Split, filter on the project, group by Project Resource and by month of the Date, and sum Hours.

*FAQ · [Timesheet Split](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dy4L0AQ)*

---

## Question

How do I report hours logged per resource per month on a project?

## Answer

Build a report on **Timesheet Split**. Each Timesheet Split holds the hours one resource logged on one day, with its **Date**, **Hours**, **Klient Project** and **Project Resource**.

1. Create a report and choose a report type based on **Timesheet Split** (search "Timesheet Split").
2. Filter on **Klient Project** equals your project.
3. Group the rows by **Project Resource**, then by **Date**, and set the Date grouping to **Calendar Month**.
4. Add **Hours** and show its **Sum**.

Export the report if you need a file.

You only see the Timesheet Splits of the timesheets you can open: a Split follows the sharing of its Timesheet. See [Who can access a Klient Project and its related records?](https://krowsoftware.my.site.com/featurehub/article?urlName=Who-can-access-a-Klient-Project-and-its-related-records)

Question: How do I report hours logged per resource per month on a project? Answer: Build a report on Timesheet Split. Each Timesheet Split holds the hours one resource logged on one day, with its Date, Hours, Klient Project and Project Resource. 1. Create a report and choose a report type based on Timesheet Split (search "Timesheet Split"). 2. Filter on Klient Project equals your project. 3. Group the rows by Project Resource, then by Date, and set the Date grouping to Calendar Month. 4. Add Hours and show its Sum. Export the report if you need a file. You only see the Timesheet Splits of the timesheets you can open: a Split follows the sharing of its Timesheet.
