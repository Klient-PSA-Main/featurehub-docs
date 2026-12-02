---
title: "Klient 51.5 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A3CjKAK"
keywords: "zero duration milestone, point in time milestone diamond, practice region invoice filter, hide holiday pto toggle, bulk invoice generation filters, upgrade to 51.5, version 51.5 changes, milestone as diamond gantt, workspace column persistence, real time assignment updates"
---

# Klient 51.5 Release Notes

> This release delivers targeted improvements and fixes across Workspace, Timesheets, Resource Planner, and Invoicing — including 0-duration milestone tasks, Practice/Region filters for bulk invoice generation, a Hide Holi

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A3CjKAK)*

---

Released on: April 27, 2026

# K - Improve It v51.5

## 💡Workspace: Support for 0-Duration Milestone Tasks

Enhanced milestone task functionality to support 0-duration milestones, representing point-in-time achievements displayed as a diamond (♦) on the Gantt timeline. Previously, milestone tasks were constrained to a minimum duration of 1 day, which did not accurately represent milestones that occur at a specific moment rather than spanning a day.

**Key Features:0-Duration Milestone Support:** Users can now set a milestone task's duration to 0 in the Duration column of Workspace. When set to 0 duration:

- The milestone displays as a diamond shape (♦) on the Gantt timeline
- Due Date automatically stays synchronized with Start Date
- The milestone represents a point-in-time event rather than a duration-based task

**Automatic Positioning for Linked Milestones:** When creating a Finish-to-Start dependency link from a regular task to a 0-duration milestone, the milestone is automatically positioned on the same day as the predecessor task's due date, with a lag value of 0 displayed in the link dialog to indicate same-day alignment.

**Enable Point-in-Time Milestones Configuration Setting:** A new org-level checkbox setting, "Enable Point-in-Time Milestones," has been added to Klient Configuration (Setup → Custom Settings → Klient Configuration). This setting controls the default duration assigned to milestone tasks when they are first created or when an existing task is converted to a milestone in Workspace:

- **Unchecked (default)**: Uses legacy behavior - milestone tasks default to 1-day duration
- **Checked**: Milestone tasks default to 0-duration (point-in-time tasks)

**Conversion Behavior:** When a task is converted from a milestone back to a regular task, its duration is preserved. If the task is later re-marked as a milestone, the configured default is applied based on the "Enable Point-in-Time Milestones" setting.

**How to Configure:**

1. Navigate to Setup → Custom Settings → Klient Configuration
2. Click "Manage" next to your organization
3. Locate the "Enable Point-in-Time Milestones" checkbox
4. Check the box to enable 0-duration milestones by default, or leave unchecked for legacy 1-day duration behavior
5. Click Save

**Note:**

The "Enable Point-in-Time Milestones" setting is unchecked by default, preserving existing behavior (1-day duration) for all organizations. To enable 0-duration milestones as the default, administrators must check the "Enable Point-in-Time Milestones" checkbox in Klient Configuration.

## 💡Generate Invoice: Filter by Practice and Region in the Generate Invoices Interface

The Generate Invoices screen now includes Region and Practice filters, so finance teams can scope their invoice runs to just the projects they're responsible for — no more scrolling through every project in the org to find theirs.

- New **Region** and **Practice** multi-select dropdowns sit alongside the existing search filters
- Pick one or several — the filters work in combination, so selecting "North America" and "Consulting" shows only projects matching both
- Works with every billing type: Time & Expense, Fixed Fee, Retainer, Milestone, % Complete — all of them
- Leave both blank, and nothing changes — you get the same results you always did
- The reset button wipes these filters along with the existing ones.

NOTE: Projects must have their Region and Practice fields populated to appear in filtered results. Projects without these fields filled in will only show when no filter is selected.

## 💡Resource Planner: Hide Holiday/PTO Rows Toggle

Added a new "Holiday/PTO" toggle to the Resource Planner that lets users hide all Holiday and PTO (Time-Off) rows and events from the toggle option. When enabled, Time-Off sections and their associated schedule events are removed from the display across all views (Day, Week, Month, Quarter, and Scheduler).

**Key Capabilities**

