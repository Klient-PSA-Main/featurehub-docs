---
title: "How do I apply a new or corrected Bill Rate to hours already logged?"
type: "FAQ"
feature: ""
category: ""
published: "2026-11-05"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkHZCA0"
keywords: "retroactive rate change, apply new rates to past hours, rate increase on ongoing project, re-rate approved time, annual rate increase, Sync Bill Rate, unapprove timesheet, bulk fix bill rates, wrong bill rate timesheet, correct rates rate card, update rate card on project batch, override invoiced rate fix, mass correct billing rate, recalculate rates timesheet, rate card wrong on timesheet"
---

# How do I apply a new or corrected Bill Rate to hours already logged?

> Hours take their **Bill Rate** from the resource’s **Project Assignment**. Switching a project to a different **Rate Card** updates the Project Assignments and every hour not yet approved. Editing the rates on the Rate C

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkHZCA0)*

---

## Question

How do I apply a new or corrected Bill Rate to hours already logged?

## Answer

Hours take their **Bill Rate** from the resource’s **Project Assignment**. Switching a project to a different **Rate Card** updates the Project Assignments and every hour not yet approved. Editing the rates on the Rate Card the project already uses updates nothing on its own: run **Klient Utilities** > **Update Rate Card on Project** with the Project and the Rate Card selected and **Include Approved** NOT ticked.

Approved hours keep the old rate in both cases. To change them, use one of the routes below.

**These changes cannot be undone, so try them first in a sandbox or on a test project.**

1. **Approved hours from a specific date, version 51.9.1 or later:** in **Mass Timesheet Operations**, filter on the Project, set the dates to start on the first day the rate applies (ideally the first day of a week), select the hours, right-click > **Edit / Move**, then click **Sync Bill Rate From Current PA** and confirm. All hours of the same task in the same week are re-rated together. Invoiced hours are skipped. See [Mass Timesheet Operations - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aq5NKAS), section 2.6.
2. **Approved hours from a specific date, older versions:** a System Administrator opens each Timesheet in the date range that holds approved, not-invoiced hours on the project and sets **Approval Status** to **--None--**. Then update the rate as described above (switch the Rate Card, or run the utility without Include Approved). Check the hours took the new rate, then set each Timesheet back to **Approved**. When timesheets are not set up by project, one Timesheet holds that person’s hours on every project for the week, and all of them change status, so check every line is Approved again. For a large volume, a mass update with a data loading tool is the alternative.
3. **Every approved hour on the project:** run the utility with **Include Approved** ticked. This changes every approved hour since the project started. Always select a project: left blank, the utility updates every project in the org. If the rate card selected is not on the project, the utility sets it.
4. **Invoiced hours (correcting an error only):** leave invoiced hours alone unless an invoice was wrong. Changing them changes invoices your clients already received and that may already be in your accounting system. To include them, a System Administrator ticks **Override Invoiced** for the running user in **Setup > Custom Settings > Klient Timesheet Configuration**; **Include Invoiced** then appears in the utility after **Include Approved**. Untick it again afterwards.

**What changes:** Bill Amounts are recalculated, so project financials and reports for past months change, including closed periods. Approved hours not yet invoiced will be invoiced at the new rate.
