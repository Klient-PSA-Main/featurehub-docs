---
title: "💡 My Timesheets - Only Allow Time On Booked Assignments - Release Notes - 51.12"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BKY5KAO"
keywords: "only allow time on booked assignments, booked assignments, task assignment status, soft booked, pipeline assignment, close time entry, closed for time entry, timesheet configuration, my timesheets, time entry restriction, Klient PSA"
---

# 💡 My Timesheets - Only Allow Time On Booked Assignments - Release Notes - 51.12

> You can now stop time being logged against tentative staffing. With Only Allow Time On Booked Assignments on, a Task Assignment accepts time only while its Status is Booked; any other status closes it, and moving it back

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BKY5KAO)*

---

Release 51.12 — Update

# My Timesheets: Only Allow Time On Booked Assignments

You can now stop time being logged against tentative staffing. With **Only Allow Time On Booked Assignments** on, a Task Assignment accepts time only while its **Status** is **Booked**; any other status closes it, and moving it back to **Booked** opens it again.

- **Pipeline**, **Soft Booked** and **Closed** assignments close themselves for time entry, with no per-assignment checkbox to maintain by hand. Hours already logged while the assignment was Booked can still be submitted for approval.
- Closing is no longer one-way — returning an assignment to Booked reopens it from any status, including Closed.
- The rule applies everywhere time is captured: My Timesheets, the timesheet calendar, Quick Time Entry, the task side panel, the mobile timesheet and the Jira app.
- Turning it on doesn't close existing non-Booked assignments straight away; each one closes the next time its **Status** changes.

![Setup Custom Settings page for Klient Timesheet Configuration, with the Only Allow Time On Booked Assignments checkbox highlighted in the Default Organization Level Value field list and shown checked, and the hierarchy table below listing a System Administrator profile-level override and a user-level override.](https://klient.com/wp-content/uploads/2026/09/my-timesheets-a5-only-allow-time-on-booked-assignments-2-scaled.png)

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** to limit time entry to Booked assignments, turn on **Only Allow Time On Booked Assignments** in Setup → Custom Settings → Klient Timesheet Configuration (off by default).

*Learn more: [My Timesheets Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000933VKAQ#feature-7-4)*

*Release 51.12 — October 7, 2026*
