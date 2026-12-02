---
title: "Does Klient PSA include any Salesforce Flows?"
type: "FAQ"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-10-07"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cmd70AA"
keywords: "klient psa salesforce flows, packaged flow, align schedule with logged hours flow, Krow__Align_Schedule_with_Logged_Hours, autolaunched flow, automate align schedule, remove unworked hours, clear future scheduled hours"
---

# Does Klient PSA include any Salesforce Flows?

> Yes, one: an active autolaunched flow, Align Schedule with Logged Hours (Krow__Align_Schedule_with_Logged_Hours).

*FAQ · [Task Side Panel](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cmd70AA)*

---

## Question

Does Klient PSA include any Salesforce Flows?

## Answer

Yes, one. Klient PSA installs an active autolaunched flow, **Align Schedule with Logged Hours** (Krow__Align_Schedule_with_Logged_Hours). It does the same thing as the **Align Schedule with Logged Hours** button: it sets each day's scheduled hours to the hours actually logged that day. It is listed in Setup → Flows and, as a managed flow, can't be edited. The rest of Klient PSA's automation is built into the package code, not delivered as flows.

The flow runs only when it is called. Pass one of its two inputs:

- **projectIds**: a text collection of Klient Project record IDs, to align every task on those projects.
- **taskIds**: a text collection of Klient Task record IDs, to align only those tasks.

It has no date inputs. Each run covers every task's full assignment period, including future weeks where no time has been logged yet, so those future days are set to 0 and the plan is cleared. The change can't be undone. To align past weeks only and keep future plans, use the button with a **Clear Until** date instead (see [Can Align Schedule with Logged Hours run automatically, for example every week on all active projects?](https://krowsoftware.my.site.com/customer/s/article/align-schedule-logged-hours-automatic-weekly)).

The user running the flow needs read access to Task Assignments, Timesheet Splits and Timesheet Details, and edit access to the day fields of Task Assignment Schedules. For example, a flow that passes the IDs of three finished projects in **projectIds** aligns all their tasks in one run; with more than one project, the work runs in the background.

Question: Does Klient PSA include any Salesforce Flows? Answer: Yes, one. Klient PSA installs an active autolaunched flow, Align Schedule with Logged Hours (Krow__Align_Schedule_with_Logged_Hours). It does the same thing as the Align Schedule with Logged Hours button: it sets each day's scheduled hours to the hours actually logged that day. It is listed in Setup → Flows and, as a managed flow, can't be edited. The rest of Klient PSA's automation is built into the package code, not delivered as flows. The flow runs only when it is called. Pass one of its two inputs: - projectIds: a text collection of Klient Project record IDs, to align every task on those projects. - taskIds: a text collection of Klient Task record IDs, to align only those tasks. It has no date inputs. Each run covers every task's full assignment period, including future weeks where no time has been logged yet, so those future days are set to 0 and the plan is cleared. The change can't be undone. To align past weeks only and keep future plans, use the button with a Clear Until date instead (see Can Align Schedule with Logged Hours run automatically, for example every week on all active projects?). The user running the flow needs read access to Task Assignments, Timesheet Splits and Timesheet Details, and edit access to the day fields of Task Assignment Schedules. For example, a flow that passes the IDs of three finished projects in projectIds aligns all their tasks in one run; with more than one project, the work runs in the background.
