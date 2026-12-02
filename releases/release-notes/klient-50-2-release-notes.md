---
title: "Klient 50.2 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000005fgrKAA"
keywords: ""
---

# Klient 50.2 Release Notes

> This release delivers a range of usability enhancements across key modules. Notable updates include support for 0 in the NPS scale, and the addition of a new field on invoices to indicate whether all invoice lines were g

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000005fgrKAA)*

---

Released on: April 2, 2025

# 💡NPS Survey Score Scale Update

Previously, the **NPS** survey began with an initial value of **1**, which could lead to unintentional bias in survey responses or inaccurate data collection. The initial value of the NPS Survey has been updated to **start at 0** — aligning with standard NPS scoring practices and providing a more neutral default.

# Improve It v50.2

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## 💡"Hide Empty Rows" Toggle in Resource Planner - C - 00011985

Introduced a "Hide Empty Rows" toggle in the Resource Planner interface. The toggle is set to OFF by default. When ON, rows with no Project Assignment Schedule (PAS) or Task Assignment Schedule (TAS) within the selected date range will be hidden from view. The toggle state is included in saved presets, respecting any custom settings the user saves.

![wegeergher.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000XyIyU&d=%2Fa%2FN30000081ezh%2FHURU_Rbac_aXpzYbfHLRfqBXGAZvZm_YGcKT6AwmpH0&asPdf=false)

## 💡Introduced Ability to Share Resource Planner Presets with Other Users - C - 00012181

Users can now **share their saved Resource Planner presets** with other users. Users can choose which presets to share and with whom, ensuring flexibility and control over shared configurations.

![Screenshot 2025-03-20 164219.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Wts5N&d=%2Fa%2FN3000007Yxcj%2Fxnx.BMqUynd3VqCWQ5q2LuWCETxiaVqZCx8pOCHxeTs&asPdf=false)

﻿![Screenshot 2025-03-20 164402.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Wtgqe&d=%2Fa%2FN3000007YxeL%2FMC2J2KaBfZtobF5L3k_.dfvKZSqFqEtfq0er0NyC9O8&asPdf=false)

## 💡"Project Owner(s)" Filter with Multi-Select and Preset Saving - C - 00012182

Added a **"Project Owner(s)"** filter on Resource Planner to allow filtering projects by their assigned owners. Users can search for and select multiple **users**, the filter will run in an OR condition, displaying projects owned by any of the selected users.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000WtoGI&d=%2Fa%2FN3000007Yxfx%2Fi74jBjxNntFooO4SeDyFCXFffcmKi5uyuyDB.q_190U&asPdf=false)

## 🚨Default View in Resource Planner

The default view in Resource Planner is now set to **Scheduled **for a more intuitive user experience.

## Ensure Shared Presets Apply to All Current and Future Project Resources

Enhanced the Sharing Preset functionality to ensure that when a preset is shared with all project resources, it is granted to both existing and future resources. Newly added project resources will now automatically have access to the shared presets, improving consistency and usability.

## 💡Added Default Preset Support for Workspace LWC- C- 00012102

Introduced a **default preset** property for the Workspace LWC, allowing different columns and filters to be displayed based on where the workspace is used. This enhancement improves user experience, especially for read-only users in communities.

With this update:

- A new optional parameter lets admins define a default preset for the component.
- Users can manually select another preset, but the defined preset will load by default.
- Options like **Save, Save As, Share, Rename, and Delete** are greyed out when using the default preset.
- The default preset selection does not affect backend settings.

![Screenshot 2025-04-02 at 6.35.22 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000YBaW2&d=%2Fa%2FN30000087Otp%2F7MoMBUzxs9ZeU88GdUc4i.Zr_CYL3IT2lPoeVSJykDo&asPdf=false)

﻿![Screenshot 2025-04-02 at 6.40.54 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000YBaW3&d=%2Fa%2FN30000087Otq%2Fx.ts6pXO1.XXf6bduKfy1ldhVL.bdFxX6Wr664_tros&asPdf=false)

## Improved Separator Line Positioning & Task Name Column Width in Workspace

Enhanced the Workspace layout by adjusting the separator line to a 50:50 split, ensuring a balanced view between the Grid and other sections by default. Additionally, increased the default width of the Task Name column to display at least 80 characters, improving readability and usability.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEc&feoid=00N1P00000A2Spm&refid=0EMN300000LVYUL)

## Hide Closed PAs and TAs from Assignees Column in Workspaces

