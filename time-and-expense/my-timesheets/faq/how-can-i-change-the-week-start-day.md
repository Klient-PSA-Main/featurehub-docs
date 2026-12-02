---
title: "How can I change the week start day?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKi1CAG"
keywords: "week starts monday or sunday, first day of week setting, change work week start, week configuration utility, week start day custom setting, fiscal week start, sunday start timesheet, recalculate after week change, week start saturday, saturday to friday week, timesheet week start any day"
---

# How can I change the week start day?

> Klient weeks can start on Sunday or Monday only.

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKi1CAG)*

---

## Question

How can I set up my Klient environment so that work weeks start on a different weekday?

## Answer

Klient weeks can start on Sunday or Monday only. The setting is **Week Start Day** (Krow__Week_Start_Day__c) in the **Klient Configuration** (Krow__Krow_Configuration__c) custom setting; when it is empty, Klient uses Monday. A system administrator can switch it between Monday and Sunday. Other days, such as Saturday, are not supported: for example, a Saturday-to-Friday week is not supported.

Due to the many impacts of the week start day change, it is **strongly recommended** to first turn on the setting in a partial sandbox and thoroughly review the results before repeating the steps in your production environment.

To change the Week Start Day:

1. Navigate to **Setup**.
2. Look for **Custom Settings** in the Quick Find box.
3. Locate **Klient Configuration** in the list and click **Manage**, then click **Edit**.
4. In the **Week Start Day** field, enter **Sunday** or **Monday**.
5. Click **Save**.

After changing the week start day, you need to run some **Klient Utilities** as follows:

1. In the App Launcher, search for **Klient Utilities**.
2. Go to the **One-Time Setup/Package Update Jobs** tab.
3. Locate **Record Migration[Timesheet] for Week Configuration** and click **Run Now**.

  - A success message will appear at the top of the screen when the Utility starts running.

4. Locate **Record Migration[Project and Task Schedule] for Week Configuration** and click Run Now.

  - A success message will appear at the top of the screen when the Utility starts running.

5. Go to the **Batch Process** tab.
6. Locate **Recalculate Utilization for all Resources** and click **Run Now**.

  - You do not need to enter any parameters in the Resource, Start Date and End Date fields.
  - A confirmation message will appear at the top of the screen. The process may take a few minutes to complete.

7. Locate **Recalculate Project Assignment Utilization for all projects** and click **Run Now**.

  - You do not need to enter any parameters in the Resource, Start Date and End Date fields.
  - A confirmation message will appear at the top of the screen. The process may take a few minutes to complete.

8. Locate **Recalculate Project Forecast** and click **Run Now**.

  - You do not need to enter any parameters in the Resource, Start Date and End Date fields.
  - A confirmation message will appear at the top of the screen. The process may take a few minutes to complete.
