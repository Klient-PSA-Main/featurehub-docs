---
title: "How can I automatically delete Missing Timesheet records once the Timesheets are submitted?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKc8CAG"
keywords: "delete missing timesheet, missing timesheet cleanup, missingtimesheetscheduler job, schedule apex missing timesheet, remove old missing timesheet records, missing timesheet reminder cleanup, auto remove missing timesheet"
---

# How can I automatically delete Missing Timesheet records once the Timesheets are submitted?

> **Missing Timesheet** records aren't automatically deleted once the corresponding Timesheet is submitted. In fact, the **Missing Timesheets Process** Klient Utility or the Scheduled Job **MissingTimesheetScheduler** will

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKc8CAG)*

---

## Question

How can I automatically delete Missing Timesheet records once the Timesheets are submitted?

## Answer

**Missing Timesheet** records aren't automatically deleted once the corresponding Timesheet is submitted. In fact, the **Missing Timesheets Process** Klient Utility or the Scheduled Job **MissingTimesheetScheduler** will only delete Missing Timesheet records from the previous week and the current week. In order words, they don't have any impact on other Missing Timesheet records existing outside of this date range.

If you wish to configure a scheduled job and run it at a certain interval, follow these steps:

1. Navigate to **Setup** > **Apex Classes**.
2. Click **Schedule Apex**.

![Image_2023-01-03_14-31-05.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000Odh3k?asPdf=false&operationContext=CHATTER)

1. Select the Apex Class **MissingTimesheetScheduler**.

  - It is recommended to schedule this process to run during downtime hours to avoid performance issues.

2. Click **Save**.

![Image_2023-01-03_14-32-01.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000Odh44?asPdf=false&operationContext=CHATTER)

You can also run the process manually at any time from the **Klient Utility** page:

![Image_2023-01-03_14-33-11.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000Odh4s?asPdf=false&operationContext=CHATTER)

> **Note:** The Missing Timesheets Process and the associated scheduled job will only delete Missing Timesheet records from the previous week and the current week. Existing Missing Timesheet records outside of this date range will not be impacted. We therefore recommend scheduling the job to run every week.