Updated the Assignees column in Editable & Project Workspace to exclude users with closed Task Assignments (TAs). Similarly, in the Global Workspace, users with closed Project Assignments (PAs) will no longer appear in the Assignees column for projects. This ensures only active assignments are displayed, improving clarity and usability.

## 💡Enable Field Set for Task Side Panel "Spend" Tab- C- 00010142

Added support for a field set to control the "Spend" tab in the Task Side Panel, allowing for customization of displayed fields. The "Task Financials" field set is now utilized to manage this tab's fields.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000XyRDf&d=%2Fa%2FN30000081c53%2Fl5pyHWOkqYVfGfN71RmgyueBlrhsLjR4rDuvJjooYqs&asPdf=false)

## Time & Actual Section Now Expands by Default in Task Side Panel- C- 00012326

The Time & Actual section in the Task Side Panel Schedule tab is now expanded by default, eliminating the need for users to click on the header to open it. This update improves usability and provides quicker access to important time-tracking details, enhancing workflow efficiency.

![Screenshot 2025-03-19 at 3.19.37 PM](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=THUMB720BY480&versionId=068N300000WqNB5&operationContext=CHATTER&contentId=05TN300000enB2X&page=0)

## 💡Improved Project Name Visibility in Rev Rec Interface - C - 00012470

# Ensured the Project Name column supports displaying up to 255 characters on the Revenue Recognition Page.

# ﻿![image (2) (1).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Xydpu&d=%2Fa%2FN30000081dab%2FhwEHNts7AAXokXRHvjVnucvPVBKXumFiXpzRtORV4VI&asPdf=false)

## 💡"All Lines Generated" Checkbox on Invoice - C - 00012023

Implemented a new checkbox field on the Invoice object named "**All Lines Generated**". When all child lines have been generated, including cases where "Enable Generate Invoice In Async Mode" is TRUE, the Invoice field "All Lines Generated" is set to TRUE to provide a clear indication of when all invoice lines have been successfully generated, improving visibility and streamlining invoicing workflows.

## 🚨Improved Timesheet Submission Logic and Row Locking- C- 00011221

Enhanced the timesheet submission process to ensure consistency and prevent potential invoicing issues. When submitting a Timesheet Detail, its status will now transition from Processing → Submitted and remain locked, preventing the addition of new Timesheet Splits to the same row. Additionally, a row will only be marked as Submitted if all associated Timesheet Splits have the status Submitted.

As part of this update, the "Unlock Timesheet on Approval" custom setting has been deprecated to maintain data integrity and ensure accurate invoicing.

# Operation Fix it v50.2

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Updated Alerts to Toast Notifications for Improved User Experience

Replaced traditional alerts with toast notifications for a smoother and less intrusive user experience. Toast notifications provide non-blocking, visually consistent messages, improving usability and workflow efficiency across the platform.

## Real-Time Status Update Fix on Workspace Grid for % Complete Changes

Fixed an issue where the status field on the Workspace grid was not updating in real-time when the **% Complete** field was modified. With this fix, status updates now reflect immediately upon changes to the **% Complete** value, ensuring accurate and up-to-date project tracking.

## Task Skipping Issue When Pasting Large Data into Workspace Grid

Resolved an issue where some tasks were being skipped when pasting a large number of tasks into the Workspace Grid. With this fix, all pasted tasks are now processed correctly, ensuring no data loss and maintaining accuracy in task management.

## CSV Export Issue in Gantt View – Comma in Task Name No Longer Causes Column Skip- C- 00011189

An issue was identified where exporting Gantt data to a CSV file caused a column misalignment if a Task Name contained a comma. This resulted in unintended column skips, affecting data integrity.

With this fix, all exported data is now wrapped in double quotes, ensuring that commas within Task Names are correctly handled as part of the text rather than as column delimiters. This update ensures that CSV exports maintain the correct column structure as per the Gantt view.

## Enhanced "Next Step" Column to Display Both Project and Task Values- C- 00008472

The Next Step field has been added to the Grid Columns (for Klient Task) and GWorkspace Project Columns (for Klient Project). In the New Global Workspace, adding either of the Next Step fields will automatically include the Klient Project's Next Step. This update ensures that the Next Step column displays values for both Projects and Tasks, improving visibility and workflow efficiency.

## Priority Field in Global Workspace Now Shared Across Projects and Tasks

The Priority field in the Global Workspace is now a shared field, making it available at both the Project and Task levels. This enhancement ensures consistency across the workspace, allowing users to manage and track priority seamlessly across different entities.

