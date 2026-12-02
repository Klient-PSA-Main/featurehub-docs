---
title: "Klient 48.4 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002Qo1KAE"
keywords: ""
---

# Klient 48.4 Release Notes

> This release introduces some exciting product updates, including our all-new Pre-Invoicing Dashboard, improvements to My Timesheets, editable rich text fields in the Workspace as well as many more bug fixes and platform 

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002Qo1KAE)*

---

Released on: 8 September 2023

# Pre-Invoicing Dashboard

Introducing the new **Pre-Invoicing Dashboard**, available out of the box and designed specifically for accounting teams. This set of powerful new reports will provide you with comprehensive data on your billable components, helping you ensure data readiness before you begin the **Generate Invoice** process.

For more information about the Pre-Invoicing Dashboard and other available reporting tools, read [Klient Reports and Dashboards](https://krowsoftware.my.site.com/customer/s/article/Klient-Reports-and-Dashboards).

# My Timesheets Improvements

Enjoy a more flexible and user-friendly timesheet submission process with our revamped feature. Now allowing line-specific saving, submitting and recalls, the enhanced **My Timesheets** interface helps you create and edit time entries without interrupting your workflow.

## Tracked Changes on My Timesheets

When you add new rows or modify existing rows on **My Timesheets** interface, updates are now highlighted in yellow. This gives you a clear overview of changes made since the last saved Timesheet.

## Dynamic Save, Submit and Recall

The **Save**, **Submit** and **Recall** features of My Timesheets now work dynamically, meaning that you can still use Klient while the process is running in the background.

- When you click **Save**, all Timesheet rows with at least one modified cell (now highlighted in yellow as described above) will be locked for the saving process.
- When you click **Submit**, all unsaved rows will be saved, then all unsubmitted and unapproved rows will be locked for the submission process.
- When you click **Recall**, all submitted but unapproved rows will be locked for the recall process.

While the system is saving, submitting or recalling rows as described above, you will still be able to edit unlocked rows or create new ones. Then, once the process is completed, the interface will update instantly, without needing to refresh the page, and the appropriate icon will appear in the relevant Timesheet rows.

# Edit Rich Text Fields from the Workspace Grid

It is now possible to edit Rich Text Area (RTA) fields directly from the **Workspace Grid View**! Simply double click the desired field and make your changes in the **RTA editor** popup.

***Note: This new feature is only available in the New Workspace, currently available in Beta. *[*Click here*](https://krowsoftware.my.site.com/customer/s/article/How-can-I-try-the-new-Project-Workspace)* for more information about upgrading to this new interface.*

# Operation Fix It - V48.4

We are constantly improving our product and fixing issues found by our developers or communicated to our customer success team. Starting with Klient version 46 and continuing up to version 48, we are doing a correction blitz in our systems. This is the list of fixes brought to you with this release.

## Unapproved Time Offs No Longer Included in Resource Utilization - C00006085

We applied a fix to make sure that only **Approved Time Off** records are included in calculations related to **Resource Utilization**. **Draft** Time Offs and those with an approval status set to **Submitted**, **Rejected** or **Recalled** are no longer taken into account.

## Fixed Missing Splits Utility - C00008250

A fix was applied to the **Missing Splits** Klient Utility so that the tool correctly finds all Timesheets records where there is a discrepancy between the Timesheet Hours and the Total Hours.

## Fixed Rearrange Child Tasks Utility for Klient Projects with 200+ Tasks - C00008269

You can now use the **Rearrange Child tasks Section in Parent Task Section for Project** utility on Klient Projects that have more than 200 related Klient Tasks.

To run this utility, search for **Klient Utilities** in the App Launcher, then look under the **One Time Setup/Package Update Jobs** tab.

## Quick Time Entry in Gmail Extension - C00008403

We fixed an issue that was preventing users of the Salesforce **Gmail** extension from loading the **Quick Time Entry** widget in the Email Application Pane.

## Hide Currency Fields on Timesheet Mass Approval - C00008475

We made some fixes in the **Timesheet Mass Approval** interface so that currency fields such as **Total Bill Amount** and **Total Cost Amount** are hidden for users added to the **Klient User No Currency **permission set group.

## Save Parent Task Value when Creating a New Task from the Kanban - C00008569

When creating a new Klient Task from the **Project Kanban**, the value specified in the **Parent Task** field is now saved properly in the record.

## Presets on Resource Request Interface - C00008589

We fixed a system issue that caused duplicate rows to display when multiple presets were applied in the **Search Resources** tool for Resource Requests.

## Moving Hours in Resource Plan - C00008606

When using the Project-level **Resource Plan** in Day view, it is now possible to move blocks of hours from one day to another without encountering errors.

## Project Name on Timesheets with Disable Task Setting - C00008667

The **Project Name** now displays properly on **My Timesheets** when the **Klient Timesheet Configuration** custom setting **Disable Task** is enabled.

## Date field in Timesheet Mass Approval - C00008747

The **Date** column of the **Timesheet Mass Approval** interface now displays the correct field as defined in the Timesheet object's **MassTimeSheetFieldSet**:

- If the **Klient Configuration** custom setting **Mass Timesheet Approval By Split** is enabled, the Date of the corresponding **Timesheet Split** record will display.
- Otherwise, either or both of the **Week Start Date** and **Week End Date** fields will display, as they are added to the **MassTimeSheetFieldSet**.
- If neither the **Week Start Date** or **Week End Date** fields are in the field set, the **Week End Date** field will display by default.

The column label was also modified to match the field label, so that users know which field is being displayed.

## Billing Type and Rate Card Fields in the Global Workspace - C00008766

We applied a bug fix to ensure that the values of the Project-level fields **Billing Type** and **Rate Card** are displaying properly in the **New Global Workspace** when those columns are added to the Grid.

## Weekly Assignments on Global Resource Planner - C00008768

When a Project Assignment is displayed or edited from the **Resource Planner**, daily hours are now taken directly from the Project Assignment record. This ensures that empty hours fields no longer get populated with values from the Project Resource's Work Schedule.

## Prevent Logging Time Against Task Templates - C00008774

You can no longer create time entries related to **Task Templates**. As it is already the case with Template Projects, Klient Projects marked as Task Templates do not appear anymore in the Project drop-down in My Timesheets and Quick Time Entry.

## Prevent Logging Time against Template Projects from the Time Tab - C00008774

We added some validation rules to prevent users from logging hours against a **Template Project** from the **Time** tab of the **Task Side Panel**. Instead, when viewing this tab for a project marked as a Template, users will see an error message.

## Reassigned Calendar Events Now Transferred to the Proper Resource - C00008803

When you reassign a Klient Task for which the **Create Event** box is checked to a new Project Resource, the old resource's calendar event gets deleted, and a new one is created in the new resource's calendar.

## Timesheet Detail and Timesheet Split Fields set to Read-Only on Page Layouts - C00008853

To prevent discrepancies with the hours displayed on **My Timesheets**, we set the accessibility of Hours fields on the Timesheet Detail and Timesheet Split page layouts to **Read-Only** for users added to the **Klient User** permission set group.

***Note: This update does not affect custom page layouts. If your environment uses custom page layouts for Timesheet Detail and Timesheet Split objects, a System Administrator will need to set all fields to read-only on those layouts. See *[*Set Field Permissions in Permission Sets and Profiles*](https://help.salesforce.com/s/articleView?id=sf.users_profiles_fls.htm&type=5)* on the Salesforce support site for more information.*

## Retain Past Holidays when Changing Holiday Schedule - C00008890

When you change the **Holiday Schedule** for a Project Resource, the system no longer deletes Timesheet Splits associated with past Holiday Dates from the previous Schedule, nor does it create Timesheet Splits for past Holiday Dates from the new Schedule.

## Updated Permissions for Invoiced Checkbox - C00009860

We updated our permissions so that only users added to the **Klient Admin** permission set group are able to edit the **Invoiced** field of the **Timesheet Split** object.

***Note: This update does not affect custom permission sets created within your environment. A system admnistrator will need to edit those manually. See Set Field Permissions in Permission Sets and Profiles on the Salesforce support site for more information.*

For full details on the permissions included in each group, review our [Permission Sets Grid](https://docs.google.com/spreadsheets/d/1ZyTIclkIeKP1loL3TDosqlaNP5U5kK_t/edit#gid=499141645&range=A1).

## Sender Field on Survey Scheduler - C00009877

We corrected the **Sender** field on the **Klient Survey Scheduler** Summary popup so that it displays the email address from which the Klient Survey was sent.

## Edit Task Field on Unapproved Expense Lines - C00009887

You can now edit the **Task** field of an Expense Line, as long as the related Expense report has not been approved.

## Search Resources with Skills Filter - C00009935

Added **Skills** are now taken into account to display search results when using the **Search for Resources** tool from the **Schedule** tab of the Task Side Panel.

## Delete Task Keyboard Shortcut on Task Side Panel - C00009949

When viewing a Klient Task from the Project Workspace **Task Side Panel**, pressing **Ctrl + Delete** now triggers a confirmation prompt, regardless of the user's permission status. If the user confirms that they want to delete the Task, but does not have the required permissions to do so, an error message will display.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
