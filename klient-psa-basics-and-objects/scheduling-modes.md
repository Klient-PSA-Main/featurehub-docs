---
title: "Scheduling Modes"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000006ILKAY"
keywords: "scheduling modes, fixed effort, fixed duration, percent actual workday, manual scheduling, how hours spread, allocate hours over duration, default scheduling mode, task scheduling mode, distribute work hours, planning mode, spread hours across dates, scheduled hours blank, hours disappear, hours reset to zero, cannot enter scheduled hours"
---

# Scheduling Modes

> Find out more about Klient's different Scheduling Modes and how they can help you manage your employees' schedule and workload according to your needs.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000006ILKAY)*

---

##### Table Of Contents

- [Overview](#MRMACARfa9k)
- [Prerequisites](#MRMACAfTEN7)

  - [Required Version](#MRMACAHRQVY)
  - [Upgrade Considerations](#MRMACAjzFVk)
  - [User Permissions](#MRMACAxgUfH)
  - [Custom Settings](#MRMACAba54A)
  - [Existing Data](#MRMACAm3GS5)

- [Set a Scheduling Mode](#MRMACAQ0d5z)

  - [Set a default Scheduling Mode for a Project](#MRMACADS2Cq)
  - [Set the Scheduling Mode from the Task Side Panel](#MRMACAA3ZfT)
  - [Set the Scheduling Mode from a Task’s Details](#MRMACAJjzzy)

- [Available Scheduling Modes](#MRMACAgOhzu)

  - [Good to know](#MRMACAhbE7Y)
  - [Normal](#MRMACAAJ9PZ)

    - [Example](#MRMACAhKgHE)

  - [Fixed Effort](#MRMACAOFqpE)

    - [Example](#MRMACArf7tc)

  - [Fixed Duration](#MRMACAADjLV)

    - [Example](#MRMACAFwJuZ)

  - [% Actual Workday](#MRMACA2vqQA)

    - [Example](#MRMACAOxNOW)

  - [Manual](#MRMACA6Nawc)

---

# Scheduling Modes

# Overview

One of Klient’s biggest assets is its powerful planning features. The platform provides you with an array of tools designed to help you manage your employees’ schedules with accuracy while giving you the flexibility to do things your way.

As a project manager, you need to make sure your resources know what to work on next. This is why we put **scheduling modes** at the core of Klient’s project planning capabilities. They offer various ways for you to allocate work hours over the duration of a project based on your team’s availability.

Scheduling modes can have an impact on your entire project’s timeline, which is why it is important to make the right choice. In this article, we will explore the different scheduling modes available in Klient and how they can help you manage your projects effortlessly.

# Prerequisites

## Required Version

This feature is available on all Klient versions. However, some elements presented in this article may not be available on versions prior to **Klient v48.8**. See the **Notes for earlier Klient versions** below for more details.

​

## Upgrade Considerations

Before using this feature, customers migrating from an earlier version of Klient should take the following actions:

- The **% Actual Workday** scheduling mode was introduced in **Klient v44**. If your initial installation was performed on an earlier version, a system administrator may need to add `% Actual Workday` to the picklist fields listed below. [Click here](https://krowsoftware.my.site.com/customer/s/article/Update-the-Picklist-Values-of-a-Field) for detailed instructions.

  - The **Default Scheduling Mode** field of the **Klient Project** object
  - The **Scheduling Mode** field of the **Klient Task** object

- The **Manual** scheduling mode was introduced in **Klient v48.8**. If your initial installation was performed on an earlier version, a system administrator may need to add `Manual` to the picklist fields listed below. [Click here](https://krowsoftware.my.site.com/customer/s/article/Update-the-Picklist-Values-of-a-Field) for detailed instructions.

  - The **Default Scheduling Mode** field of the **Klient Project** object
  - The **Scheduling Mode** field of the **Klient Task** object

## User Permissions

To define a scheduling mode for a Klient Task, users need to be added to one of the following Permission Set Groups:

- Klient Admin
- Klient User
- Klient User No Currency

## Custom Settings

The following **Klient Configuration** custom settings can have an impact on the behavior of scheduling modes:

- **Disable Resource Rescheduling:** If checked, Task Assignments are not automatically updated when a change is made to the related Klient Task.
- **Disable Task Scheduling:** If checked, the Estimated Hours of a Klient Task are not automatically scheduled to Project Resources when they are assigned to the task. In this case, hours must be assigned manually regardless of the selected scheduling mode.

​

The following **Klient User Configuration** custom setting can also have an impact on the behavior of scheduling modes:

- **Warn on Over-Scheduling:** If checked, a warning message will display if you attempt to schedule hours that exceed a resource’s availability.

## Existing Data

In order to use scheduling modes, you will need the following data in your Klient system:

- At least one actve **Klient Project**
- At least one active **Klient Task** within that project
- At least one active **Project Resource** with a defined **Work Schedule**

# Set a Scheduling Mode

The scheduling mode determines how work hours are allocated to project resources over the duration of a task. It is established at the **Klient Task** level, after which all Task Assignments created for a task will use the selected scheduling mode.

It is worth noting that scheduling modes only apply to Task Assignments, and *not* Project Assignments. As a result, if you only use Project Assignments to manage your projects, selecting a different scheduling mode will not have any impact on the way hours are allocated to your resources.

There are three ways to set the scheduling mode for a task in Klient:

- Setting a default scheduling mode at the **Klient Project** level
- From the **task side panel** of an individual Klient Task
- From an individual Klient Task’s **record page**

> **Note:** If you do not set a scheduling mode, the **Normal** option will be used by default.

## Set a default Scheduling Mode for a Project

When you set a default scheduling mode for a Klient Project, all Klient Tasks created as part of this project will be using this mode by default.

Here is how you can configure it:

1. Create a new **Klient Project** or open an existing one.

  - Read [Create a Klient Project](https://krowsoftware.my.site.com/customer/s/article/Create-a-Klient-Project) for more information.

2. In the **Details** tab, scroll down to the **Configuration** section.
3. Click the **pencil icon** next to the **Default Scheduling Mode** field and select the desired value.
4. Click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HyUj6&d=%2Fa%2FN3000001GYEs%2FpQD9oLjRxyZfoZfl8uJp4WAhDBvc9XNcEXYRWpuNgCs&asPdf=false)

​

> **Note: **The Default Scheduling Mode will only apply to newly created Tasks. Existing Tasks must be updated manually.

​

## Set the Scheduling Mode from the Task Side Panel

If you need to use a different scheduling mode than the project default for a specific Klient Task, you can edit it manually. Here is how:

1. Create a new **Klient Project** or open an existing one.
2. Open the **Project Workspace** or the **Kanban** to view the project tasks.
3. Create a new Klient Task or select an existing one, then click the **pencil icon** to view the **Task Side Panel**.
4. In the **Schedule** tab, set the **Scheduling Mode** to the desired value.

![Screenshot 2024-07-22 162442.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Hyxuf&d=%2Fa%2FN3000001Gl41%2Fv0FpyfFzH8cdqNPgAiMccS8gAvBFWLop_UnPXPl89FU&asPdf=false)

​

## Set the Scheduling Mode from a Task’s Details

The Scheduling Mode setting of a task is also available directly on the Klient Task record page:

1. Create a new **Klient Task** or open an existing one.
2. In the **Details** tab, scroll down to the **Setup** section.
3. Click the **pencil icon** next to the **Scheduling Mode** field and select the desired value.
4. Click **Save**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000HyxwH&d=%2Fa%2FN3000001Gl5d%2FYS7SYfIFNRqpeZt0xn9gU1IgA_utCmv.lRPob1B6nqQ&asPdf=false)

​

# Available Scheduling Modes

When you assign a task to one or several resources, Klient uses the following data to allocate hours:

- **Task Estimated Hours:** This is the total amount of work hours that will be divided among all assigned resources.
- **Task Start Date** and **Due Date:** Klient uses these dates to determine the task duration and calculate daily hours. Depending on the scheduling mode, the due date may be automatically adjusted to fit the assignees’ availability.
- **Task Scheduling Mode:** This determines the calculation method used to allocate hours, as described in the sections below.
- **Resource Work Schedule:** Hours are assigned based on a resource’s availability, meaning that daily work hours, Time Off, Holidays, and other existing assignments may be taken into account, depending on the selected scheduling mode.

## Good to know

- All assignments under the same Klient Task use the same scheduling mode.

  - If you select the **Manual** scheduling mode, you must use it across the entire Klient Project.

- Typically, assigned hours are NOT recalculated when approved **Time Off**, **Holidays** and other **Task Assignments** are added or removed after the creation of the initial Task Assignment.

  - **Exception:** If you select the **% Actual Workday** scheduling mode, assigned hours are adjusted for new approved Time Off and Holidays, and the assignment schedule is recreated based on the revised availability of the resource.

- Calculated hours are rounded to the **second decimal** (e.g. 5.3328 becomes 5.33).
- You can use the scheduling mode to **group or filter** the information in the Project Kanban and Workspace interfaces.
- When creating a project from a **template**, you cannot override the set **Default Scheduling Mode**. Your new project will always use the value defined in the template, even if you specify a different mode in the project creation form.

​

You will find below a description of the calculations behind each available scheduling mode.

## Normal

The **Normal** scheduling mode is the default option that will be applied if you don’t specify a mode at the task or project level. When this mode is selected, and a Project Resource is assigned, the hours are allocated as follows:

1. If **Estimated Hours** have been specified on the task, these hours are automatically divided evenly and scheduled for each day between the assignment Start and End dates.
2. If the task’s **Estimated Hours** field is blank upon assignment, you must specify either a number of **Hours** or a **percentage **to schedule hours for the resource.

  - If you enter a set number of **Hours**, these hours are divided evenly and scheduled for each day between the assignment Start and End dates. The **%** field is then automatically populated with the value represented by the assigned hours.
  - If you enter a **percentage**, this proportion of the resource’s work schedule is allocated to the task for each day between the assignment Start and End dates. The **Hours** field is then automatically populated with the number of assigned hours.

3. The task **Due Date** does not adjust automatically if the allocated hours and task duration do not allow to respect the resource’s work schedule. In case of overscheduling, a warning message will ask you to confirm the assignment.

### Example

Roxanne Green works **8 hours** per day, Monday through Friday. One week, she is assigned to a task for which no Estimated Hours have been specified. The task duration (based on the Start Date and Due date) is set to **5 days**.

1. Roxanne’s manager sets the **Hours** field to **30**.
2. 30 hours spread evenly over 5 days = **6 hours per day**.
3. 6 daily hours out of a 8 hour work schedule = **75%**.

This means that, between the Start Date and the Due Date, **6 hours** will be booked each day in Roxanne’s schedule.

## Fixed Effort

The **Fixed Effort** scheduling mode was designed to help you determine a task’s **Due Date** based on the effort and the Estimated Hours. It uses the defined **% value** and applies it to the corresponding resource’s work schedule to allocate hours every day until all estimated hours are scheduled. Then, as you add or remove resources, the Due Date adjusts automatically based on the time required to complete the task at the set effort rate.

By default, the **%** value is set to **100** and the hours are allocated accordingly, but you can specify a different percentage for any assigned resource.

> **Note:** With **Fixed Effort**, the hours scheduled for each resource are always calculated from the task’s **Estimated Hours**. Hours typed directly for a resource, for example in the Project Workspace, are recalculated and replaced, and if the task has no Estimated Hours they are reset to 0. To enter each resource’s hours yourself, use the **Normal** scheduling mode instead.

​

> **Note:** Keep in mind that automatically adjusting the due date of a task may also impact the due date of parent tasks as well as predecessors and successors, if any.

### Example

Roxanne Green works **8 hours** per day, Monday through Friday. One week, she is assigned a task estimated at **20 hours**. The task’s Start Date is Monday the 1st, and on this particular week, Thursday is a **scheduled holiday**.

1. Upon assignment creation, Roxanne is scheduled at **100% of her capacity** until all hours are assigned. This means she is scheduled 8 hours on Monday and Tuesday, and 4 hours on Wednesday.

  - 8 hours + 8 hours + 4 hours = **20 total hours**

2. Roxanne’s manager wants her to spend only half of her time on this task. He sets the **%** field to **50** for her Task Assignment.

  - 8 hours capacity x 50% = **4 hours per day**

3. As a result, Roxanne is scheduled **4 hours** per day on this task, meaning she needs **5 days** to complete it.

  - 20 total hours ÷ 4 daily hours = **5 days**

4. Roxanne is not scheduled any hours on Thursday because it is a holiday. Her hours will be spread over Monday, Tuesday, Wednesday, Friday, and the following Monday. Consequently, the **Due Date** of the task is updated to Monday the 8th.

## Fixed Duration

When you select the **Fixed Duration** scheduling mode, the resource’s allocated hours are scheduled evenly across the task’s duration. However, the task’s Due Date does not adjust automatically.

​

> **Note:** When using the Fixed Duration scheduling mode, always verify that the **%** value of your assignments does not exceed **100** to avoid overscheduling.

### Example

Roxanne Green works **8 hours** per day, Monday through Friday. One week, she is assigned a task estimated at **60 hours**. The task’s Start Date is Monday and the Due Date is Friday, meaning the task spans **5 work days**.

1. 60 hours divided equally over 5 days = **12 hours per day**
2. To finish the task by its due date, Roxanne would need to work 12 hours per day, which represents **150%** of her capacity. To avoid overscheduling, her manager decides to assign a second resource, Eva Pink, and allocate her the **20 hours** that exceed Roxanne’s capacity.
3. Roxanne’s workload is reduced to 40 hours divided equally over 5 days = **8 hours per day** (100% capacity).
4. Eva’s 20 hours are divided equally over the same 5 days = **4 hours per day** (50% capacity).

​

## % Actual Workday

> **Note for earlier Klient versions:** This scheduling mode is only available on **Klient v44** and later versions.

​

When you select **% Actual Workday** as a scheduling mode, Klient allocates hours for the tasks using the following method:

1. Calculate, for each day between the Assignment Start Date and Assignment End Date, the actual availability of the resource by subtracting approved **Time Off** and **Holiday **hours from the resource’s work schedule hours.
2. Calculate, for each day between the Assignment Start Date and Assignment End Date, the number of hoursto assign based on the **% Effort** entered on the Task Assignment and the project resource’s actual availability.

> **Note:** If an **approved Time Off** or **Holiday** is added or removed *after* the creation of the Task Assignment, scheduled hours are automatically updated based on the resource’s new availability.

### Example

Roxanne Green works **8 hours** per day, Monday through Friday. One week, she gets a Task Assignment at **50%** of her actual capacity. On this particular week, **Monday is a Holiday** and she is taking **Friday afternoon off**.

1. Monday's actual availability is 8 hours work schedule - 8 hours Holiday = 0 hours actual availability
Hours assigned/scheduled on Monday is 50% of 0 hours of actual availability = 0 hours
2. Tuesday's actual availability is 8 hours work schedule - 0 hours Holiday/Time Off = 8 hours actual availability
Hours assigned/scheduled on Tuesday is 50% of 8 hours of availability = 4 hours
3. Wednesday's actual availability is 8 hours work schedule - 0 hours Holiday/Time Off = 8 hours actual availability
Hours assigned/scheduled on Wednesday is 50% of 8 hours of availability = 4 hours
4. Thursday’s actual availability is 8 hours work schedule - 0 hours Holiday/Time Off = 8 hours actual availability
Hours assigned/scheduled on Thursday is 50% of 8 hours of availability = 4 hours
5. Friday’s actual availability is 8 hours work schedule - 4 hours Time Off = 4 hours actual availability
Hours assigned/scheduled on Friday is 50% of 4 hours of actual availability = 2 hours

Roxane is therefore assigned **14 total hours** to this week-long task.

## Manual

> **Note for earlier Klient versions:** This scheduling mode is only available on **Klient v48.8** and later versions.

​

The **Manual** scheduling mode was designed for users who want to keep control over their resources’ schedules. It ensures that the resource’s scheduled hours and the task’s due dates are not automatically recalculated when other components of the project are updated. As opposed to other scheduling modes, all tasks within a project must use the Manual scheduling mode when the Klient Project’s **Default Scheduling Mode** is set to Manual.

When the Manual scheduling mode is in use, **Hours** and **%** values cannot be specified in the Schedule tab of the Task Side Panel. Scheduling must be done manually through one of the following methods:

- By adding hours directly on the timeline of the **Resource Planner** or the project-level **Resource Plan**
- By entering hours under the appropriate Project Resource when using the Project Workspace in **Assignment View**
- By clicking the calendar icon in the **Schedule** tab of the **Task Side Panel** to edit the Task Assignment

Moreover, task due dates will not be updated, and changes made to other Task Assignments will not affect hours that have been scheduled manually. As a result, project managers should be particularly mindful of project plans and resources’ schedules when using the Manual scheduling mode, because any changes to the project’s timeline will not be automatically reflected in related assignments.

There are a few things to keep in mind when using the Manual scheduling mode with Templates:

- If you clone a project template with Manual as a Default Scheduling Mode, the template’s Klient Tasks and Task Assignments are copied over to your new project, but not its Task Assignment Schedules. This means that no hours are automatically scheduled for assigned resources.
- Any task template is automatically set to the Manual scheduling mode when added to a project that uses the Manual Default Scheduling Mode.
- On the other hand, a task template whose scheduling mode is set to Manual cannot be added to a project that uses any Default Scheduling Mode other than Manual.
