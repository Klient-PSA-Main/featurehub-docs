---
title: "How do I submit timesheets for multiple projects at once?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-02-26"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N300000093I1KAI"
keywords: "submit timesheet, multiple projects, approval, per-project submission"
---

# How do I submit timesheets for multiple projects at once?

> Click Submit to send all rows for the current week together. Each project creates a separate Timesheet record, so approvers receive one request per project. Failed validations on some rows do not bloc

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N300000093I1KAI)*

---

## Question

How do I submit timesheets for multiple projects at once?

## Answer

Click Submit to send all rows for the current week together. Each project creates a separate Timesheet record, so approvers receive one request per project. Failed validations on some rows do not block successfully validated rows from submitting.

When you click **Submit** on My Timesheets, all timesheet rows for the current week are submitted together in one action.

However, Klient PSA creates a separate Timesheet record (Krow__Timesheet__c) for each project you log time against. This means:

- Your approver(s) receive **one approval request per project**
- If some rows fail validation, successfully validated rows still submit while failed rows remain editable
- Each project timesheet follows its own approval process (which may have different approvers)

This per-project structure enables granular approval routing. For example, Project Manager A can approve timesheets for their projects while Project Manager B approves timesheets for theirs, even though the user submitted everything at once.
