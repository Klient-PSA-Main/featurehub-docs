---
title: "When I import timesheet data, why can’t I map Total Billable Hours, Total Cost Amount or Total Bill Amount on Timesheet Detail?"
type: "FAQ"
feature: "Timesheets"
category: "Time & Expense"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRIX0A2"
keywords: "cannot map total billable hours, total cost amount import, total billable amounts roll-up, import timesheet data, import timesheet detail, roll-up of timesheet split, data loader timesheet mapping"
---

# When I import timesheet data, why can’t I map Total Billable Hours, Total Cost Amount or Total Bill Amount on Timesheet Detail?

> You can’t map them because Klient PSA calculates them: they’re roll-up and formula fields, which an import can’t write to.

*FAQ · [Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRIX0A2)*

---

## Question

When I import timesheet data, why can’t I map Total Billable Hours, Total Cost Amount or Total Bill Amount on Timesheet Detail?

## Answer

You can’t map them because Klient PSA calculates them: they’re roll-up and formula fields, which an import can’t write to. **Total Billable Hours** (Krow__Total_Billable_Hours_New__c), **Total Cost Amount** (Krow__Total_Cost_Amount__c) and **Total Bill Amount** (Krow__Total_Bill_Amount__c) are roll-up summaries on the parent Timesheet (Krow__Timesheet__c) that add up its Timesheet Splits. On Timesheet Detail, **Total Hours**, **Total Billable** and **Total Cost** are formulas.

Import the inputs instead: **Project Resource**, **Klient Project**, **Klient Task**, **Week Start Date**, **Week End Date**, the daily hours (**Sun** to **Sat**) and **Billable**. Leave **Timesheet** empty. Klient PSA finds or creates the Timesheet for that resource and week, sets the line’s **Bill Rate** and **Cost Rate**, and creates a Timesheet Split for each day with hours. The totals then fill in.

For example, a Billable line with 8 hours Monday to Friday and a Bill Rate of 150 creates five Timesheet Splits. If it’s the resource’s only line that week, the Timesheet shows Total Billable Hours of 40 and Total Bill Amount of 6,000.

For the full import steps, see [How do I import Time Entries from another system?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-do-I-import-Time-Entries-from-another-system)

Question: When I import timesheet data, why can’t I map Total Billable Hours, Total Cost Amount or Total Bill Amount on Timesheet Detail? Answer: You can’t map them because Klient PSA calculates them: they’re roll-up and formula fields, which an import can’t write to. Total Billable Hours (Krow__Total_Billable_Hours_New__c), Total Cost Amount (Krow__Total_Cost_Amount__c) and Total Bill Amount (Krow__Total_Bill_Amount__c) are roll-up summaries on the parent Timesheet (Krow__Timesheet__c) that add up its Timesheet Splits. On Timesheet Detail, Total Hours, Total Billable and Total Cost are formulas. Import the inputs instead: Project Resource, Klient Project, Klient Task, Week Start Date, Week End Date, the daily hours (Sun to Sat) and Billable. Leave Timesheet empty. Klient PSA finds or creates the Timesheet for that resource and week, sets the line’s Bill Rate and Cost Rate, and creates a Timesheet Split for each day with hours. The totals then fill in. For example, a Billable line with 8 hours Monday to Friday and a Bill Rate of 150 creates five Timesheet Splits. If it’s the resource’s only line that week, the Timesheet shows Total Billable Hours of 40 and Total Bill Amount of 6,000. For the full import steps, see How do I import Time Entries from another system? (https://krowsoftware.my.site.com/featurehub/article?urlName=How-do-I-import-Time-Entries-from-another-system)
