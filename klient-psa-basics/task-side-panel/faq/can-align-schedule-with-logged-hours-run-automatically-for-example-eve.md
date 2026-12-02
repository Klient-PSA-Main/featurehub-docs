---
title: "Can Align Schedule with Logged Hours run automatically, for example every week on all active projects?"
type: "FAQ"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-10-07"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cFNp0AM"
keywords: "align schedule with logged hours, automate align schedule, schedule weekly, flow align schedule, remove unworked hours, scheduled hours logged hours, clear future schedule"
---

# Can Align Schedule with Logged Hours run automatically, for example every week on all active projects?

> There is no built-in schedule for Align Schedule with Logged Hours: you run it yourself for a project, several projects or a single task.

*FAQ · [Task Side Panel](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cFNp0AM)*

---

## Question

Can Align Schedule with Logged Hours run automatically, for example every week on all active projects?

## Answer

There is no built-in schedule for **Align Schedule with Logged Hours**: you run it yourself for a project, several projects or a single task.

The action sets each day's scheduled hours to the hours actually logged that day. Days with no logged time are set to 0, and days with more time logged than scheduled are raised to the logged amount. The **Clear From** and **Clear Until** dates default to the project's full assignment period, which includes future weeks where no time has been logged yet, so a run with the default dates clears all future scheduled hours. The change cannot be undone. The packaged flow **Align Schedule with Logged Hours** behaves the same way and has no date inputs, so scheduling it clears future hours on every run (see [Does Klient PSA include any Salesforce Flows?](https://krowsoftware.my.site.com/customer/s/article/klient-psa-packaged-salesforce-flows)).

To keep future plans intact, run it manually and set **Clear Until** to a day that has already passed, such as yesterday:

- **One project:** on the project record, click **Align Schedule with Logged Hours**, set **Clear From** and **Clear Until**, and click **Save**.
- **Several projects:** in the **Klient Projects** list view, select the projects, click **Align Schedule with Logged Hours**, and set the same date range.
- **One task:** in the Task Side Panel, on the **Schedule** tab, use **Align Sch with Logged**.

For example, on a Monday, set **Clear From** to the previous Monday and **Clear Until** to yesterday: last week's scheduled hours then match the hours logged, and the schedule from today onward stays as planned.

Question: Can Align Schedule with Logged Hours run automatically, for example every week on all active projects? Answer:

There is no built-in schedule for **Align Schedule with Logged Hours**: you run it yourself for a project, several projects or a single task.

The action sets each day's scheduled hours to the hours actually logged that day. Days with no logged time are set to 0, and days with more time logged than scheduled are raised to the logged amount. The **Clear From** and **Clear Until** dates default to the project's full assignment period, which includes future weeks where no time has been logged yet, so a run with the default dates clears all future scheduled hours. The change cannot be undone. The packaged flow **Align Schedule with Logged Hours** behaves the same way and has no date inputs, so scheduling it clears future hours on every run (see [Does Klient PSA include any Salesforce Flows?](https://krowsoftware.my.site.com/customer/s/article/klient-psa-packaged-salesforce-flows)).

To keep future plans intact, run it manually and set **Clear Until** to a day that has already passed, such as yesterday:

- **One project:** on the project record, click **Align Schedule with Logged Hours**, set **Clear From** and **Clear Until**, and click **Save**.
- **Several projects:** in the **Klient Projects** list view, select the projects, click **Align Schedule with Logged Hours**, and set the same date range.
- **One task:** in the Task Side Panel, on the **Schedule** tab, use **Align Sch with Logged**.

For example, on a Monday, set **Clear From** to the previous Monday and **Clear Until** to yesterday: last week's scheduled hours then match the hours logged, and the schedule from today onward stays as planned.
