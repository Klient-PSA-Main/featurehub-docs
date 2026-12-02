---
title: "Resource Utilization - eLearning"
type: "eLearning"
feature: "Resource Utilization"
category: "Resource Management"
published: "2026-10-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MULKA2"
keywords: "resource utilization training, utilization eLearning, PSA utilization course, billable utilization training"
---

# Resource Utilization - eLearning

> Interactive course on Resource Utilization: the billable, planned, hard and scheduled percentages and when each applies, the eight inputs that feed them, weekly versus monthly granularity, where utilization is surfaced, 

*eLearning · [Resource Utilization](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MULKA2)*

---

Utilization answers one question — how much of someone's available time is actually being used, and how much of that is billable. Klient PSA calculates it for you, stores it, and surfaces it in several places.

The subtlety is that there is no single "utilization" number. There are several, they answer different questions, and knowing which one you are looking at is most of the skill.

## In this course you'll learn

- What utilization is measured against, and the two records that store it
- The different utilization percentages and when each one is the right one
- Where the inputs come from — and why PTO is a choice, not a given
- Where you can see utilization day to day
- How it gets calculated, and what to do when the numbers look stale

## What Gets Measured, and Where It Lives

Utilization is a ratio: hours used against hours available. "Available" comes from the person's work schedule, so it already accounts for how much they are actually expected to work.

Klient PSA stores the results in two places, and they answer different questions:

#### Resource Utilization

Utilization **per person**, per period. This is what you look at to answer "how busy is this consultant?"

#### Project Assignment Utilization

Utilization **per project assignment**. This answers "how much of this person's time is this project consuming?" — the same hours, sliced by project rather than by person.

Both are calculated records rather than things you type. That matters: if a number looks wrong, the fix is usually to correct an input or re-run a calculation, not to edit the utilization record.

## The Different Utilization Numbers

Several percentages are maintained side by side. Reading the wrong one is the most common mistake with this feature.

