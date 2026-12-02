---
title: "Time Rollup - Nightly Reconciliation Job - Release Notes - 51.11"
type: "Release Notes"
feature: "Time Rollup"
category: "Time & Expense"
published: "2026-08-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AuP7KAK"
keywords: "time rollup, nightly reconciliation, scheduled job, Klient Utilities, batched time rollups, project hours sync, Salesforce PSA time tracking"
---

# Time Rollup - Nightly Reconciliation Job - Release Notes - 51.11

> An optional nightly job re-checks time rollups on projects and tasks, catching any the live update and the 15-minute scheduler missed. Enable it from Klient Utilities.

*Release Notes · [Time Rollup](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AuP7KAK)*

---

Release 51.11 — Update

# Time Rollup: Nightly Reconciliation Job

If you run time rollups on a schedule, an optional nightly job now re-checks your projects and picks up any whose hours drifted out of date — catching the ones a failed batch or an interrupted job run would previously have left behind.

- A new **Scheduled** tab on the **Klient Utilities** page shows whether the nightly job is active and when it next runs.
- **Enable nightly job** turns it on; it then runs every night at 2:00 AM in your org's timezone. You can disable it again from the same tab.
- The job only reprocesses projects whose logged time has changed since their last rollup, so nightly runs stay light on larger orgs.

**Where it appears:** open the **Klient Utilities** page and select the new **Scheduled** tab, alongside **Batch Process**, **One Time Setup/Package Update Jobs**, and **Missing Splits**. The highlighted areas below are new in this release — the tab itself, and the status line that reports the next run once the job is enabled.

![The Klient Utilities page in Salesforce showing the new Scheduled tab in two states. Before enabling: the Scheduled tab is outlined and labelled New in 51.11, the Nightly Time Rollup Reconciliation row reads Status Not scheduled with an Enable nightly job button. After enabling: the status reads Scheduled, next run 8/21/2026, 2:00 AM, and the button becomes Disable.](https://klient.com/wp-content/uploads/2026/08/klient-utilities-scheduled-tab-51-11-scaled.png)

#### 🚨 Upgrade Considerations 🚨

- **The nightly job is off after upgrading — an administrator has to enable it.** Open the **Klient Utilities** page, go to the **Scheduled** tab, and click **Enable nightly job**. The status changes to show the next run time.
- **Enable it if you already use scheduled time rollups.** It is a safety net for that setup, so it is worth turning on wherever rollups run on a schedule rather than in live mode. Orgs using live time rollups do not need it.
- **Nothing else changes.** Your existing rollup schedule keeps running exactly as it does today, and no hours are recalculated until you enable the job.

*Release 51.11 — August 20, 2026*