- New Holiday/PTO toggle pill available in the Resource Planner header.
- When toggled ON, all Time-Off rows and time-off events are hidden from the planner.
- The preference is saved per user and restored on subsequent visits.
- Works consistently across all planner views: Day, Week, Month, Quarter, and Scheduler.
- Toggle syncs between compact and comfy mode control panels.
- Default state is OFF (Holiday/PTO rows remain visible by default).

This feature helps users focus on project assignments and task schedules by decluttering the planner when Holiday/PTO visibility is not needed.

## Snap Workspace: Project Assignment Daily Snap API parameter

Enhanced the Snap Service invocable action createDailySnapsFromFlow to expose additional configuration parameters, allowing more flexible control over snapshot creation behavior.

New Input Parameters:

dontDelete (Boolean) – Skip deletion of existing snaps during snapshot creation (previously hardcoded to false)

includeProjectAssignments (Boolean) – Include Project Assignment Schedules in the snapshot (previously hardcoded to false)

# K - Operation Fix it v51.5

## Timesheet: Prevent Modification of Submitted/Approved Timesheet Records

Fixed a data integrity issue where Timesheet Details and Timesheet Splits could be edited or deleted even when submitted or approved, causing mismatches between parent and child records. Previously, users could modify or delete these records from the Side Task Panel, Standard UI, or other interfaces, and the system would save the changes without proper validation, resulting in inconsistent data.

The system now prevents modifications and deletions to Timesheet Details and Timesheet Splits across all interfaces when timesheets are submitted or approved:

**Protection Across All Interfaces:** Timesheet Details and Timesheet Splits cannot be edited or deleted from:

- My Timesheet UI
- Side Task Panel Time tab
- Standard Salesforce UI (Timesheet Detail and Timesheet Split record pages)

**Status-Based Protection:**

- **Submitted Timesheets**: Editing and deletion are blocked. Users must recall or reject the timesheet before making modifications.
- **Approved Timesheets**: Editing and deletion are blocked. Users must recall the approval before making modifications.

![Screenshot 2026-04-17 at 2.07.41 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000yQXiY&d=%2Fa%2FN300000Kjhmr%2FaErBHrtXqowtScFKSb2nw1IVGU3DoaSN9WAZK4kwYWo&asPdf=false)![Screenshot 2026-04-17 at 2.07.09 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000yQg2l&d=%2Fa%2FN300000KjhoT%2FSx9aGZ9y9Rp0LMaydGLjzZHzGwjIXYK.5yWcRVOXao0&asPdf=false)

**Partial Approval Scenarios:** In partial timesheet approval workflows, if any Timesheet Split is approved while others remain submitted, all splits (both approved and submitted) are protected from editing and deletion. This ensures complete data integrity across the entire timesheet.

**Hours Protection:** Changes to hours on days with approved or submitted splits are blocked. Users must recall the approval or change the status to rejected before modifying those specific days.

**Global Field Protection:** Changes to global fields (Project, Task, Role) are blocked when any related Timesheet Split is approved or submitted, as these changes would affect all splits.

**Timesheet Admin Exception:** Users with the Timesheet Admin custom setting can still edit submitted (but not approved) timesheets from the embedded My Timesheets component on the Timesheet record page. This allows administrators to make necessary corrections while maintaining data integrity between Timesheet Details and Timesheet Splits.

**Error Messaging:** Users now receive clear error messages when attempting to edit or delete protected Timesheet Details or Splits, explaining that the timesheet status must be changed before modifications can be made. The error message can be customized via the `Timesheet_Approved_Split_Update_Restricted` custom label.

## Release Notes Name Holiday Schedule: CPU Time Limit Error When Saving Holiday Dates

Fixed an issue where saving a Holiday Schedule with multiple holiday dates in the Onboarding Wizard would fail with an "Apex CPU time limit exceeded" error in organizations with large numbers of project resources (200+). This error prevented administrators from adding or updating holiday schedules, particularly when loading holiday dates from a CSV file.

The save operation has been optimized and restructured to handle large data volumes efficiently. The system now processes holiday schedule updates in multiple steps, ensuring that even organizations with extensive resource lists can successfully save holiday schedules without encountering CPU timeout errors.

**Performance Improvements:**

- Enhanced processing efficiency for creating and updating Holiday Date records
- Optimized automatic Timesheet Detail record generation for holiday dates
- Improved handling of bulk holiday date operations (insert, update, delete)

