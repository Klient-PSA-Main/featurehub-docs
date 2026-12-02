---
title: "Resource Planner - Partial-Day PTO Start and End Time - Release Notes - 51.11"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FiK6KAK"
keywords: "partial day PTO, time off start and end time, resource planner hourly view, half day time off Salesforce, PTO time range, Salesforce resource planning time off"
---

# Resource Planner - Partial-Day PTO Start and End Time - Release Notes - 51.11

> Time Off requests can now specify a Start Time and End Time for partial days, and the Resource Planner Hour View renders that time off across only those hours instead of the whole day.

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FiK6KAK)*

---

Release 51.11 — Update

# Resource Planner: Partial-Day Time Off Now Shows at the Right Hours

**What changed:** A Time Off request can now specify a Start Time and End Time for a partial day, and the Resource Planner **Hour View** shows that time off across only those hours instead of blocking out the entire day.

- Set an optional **Start Time** and **End Time** on a Time Off record to cover part of a day rather than a full one.
- In the Resource Planner **Hour View**, each partial-day time off appears as its own block spanning just its time range, labelled with its hours and time off type.
- Full-day time off — where no times are set — behaves exactly as before, and the **Day**, **Week** and **Month** views are unchanged.

**Where you set it:** open a **Time Off** record. The highlighted **Start Time** and **End Time** fields below are new in this release — they sit in the **IF PARTIAL** section, next to the existing **Hours** field. Leave both blank for a normal full-day request; they must be filled in together, and End Time must be after Start Time.

![Time Off record for a resource. In the IF PARTIAL section, the new Start Time (1:00:00 PM) and End Time (5:00:00 PM) fields are outlined and labelled New in 51.11, below the existing Hours field.](https://klient.com/wp-content/uploads/2026/08/time-off-partial-day-start-end-time-highlighted-51-11.png)

**Where it appears:** in the Resource Planner, pick **Hour View** from the calendar menu and expand a resource to reveal its **Time-Off** row. The highlighted block below is the new partial-day rendering — it covers only 1:00 PM to 5:00 PM and is labelled with its 4 hours. The full-day time off on the row above still spans the whole day, exactly as before.

![Resource Planner Hour View for a single day. One resource's Time-Off block is outlined and labelled New in 51.11, spanning only 13:00 to 17:00 and showing 4.00 hours, while another resource's full-day time off above it still spans the whole day from 08:00 to 23:00 at 8.00 hours.](https://klient.com/wp-content/uploads/2026/08/resource-planner-partial-day-pto-hour-view-highlighted-51-11.png)

#### 🚨 Upgrade Considerations 🚨

- **New fields:** `Krow__Time_Off__c.Krow__Start_Time__c` (Start Time) and `Krow__Time_Off__c.Krow__End_Time__c` (End Time), both optional Time fields, added to the Time Off page layout.
- **New validation rule:** Partial Day Time Range Valid on Time Off — Start Time and End Time must both be set or both be blank, and End Time must be after Start Time.
- **Field-level security:** read/edit on the two new fields is granted in the packaged permission sets (Klient Admin, Klient User, Klient Mini Permission, and the Klient PS1–PS4 Admin / User / User No Currency / Read-Only sets). If your org uses custom permission sets for Time Off, grant access to the two new fields there as well.
- **No behavior change for existing records:** time off created before the upgrade has no Start/End Time and continues to display as full-day. Time off hours and timesheet calculations are unaffected — this changes the planner display only.

**Learn more:** [Resource Planner Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xu9KAA)

*Release 51.11*