## "My Projects" Filter in Global Workspace to Include Owned Projects- C- 00012801

Fixed an issue where the "My Projects" filter in Global Workspace did not include projects owned by the user if they did not have a Project Assignment (PA). Now, the filter correctly displays Klient Projects that are either owned by or assigned to the user, except for those marked as Archived, ensuring alignment with the expected behavior.

## Update F11 Shortcut Legend in Project Workspace- C- 00012805

Updated the shortcut legend in Project Workspace to correctly reflect the browser's full-screen shortcut. The legend now accurately displays "Toggle Browser Full Screen", with the correct shortcut for Mac (Control + Command + F) and standard F11 for other systems.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEc&feoid=00N1P00000A2Spm&refid=0EMN300000L1DS9)

## Update "Delete" Keyboard Shortcut Legend for Mac in Workspace- C- 00012858

Updated the shortcut legend in Workspace to reflect the correct "Delete" keyboard shortcut for Mac users. The legend now correctly displays "fn + delete" for Mac, ensuring consistency and accuracy across platforms.

![Screenshot 2025-03-07 122335](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/renditionDownload?rendition=ORIGINAL_Png&versionId=068N300000VlzZF&operationContext=CHATTER&contentId=05TN300000dMazF)

## Improved Copy-Paste in Workspace – WBS Number Order Retained

Previously, when copying and pasting tasks in the Workspace, tasks order was not getting maintained on page Refresh when pasting the large number of tasks.

With this update, tasks will now be pasted in the same order as they were copied and will maintain the same order on page Refresh, ensuring that the WBS number sequence is maintained for better accuracy and workflow consistency.

## Special Character Handling in Description Column for Gantt CSV Export

Previously, when exporting Gantt data to a CSV file, values in the Description column were not displayed correctly if they contained special characters. This issue caused data corruption or improper formatting in the exported file.

With this fix, special characters in the Description column are now properly handled, ensuring that the exported CSV maintains accurate and readable data.

## Owner & Account Filter Removal Issue in Workspace- C- 00012449

Fixed an issue where the "Remove" icon was not working when filtering tasks by the owner or Account in Workspace. Additionally, resolved unnecessary backend calls occurring with each keystroke by addressing the debounce issue in the Owner and Account project filters, as well as the "By Project" filter.

## Fixed Swap Interface Incorrectly Includes PTO and Holiday Hours - C - 00012160

Adjusted the Swap Resource interface logic to exclude time off (PTO) and holiday hours from the displayed scheduled total. This fix ensures accurate visibility into a resource’s **true project allocation**, preventing confusion and supporting better decision-making during resource swaps.

## Fixed Endless Loading and Incorrect Message in Project Resource Plan - C - 00012435

Fixed an issue where, Users can now expand resources in the Scheduled View without encountering incorrect messages or experiencing unresponsive loading states, improving overall usability and efficiency.

## Fixed Actual Hours Display Mismatch in Project Resource Plan - C - 00012433

Fixed an issue where the Display Actual Hours toggle state now correctly reflects the actual behavior upon initial access. If actual hours are hidden, the toggle will correctly show **'off' **by default. If actual hours are displayed, the toggle will be set to **'on'**.

## Fixed Incorrect % Allocation and Task-Level Display in Global Resource Planner - C - 00012863.

Fixed to display, Actual time logged to a **task** in timesheets is reflected at the **task level** in the planner correctly when see % toggle is enabled.

![Screenshot 2025-04-02 174714.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000XybeR&d=%2Fa%2FN30000081e21%2FXwRqGrGuuwFRyxOCG1EbNFyA_5CVjjVa9p1npeF8fiY&asPdf=false)

## Time Tab Issue for Tasks Created in Global Kanban- C- 00012269

Fixed an issue where users were unable to enter time or view the information message in the Time Tab of the Task Side Panel when creating a task directly from the Global Kanban. Now, If a task is not linked to a project, the following message will be displayed in the Time tab of that task: **"Task is not linked to a project. For logging time a task needs to be linked to a project."**

## "Copy From Previous Week" Issue in My Timesheet when there's a Holiday- C- 00012688

Fixed an issue where users encountered an "Attempt to de-reference a null object" error when using the "Copy From Previous Week" button in My Timesheet, particularly when a holiday was present. Now, if only a holiday is in the previous week, no action occurs, and if other time entries exist, they are copied as expected.

## "Invalid ID" Issue in Task Side Panel Time Entry- C- 00012744

