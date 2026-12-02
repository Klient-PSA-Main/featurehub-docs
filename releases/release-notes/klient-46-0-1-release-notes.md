---
title: "Klient 46.0.1 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKjOCAW"
keywords: ""
---

# Klient 46.0.1 Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKjOCAW)*

---

##### Table Of Contents

- [New Features](#aJHACA4DqEN)

  - [Project Resource Start Date and End Date](#aJHACAkr2TC)

    - [Added Elements](#aJHACAHSpVd)

  -

    - [Learn More](#aJHACAZjbzi)

  - [Enhancements](#aJHACAjxkTb)

    - [Resource Planner and Project Resource Plan Enhancements](#aJHACAq7jHI)
    - [Other Enhancements](#aJHACAThYKP)

  - [How to Upgrade](#aJHACA0zCYG)

---

# Klient 46.0.1 Release Notes

The following Release Notes introduce the new features, enhancements, and bug fixes made available since Klient v45.0.1, including new fields for the Project Resource object and a new Invoice generation API.

---

# New Features

## Project Resource Start Date and End Date

In order to increase the accuracy of Resource Utilization (RU) and Project Assignment Utilization (PAU), we added the **Utilization Start Date** and **Utilization End Date** fields to the **Project Resource** object, designed to indicate the first and last day of the Project Resource's employment.

  - When a Utilization Start Date or End Date is entered for a Project Resource, the **workweek hours** for RU and PAU records will exclude any time outside those dates.

    - For example, If a Project Resource's Start Date is marked as Tuesday, November 15th, the RU and PAU records for November will only include the working hours between November 15th and November 30th in their calculations.

  - **RU and PAU records** will not be created for dates before the Start Date or after the End Date.
  - **Holiday Timesheets** will not be created for Holiday Dates before the Start Date or after the End Date.

This new feature prevents the unnecessary creation of RU and PAU records outside the employment date range of a Project Resource. However, RUs, PAUs and Holiday Timesheets that had already been created before the Utilization Start Date and/or End Date were added to a Project Resource will not be deleted automatically if they are outside the date range. Existing RU and PAU records will be automatically adjusted to reflect the employment date range of the Project Resource the next time the Resource Utilization calculation is run.

> **Note:** Users must be added to the Klient Admin Permission Set Group to view or edit the Utilization Start Date and End Utilization Date fields.

###
Added Elements

This feature introduces new elements that must be added to the proper **page layout**, as described below. [Click here](https://krowsoftware.my.site.com/customer/s/article/Add-a-Field-to-a-Page-Layout) for detailed instructions.

|  | A | B | C | D |
| --- | --- | --- | --- | --- |
| 1 | **Object Name** | **Element Type** | **Element Name** | **Position in Page Layout** |
| 2 | Project Resource | Field | Utilization Start Date | Project Resource Detail |
| 3 | Project Resource | Field | Utilization End Date | Project Resource Detail |

##
Invoice Generation API

It is now possible to create Invoice records automatically through a custom flow or button thanks to Klient's new **Invoice Generation APIs**.

The **GenerateInvoiceAPI** Apex Action allows you to automatically generate a new Invoice from given parameters like Klient Project and date range.

  - If only one record matches the given parameters, the Apex Action returns the ID of the newly created Invoice record.
  - If multiple records are found for the given parameters, the Apex Action runs asynchronously and its results are sent by email once the batched process is complete.

###
Learn More

Read our help article on the [GenerateInvoiceAPI](/articles/Knowledge/Generate-Invoice-API) Apex Action for more details.

---

# Enhancements

## Resource Planner and Project Resource Plan Enhancements

  - When a **Project Assignment’s Status** is updated from the Klient Project Resource Plan, the related **Project Assignment Schedule’s Status** is now automatically updated accordingly.
  - The Resource Planner now enforces **sharing and visibility settings**. Users must be able to view a Klient Project record in order for the Project to show in the Resource Planner.
  - In the Resource Planner, it is now possible to **drag and drop** the hours to a different month to quickly modify the schedule.

##
Other Enhancements

  - When **recurring Klient Tasks** are created from the Workspace (Repeat tab of the Task Panel), Task Assignment Schedules of the initial Klient Task are now copied over to the repeat Klient Tasks along with the Task Assignments.
  - Moreover, **Recurring Klient Tasks** created from the Workspace (Repeat tab of the Task Panel) can now be scheduled to occur on a specific day (e.g. the first Monday of the month) or date (e.g. on the 15th day of the month).
  - Users in the** Klient User** and **Klient User No Currency** Permission Set Groups can now approve Timesheets from the **Timesheet Approval** page when they are the owner of the related Klient Project.
  - We edited the **Klient Execution And Delivery User No Currency** Permisison Set so that users added to this set are able to approve Time Off if they are Approvers within an approval process.

---

# How to Upgrade

Read [How to Upgrade Klient to a New Release](/articles/Knowledge/How-to-Update-Klient-to-a-New-Release) for detailed instructions on how to upgrade to the latest Klient version.
