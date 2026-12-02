---
title: "How do I recalculate hours on Project and Tasks?"
type: "FAQ"
feature: "Time Rollup"
category: "Time & Expense"
published: "2026-11-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkFsCAK"
keywords: "hours not matching timesheet splits, logged hours wrong on task, project hours discrepancy, recalculate hours button, fix rolled up hours, actual hours off, refresh task hours, hours out of sync project, recalculate hours automatically, schedule time rollup, time rollup every 15 minutes, batch actuals update scheduled job, nightly time rollup reconciliation, hours not updating until recalculate, re-costing, back-date cost rate, reconciliation job, cost rollup not recalculating"
---

# How do I recalculate hours on Project and Tasks?

> If you notice a discrepancy between the hours fields at the Project or Task level and the actual hours logged in Timesheet Splits for that Project or Task, you can recalculate the hours from the Klient Utilities tab or v

*FAQ · [Time Rollup](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000XkFsCAK)*

---

## Question

Some of my Projects' or Tasks' logged hours do not match the related Timesheet Split data. How do I recalculate hours for those projects or tasks?

## Answer

If you notice a discrepancy between the **hours fields** at the Project or Task level and the actual hours logged in **Timesheet Splits** for that Project or Task, you can recalculate the hours from the **Klient Utilities** tab or via the **Recalculate Hours** button directly on the Klient Project Details page.

**From the Klient Utilities Tab**

1. Navigate to **Klient Utilities**.
2. Scroll down to **Recalculate hours On Project and tasks**.
3. Click **Show advanced options** (**advance options** before 51.12).
4. Search for the specific task or project in the appropriate field.
5. Click **Run Now** next to the Task or Project you selected.

![2022-04-14_16-36-44.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000Dd8P&feoid=00N1P00000A2Sfm&refid=0EM4z000003Pceq)

**Adding the Recalculate Hours button on the Klient Project page**

1. Go to **Setup > Object Manager > Klient Project > Page Layouts** and select the desired page layout.
2. In the **Mobile & Lightning Actions** section, locate the **Recalculate Hours** button.
3. Click and drag the button in the **Salesforce Mobile and Lightning Experience Actions** section.
4. Click **Save**.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000Dd8P&feoid=00N1P00000A2Sfm&refid=0EM4z000005SGTz)

The button will then be accessible from the Klient Project toolbar:
![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000Dd8P&feoid=00N1P00000A2Sfm&refid=0EM4z000005SIaY)

**Can this run automatically?**

Yes. An administrator can schedule the time rollup so project and task hours update on their own, without running Recalculate Hours by hand.

1. Go to **Setup > Custom Settings > Klient Configuration** (Krow__Krow_Configuration__c) > **Manage** and check **Enable Batch Actuals Update With Sch Job** (Krow__Enable_Batch_Actuals_Update_With_Sch_Job__c).
2. Open **Klient Utilities** and schedule the job:

  - 51.12 and later: on the **Scheduled Jobs** tab, find **Time rollup on project (runs every 15 minutes)** and click **Schedule job**. The card appears only after the setting above is saved.
  - Before 51.12: on the **Batch Process** tab, find **Schedule Time rollup on project job** and click **Run now**.

With the setting checked, saved time no longer rolls up right away. The project is flagged **Sync Time Rollup** (Krow__Sync_Time_Rollup__c), and the job, which reschedules itself every 15 minutes, rolls up every flagged project. The setting alone schedules nothing: if you check it but do not schedule the job, project and task hours stop updating until the job runs or you run Recalculate Hours.

For example, if a consultant saves 8 hours at 10:02, the project’s hours include them after the next 15-minute run instead of right after the save.

**Optional nightly safety net (51.11 and later):Nightly Time Rollup Reconciliation** runs every night at 2:00 AM, in the time zone of the user who schedules it, and rolls up non-archived, non-template projects whose timesheet splits changed after their last sync, or that have never been synced. It is off until an administrator turns it on: in 51.11, on the **Scheduled** tab of Klient Utilities, click **Enable nightly job**; in 51.12 and later, on the **Scheduled Jobs** tab, click **Schedule job** on its card. Its time cannot be changed. The nightly job also picks up time whose cost or bill rate was changed directly on a timesheet split. Saving a rate change does not refresh the project on its own.

**Note:** If **Disable New Time Rollup Batch Process** is checked in **Setup > Custom Settings > Klient Trigger Settings**, the nightly job only marks the changed projects with **Sync Time Rollup** and does not recalculate them. The job still completes with no errors and no totals change; the only visible sign is **Sync Time Rollup** left checked on the project. Run **Recalculate Hours** on those projects instead.

See [Batched Time Rollups with Scheduler](https://krowsoftware.my.site.com/customer/s/article/batched-time-rollups-with-scheduler) and [Time Rollup - Nightly Reconciliation Job - Release Notes - 51.11](https://krowsoftware.my.site.com/customer/s/article/time-rollup-nightly-reconciliation-job-release-notes-51-11).