![A Resource Utilization record showing billable utilization, planned utilization, work week hours and target utilization fields side by side.](https://klient.com/wp-content/uploads/2026/07/resource-utilization-record-detail-fields.png)

#### Billable and Non-Billable Utilization %

The split that matters commercially. **Billable** is the share of available time spent on work a client pays for; **non-billable** is the rest of the productive time — internal work, admin, enablement.

A person can be extremely busy and have low billable utilization. Those are different problems and the two figures are what tell them apart.

#### Billable Utilization Including PTO

The same billable figure, but with paid time off treated as part of the picture rather than removed from it.

This exists because organizations genuinely disagree about whether a week's holiday should depress someone's utilization. Both views are legitimate — what matters is that everyone reads the same one when comparing people.

#### Planned Utilization % — and its two variants

**Planned** is forward-looking: how much of someone's upcoming availability is already committed.

Two stricter variants exist. **Planned — Hard** counts only firm commitments, excluding soft bookings. **Planned — w/o Pipeline** excludes pipeline work that has not been won yet.

Use the strict variants when you are deciding whether you can genuinely staff something. The headline planned figure can look reassuring precisely because it includes work that may never land.

#### Scheduled Utilization %

Based on task assignment schedules — what has actually been scheduled at task level, rather than what was planned at assignment level.

### Weekly or monthly

![The Resource Utilization list view showing billable utilization percentage, planned hours and work week hours for several resources.](https://klient.com/wp-content/uploads/2026/07/resource-utilization-list-view-monthly-records.png)

Utilization is maintained at both **weekly** and **monthly** granularity, and it can be viewed **by resource** or **by project**. A number that seems wrong is quite often the right number at the other granularity — check which one you are reading before investigating further.

## Where the Numbers Come From

Utilization is only as good as its inputs. Eight sources feed it.

- **Work schedule** — defines available hours. This is the denominator; if it is wrong, every percentage is wrong.
- **Timesheet actuals** — what was really logged.
- **Project assignment schedules** — planned hours.
- **Task assignment schedules** — scheduled hours.
- **Time off** and **holiday hours** — non-working time.
- **Soft booked hours** — tentative commitments, which the "Hard" variant excludes.
- **Pipeline hours** — unwon work, which the "w/o Pipeline" variant excludes.

Time off types can be configured to count toward utilization or not, and that decision is made during onboarding — which is why two orgs with identical timesheets can report different utilization.

## Where You Actually See It

- **My Timesheets utilization widget** — your own figure while you fill your week, so you can course-correct rather than discover it later.
- **Resource Planner utilization view** — utilization across the team while you plan, which is where over- and under-loading becomes obvious.
- **Pre-built reports** — ready-made reporting for management views.
- **The Resource Utilization record page** — the underlying record, for when you need to see exactly what was calculated for a period.

Two Snap Workspace utilization views — a dedicated utilization chart and a heatmap utilization metric — are **marked Coming Soon** and are not available yet. If you are looking for utilization inside Snap Workspace today, use the Resource Heatmap and read its cell tooltips instead.

## Calculation, and Fixing Stale Numbers

![The Klient Configuration custom setting showing the Create Resource Utilization by Month, by Week and by Project checkboxes.](https://klient.com/wp-content/uploads/2026/07/klient-configuration-utilization-mode-options.png)

Utilization is produced by scheduled batch jobs rather than recalculated live on every change. That is why a number can lag reality, and knowing the tools is what turns "the data is wrong" into a two-minute fix.

#### The scheduled jobs

There are three: a **partial** resource utilization scheduler for routine incremental updates, a **full** one for complete rebuilds, and a separate scheduler for **project assignment** utilization.

Partial is the everyday job. Full is heavier and exists for when the data needs rebuilding from scratch.

#### Klient Utilities — the manual levers

Utilities offers **Recalculate Utilization for All Resources**, **Recalculate PA Utilization for All Projects**, and **Delete All RU Records**.

The recalculations are the usual answer to stale figures after a bulk data change. Deleting all records is a genuinely destructive reset — reach for a recalculation first.

#### Run Utilization on a single record

A record-level button re-runs the calculation for one record. When one person's figure looks wrong, this is far better than a global rebuild.

#### Switches that change what is counted

Configuration can disable the utilization trigger, hide the utilization display on the timesheet, and hide the planner utilization view per user. **Include PTO in Utilization** is also a per-user setting.

At the data level, a project can be marked to include in utilization, a resource can be excluded from it, and utilization start and end dates can be set on a project resource. Those dates belong to the person, not to one project: they apply across every project and usually mark when someone joined or left the company. They also decide which holiday dates are created in that person's timesheet.

You are deciding whether a consultant has capacity for new work. Which planned figure is safest to rely on?

- Planned Utilization %, because it is the headline number
- Planned Utilization % — Hard, or w/o Pipeline, because they exclude soft bookings and unwon pipeline
- Billable Utilization %, because only billable work counts
- Scheduled Utilization %, because it comes from task schedules

The headline planned figure includes soft bookings and pipeline — work that may never happen. It can look comfortingly full while the person is genuinely free. The Hard and w/o Pipeline variants strip that out, which is exactly what you want when committing someone to real work.

Whether PTO counts toward utilization is fixed by the product and cannot be changed.

- True
- False

False. There is a dedicated Billable Utilization Including PTO figure, **Include PTO in Utilization** is a per-user setting, and time off types can be configured to count or not. Organizations genuinely disagree on this — what matters is that everyone compares like with like.

After a bulk data correction, one resource's utilization still looks wrong. What is the proportionate fix?

- Delete All RU Records and let the schedulers rebuild everything
- Use the record-level Run Utilization button to recalculate that one record
- Edit the utilization percentage on the record directly
- Disable the resource utilization trigger

Utilization records are calculated, not typed, so editing them directly is not the fix. Start at the smallest scope: the record-level Run Utilization button. Escalate to a Klient Utilities recalculation if it is widespread — and treat Delete All RU Records as a last resort, since it is genuinely destructive.

Everyone's utilization is suddenly far higher than expected, across the board. Which input would you check first?

- The work schedule — it defines available hours, so it is the denominator for every percentage
- Pipeline hours
- Soft booked hours
- The Resource Planner utilization view settings

Available hours come from the work schedule. If that denominator is wrong — too few hours per week, say — every utilization percentage inflates at once. An org-wide shift in the same direction points at a shared input, and the work schedule is the most shared of them all.

Where can you see utilization today? Select all that apply.

- The My Timesheets utilization widget
- The Resource Planner utilization view
- Pre-built Resource Utilization reports
- The Resource Utilization record page
- The dedicated Snap Workspace utilization chart

The Snap Workspace utilization view and its heatmap utilization metric are both marked Coming Soon and are not available yet — the percent icon in Snap Workspace is greyed out. For utilization inside Snap Workspace today, hover a Resource Heatmap cell, which shows Utilization % in its tooltip.
