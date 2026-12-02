---
title: "What are Assignment Rates?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LINiCAO"
keywords: "assignment rate object, change bill rate over time, effective date rate, rate change mid-project, project assignment rate history, time-based billing rate, future rate increase, rate escalation, stamped rate on timesheet detail"
---

# What are Assignment Rates?

> **Assignment Rate** is an Klient custom object that can optionally be used to adjust the rates of a Project Assignment over time. When you create Assignment Rates under a Project Assignment, Klient retrieves the Rates fr

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LINiCAO)*

---

## Question

What are Assignment Rates?

## Answer

**Assignment Rate** is an Klient custom object that can optionally be used to adjust the rates of a Project Assignment over time.

When you create Assignment Rates under a Project Assignment, Klient retrieves the Rates from the latest appropriate Assignment Rate record instead of getting the rates from the Project Assignment itself when creating Timesheets. If no Assignment Rate record with an **Effective Date** in the past is found, the Rates from the Project Assignment itself will be used.

Assignment Rates are stamped onto the **Timesheet Details** record that is created when a Project Resource logs time. As a consequence, if the Effective Date of an Assignment Rate falls in the middle of a week, and the resource has already started logging time on the project, a new row must be created on My Timesheets for the new rate to be used. This is because a row on My Timesheet corresponds to a Timesheet Details record.

Similarly, Klient will not retroactively update existing time entries if you add Assignment Rates with an Effective Date in the past. Assignment Rates are intended to be created in advance to ensure that a new rate will be used starting on a specific date. There is not automation that updates the rates on the Project Assignment on the Effective Date of an Assignment Rate.

> **Note:** Assignment Rates are only used with Timesheets. They are not currently taken into consideration when calculating revenues and costs from planned or scheduled hours.
