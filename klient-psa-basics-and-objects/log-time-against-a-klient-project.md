---
title: "Log Time Against a Klient Project"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLB3CAO"
keywords: "log time, enter hours timesheet, fill timesheet, my timesheets, billable hours, track time, submit timesheet, timer, log work hours, timesheet entry, record time on task, holidays time off timesheet, add time entry"
---

# Log Time Against a Klient Project

> Fill out your work Timesheet while simultaneously adding your billable time to the customer’s invoice.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLB3CAO)*

---

##### Table Of Contents

- [Overview](#BNBACAtuJop)
- [Prerequisites](#BNBACANANQg)

  - [Required Version](#BNBACAarEZF)
  - [User Permissions](#BNBACATYoZK)
  - [Custom Settings and Field Sets](#BNBACA13Dwv)
  - [Existing Data](#BNBACAC6TAz)

- [Log Time From My Timesheets](#BNBACALxE5c)

  - [Navigation](#BNBACAuB3U6)
  - [Enter Hours in a Timesheet](#BNBACAq58gW)
  - [Submit a Timesheet](#BNBACArVlb7)
  - [Holidays and Time Offs](#BNBACAniie1)

- [Log Time From the Global Action Menu](#BNBACA21xVY)

  - [Using the Timer](#BNBACA31T8U)

- [Related Articles](#BNBACAQFD2l)

---

# Log Time Against a Klient Project

# Overview

Anyone who works as hard as you do needs an easy way to track how they spend their time during the work week. And that is exactly what Klient’s **Timesheets** are for: providing you with an intuitive interface to log your work hours.

There can be many reasons to keep track of the hours you spend on a task. For example, if your project is billable, you need to know how many hours to charge your customer. You might also want to make sure that your team doesn’t go over the amount of time allocated for a task.

The main benefit of Klient’s holistic approach to Timesheets is that not only does it allow your HR staff to oversee and approve your resources’ worked hours, but it also associates hours with the relevant projects, tasks, and assignments. This means that the entire team sees the real-time status of the project in terms of hours and financials.

​Now, let’s have a look at how you can log your worked hours in Klient.

# Prerequisites

## Required Version

This feature is available on all Klient versions.

## User Permissions

To enter time against a Klient Project, Users need to be added to one of the following Permission Set Groups:

- Klient User
- Klient User No Currency
- Klient Admin

## Custom Settings and Field Sets

The following **Timesheet Configuration** custom settings can have an impact on the layout and behavior of **My Timesheets** interface:

- **Allow New Time Entry After Submit:** If checked, new rows can be added to a week after its time has been submitted or approved; the submitted and approved rows themselves stay locked. Otherwise, the **Save**, **Submit**, **Add Row**, **Copy from Previous Week** and **Copy from Schedule** buttons are hidden from **My Timesheets** once every row in the week is submitted or approved.
- **Display Timesheets by Alpha On Load:** If checked, when loading **My Timesheets**, timesheet rows display alphabetically by project name, then by task name.
- **Enable Project Assignment Schedule On TS:** Checking this setting makes the **PAS** and **PAS Component** toggles available on My Timesheets.

  - ***Note:** You can try disabling this setting if you experience slow loading times.*

- **Enable Task Assignment Schedule On TS:** Checking this setting makes the **TAS** and **TAS Component** toggles available on My Timesheets.
- **Enable Comments Mode in My Timesheet: **Checking this setting makes the **Comments box for each day** toggles available on My Timesheets.

The following **Timesheet Detail** field sets have an impact on the layout of My Timesheets interface:

- **Mobile Timesheet Detail Fieldset: **Determines which fields are visible in the Timesheet grid on the mobile version of **My Timesheets**.
- **Timesheet Detail Fieldset:** Determines which fields are visible in the Timesheet grid on **My Timesheets**.

## Existing Data

In order to use Timesheets in Klient, you need access to the following:

- A Project Resource with the **Timesheet User** box checked linked to your User profile.

# Log Time From My Timesheets

**My Timesheets** is a proprietary Klient interface that offers a quick and easy way to log the hours you worked on various Klient Tasks. You can access it by searching `My Timesheets` in the App Launcher:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000G0EUo&d=%2Fa%2FN3000000Q9yv%2FtntHtlgXU3fT9d0wqLxkQrt_U5fjoO08rxQ0GJYVeYA&asPdf=false)

​

## Navigation

My Timesheets interface takes the form of a weekly grid where each row represents a Klient Task for which you are logging hours, and each column is a day of that week. By default, My Timesheets opens on the current week.

![Screenshot 2024-08-05 165033.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000G0HpF&d=%2Fa%2FN3000000QA0X%2FTqURf4sn83401ra5X.L2._B6EBj2sfNFPcDjgbQE_rM&asPdf=false)

> **Note:** The elements presented in this article reflect Klient’s default page layouts. Customizations added by your organization will not be shown here.

​

As illustrated above, the components of My Timesheet are:

A. Timesheet header

B. Date selector

C. Project Resource selector

D. Timesheet grid

E. Component toggles

​

In the **Timesheet header**, you can view data about the total hours and utilization for the currently displayed work week. This data updates automatically as you add hours to your timesheet.

With the **Date Selector**, you can click the arrows or select a date in the field to view a different week:

![65D49A28-7E03-466F-B3C6-5029AC7540DF.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000FzPdf&d=%2Fa%2FN3000000QA29%2Fl49qItIWkdSjidSgiZyPNDVBMpZ_c7w77KH1xhxRgTo&asPdf=false)

​

Next to the date, you can see the name of the Project Resource whose Timesheet you are viewing. By default, you will see your own timesheet. Depending on your role and permissions in your Klient environment, you might be able to use the **Project Resource selector** to view a different resource and edit their Timesheet.

The **Timesheet grid **is the main component of My Timesheet. This is where you enter the hours you worked on projects and tasks. You will learn about the Timesheet grid in the [Enter Hours in a Timesheet](#Enter_hours_Timesheet) section below.

In the bottom left corner, just above the **Save** and **Submit** buttons, your system administrator may have added a custom message containing a warning or instructions:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000G0HsT&d=%2Fa%2FN3000000QA6z%2F93KPTRX.JyA61J6ZuwvmlAs98.JhErjTLvyjbRmHzbo&asPdf=false)

​

In the bottom right corner, under the Timesheet grid, there are 6 **Component toggles** that allow you to hide or display additional information (system administrators can decide to show or hide any of these toggles, so it’s possible you don’t see them all).

Enabling the **Comments mode **toggle displays all timesheet notes so they can easily be reviewed and edited. Project and Task columns become read-only in this mode. Users can only Save, Submit, or recall the Timesheet. New rows cannot be added when the Comments mode is enabled.

![2024-08-05_17-32-52.gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000FzNtp&d=%2Fa%2FN3000000QA8b%2F06EzBF1_rXnlZ7_RJmdZJgovKRNnfGvfXmgkxAmerfU&asPdf=false)

Enabling the **Hide Weekends** toggle hides weekend columns.

![2024-08-05_18-07-14.gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000G0Hu5&d=%2Fa%2FN3000000QAAD%2Fvnsx68uj54wlMc8qwSruCf6I.JIWL_JemT1PC8k304E&asPdf=false)

Enabling the **PAS and TAS toggles** will add two columns to the Timesheet grid:

![ED1314B4-7A50-435A-AF41-2F685CBBE324 (1).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000Cvk5&feoid=00N1P00000A2Spm&refid=0EMN300000BD7F4)

- The **PAS column** indicates the Project Resource’s total scheduled hours this week as per the Project Assignment Schedule related to the selected Klient Project.
- The **TAS column** indicates the Project Resource’s total scheduled hours this week as per the Task Assignment Schedule related to the selected Klient Task.

Enabling the **PAS Component** toggle adds the **My Projects** section underneath the Timesheet grid. In this section, you will see all active Project Assignments for the selected Project Resource, along with scheduled hours.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000G07Zv&d=%2Fa%2FN3000000QABp%2FhYlYVPWQFgpvF.loreBSE_UmFDcD9LYMPwbkPDShiu0&asPdf=false)

Depending on your permissions, you may be able to edit Project Assignments directly from the PAS Component. Any change made here will be reflected in the corresponding **Project Assignment Schedule** records.

The last toggle controls the visibility of the **TAS Component**, which adds a My Tasks section underneath the Timesheet grid. This component presents all the Project Resource’s Task Assignments that include scheduled hours in the selected week. This information is read-only.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000G03ny&d=%2Fa%2FN3000000QADR%2FImUSKITol18GcvCqOhZlj_o2qgPBKTAeJpUfOzfVvhs&asPdf=false)

​

Klient saves the settings of these six toggles, meaning that the next time you access My Timesheets, the page will appear exactly as you previously left it, with the same toggles turned on and off.

​

## [Enter Hours in a Timesheet]

To create a Timesheet entry from the **My Timesheets** tab:

1. In the **Project/Task** column, select the desired **Klient Project** in the drop-down menu.
2. A list of active **Klient Tasks** from the selected project will appear; select the desired task.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Fzsit&d=%2Fa%2FN3000000Q0sQ%2FcQvi1blQbrG0ZBt4r.3fSq9kLBL.ZxQ0LwxxAvgDdz0&asPdf=false)

> **Note:** You cannot log time against **Archived **projects, project marked as **Templates, **and Project Assignments, Task Assignments or Klient Tasks for which **Close Time Entry **is checked. These projects or tasks will not appear in the list. By default, **Completed **tasks are also hidden from the list of tasks shown on My Timesheets.

1. Enter the **number of hours** in the appropriate date cell(s).

  - You must enter minutes as a decimal value, meaning 15 minutes of work must be entered as 0.25 hours, 30 minutes of work must be entered as 0.5 hours, and so on.

2. Click the **speech bubble icon** next to each cell where you are adding hours and add a note about the work you performed. Keep in mind that, depending on your environment’s invoice settings, notes related to **Klient Tasks** could appear on customer invoices.
3. If you want to create additional Timesheet entries, click the **Add Row** button and repeat the steps described above. To delete a row, use the **trash can icon**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000G0I3l&d=%2Fa%2FN3000000QAF3%2F1wuqedspRmGKdft8bfgBZZ7umOChDKcB0A0al8UrYIw&asPdf=false)

​

1. Don’t forget to click **Save** before you navigate away from My Timesheets.

When you make changes to an existing Timesheet, updated cells are highlighted in yellow until you save the changes:

![17866B89-992D-4C0F-9A35-1D7D213B303E.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000G0B5X&d=%2Fa%2FN3000000QAGf%2FM002oIbiGuusQJpMenTmmBfCYx.blwhBL8Qzz5u_NL0&asPdf=false)

​

We recommend you **Save your Timesheet** every time you add a few time entries to avoid losing unsaved information after a page timeout or a connection issue. You will be able to edit or delete your entries after saving them.

It is also worth noting that once a Klient Task is marked as **Completed**, existing saved hours will remain in My Timesheets, but the row will be greyed out and you will not be able to log additional hours against this task. However, this will not prevent you from submitting your Timesheet.

The **Copy From Previous Week** button instantly creates rows for all the Klient Tasks on which you logged time the previous week. This is particularly helpful if you are working on long-term projects; all you need to do afterward is input your hours in the appropriate date cells.

If you click the **Copy From Schedule** button, all the Klient Tasks for which you have assigned hours in this week will instantly be added as new rows in My Timesheets.

## Submit a Timesheet

To submit your Timesheet for approval, click the **Submit** button. All unsaved changes will be saved, and unsubmitted, non-approved rows will be locked for the duration of the submission process.

Your system administrator may have set up a custom validation flow to verify that timesheets meet all internal criteria before they are submitted. In this case, the flow will run automatically when you click **Submit**. If an error message displays, you must make the appropriate corrections to your time entries and submit them again. The Timesheet will only go through the submission process once the validation flow completes successfully.

Once the submission process is complete, submitted rows will have a checkmark icon, their status will be changed to **Submitted** and they will be greyed out:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000FzurA&d=%2Fa%2FN3000000PzjT%2FLLAAmaDmgYu_Nt8TI5.GTh7D8BJ_UIBZHTsKikZrE4k&asPdf=false)

Submitted Timesheet rows can no longer be edited or deleted. However, you can use the **Recall** button to cancel a submission, as long as the Timesheet rows have not yet been approved.

​

> **Note:** While you cannot log new hours against Project Assignments, Task Assignments or Klient Tasks for which **Close Time Entry **is checked, you can still submit existing Time entries that were created and saved before the setting was checked.

​

You can log additional work hours after the Timesheet has been submitted. To log time for an existing Klient Task row after the Timesheet hours have been submitted or approved, simply create a new row and re-select the same project and task.

When you submit a Timesheet, it is automatically sent to the appropriate resource as per the approval process defined by your organization.

## Holidays and Time Offs

Timesheet rows for Holidays and approved Time Offs are considered when calculating worked hours and availability. They also display on My Timesheet at the corresponding date:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000G095P&d=%2Fa%2FN3000000QAJt%2F8MpN_UzmjPhSTHvO8Fb7bspymZQjp04Y0psM_bND0eE&asPdf=false)

Holiday Timesheet rows are taken directly from the **Holiday Schedule** specified on the Project Resource’s Work Schedule.

​

> **Note:** Holiday Schedules are typically created as part of the Onboarding Wizard.

​

**Time Offs** need to be created in the system and approved as per the established process in order to appear on My Timesheets. We will look more closely at Time Offs in the [Request Time Off](https://krowsoftware.my.site.com/customer/s/article/Request-Time-Off) section of this chapter.

Both Holidays and Time Offs appear as greyed-out rows in My Timesheet and cannot be edited or deleted.

# Log Time From the Global Action Menu

You can quickly create a new Timesheet entry using the **Quick Time** tool, accessible from the **Global Action** menu in the top right corner of any Klient page:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000FzVzH&d=%2Fa%2FN3000000PtFq%2FkOZtXlxuVyq.8NC71xey5IzOIf_176go0MDN1K14lUE&asPdf=false)

The Quick Time tool will open as a popup:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000G0IBp&d=%2Fa%2FN3000000QAOj%2FhAgs4N_eANmEkGojJLdMeHIsEUi8wJ6UkdhKJ098TwA&asPdf=false)

​

To create a Timesheet entry from the **Quick Time** popup:

1. Select a Klient Project in the **Project** dropdown menu.
2. Select a Klient Task in the **Task** dropdown menu.
3. Enter the number of hours worked in the **Hours** field.

  1. You must enter minutes as a decimal value, meaning 15 minutes of work must be entered as 0.25 hours, 30 minutes of work must be entered as 0.5 hours, and so on.
  2. If you are using the Timer, this field will auto-fill when you click **Stop**.

4. Verify the **Date** field; the default value is today’s date.
5. Add a **Note** about the work you performed.

  1. Keep in mind that, depending on your environment’s invoice settings, notes related to Klient Tasks could appear on customer invoices.

6. Click **Save**.

Once saved, hours logged from the **Quick Time** popup will appear as new rows in **My Timesheets**.

## Using the Timer

The **Timer** is a useful tool that helps you track the amount of time you spend on a task. Simply click the **Start** button when you start working on a task, then click **Stop** when you are done. The hours tracked by the Timer will be automatically input in the Hours field.

![2A90D915-F4D4-4C77-AC92-3C4A81DF01E6.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000FzjKc&d=%2Fa%2FN3000000PvSw%2FEICWFsSXAsXx7TMjoi6YA8BxVF_YZtI9wfyd8DRy1Hk&asPdf=false)

​

The Timer can start only after you select a Project (and a Task, if your setup requires one), and it does not automatically save time to your Timesheet. When the timer is stopped, it simply transfers its value into the Hours field of the Quick Time popup. You must still check the project, task, and date against which this time should be saved, and click the **Save** button.

​

> **Note:** You can only use **one Timer at a time** in Klient. The Timer runs in your browser, so stop it and save your time before you log out or close the browser; see [How does the built-in timer work in Quick Time Entry?](https://krowsoftware.my.site.com/customer/s/article/quick-time-entry-timer-how-it-works)

# Related Articles

[Timesheet - Object](https://krowsoftware.my.site.com/customer/s/article/Timesheet-Object)

[Mobile Timesheet](https://krowsoftware.my.site.com/customer/s/article/mobile-timesheet)

[Review and Approve Timesheet](https://krowsoftware.my.site.com/customer/s/article/Review-and-Approve-Timesheets)
