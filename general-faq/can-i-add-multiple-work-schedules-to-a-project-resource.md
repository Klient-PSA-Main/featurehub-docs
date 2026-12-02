---
title: "Can I add multiple Work Schedules to a Project Resource?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKWZCA4"
keywords: "second work schedule for a resource, resource not working fridays in summer, add another schedule, change working days temporarily, alternate weekly hours, part time period setup, how to set summer hours, resource schedule vs work schedule vs time off, recurring day off, reduce hours seasonally, leave friday blank non working day"
---

# Can I add multiple Work Schedules to a Project Resource?

> A Project Resource still has exactly **one Work Schedule** — that is their standard week, and it carries no dates. Klient does not support a second Work Schedule. To change a resource's hours for a period, add one or mor

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKWZCA4)*

---

## Question

One of my Project Resources won't be working on Fridays during the summer. How can I set up an alternative Work Schedule for this Resource?

## Answer

A Project Resource still has exactly **one Work Schedule** — that is their standard week, and it carries no dates. Klient does not support a second Work Schedule.

To change a resource's hours for a period, add one or more **Resource Schedules** instead. A Resource Schedule has a **Start Date**, an **End Date**, and hours for each day Monday to Sunday. For every date in that range — both dates included — it **replaces** the Work Schedule. Outside every Resource Schedule, the Work Schedule applies again. A resource can have as many as you need, as long as their date ranges do not overlap.

**For the summer example:** leave the Work Schedule as it is, and create one Resource Schedule from 1 July to 30 September with Mon–Thu 8 hours and **Friday left blank**. A day left blank inside the range is a non-working day, so every Friday in that period becomes 0 hours automatically.

Create them on the **Resource Schedules** related list of the Project Resource record. Capacity, availability, utilization, scheduling, timesheets and time off all pick up the change immediately.

**Which one should you use?**
• **Resource Schedule** — the working pattern itself is different for a period.
• **Time Off** — the resource is away on specific days, but their normal pattern has not changed.
• **Holiday Schedule** — nobody works that day.

*Note:* creating a Resource Schedule does not rebuild assignment schedules that already exist for those dates. If the range overlaps existing assignments, ask an administrator to run **Recalculate Resource Schedule (Project & Task Assignment Schedules)** on the Utilities page.
