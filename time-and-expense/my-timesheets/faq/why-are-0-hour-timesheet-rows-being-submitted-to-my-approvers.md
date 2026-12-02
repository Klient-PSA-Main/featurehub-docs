---
title: "Why are 0-hour timesheet rows being submitted to my approvers?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-02-26"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N300000093JdKAI"
keywords: "0 hours, zero hours, empty timesheet, approval process, entry criterion, copy from previous week"
---

# Why are 0-hour timesheet rows being submitted to my approvers?

> Klient does not auto-delete 0-hour rows. This happens when Copy From Previous Week creates rows that the user does not log time against. Configure your Approval Process with entry criterion Krow__Tota

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N300000093JdKAI)*

---

## Question

Why are 0-hour timesheet rows being submitted to my approvers?

## Answer

Klient does not auto-delete 0-hour rows. This happens when Copy From Previous Week creates rows that the user does not log time against. Configure your Approval Process with entry criterion Krow__Total_Hours__c > 0 to filter them out.

Klient PSA does not automatically delete or block 0-hour timesheet rows. This commonly happens when users use **Copy From Previous Week** to bring in last week's project/task rows but do not log time against all copied rows in the current week. The 0-hour rows remain and get submitted along with everything else.

**To prevent 0-hour timesheets from reaching approvers:**

1. Navigate to **Setup → Approval Processes**
2. Open the approval process on **Krow__Timesheet__c**
3. Add an **Entry Criterion:** `Krow__Total_Hours__c greater than 0`
4. Click **Save**

This ensures only timesheets with actual hours logged enter the approval workflow. Users can still keep 0-hour rows as placeholders without cluttering the approval queue.