**Applies To:** This fix benefits organizations with 200+ project resources where holiday schedule saves previously timed out, but the performance improvements apply to all organizations regardless of size.

## Invoices & Vendor invoice – Validation Errors Now Visible After Generation

Fixed an issue where validation rule errors during invoice and vendor bill generation were silently ignored, giving users no indication that something had gone wrong. Errors that occur during timesheet split processing are now written to the **Sync Result** field on the affected Invoice record and displayed directly on the Create Vendor Bill page for Vendor Bill records.

Applies to all generation paths: single invoice, batch invoice, and batch vendor bill.

## My Timesheet: Required Comment Validation Bypass with Blank Spaces

Fixed an issue where the Notes Required validation on My Timesheet could be bypassed by entering only spaces in the comment field. When spaces-only entries were submitted, they passed validation and allowed records to save with effectively blank comments. Additionally, the comment icon incorrectly indicated that a comment existed when only spaces were entered.

The system now treats spaces-only input as blank. When the Notes Required custom setting is enabled, entering only spaces in the comment field triggers the validation error as expected, preventing the timesheet entry from being saved. The comment icon also correctly remains in its default empty state when only spaces are entered.

## Workspace: Real-Time Assignment View Updates

Enhanced the Assignment view in Workspace to provide real-time updates when making assignment changes, eliminating the need for manual page reloads. Previously, after adding Project Assignments, entering hours for new assignees, updating assignments, or removing assignments, users had to manually reload the page to see the changes reflected. Avatars in the Assignees column and PA column headers would remain stale, and new PA columns would not appear until a reload.

The Assignment view now updates instantly without requiring a page reload:

**Adding a Project Assignment:** The new PA column appears immediately with the correct resource avatar in the column header and in the Assignees column. New columns are appended at the end of the Assignment view in the order they were created, and this order is preserved across sessions.

**Entering Hours for a New Assignee:** When hours are entered in an assignment column for a resource that was not previously assigned to a task, the resource avatar appears in the Assignees column immediately after saving—no reload needed.

**Updating a Project Assignment:**

- Non-cascading changes (bill rate, role, dates, name) update instantly in place
- Changes that affect Task Assignments (resource change, status set to Closed) trigger an automatic reload to reflect cascading backend updates

**Removing a Project Assignment:** The column and its avatar are removed from the Assignees column immediately upon deletion.

**Schedule Tab and Choose Assignees Modal:** Saving changes through the Side Task Panel Schedule tab or the Choose Assignees modal now automatically refreshes the Assignment view to reflect the updated assignments.

**Applies To:** These improvements are available in Single Workspace and Editable Workspace views.

**Note: **For existing projects where PA column order was never set, the column positions will be stabilized the first time a new PA is added—existing columns will be assigned a consistent order at that point. No manual action is required.

## Workspace: Assignment Column Order Persistence Issue

Fixed an issue where reordering assignment columns using Move Left/Move Right in the Workspace Assignment view would fail to persist correctly after multiple moves and eventually stop saving entirely. After performing several column reorder operations, refreshing the page would not reflect the intended column order, and subsequent attempts to reorder columns would have no effect.

The system now correctly saves and maintains assignment column order across all reordering operations and page refreshes. For projects where column order data was previously corrupted by this issue, the first column move operation will automatically repair the order for all assignment columns, ensuring correct behavior going forward.

**Applies To:** Single Workspace and Editable Workspace Assignment views.

## My Timesheet: Delete Completed Task Rows

Fixed an issue where users were unable to delete completed task rows from My Timesheet, even when those rows contained zero hours. When using "Copy from Last Week" or "Copy from Schedule," completed tasks would be copied over as greyed-out rows. While users were correctly prevented from logging time on these tasks due to the custom setting that disables time entry on completed tasks, they were also incorrectly prevented from deleting these empty rows, causing unnecessary clutter on their timesheets.

Users can now delete completed task rows from My Timesheet when they contain zero hours, allowing them to maintain a clean and focused timesheet view. The Delete option in the kebab menu is now enabled for completed tasks with no time logged, while still preventing time entry on completed tasks as configured.

## Side Task Panel: Edit Task Assignment Schedule - Improved Effort and Hours Handling

