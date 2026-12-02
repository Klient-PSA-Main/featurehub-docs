---
title: "How are Bill Rates assigned for Timesheets and Invoices?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJxKCAW"
keywords: "how is bill rate assigned, where does bill rate come from, bill rate on timesheet, bill rate from project assignment, rate card bill rate, task rate override, bill rate not updating, change bill rate propagate, invoice bill rate source, timesheet split bill rate"
---

# How are Bill Rates assigned for Timesheets and Invoices?

> When a resource logs time, Klient creates a Timesheet Split and a Timesheet Detail record, where the Bill Rate is stamped. The Bill Rate on a Timesheet Split is then used to calculate the invoice amount of Time & Expense

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJxKCAW)*

---

## Question

How does Klient assign Bill Rates to Project Resources on Timesheets and Invoices?

## Answer

When a resource logs time, Klient creates a Timesheet Split and a Timesheet Detail record, where the Bill Rate is stamped. The Bill Rate on a Timesheet Split is then used to calculate the invoice amount of Time & Expense projects.

Timesheet Detail and Timesheet Split records get their Bill Rate from the Project Assignment record for the related Project Resource. If the Bill Rate of a Project Assignment changes, existing Timesheet Details and Timesheet Splits that have not yet been approved will be updated accordingly. The new Bill Rate also propagates to Task Assignment records linked to the updated Project Assignment record.

The Project Assignment record can get its Bill Rate from different places depending on the information available:

- **Bill Rate on Rate Card**: If the Klient Project has a Rate Card with a Bill Rate for the Project Resource Role defined on the Project Assignment record, this Bill Rate is used on the Project Assignment.
- **Bill Rate on Project Resource**: If no Rate Card is assigned for the specified Role, the Project Resource's Bill Rate is used.
- **Manual Edit**: The Bill Rate can be manually edited directly in the Project Assignment. It will remain in effect unless a new Project Rate Card with a Bill Rate for the Project Assignment's Role is selected, in which case the Bill Rate will be automatically updated to match the rate of this new Project Rate Card.

> **Note:** Updating the Bill Rates of a Project Rate Card does not automatically update the Bill Rate of existing Project Assignments for Projects using this Rate Card. Similarly, updating the default Bill Rate of a Project Resource does not update the Bill Rate on existing Project Assignments for the Project Resource.

The Task Rate, defined at the Klient Task level, supersedes all other rates. Think of it as a blunt force weapon to force a Rate on a Task. When you add a Task Rate, all Project Resources, irrespective of their Role, will use that Rate when Timesheet Detail and Timesheet Split records are created.
