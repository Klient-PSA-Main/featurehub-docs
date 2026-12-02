---
title: "Project Financials - Scheduled Cost on Non-Billable Tasks - Release Notes - 51.11"
type: "Release Notes"
feature: "Project Financials"
category: "Billing & Financials"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AuNVKA0"
keywords: "scheduled cost, non-billable task, cost rate, project financials, Salesforce PSA cost tracking, scheduled revenue, cost roll-up, task assignment cost"
---

# Project Financials - Scheduled Cost on Non-Billable Tasks - Release Notes - 51.11

> Non-billable tasks now report Scheduled Cost based on the resource cost rate, while Scheduled Revenue correctly stays at zero. A recalculation is required.

*Release Notes · [Project Financials](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AuNVKA0)*

---

Release 51.11 — Fix

# Project Financials: Scheduled Cost on Non-Billable Tasks

**Fixed:** Tasks marked as non-billable reported a **Scheduled Cost** of 0.00 even when hours were scheduled against them; cost now reflects the resource's cost rate, while **Scheduled Revenue** correctly stays at 0.00.

A task with 3 scheduled hours against a resource costing 113 per hour previously showed a Scheduled Cost of 0.00 next to Scheduled Hours of 3.00 — it now shows 339.00. The same correction applies to **Remaining Scheduled Cost**, **Scheduled Cost Variance**, **Logged Cost** and **Scheduled Cost at Completion** on the task, and to the cost figures these roll up into on the project. Revenue on non-billable work is unchanged and remains zero, which is correct.

#### 🚨 Upgrade Considerations 🚨

- **A recalculation is required before existing tasks update.** The roll-up fields refresh automatically when the release is installed, but **Scheduled Cost** on the task and the project is a stored value, so tasks that existed before the upgrade keep displaying 0.00 until they are recalculated. No script is needed — run the **Recalculate Estimated vs Actuals from Task Assignments to Project** action on the Klient Utilities page. Leave **Only for specific project** blank to process the whole org, or enter a project to scope the run. Run it against one project first to review the result, then org-wide.
- **Expect reported cost to increase.** Wherever non-billable scheduled work exists, task and project cost figures will rise once recalculated — on one project reviewed during testing, Scheduled Cost at Completion went from 59,570 to 122,320. This is cost that was always being incurred but was previously excluded from the totals, not a change to your data. Tell your finance and delivery teams before running the recalculation so the increase is not read as a regression.

*Release 51.11 — August 20, 2026*
