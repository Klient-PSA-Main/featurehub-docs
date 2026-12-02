---
title: "How do I update the Cost Rate of a Project Resource?"
type: "FAQ"
feature: ""
category: ""
published: "2026-10-15"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkDXCA0"
keywords: "change cost rate resource, update bill rate project resource, cost rate not updating assignments, project assignment cost rate, cascade rate to task, resource rate change, edit resource cost, rate not applying to timesheet, update rate card on project, cost rate on assignment, re-price timesheet costs, recalculate cost rate, approved timesheets cost rate, update cost on logged time"
---

# How do I update the Cost Rate of a Project Resource?

> The Cost Rate can be modified directly on a Project Resource record's details page. When a resource is assigned to a Task, Klient creates a **Project Assignment** if none previously existed for the parent Klient Project.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkDXCA0)*

---

## Question

How do I update the Cost Rate of a Project Resource?

## Answer

The Cost Rate can be modified directly on a Project Resource record's details page.

When a resource is assigned to a Task, Klient creates a **Project Assignment** if none previously existed for the parent Klient Project. The **Cost Rate** and **Bill Rate** of the Project Resource are added to the Project Assignment record, and it's those rates that are used by default on any related Klient Task to which the resource is later assigned, as well as on Timesheets.

Remember, however, that changing the Cost Rate directly on the Project Resource record does not trigger an update of the rate for existing Project Assignments.

A best practice is to assemble a report or list view of **Project Assignment** records and update the Cost Rates as needed. The new rate will then cascade down to related Task Assignments.

**What happens to time already logged?**

When you change the Cost Rate on a Project Assignment, Klient re-prices every existing time entry on that assignment whose timesheet is not approved. This runs in the background and usually takes about a minute. Time on approved timesheets keeps the rate it was logged at.

To re-price approved time, change the timesheets back to a non-approved status first (recall or reject them), then update the Cost Rate on the Project Assignment, wait for the update, and approve the timesheets again. Timesheets you leave approved are not changed, which is how you limit the update to a date range.

If the assignment has **Assignment Rates**, the Assignment Rate in effect is used instead of the Project Assignment's rate, so update the Assignment Rate.

The project's **Total Cost Amount** only counts approved time and is not refreshed by a rate change on its own. After re-pricing, click **Recalculate Hours** on the project. Margin then updates automatically.