Enhanced the Edit Task Assignment Schedule modal to provide clearer input handling and more flexible scheduling options. Previously, users were required to enter a % Effort value to save changes, even when they wanted to specify Total Hours directly. The modal now supports both percentage-based and hours-based scheduling with improved validation and clearer field behavior.

**Key Improvements:Mutually Exclusive Fields:** The % Effort and Total Hours fields are now displayed side-by-side with an "OR" separator, making it clear that only one drives the schedule at a time:

- Entering a % Effort value automatically disables and clears the Total Hours field
- Entering a Total Hours value automatically disables and clears the % Effort field
- Clearing either field re-enables the other; if Total Hours is cleared, % Effort defaults back to 100

![Screenshot 2026-04-16 at 5.53.23 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000yKu6r&d=%2Fa%2FN300000Kh7Qv%2FLcKvm4H0qQHa6I3k_t20gcaStNIa96qJQsu3_TVQ5js&asPdf=false)

**Enhanced Input Validation:**

- Non-numeric characters are blocked at the keystroke level for both fields
- Zero and negative values are rejected with an error message
- At least one field must contain a value greater than 0 to save successfully
- Setting an End Date before the Start Date displays an inline error and disables the Save button until corrected

**Accurate Hours Calculation:**

- When Total Hours is explicitly entered, that value is saved directly and not overwritten by percentage-based recalculations
- When % Effort is changed, hours and daily schedule entries are calculated proportionally based on the resource's work schedule
- Existing values are preserved when neither field is modified

**Clear Error Feedback:** Unexpected save errors now display a visible error message instead of failing silently, helping users understand and resolve issues.

**Applies To:**

- Edit Task Assignment Schedule modal (accessible from Gantt view, Resource Planner, and standard Salesforce views)
- Task Assignment hours and percentage calculations

## Invoice : Emails Not Using Configured Org-Wide Reply-To Address

Fixed an issue where replies to invoices sent from an org-wide email address were delivered to the sending user's personal inbox instead of the org-wide address. Recipients saw the correct sender name (e.g. "Accounts Receivable") in the From field, but hitting Reply would route their response to the individual user — not the shared address it appeared to come from.

Replies now go to the org-wide email address as expected.

## Missing Timesheet Notifications : Reporting Incorrect Hours for Weeks with Partial Holidays

Fixed an issue where the Missing Timesheet notification email reported more logged hours than a user actually tracked for weeks containing a partial holiday. Users were receiving notifications stating incorrect totals (e.g., "you logged 49 hours" when only 13 were logged). The system now correctly counts partial holiday hours once per resource per holiday date.

**NOTE:** Timesheets created before this fix may still contain incorrect holiday hours. Admins should:

1. Identify affected weeks using the query provided by your Klient support contact
2. For **unsubmitted/submitted** timesheets — re-save the relevant holiday record to auto-correct
3. For **approved** timesheets — reject, re-save the holiday record, then re-approve

## My Timesheet: Improved Performance for Organizations with Close Time Entry Projects

Enhanced the data retrieval process for My Timesheet and Quick Time Component to improve performance and reliability for organizations with large numbers of projects. Previously, the system retrieved all projects (including those marked as "Close Time Entry") and filtered them in the user interface layer, which could cause slow load times or incomplete project lists when approaching query limits.

The system now filters out "Close Time Entry" projects at the database query level during data retrieval, significantly reducing the amount of data processed and improving load times. This is particularly beneficial for organizations that have migrated large numbers of legacy or closed projects into Klient.

**Performance Improvements:**

- Faster My Timesheet and Quick Time Component load times
- Reduced database query overhead
- Prevents issues when approaching Salesforce query limits (5,000 records)
- More efficient data processing for all organizations

**User Experience:** The behavior and functionality of My Timesheet and Quick Time Component remain unchanged from the user's perspective. Projects marked as "Close Time Entry" continue to be excluded from time entry options, but the filtering now happens more efficiently during data import rather than in the user interface.

## Workspace: Mass Assignee Notification Email Limit Error

Fixed an issue where using the "Notify Resource(s)" option in the Choose Assignees mass action modal would cause a Salesforce governor limit error when more than 10 tasks were selected. The error ("Too many Email Invocations: 11") would crash the Workspace, requiring users to close and reopen the tab to resume work.

