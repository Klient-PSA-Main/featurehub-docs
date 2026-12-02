---
title: "Can one expense report include expenses from several projects?"
type: "FAQ"
feature: "Expenses"
category: "Time & Expense"
published: "2026-10-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cVSb0AM"
keywords: "expense report multiple projects, one expense report per project, expense report several projects, expense lines different projects, submit expense report project, expense report project field, expense report approval project owner, expense line project, log expenses"
---

# Can one expense report include expenses from several projects?

> Create one expense report per project. An expense report has a single Project, and approval, project sharing and the Sage Intacct sync all work from that one project.

*FAQ · [Expenses](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cVSb0AM)*

---

## Question

Can one expense report include expenses from several projects?

## Answer

Create one expense report per project. An expense report has a single **Project**, and approval, project sharing and the Sage Intacct sync all work from that one project.

Each expense line also has its own **Project** (Krow__Project__c on Krow__Expense_Line__c), and Klient PSA does not block lines from different projects, but this only works when the report’s Project (Krow__Krow_Project__c on Krow__Expense_Krow__c) is left blank. That is not recommended:

- When the report has a Project, every new line takes it, the line’s Project cannot be changed in the expense line form, and changing the report’s Project moves all of its lines to the new project.
- A report is submitted and approved or rejected as a whole, so one decision covers the expenses of every project on it.
- A report with no Project has no **Project Owner**, so no project manager gets access to it automatically.
- Expense reports without a Project are not sent to Sage Intacct.

Expense costs and invoices always follow each line’s own Project, so splitting expenses into one report per project changes nothing on the billing side.

For example, if Jenny Red had expenses on Project A and Project B this month, she creates two expense reports, one for Project A and one for Project B. Each report is approved on its own, and each project’s owner gets access to the report for their project.

Question: Can one expense report include expenses from several projects? Answer: Create one expense report per project. An expense report has a single Project, and approval, project sharing and the Sage Intacct sync all work from that one project. Each expense line also has its own Project (Krow__Project__c on Krow__Expense_Line__c), and Klient PSA does not block lines from different projects, but this only works when the report’s Project (Krow__Krow_Project__c on Krow__Expense_Krow__c) is left blank. That is not recommended: - When the report has a Project, every new line takes it, the line’s Project cannot be changed in the expense line form, and changing the report’s Project moves all of its lines to the new project. - A report is submitted and approved or rejected as a whole, so one decision covers the expenses of every project on it. - A report with no Project has no Project Owner, so no project manager gets access to it automatically. - Expense reports without a Project are not sent to Sage Intacct. Expense costs and invoices always follow each line’s own Project, so splitting expenses into one report per project changes nothing on the billing side. For example, if Jenny Red had expenses on Project A and Project B this month, she creates two expense reports, one for Project A and one for Project B. Each report is approved on its own, and each project’s owner gets access to the report for their project.
