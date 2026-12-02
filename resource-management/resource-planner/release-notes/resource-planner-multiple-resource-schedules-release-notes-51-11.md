---
title: "🔥💡 Resource Planner - Multiple Resource Schedules - Release Notes - 51.11"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FirxKAC"
keywords: "temporary work schedule change, four day week for a period, seasonal reduced hours, part time for a quarter, phased return from leave, dated schedule override, change hours for a date range, alternate schedule without editing work schedule, week start date renamed to start date, holiday hours override, recalculate resource schedule utility, whats new 51.11 resource planner"
---

# 🔥💡 Resource Planner - Multiple Resource Schedules - Release Notes - 51.11

> A resource keeps one Work Schedule; Resource Schedules are dated overrides that replace it for a specific period, with capacity, availability, utilization, scheduling, timesheets and time off all resolving the correct hours per calendar date.

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FirxKAC)*

---

Release 51.11 — New Feature

# 🔥💡 Resource Planner: Multiple Resource Schedules

**What's new:** A resource still has one Work Schedule. On top of it you can now add **Resource Schedules** — dated overrides that replace the Work Schedule for a specific period and then stop on their own. A four-day week for one quarter, reduced hours for a season, or a phased return from leave is recorded once, and capacity, availability, utilization, scheduling, timesheets and time off all read the correct hours for every calendar date.

## Key capabilities

- **Record a temporary working pattern that ends by itself.** Set Monday-to-Sunday hours over any date range on the Project Resource. Outside the range the Work Schedule governs again, with nothing to undo.
- **Correct hours everywhere, resolved one calendar date at a time.** Planner capacity, availability and utilization, Compare Resources, Resource Requests, task scheduling, Workspace and Gantt, Kanban, project clone and import, Time Off, timesheets, missing-timesheet reminders and utilization records all read the hours that actually apply.
- **See the override before you schedule.** The New Schedule modal and the Edit Task Assignment Schedule popup show a read-only **Existing Resource Schedule for this period** panel listing every schedule covering the dates you picked.
- **Unambiguous by design.** A resource can have as many Resource Schedules as you need, on one condition: their date ranges may not overlap.

![Resource Planner Availability view showing weekly capacity changing from 40 hours to 32 hours to 30 hours as different Resource Schedules apply](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs6-availability-effective-hours.png)

#### The one rule to remember

Inside its date range a Resource Schedule governs each day **completely**. A day left blank is a non-working day — zero hours, not "unspecified, so use the Work Schedule". That is how you record a four-day week: leave Friday blank.

## Where to find it

Open a **Project Resource** record, go to the **Resource Schedules** related list and click **New**. Set **Start Date** and **End Date** — both required, both inclusive, any calendar dates — then enter the hours for each day. Administrators and Resource Managers create and maintain these records; everyone else simply sees the correct hours.

![Resource Schedules related list on a Project Resource showing date-ranged schedules with Start Date, End Date and daily hours: a reduced-hours schedule at 6 hours a day and two four-day weeks with Friday at zero](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs1-project-resource-related-list.png)

#### 🚨 Upgrade Considerations 🚨

- **Two fields were relabelled.** *Week Start Date* is now **Start Date** and *Week End Date* is now **End Date**. The API names are unchanged (`Krow__Week_Start_Date__c`, `Krow__Week_End_Date__c`), so reports, list views and integrations keep working — update training material and custom layouts that use the old labels.
- **Both dates are now required**, and every schedule must have hours on at least one day.
- **A Resource Schedules related list was added** to the packaged Project Resource layout. Add it to any custom Project Resource layout.
- **Recalculation is manual.** Capacity, availability and utilization update immediately; Project and Task Assignment Schedules already generated for those dates are rebuilt only when you run **Recalculate Resource Schedule (Project & Task Assignment Schedules)** on the Utilities page.
- **Review Enable Schedule On Timesheet** before rolling out schedules that span more than one week. The *My Schedule* section of My Timesheets writes to the same Resource Schedule records, and a weekday edit applies to every week the record covers.
- **Resources with no Resource Schedule are unaffected.** Behaviour is unchanged and there is nothing to migrate.

Setup steps, field-level security and troubleshooting are covered in the [Resource Planner Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xvlKAA).

## Known limitations

- The mobile timesheet is not Resource Schedule aware and continues to read the Work Schedule, so it can show different capacity from the desktop for the same dates. Deferred to a later release.
- Overlapping Resource Schedules are not supported, by design. To change part of a range, split it into two adjacent, non-overlapping records.

**Learn more:** [Resource Planner Feature Reference — 9.5 Resource Schedules](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xu9KAA#feature-9-5), which covers worked examples, the full list of affected surfaces, and how to change, split, end or remove a schedule · [Resource Schedule object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B6ZxKAK)

*Release 51.11 — Beta: August 10, 2026*