The system now sends all email notifications in a single batched call regardless of how many tasks are selected, staying within Salesforce email invocation limits. All notification scenarios are preserved, including notifying resources when adding a new assignee, adding contributors, or replacing an existing assignee.

Users can now safely use the "Notify Resource(s)" option when mass assigning resources to any number of tasks without encountering email limit errors.

## Resource Planner: Resources with Existing Assignments Not Found When Using Swap

Fixed an issue in the Resource Planner where resources could not be found when using the **Swap Resource** functionality if that resource already had a Project Assignment on the same project — even when the placeholder being swapped was for a different role. As a result, valid swap candidates were silently excluded from search results with no error message. Resources can now correctly be found and swapped into a different role on the same project, bringing the Resource Planner swap behaviour in line with the Assignment view and PA record swap, which already handled this scenario correctly.

## Workspace: Last Column Resize and Visual Improvements

Fixed multiple issues related to the last column in the Workspace grid, improving both functionality and visual appearance.

**Key Fixes:Column Resize Functionality:** Restored the ability to drag-resize the rightmost column in the Workspace grid. Previously, after the DHTMLX v9 upgrade, the resize handle was not visible on the last column, preventing users from adjusting its width. Users had to move the column to a different position, resize it, and move it back as a workaround. The resize handle is now available for all columns, including the rightmost column, allowing users to adjust column widths freely regardless of position.

**Visual Alignment:** Fixed a visual issue where the bottom border of the grid column header bar extended 1 pixel past the last column's right edge. The header border now correctly aligns with the last column in all themes, providing a cleaner and more polished appearance.

## Resource Planner: Empty Rows Not Hidden When Date Reside Settings Are Enabled

Fixed an issue in the Resource Planner's Scheduled view where empty rows were still visible even when both **Project Assignment Dates Reside** and **Task Scheduled Dates Reside** settings were enabled in Klient Config. When these settings are active, the **Hide Empty Rows** toggle is locked ON — however, rows with no scheduled hours were not being hidden as expected. Empty rows are now correctly hidden when these settings are enabled.

## Missing Timesheet Notification: Incorrect Hours Displayed for Recipients

Fixed an issue where all recipients after the first would receive incorrect hours in their Incomplete Timesheet Notification email. Each recipient now correctly receives an email reflecting their own logged and required hours.

## Missing Timesheet Notification: Week End Date Timezone Shift (Display Issue)

Fixed an issue where Incomplete Timesheet Notification emails displayed an incorrect week end date for users in timezones west of UTC. Affected users would see a date one day earlier than expected (e.g. "Feb 20" instead of "Feb 21"). The correct week end date now appears in all notification emails regardless of the user's timezone.

## Missing Timesheet Notification: Notifications Sent for Wrong Week When Incorrect Start Date Selected

Fixed an issue where selecting a date that did not match the org's configured week start day caused Missing Timesheet notifications to be sent for the previous week instead of the intended one. This led to administrators unknowingly triggering notification emails with incorrect timesheet data, hours, and recipients. The system now validates the selected date against the configured week start day and returns an error if there is a mismatch, ensuring notifications are always sent for the correct week.

## Resource Planner: Hide Placeholder Incorrectly Removing Non-Placeholder Resources

Fixed an issue in the Resource Planner where enabling the **Hide Placeholder** toggle incorrectly removed non-placeholder project resources from view. This occurred when there were more than 1,000 active project resources and a non-placeholder resource had a name beginning with a late alphabetical character (e.g. "Z"). Only placeholder resources are now hidden when the toggle is enabled, regardless of the total number of resources or their names.

## Klient Task: Timesheet Detail Created Without Project Assignment/Bill Rate

Fixed an issue where Timesheet Details could be created with missing Project Assignment and Bill Rate information when entering time against a second project on the same timesheet. After saving a row for one project, the auto-added new row would silently carry over the previous project's role, preventing the system from matching the correct Project Assignment on save.

The system now properly resets all row data when a new timesheet row is added, ensuring the correct Project Assignment, Project Role, and Bill Rate are applied regardless of the previously saved entry.

**Note:** Existing Timesheet Details created with missing data are not retroactively corrected and should be reviewed manually if needed.

