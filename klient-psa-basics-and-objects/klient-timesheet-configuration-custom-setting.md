---
title: "Klient Timesheet Configuration Custom Setting"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-12"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA01P000000MMWmSAO"
keywords: "timesheet settings, configure timesheets, my timesheets options, disable account timesheet, billable flag setting, copy previous week, copy from schedule, copy time entries, self approval timesheet, share timesheet with manager, disable milestone, timesheet custom setting fields, mobile timesheet configuration"
---

# Klient Timesheet Configuration Custom Setting

> The Klient Timesheet Configuration custom setting allows you customize how timesheets work in Klient.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA01P000000MMWmSAO)*

---

# Table of Contents

**[How to Configure](#How_to_Configure)**

[Access the Klient Timesheet Configuration Custom Setting](#Access_the_Klient_Timesheet_Configuration_Custom_Setting)
[Description of Fields](#Description_of_Fields)

---

# [How to Configure]

## [Access the Klient Timesheet Configuration Custom Setting]

In order to change how the **My Timesheets** tab and the **Mobile Timesheet** operate, you can adjust the field options available on the **Klient Timesheet Configuration** custom setting.

1. As a **System Administrator**, click the ! icon and click **Setup**.
2. Search for `custom settings` and click **Custom Settings**.
3. Click **Klient Timesheet Configuration**.
4. Click **Manage**.
5. From this view, you can edit either the **Default Organization Level Value** (org-wide defaults) or for specific users and profiles.

## [Description of Fields]

| **Field Name** | **Applies To** | **Description** |
| --- | --- | --- |
| **Account Required** | Desktop and Mobile | If enabled, the **Account** field is required to save a timesheet entry. If **Account Required **is enabled at the same time as** Disable Account**, then **Disable Account** will be ignored. |
| **Allow New Time Entry After Submit** | Desktop and Mobile | If enabled, new timesheets can be added and submitted after timesheets are already submitted and/or approved. |
| **Allow Punch Time Edit** | Desktop | If enabled, punch-in and punch-out fields will be editable on **My Timesheets**. |
| **Allow Timesheet Self Approval** | Desktop | If enabled, a logged-in user will see their name in the resource picklist on the **Timesheet Approval** tab (**Timesheet Mass Approval**) and will be able to approve their own timesheet records. |
| **Assigned Approver Can Edit Record** | Desktop | If enabled, the assigned approver can edit records during the approval process. |
| **Collapse Tasks On Timesheet** | Desktop | If enabled, the task list will show sub-tasks as collapsed by default when selecting **Projects/Tasks** on **My Timesheets**. |
| **Copy Time Entries** | Desktop | If enabled, the hours are copied along with the rows: **Copy From Previous Week** copies the previous week's hours, and **Copy From Schedule** copies the hours from the user's Task Assignment Schedules for that week. If disabled, both buttons on **My Timesheets** add the rows with 0 hours. |
| **Disable Account** | Desktop and Mobile | If enabled, the **Account** field will not show to select an account on **My Timesheets** or the **Mobile Timesheet**. If **Account Required **is enabled at the same time as** Disable Account**, then **Disable Account** will be ignored. |
| **Disable Billable Flag** | Desktop and Mobile | If enabled, the Billable flag will not be displayed on **My Timesheets** or the **Mobile Timesheet**. |
| **Disable Notes** | Desktop and Mobile | If enabled, **Notes icons** will not be available on **My Timesheets** or the **Mobile Timesheet**. |
| **Disable Completed Tasks** | Desktop and Mobile | If enabled, completed tasks will not be available to be selected on **My Timesheets** or the **Mobile Timesheet**. |
| **Disable Milestone** | Desktop and Mobile | If enabled, milestone tasks will not show in the task field. (**Disable Task** should be disabled.) |
| **Disable Project** | Desktop and Mobile | If enabled, the **Project** field will not be displayed for a time entry on the **Mobile Timesheet**. On **My Timesheets**, the **Project/Task** column is replaced with a **Task** column that lists only the tasks with no project that the user is assigned to. |
| **Disable Task Time Assignment Error** | Desktop | If enabled, there will be no error message stating "You are not assigned this task to enter time" if a user attempts to enter time for a task on which they are not assigned in the **My Work**, **My Projects**, or **Klient Projects** tabs. |
| **Disable Task Time Entry** | Desktop | If enabled, the **Time** tab in the right-hand task detail panel will not be available to enter time in the **My Work**, **My Projects**, or **Klient Projects** tabs. |
| **Disable Task** | Desktop and Mobile | If enabled, only milestone-type tasks will show in the task field. (**Disable Milestone** should be disabled.) |
| **Disable Time Approval** | Desktop and Mobile | If enabled, the button to submit for approval will be removed on **My Timesheets **and the **Mobile Timesheet**. |
| **Disable Utilization Display On Timesheet** | Desktop | If enabled, the utilization % fields will not show on **My Timesheets** – only hours will show. |
| **Display Assigned Tasks Only** | Desktop and Mobile | If enabled, only tasks assigned (to an **Owner** or **Contributor**) will be available to enter time against. |
| **Display Task Hours on Timesheet** | Desktop | If enabled, 3 read-only columns (**Task Assignment Scheduled**, **Billable**, and **Variance **for the project resource) will displayed when a task is selected on the **My Timesheets** tab. These values will be updated as time is entered against these tasks. |
| **Display Timesheets By Alpha When Saved** | Desktop | If enabled, when a timesheet is saved on the **My Timesheets** tab, timesheet rows will be displayed in alphabetical order based on the **Project** name. |
| **Enable Comments Mode in My Timesheet.** | Desktop | If enabled, My Timesheet page will show comments box for each day. |
| **Enable Full Week Entry** | Desktop | If enabled, the **My Timesheets** tab will allow for a full week's worth of time to be entered into one cell. |
| **Enable Holiday Time Edit** | Desktop | If enabled, any holiday timesheet entries on the **My Timesheets** tab will be editable, allowing for holiday hours to be edited (updated/overrided). |
| **Enable Max Hour Per Day Limit** | Desktop and Mobile | If enabled, a timesheet entry for any given day will be limited to 24 hours. |
| **Enable Multiple Project Roles** | Desktop | If enabled, a new column named **Project Role** will allow for multiple roles to be chosen from the **My Timesheets** tab. Available roles will be based on the project resource and the various roles they occupy on a particular project (via project assignments). |
| **Enable Project Based Timesheet** | Desktop | If enabled, individual timesheets will be created per project, when saved from **My Timesheets**. This is recommended if **Timesheet Approval** is enabled and the **Project Owner** is the **Approver**. |
| **Enable Project Manager Picklist** | Desktop | If enabled, the resource picklist on **My Timesheets** will include every active project resource with a Project Assignment on a project the currently logged-in user owns (their own Project Assignment on it is marked as the owner, or they are the project's record owner), where the **Timesheet User** field is enabled on the project resource record. It can be enabled together with **Enable Team Picklist**: the picklist then combines both lists. If **Enable Resource Picklist** is also enabled, this narrower list is used instead of every resource. |
| **Enable Project Schedule On Timesheet** | Desktop | If enabled, a user's project schedule will be shown at the bottom of **My Timesheets**. |
| **Enable Project Typeahead** | Desktop | If enabled, Typeahead will be enabled on **My Timesheets**. |
| **Enable Schedule On Timesheet** | Desktop | If enabled, the **My Schedule** section will appear on the **My Timesheets** tab. Clicking the **Save Schedule** button will save that schedule as an alternative work schedule for the resource under the **Resource Schedule **tab. |
| **Enable Team Picklist** | Desktop | If enabled, the resource picklist will include every active resource whose user has the currently logged-in user in the **Manager** field (direct reports only), where the **Timesheet User** field is enabled on the project resource record. It can be enabled together with **Enable Project Manager Picklist**: the picklist then combines both lists. If **Enable Resource Picklist** is also enabled, this narrower list is used instead of every resource. |
| **Enable Timesheet Recall** | Desktop and Mobile | If enabled, the button to recall timesheets will show on **My Timesheets** and the **Mobile Timesheet** once a timesheet is submitted. |
| **Exclude Timesheet Weekends** | Desktop and Mobile | If enabled, Saturday and Sunday will not be displayed on **My Timesheets** or the **Mobile Timesheet** for a user to enter time against. |
| **Include Holidays on Timesheets** | Desktop and Mobile | If enabled, holiday dates will be included on timesheets as read-only entries. |
| **Include PTO on Timesheets** | Desktop and Mobile | If enabled, time off will be included on timesheets. |
| **Make Billable Flag Read-Only** | Desktop and Mobile | If enabled, the **Billable** flag will be read-only on **My Timesheets** and the **Mobile Timesheet**. |
| **Max Total Hours** | Desktop and Mobile | Set the maximum total number of hours that can be submitted for approval with a timesheet (**Total Hours** field sums all time entries on the timesheet). |
| **Milestone Required** | Desktop and Mobile | If enabled, a timesheet line can only be saved if its **Milestone** (`Krow__Milestone__c`) is filled in; lines flagged **Is From PTO** (`Krow__Is_From_PTO__c`) or **Is From Holidays** (`Krow__Is_From_Holidays__c`) are exempt. It does not add a milestone row or field and does not change which tasks are listed. On **My Timesheets**, the **Milestone** is filled in from the task you select: the task itself if it is a milestone, otherwise the milestone it sits under (if **Split Project/Task Fields** is enabled, only selecting a milestone task fills it). On the **Mobile Timesheet**, you must select a milestone task. Do not enable it together with **Disable Milestone**: lines still need a **Milestone**, but milestone tasks are hidden and cannot take time. |
| **Min Total Hours** | Desktop and Mobile | Set the minimum total of hours that must be submitted for approval with a timesheet, summed across all projects/tasks (**Total Hours** field sums all time entries on the timesheet). |
| **No of New Rows On My Timesheet** | Desktop | Specify the number of new rows that you want to enter at a single time on **My Timesheets** if using a custom lookup field to fill the timesheet. |
| **Notes Required** | Desktop and Mobile | If enabled, notes will be required for time entries on **My Timesheets** and the **Mobile Timesheet**. |
| **Order Task Option By Project** | Desktop | If enabled, the option to sort by project task will be available on **My Timesheets**. |
| **Override Invoiced** | Desktop | If enabled, a user can update a timesheet that has time that was marked as **Invoiced**. If disabled, attempting to do so will display an error message. |
| **Project Required** | Desktop and Mobile | If enabled, the **Project** field must be filled in to save a time entry on a timesheet. |
| **Project/Task Field Length** | Desktop | Set the length in number of pixels for the **Project/Task** field on **My Timesheets**. |
| **Punch Time** | Desktop | If enabled, the punch-in and punch-out fields are enabled on **My Timesheets**. |
| **Run Auto Save Process** | Desktop | If enabled, a failure in saving a timesheet due to the "Unable to lock" error will cause an autosave process to run for rows that failed to save. |
| **Share Timesheet with Manager** | Desktop | If enabled, timesheet records will be shared with a user's manager. |
| **Share Timesheet with Project Manager** | Desktop | If enabled, timesheet records will be shared with the project manager. |
| **Split Project/Task Fields** | Desktop | If enabled, the **Project/Task** field will be split into two separate fields (**Project** and **Task**) on **My Timesheet**. |
| **Task Required** | Desktop and Mobile | If enabled, a task must be specified to save a timesheet entry on **My Timesheets** and the **Mobile Timesheet**. |
| **Timesheet Admin** | Desktop | If enabled, you will be able to edit the timesheet embedded component on the **Timesheets** tab. |
| **Unlock Timesheet on Approval (Deprecated)** | Desktop and Mobile | If enabled, the timesheet records will remain unlocked for editing after a timesheet has been submitted/approved. |
| **Validate Against Project Hours** | Desktop and Mobile | If enabled, a timesheet will not be able to be submitted if its hours exceed the **Estimated Project Hours** for a project |
| **Enable Resource Picklist** | Desktop | If enabled, a user will be able to select and enter time for every active project resource with the **Timesheet User** field enabled. Enable it on its own: if **Enable Team Picklist** or **Enable Project Manager Picklist** is also enabled, the picklist lists only the team or project resources. If none of the three picklist settings is enabled, the picklist shows only the user and is disabled. |
| **Week Start Day** | Desktop and Mobile | This field is relevant to timesheets and is available in the **Klient Configuration** custom setting. Specify the day of the week on which you would like timesheets to start. If your week starts on Monday, specify "Monday" or "Mon". (Note: **Project Resource Work Schedules** will need to be adjusted to support this functionality. This is a system-wide change and has significant system impacts. We do not recommend turning this setting on in production before testing it first.) |
