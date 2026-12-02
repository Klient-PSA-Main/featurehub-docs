---
title: "Request Time Off"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLBNCA4"
keywords: "request vacation, book pto, log sick leave, submit absence request, take a day off, enter vacation hours, time off approval, add vacation to calendar, parental leave request, out of office, request leave, schedule time away"
---

# Request Time Off

> Keep your work schedule up to date by adding your time off in the system.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLBNCA4)*

---

##### Table Of Contents

- [Overview](#QBGACAhpqLy)
- [Prerequisites](#QBGACAMJLiu)

  - [Required Version](#QBGACAyQFoV)
  - [User Permissions](#QBGACAGbnsZ)
  - [Existing Data](#QBGACAVBz7L)

- [Submit a Time Off Request](#QBGACAP09pv)

  - [Create a New Time Off](#QBGACAAdEj0)
  - [Submit a Time Off](#QBGACAzny7T)
  - [Time Off and Task Assignments](#QBGACAEehRw)

- [Related Articles](#QBGACAdA9Ru)

---

# Request Time Off

# Overview

In Klient, the **Time Off** object represents a period during which a resource is normally scheduled to work, but is exceptionally absent from work. It can include vacation, sick leave, parental leave, jury duty, or any other form of absence offered by your organization and defined as a Time Off Type in your system.

There are many reasons to log your time off in Klient. Not only does it provide a convenient process for resources to inform their managers of their intent to be absent from work, but it also updates relevant records such as your Timesheets and Resource Utilization, so that your worked hours and availability are always up to date in the system.

Just like Timesheets and Expenses, Time Offs are subject to your manager’s approval in Klient. In this article, you will learn how to create a Time Off request and submit it for approval.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To request Time Off, users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

##
Existing Data

In order to create a Time Off request, you will need the following data in your Klient system:

- A **Project Resource** associated with your User profile

​

# Submit a Time Off Request

Requesting time off in Klient is a two-step process. First, create a new Time Off record, then send it for approval.

## Create a New Time Off

1. In the **App Launcher**, search for `Time Offs`.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogyg4&d=%2Fa%2F4z000000Uube%2FvdMlHG9TSnqCktOQnnMImOQUkVpxQ8pdZk9DsN3jISk&asPdf=false)

​

1. On the Time Off tab, click **New** in the toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogygl&d=%2Fa%2F4z000000Uubj%2Fz4MIbLRgxfa2YDX5QxPRMt5G4H1MwRNVrQPZ6_vnzh0&asPdf=false)

1. In the **Type** field, select the type of time off you are requesting.

  - The values available here are defined by your organization as part of the [Onboarding Wizard](https://klient.force.com/customer/s/article/Onboarding-Wizard).

2. Enter the **Start** and **End Dates** of your Time Off.

  - If your request is for one day or less, enter the same date in both fields.

3. If left blank, the **Project Resource** field will auto-populate with the resource associated with the user creating the record. If you are creating this request for someone else, search and select the appropriate Project Resource.
4. **For requests shorter than one full day:** Enter the number of hours you are requesting in the **Hours** field. Leave this field blank if you are requesting Time Off for one full day or longer.

  - See [Combining Time Off and Holidays](#CombiningTimeOffHolidays) below for more details on partial Time Off.

5. Optionally, add a short description of the time off in the **Note **field.
6. Click **Save**.

You will be taken to your new Time Off details page:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogygq&d=%2Fa%2F4z000000Uubo%2FeSp1Vmdj.5kfqnymVkzSEfHm8IB2BH2OD3SmsUB8iEg&asPdf=false)

In the **Summary** section, you will see the **Total Absence** duration, in days and in hours. The Hours value represents the number of requested hours between the Time Off Start Date and End Date, as per the Project Resource’s Work Schedule. Any non-working days such as weekends and holidays are therefore excluded from this duration.

The Total Absence in days tallies one day for every workable day between the Time Off Start Date and End Date. It is not a calculation of the Total Absense in hours divided by the Work Schedule of the resource. In other words, if you take a day and a half of Time Off, the **Total Absence (Days)** field will display 2.

At the bottom of the details page, you can see a list of **Time Off Splits**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogygv&d=%2Fa%2F4z000000Uubt%2Fa.5WC2RBBqQBQEIpi0oLH9MdS2RTqgYppU9OkLg4uk8&asPdf=false)

Klient creates a separate **Time Off Split** record for each working day during the Time Off period. Once the Time Off request is approved, Time Off Splits are automatically linked to corresponding Timesheet Splits in the Project Resource’s Timesheet.

​

### []Combining Time Off and Holidays

When you combine Time Off with existing **Holiday Dates**, the system optimizes the calculations to avoid any overlap. If you do not enter any value in the **Hours** field when you create the Time Off, the number of hours is calculated as such:

**Work Schedule hours - Holiday Date hours = Time Off hours**

As a result, Time Off Splits are not created for full Holiday Dates appearing on the Project Resource’s Holiday Schedule and occurring within the Time Off period. In the case of **partial Holiday Dates**, only the remainder of the day’s hours will be included in the Time Off split.

**Example:**
Roxanne Green is scheduled to work **8 hours per day**, from Monday to Friday. She has a half-day holiday on **Friday, August 9th**. She decides to create a Time Off request from **Thursday, August 8th** to **Monday, August 12th**.

Here is how the Time Off Splits are created:

- **Thursday August 8th:** 8 Work Schedule hours - 0 Holiday Hours = 8 hours (1 day)
- **Friday August 9th:** 8 Work Schedule hours - 4 Holiday Hours = 4 hours (0.5 day)
- **Saturday August 10th:** 0 Work Schedule hours; no Time Off Split created
- **Sunday August 11th:** 0 Work Schedule hours; no Time Off Split created
- **Monday August 12th:** 8 Work Schedule hours - 0 Holiday Hours = 8 hours (1 day)

Her Time Off request includes **3 Time Off Splits**, for a total of **20 hours** or **2.5 days**.

##
Submit a Time Off

When you are ready, click the **Submit for Approval** button in the toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Ogyh5&d=%2Fa%2F4z000000Uuby%2FAFZSr2YzdjtGEgHDElI85.BDSidwibO4cXogA3MNX0Y&asPdf=false)

The Time Off will be sent to the appropriate resource, as per the approval process defined by your organization. You can see the Approval Status of your Time Off requests from **Time Offs** list view.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OgyhA&d=%2Fa%2F4z000000Uuc3%2FG1fUOodBi0r2sLbQk_Q.orFwKe4fYNODYNN3ILUIuHQ&asPdf=false)

Once a Time Off request is **Approved**, a new row is added to **My Timesheet** at the corresponding dates, with a distinctive palm tree icon:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OgyhF&d=%2Fa%2F4z000000Uuc8%2FiebHWXw_96eH1F8ciqeE0pWeTl3WBT6YJ40.N6itd3s&asPdf=false)

## Time Off and Task Assignments

A Project Resource’s availability takes Time Off into consideration. When scheduling Project Resources on tasks, Klient skips days when the resource is on Time Off. However, for hours that were already scheduled before the Time Off was approved, the behavior depends on the **Scheduling Mode** selected for each Klient Task to which the resource is assigned.

- If a task’s scheduling mode is set to **% Actual Workday**, the resource's scheduled hours are recalculated, taking the Time Off into consideration while still meeting the effort percentage defined on the Task Assignment.
- For all other scheduling modes, Project Resources’ scheduled hours are not recalculated, which could lead to a resource being overallocated. Hours that exceed the resource’s total capacity appear in red in the Resource Planner.

#
Related Articles

[Time Off - Object](https://klient.force.com/customer/s/article/Time-Off-Object)
[Time Off Types - Object](https://krowsoftware.my.site.com/customer/s/article/Time-Off-Types)
[Scheduling Modes](https://klient.force.com/customer/s/article/Scheduling-Modes)
