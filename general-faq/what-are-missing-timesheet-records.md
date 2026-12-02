---
title: "What are Missing Timesheet records?"
type: "FAQ"
feature: ""
category: ""
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJaBCAW"
keywords: "missing timesheets, who hasn't submitted time, find users with no timesheet, generate missing timesheet report, timesheet compliance, schedule missing timesheet job, previous week no timesheet, timesheet not submitted list, run missing timesheets process, chase late timesheets, non compliant resources, partial PTO, time off, partial week, Klient Utility Page, Klient Utilities"
---

# What are Missing Timesheet records?

> The **Missing Timesheets** tab displays information based on the missing timesheets process. This process creates a Missing Timesheet record for each Project Resource whose timesheet hours for the previous week are below

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJaBCAW)*

---

## Question

What are Missing Timesheets and how do I configure a process to generate them?

## Answer

The **Missing Timesheets** tab displays information based on the missing timesheets process.

This process creates a Missing Timesheet record for each Project Resource whose timesheet hours for the previous week are below their expected weekly hours. Expected hours come from the **Total Weekly Expected Hours** field on the Project Resource, or from their Work Schedule when that field is blank. Holidays and approved time off that appear on the timesheet count towards the total, so a resource who took part of the week off and logged the rest is not flagged. If a resource has no expected hours and no Work Schedule, a record is created only when they have no timesheet at all for that week.

**Note:** Before version 51.11.3, the process flagged only resources with no timesheet at all for the week, however many hours they had logged.

For example, if the process runs on a Monday, it will look at the previous week (Monday-Sunday) to find missing timesheets.

A Klient Admin user can run the process manually from **Klient Utilities** (open the App Launcher and search for **Klient Utilities**), or via a weekly scheduled job.
![image001.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000CWnJ&feoid=00N1P00000A2Sfm&refid=0EM4z000006ihqW)
If a user later creates a timesheet, you need to rerun the process to see an updated list of Missing Timesheet records. The Missing Timesheet records are not automatically deleted when resources log time. We recommend using a scheduled job to run the process at a certain interval to keep your reports up to date. Keep in mind, however, that the process only looks at the previous week and does not re-evaluate prior weeks.

To configure this process, follow the instructions detailed in the video below:
[Watch Video](https://h-vd.io/QdanBLYX?)
