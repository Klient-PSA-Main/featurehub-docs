---
title: "Batched Time Rollups with Scheduler"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA01P000000MMWXSA4"
keywords: "unable to lock row error, cpu timeout timesheet, batch time rollups, schedule time rollup job, enable batch actuals update, timerolluponproject scheduler, actualsrollup scheduler nightly, performance many timesheets, sync time rollup field, time rollup batching every 15 minutes, change rollup interval, reduce 15 minute interval, time rollup frequency, recommended rollup interval"
---

# Batched Time Rollups with Scheduler

> In order to maintain Klient performance when many timesheets, project assignments, and/or task assignments are being created and updated, Klient has created a process to do time rollups in batches every 15 minutes and pr

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA01P000000MMWXSA4)*

---

# How to Configure

You will need to be a **System Administrator** to follow these steps:

1. Check the **Enable Batch Actuals Update With Sch Job **field in the **Klient Configuration** custom setting.

!

1. Access the **Klient Utilities** tab and activate the scheduled job labeled **Schedule Time rollup on project job which will run in every 15 minutes** by clicking the **Run now **button next to it.

!

This activates the `TimeRollupOnProjectRecurringScheduler` job which recalculates time rollups on projects where the **Sync Time Rollup** field is checked.

The standard time rollup process (time rollups on a project in live mode) will no longer trigger. Any changes (rows created, updated, or deleted) will only update the **Sync Time Rollup** field on the project and project assignments. The scheduled job will calculate time rollups with this field checked going forward.

**Note:** If you are using **Batched Time Rollups with Scheduler**, any user making time entries and project assignments will need to have read/edit access to the **Sync Time Rollup** field on both the **Klient Project** and **Project Assignments** objects.

1. Schedule the `ActualsRollupOnProjectAssgnmentScheduler` job as a nightly job, at the time of your choosing, to do time rollups on project assignments . Do this by accessing the **Schedule Apex** button in the **Apex Classes** section in **Setup**. Click **Save**.

!

If you’ve completed these three steps, the **Batched Time Rollups with Scheduler** feature will be fully configured.

# How often does the job run?

The **Time rollup on project** job runs every 15 minutes. The interval is fixed: each run schedules the next one 15 minutes later, and no setting changes it.

Each run recalculates every project with **Sync Time Rollup** checked, one project after another, until none are left, and the job does not start a new rollup while the previous one is still running. When a lot of time is being entered, the time it takes to work through the projects matters more than the interval.

To update one project’s hours right away, use **Recalculate Hours** on the project page or in **Klient Utilities**. See [How do I recalculate hours on Project and Tasks?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-do-I-recalculate-hours-on-Project-and-Tasks)

**Important:** Schedule the job only once. Clicking **Run now** (**Schedule job** in 51.12 and later) a second time starts a second chain of jobs that runs alongside the first. **Setup > Scheduled Jobs** should list a single `TimeRollupOnProjectRecurringScheduler` entry.