## Public Project Workspace: Configuration Validation & URL Safety

Fixed an issue where the Public Project Workspace URL field on Project records displayed a clickable link even when the Site URL had not been configured in Project Settings. The field now only shows a link when a Site URL is present, preventing administrators from accidentally sharing broken or incomplete links with external stakeholders. When the Site URL is blank, the field remains blank.

## Mass Snap Generation - Per-Project Grouping

Previously, when running a Snap batch for multiple projects at once, only a single Snap record was created for the entire batch. The Project, Batch Project, Project Status, and Date Range fields on the Snap record were left empty, making it difficult to identify which project each Snap belonged to.

The Snap batch now creates a separate Snap record for each project when processing a multi-project collection.

## Timesheet: Admin Edit Override Lost on Postback Actions

Fixed an issue where Timesheet Admin users (`Timesheet_Admin__c = true in `Timesheet Configuration) lost the ability to edit timesheet rows on the embedded Visualforce page after any user interaction, causing all rows to revert to read-only, even though the Timesheet was not approved. The admin edit permission is now maintained consistently throughout the session, regardless of user actions performed on the page.

## Public Project Workspace : Permission Errors for Guest Users

Guest users with the "Klient Guest User" permission set were unable to load the public workspace or Gantt view due to an Account object permission error. The unnecessary Account permission check has been removed, allowing guest users to access the workspace successfully with reduced permission requirements.

## Public Project Workspace: Description Column & Text Wrapping

Fixed an issue in the Public Workspace where double-clicking a Description cell opened a rich-text editor that loaded indefinitely with no way to dismiss it. The cell now opens a read-only modal displaying the full content, sizes to fit, scrolls for longer entries, and can be closed with a Close button. Double-clicking an empty cell does nothing. Additionally, admin-configured text wrap settings that were previously ignored on load are now correctly applied. Viewers can also right-click any text or description column header to toggle text wrapping for their session.

## Workspace: Assignment UI Silent Failure When Entering 1,000+ Hours

Fixed an issue where entering 1,000 or more hours for a task assignment in the Workspace Assignment UI would fail without generating Task Assignment Schedules (TAS) or calculating Scheduled Revenue. The system now correctly processes assignments with 1,000+ hours, ensuring accurate TAS generation and revenue calculations for long-term assignments.

**Enhanced Error Messaging:** When the hours entered exceed an internal system limit based on the task's duration (approximately 80,000 hours for a single-day task), the system now displays a clear error message: "Hours value is too large for the task duration. Please reduce the hours or extend the task date range." This helps users understand how to resolve the issue.

![Screenshot 2026-04-16 at 2.20.43 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000yKrVR&d=%2Fa%2FN300000KgwDm%2FK7TJXYKscr5TgtyRICW64G1E5u.HWIlGcd6PHgQp4DE&asPdf=false)

**Use Case Example:** Support tasks covering an entire year can easily require 1,500+ hours for a single assignment. These assignments can now be entered and managed correctly in the Workspace Assignment UI.

## Workspace: Scheduled Revenue Display Issue for No Currency Users

Fixed an issue where users without currency access would briefly see a Scheduled Revenue value appear in the Assignment view when editing hours in a task row. The value would disappear after approximately one second, creating a confusing user experience.

The system now correctly suppresses the Scheduled Revenue cell update for No Currency users during the save process, ensuring that no revenue values are displayed at any point when editing hours. This behavior is now consistent with how currency-restricted users experience other parts of the Workspace.

## My Timesheet : Calendar Events Now Log Hours and Notes Correctly on Month-Crossing Weeks

Fixed an issue where calendar events (e.g., from the Outlook integration) added to a timesheet failed to populate hours and comments when the week spanned two months (e.g., Feb 29 – Mar 2). The Project and Task were saved correctly, but hours and notes were silently dropped. The issue was most visible in locales using `.` or `-` as date separators (e.g., German `DD.MM.`).

Also fixed a related issue where the "Add to Timesheet" dialog sometimes retained values from a previously selected event when reopened in the same session.

**User Impact**

- Calendar events added to a timesheet now correctly populate hours and comments on weeks that cross a month boundary.
- The "Add to Timesheet" dialog now always displays the correct values for the selected event.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
