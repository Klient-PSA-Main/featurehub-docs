---
title: "Can we require notes on time entry but only for specific projects and tasks?"
type: "FAQ"
feature: ""
category: ""
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LICfCAO"
keywords: "require time notes, mandatory comments timesheet, notes required specific projects, validation rule time comment, force notes on time entry, timesheet notes mandatory, require comment on certain tasks, time comment validation, notes required per task, make notes optional some projects, timesheet comment requirement"
---

# Can we require notes on time entry but only for specific projects and tasks?

> There is no setting to control notes requirements at a project or task level but this is something a validation rule can handle. This can be combined with custom fields you'll add to the Klient Project and/or Klient Task

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LICfCAO)*

---

## Question

Is there a way to require notes when time is logged on My Timesheets, but only for specific projects or tasks?

## Answer

There is no setting to control notes requirements at a project or task level but this is something a validation rule can handle. This can be combined with custom fields you'll add to the Klient Project and/or Klient Task object to let you and your users flag those projects and tasks where notes are required.

Here's an example of what this validation rule would look like:
![2022-07-08_16-59-40.jpg](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000Colp&feoid=00N1P00000A2Sfm&refid=0EM4z00000463tJ)

The example above is a simple formula checking if the time comment notes field is empty (Time Comments, Krow__Time_Comments__c, on the Timesheet Split object) AND a custom checkbox field called "Timesheet Notes Required" is checked for the task where time is being logged. If the formula is true (notes are required but empty) then the following error is shown to the user when the Save button is clicked: "Notes are required on this task" and that specific timesheet row is highlighted in red.

![2022-07-08_17-13-04.jpg](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000Colp&feoid=00N1P00000A2Sfm&refid=0EM4z00000463tO)

IMPORTANT: If Notes were previously set to be required at the organization level, for each an every time entry, make sure to update the following setting.
Setup > Custom Settings > Klient Timesheet Configuration > Notes Required (unchecked unless you want Notes to always be required).