Fixed an issue where users encountered an "Invalid ID" error when logging time from the Time tab in the Task Side Panel for a task within a Global Project. Now, users can enter time against a task on a global project even without a project assignment, aligning the behavior with My Timesheet. Additionally, If a user has a Project Assignment (PA) or Task Assignment (TA), they no longer need to enter Resource & Role. If the project is global and the user does not have a PA/TA, Resource & Role is also not required.

## Incorrect Validation Error When Resubmitting Time Entries

The validation logic has been updated to correctly recognize previously submitted hours. Now, when a user resubmits only the corrected rows, the system ensures that the total submitted hours (including already approved entries) are properly counted.

## Display Issue in Validation Rule Error Messages on My Timesheet page- C- 00012883

Resolved a display issue in validation rule error messages where the message containing "'" was not showing properly on the My Timesheet page. Error messages will now display correctly, improving readability and user experience.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEc&feoid=00N1P00000A2Spm&refid=0EMN300000LVWkH)

## My Tasks Display Issue for Task Names with Apostrophes- C- 00012966

Resolved an issue where tasks with an apostrophe ( ' ) in their name were not displayed in the My Tasks section of My Timesheet after entering and saving time. Previously, refreshing the page caused these tasks to disappear when the TAS toggle was enabled. With this fix, tasks containing apostrophes will now display correctly, ensuring a seamless timesheet experience.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEc&feoid=00N1P00000A2Spm&refid=0EMN300000LVXlB)

## Issue with Timesheet Row Deletion on My Timesheet page Not Persisting- C- 00013116

Resolved an issue where deleting a Timesheet row with 0 hours was not consistently applied. Previously, after saving and reopening My Timesheet, the deleted row would reappear. With this fix, deleted rows are now properly removed and no longer persist after saving and reopening.

## Mileage Fields Display for Non-Mileage Expense Types- C- 00012788

Fixed an issue where mileage-specific fields (distance and rate) were incorrectly displayed for non-mileage expense types named "Travel". Now, these fields will only appear when the selected expense type is categorized as "Mileage/Fuel". Additionally, the currency picklist remains locked only in organizations where multi-currency is disabled, ensuring correct behavior across different org settings.

## Expense Line Receipt Attachment Issue in Mobile App- C- 00012802

Fixed an issue where users attempting to attach a receipt to an Expense Line from the mobile app were redirected to a blank page instead of seeing the attachment popup. With this update, users will now correctly see the Attachment Popup, allowing them to select or upload a file as expected. This fix enhances the mobile app's usability and ensures a smoother expense submission process.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEc&feoid=00N1P00000A2Spm&refid=0EMN300000LVX5F)

## Task Schedule Tab Not Updating Scheduled Hours in Real-Time- C- 00012796

Fixed an issue where the Scheduled Hours field in the Schedule tab in the Task Side Panel was not updating in real-time when adding hours to an existing Task Assignment (TA). This functionality, has been restored, ensuring that scheduled hours update immediately upon modification.

![Screenshot 2025-04-02 at 6.27.24 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWEc&feoid=00N1P00000A2Spm&refid=0EMN300000MBksT)

## Klient Utilities Not Processing All Projects When No Record Type Exists - C - 00012931

Updated **Klient Utilities** to ensure that when no parameters are provided, the batch jobs correctly process all projects, even in organizations without record types on Klient Project for Recalculating actuals rollup on projects and Recalculating actuals rollup on project assignments

## Improved Error Messaging for Resource Scheduling

In the Project Resource Plan, when attempting to schedule a resource without an assigned work schedule, the system previously displayed an unhelpful error message. When users check the box to schedule a resource who does not have a work schedule, the system now displays a clear and consistent message: Work schedule hours cannot be 0.

## PA and TA Not Created while inserting task template - C - 00012976

Resolved an issue where the Insert task Template failed to create a **Project Assignment(PA)** and **Task Assignment(TA)** when the resource did not have an existing PA on the project. Now, when a new project is created, the PA and TA are created with the task.

## Passwords Displayed in Plain Text on Integration Hub Page - C - 00011785

Updated the Integration Hub UI to display masked values for passwords after saving, ensuring that sensitive data is no longer visible to users.

## QuickBooks Integration Fixes - C - 00010977

Resolved an issue where all invoices imported from QuickBooks displayed an exchange rate of $1. The integration now correctly fetches and applies the appropriate exchange rate based on the invoice data.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
