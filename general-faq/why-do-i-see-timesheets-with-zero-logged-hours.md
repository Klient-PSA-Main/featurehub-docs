---
title: "Why do I see Timesheets with zero logged hours?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIdHCAW"
keywords: "empty timesheets, zero hour timesheet records, blank timesheets, timesheet with no hours, leftover timesheet after deleting time, timesheet detail vs split, time off rejected timesheet, orphan timesheet records, why blank timesheets exist, timesheet object structure, deleted time entries, zero hour timesheet not on approval tab, timesheet approval tab missing timesheets, change approval entry criteria, approve empty timesheet"
---

# Why do I see Timesheets with zero logged hours?

> There are a few scenarios that can lead to zero hours Timesheets. It can happen when a user logs time and later deletes those time entries, or when they fill a Time Off request that is later rejected or deleted. In Klien

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIdHCAW)*

---

## Question

Why do I see Timesheets with zero logged hours?

## Answer

There are a few scenarios that can lead to zero hours Timesheets. It can happen when a user logs time and later deletes those time entries, or when they fill a Time Off request that is later rejected or deleted.

In Klient, Timesheets are made up of 3 objects:

- **Timesheet: **One per week, for each Project Resource and Klient Project. In case of time off requests, Timesheets are also created, but not linked to any project.
- **Timesheet Detail:** Linked to a Timesheet record; they cannot exist on their own. There is one per week, for each Project Resource and Klient Project, with the addition of the task information. Timesheet Details are the rows you see on My Timesheets tab, meaning that you will have multiple Timesheet Details records under the same Timesheet if the resource logs time on multiple Klient Tasks within a Klient Project.
- **Timesheet Splits:** Linked to a Timesheet Details record; they cannot exist on their own. Timesheet Splits introduce the notion of date as they correspond to the daily cells you see on My Timesheets tab. This means that you will have multiple Timesheet Split records under the same Timesheet Detail record if the resource logs time against a Klient Task multiple times in a given week.

When a user logs time, Klient creates all the necessary records on those 3 objects. If the user later deletes time entries or an entire row on My Timesheets, Klient deletes the corresponding Timesheet Split and Timesheet Detail records but does not delete the Timesheet record, even though that Timesheet record might no longer be related to any actual logged hours.

When a Time Off request is approved, Klient also creates corresponding Timesheets, Timesheet Details and Timesheet Splits. If that Time Off is later rejected or deleted, Klient deletes the matching Timesheet Detail and Timesheet Split records, but leaves the parent Timesheet record in the system. This explains why you can sometimes find zero-hour Timesheet records.

The My Timesheets interface relies on Timesheet Detail records to display data (remember: one row on My Timesheets = one Timesheet Detail record). This explains why empty Timesheets do not show on My Timesheets tab, but can be found when looking at all the Timesheets under a project, or related to a resource, or on the Timesheets records tab, for example.

Finally, keep in mind that Approval processes are typically running at the Timesheet level, where a project owner gets to approve the hours entered by a resource on a Klient Project, whether the resource logged time on one or several Klient Tasks in the project. When an Approval process contains entry criteria to only process Timesheets where Hours > 0, empty Timesheets remain in the system as Submitted Timesheets and never get approved. The same can be true with Time Off related timesheets if there is no approval process handling those timesheets that are not related to any project. Since they are not directed to an approver and are not actively pending any approval, they will remain unapproved. On the other hand, when an Approval process does not include any entry criteria related to hours, approvers could see and approve zero-hour Timesheets.

If your Timesheet Approval tab approves by split (**Mass Timesheet Approval By Split** is ticked in Klient Configuration), zero-hour Timesheets never appear on that tab, even when your approval process lets them in. In that mode the tab lists Timesheet Splits, and an empty Timesheet has none. An approver can still approve one from the Timesheet record itself. When approval by split is off, the tab lists whole Timesheets, including zero-hour ones.

To change which Timesheets enter an approval process, go to **Setup > Process Automation > Approval Processes**, choose **Timesheet** under **Manage Approval Processes For**, open the process, and click **Edit** next to **Entry Criteria**.
