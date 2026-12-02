---
title: "Can I schedule Auto-Sync without running Anonymous Apex?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4S9KAK"
keywords: "Auto-Sync schedule, Scheduled Job, Scheduled Job Status, Every 15 Minutes, Hourly, Run Now, Unschedule All, Klient Jira Sync tab, Klient Jira Sync Admin, no Anonymous Apex"
---

# Can I schedule Auto-Sync without running Anonymous Apex?

> Yes. On the Klient Jira Sync page, open the Scheduled Job tab and click Every 15 Minutes or Hourly; the buttons need the Klient Jira Sync Admin permission set or Modify All Data.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4S9KAK)*

---

## Question

Can I schedule Auto-Sync without running Anonymous Apex?

## Answer

Yes. Open the Klient Jira Sync page, click the Scheduled Job tab, and under Scheduled Job Status click Every 15 Minutes or Hourly; Run Now runs a sync right away and Unschedule All stops the schedule after you confirm. These buttons appear only for users with the Klient Jira Sync Admin permission set or the Modify All Data permission, and Enable Jira Integration must be on; other users see the job status only. To change the frequency, click Unschedule All, then choose the other one. The schedule syncs every project whose Project Auto-Sync is on. If you prefer scripting, a user who can run Anonymous Apex can also start it with:

`Klient_JiraSync.JiraSyncScheduler.scheduleEvery15Minutes();`

**Question:** Can I schedule Auto-Sync without running Anonymous Apex?

**Answer:** Yes. Open the Klient Jira Sync page, click the Scheduled Job tab, and under Scheduled Job Status click Every 15 Minutes or Hourly; Run Now runs a sync right away and Unschedule All stops the schedule after you confirm. These buttons appear only for users with the Klient Jira Sync Admin permission set or the Modify All Data permission, and Enable Jira Integration must be on; other users see the job status only. To change the frequency, click Unschedule All, then choose the other one. The schedule syncs every project whose Project Auto-Sync is on. If you prefer scripting, a user who can run Anonymous Apex can also start it with:

`Klient_JiraSync.JiraSyncScheduler.scheduleEvery15Minutes();`
