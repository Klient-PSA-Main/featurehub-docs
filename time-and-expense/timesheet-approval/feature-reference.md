---
title: "Timesheet Approval - Feature Reference"
type: "Feature Reference"
feature: "Timesheet Approval"
category: "Time & Expense"
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093WXKAY"
keywords: "timesheet approval reference, mass timesheet approval, split approval, timesheet recall, delegated approval, PTO timesheet, approval status, Klient PSA timesheet"
---

# Timesheet Approval - Feature Reference

> Comprehensive reference for all Timesheet Approval capabilities in Klient PSA. Covers submission, mass approval, split-level approval, recall, delegation, email notifications, PTO integration, and configuration.

*Feature Reference · [Timesheet Approval](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093WXKAY)*

---

Feature Reference

# Timesheet Approval

Comprehensive documentation for all Timesheet Approval capabilities organized by category. This reference covers the complete approval lifecycle in Klient PSA, from individual timesheet submission through mass approval, split-level approval, recall and resubmission, delegated approval, email notifications, PTO integration, and all configuration settings. Use this guide alongside Salesforce and Agentforce to understand every aspect of how timesheet approval works.

Timesheet Submission

[1.1 Submit Button](#feature-1-1) [1.2 Pre-Submission Validation](#feature-1-2) [1.3 Approval Status Field](#feature-1-3) [1.4 Timesheet Locking](#feature-1-4) [1.5 Min/Max Hours Validation](#feature-1-5)

Mass Timesheet Approval

[2.1 MTA Interface](#feature-2-1) [2.2 Search Filters](#feature-2-2) [2.3 Approval Status Filter](#feature-2-3) [2.4 Results Grid](#feature-2-4) [2.5 Select All / Checkboxes](#feature-2-5) [2.6 Approver Comment](#feature-2-6) [2.7 Approve/Reject Dropdown](#feature-2-7) [2.8 Group By Dropdown](#feature-2-8) [2.9 Pagination](#feature-2-9) [2.10 Sheet & Clock Icons](#feature-2-10) [2.11 Saved User Preferences](#feature-2-11) [2.12 Reset Button](#feature-2-12)[2.13 Task Column](#feature-2-13)

Individual Approval

[3.1 Standard SF Approval](#feature-3-1)

Split-Level Approval

[4.1 Enable Split Approval](#feature-4-1) [4.2 MTA By Split Setting](#feature-4-2) [4.3 Split Rows in MTA](#feature-4-3) [4.4 Editable Time Comments](#feature-4-4) [4.5 Parent Auto-Update](#feature-4-5) [4.6 Status Filter](#feature-4-6) [4.7 Task Filter Box](#feature-4-7)[4.8 Scheduled Hours Column](#feature-4-8)

Recall & Resubmission

[5.1 Recall Button](#feature-5-1) [5.2 Enable Recall Setting](#feature-5-2) [5.3 Recall Status](#feature-5-3) [5.4 Resubmission After Rejection](#feature-5-4) [5.5 Rejected Times Buttons](#feature-5-5)

Delegated Approval

[6.1 Delegated Approver](#feature-6-1) [6.2 Delegate May Approve](#feature-6-2)

Email Notifications

[7.1 Approval Email](#feature-7-1) [7.2 Approved Email](#feature-7-2) [7.3 Rejected Email](#feature-7-3)

PTO / Time-Off Integration

[8.1 Auto-Submission of PTO](#feature-8-1) [8.2 Auto-Approval of PTO](#feature-8-2) [8.3 PTO in Mass Approval](#feature-8-3)

Configuration & Admin Setup

[9.1 Timesheet Configuration](#feature-9-1) [9.2 Self Approval](#feature-9-2) [9.3 Disable Time Approval](#feature-9-3) [9.4 Share with Manager](#feature-9-4) [9.5 Share with PM](#feature-9-5) [9.6 Approver Can Edit](#feature-9-6) [9.7 Project Based Timesheet](#feature-9-7) [9.8 Reporting](#feature-9-8)

---

## 1. Timesheet Submission

### 1.1 Submit Button on My Timesheets

The primary action that initiates the approval workflow by submitting a timesheet for review.

#### What it does

Displays a **Submit** button on the My Timesheets page that sends the current week's timesheet(s) into the configured Salesforce Approval Process. Upon clicking, the timesheet status changes to "Submitted" and the record becomes read-only.

#### Who it's for

All team members and project resources who track time and need to submit their weekly timesheets for manager or project owner approval.

#### Why use it

Formalizes the time entry review cycle so that hours are verified before they flow into billing, invoicing, and project reporting. Prevents unauthorized changes after submission.

![My Timesheets interface in Klient PSA with the Submit button highlighted and timesheet status indicators visible for each project row](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-my-timesheet-submit-scaled.png)

#### How to Use It

1. Navigate to **My Timesheets** in the Klient PSA app.
2. Enter your time for the current week across all assigned projects and tasks.
3. Review your entries to ensure accuracy.
4. Click the **Submit** button at the top of the page.
5. The system validates the timesheet (checking minimum/maximum hours, custom validation flow, etc.) and, if valid, submits it to the Approval Process.
6. The **Krow__Approval_Status__c** field on the **Krow__Timesheet__c** record changes to **Submitted**.

#### Tips

- The Submit button is hidden when the **Krow__Disable_Time_Approval__c** setting is checked on the **Krow__Krow_Timesheet_Configuration__c** custom setting.
- If **Krow__Enable_Project_Based_Timesheet__c** is enabled, separate timesheet records are created per project, and each is submitted individually through the Approval Process.
- Once submitted, the timesheet becomes read-only. Use the Recall feature (if enabled) to make changes after submission.

### 1.2 Pre-Submission Validation (Custom Validation Flow)

An extensible validation mechanism that runs custom checks before the timesheet is submitted for approval.

#### What it does

Allows administrators to configure a custom Salesforce Flow that executes before the timesheet submission is processed. The flow can validate business rules such as requiring time comments, checking task assignments, or enforcing project-specific policies. If validation fails, the submission is blocked and an error message is displayed.

#### Who it's for

Administrators who need to enforce organization-specific business rules beyond the standard minimum/maximum hours validation.

#### Why use it

Catches data quality issues before timesheets enter the approval workflow, reducing rejection rates and ensuring submitted timesheets meet organizational standards.

#### How to Use It

1. Create an autolaunched Flow with input variables **StartWeekDate**, **EndWeekDate** and **ProjectResourceId**, and output variables **validated** (Boolean) and **timesheetErrorMessage** (Text).
2. Enter the flow's API name in the **Custom Validation Flow** (**Krow__Custom_Validation_Flow__c**) field of the **Krow__Krow_Timesheet_Configuration__c** custom setting.
3. When a user clicks **Submit**, the system invokes the flow before triggering the Approval Process.
4. If the flow returns a failure, the submission is blocked and the user sees the error message defined in the flow.

#### Tips

- Keep validation flows focused and performant to avoid slowing down the submission experience.
- Use descriptive error messages so users understand what to fix before resubmitting.
- Test validation flows thoroughly in a sandbox before enabling in production.

### 1.3 Approval Status Field

The picklist field that tracks where each timesheet stands in the approval lifecycle.

#### What it does

The **Krow__Approval_Status__c** picklist field on **Krow__Timesheet__c** (and **Krow__Timesheet_Split__c** in split mode) records the current approval state. Standard values include: **Submitted**, **Approved**, **Rejected**, and **Recalled**.

#### Who it's for

All users involved in the approval workflow: team members checking their submission status, approvers reviewing pending timesheets, and administrators building reports.

#### Why use it

Provides a single source of truth for timesheet approval state, enabling list views, reports, dashboards, and automation to track the approval pipeline.

#### How to Use It

1. View the **Krow__Approval_Status__c** field on any **Krow__Timesheet__c** record to check its current state.
2. Use Salesforce list views or reports filtered by **Krow__Approval_Status__c** to track pending, approved, or rejected timesheets.
3. In the Mass Timesheet Approval interface, the Approval Status filter lets approvers search by status value.

#### Tips

- Enable Field History Tracking on **Krow__Approval_Status__c** to maintain an audit trail of all status changes.
- The same field exists on **Krow__Timesheet_Split__c** when split-level approval is enabled, allowing per-split status tracking.
- Create a report or dashboard that monitors timesheets stuck in "Submitted" status beyond your target approval SLA.

### 1.4 Timesheet Locking on Submission

Automatic read-only enforcement that prevents changes to submitted timesheets.

#### What it does

When a timesheet is submitted for approval, the record and its associated time entries become read-only on the My Timesheets page. Users cannot add, edit, or delete time entries until the timesheet is either approved, rejected, or recalled.

#### Who it's for

All team members who submit timesheets. This protects the integrity of hours under review.

#### Why use it

Ensures that the hours an approver reviews are the same hours that were submitted. Prevents accidental or intentional edits while the timesheet is under review.

#### How to Use It

1. Submit a timesheet using the **Submit** button on My Timesheets.
2. The timesheet cells become read-only and are no longer editable.
3. To make changes, either wait for rejection or use the **Recall** button (if enabled) to return the timesheet to an editable state.

#### Tips

- The Salesforce Approval Process record lock enforces this behavior. If **Krow__Assigned_Approver_Can_Edit_Record__c** is enabled, the designated approver can still edit the record during approval.
- Locking applies to the My Timesheets user interface. The underlying Salesforce record lock is managed by the Approval Process configuration.

### 1.5 Minimum / Maximum Total Hours Validation

Configurable hour thresholds that prevent submission of timesheets with too few or too many hours.

#### What it does

The **Krow__Min_Total_Hours__c** and **Krow__Max_Total_Hours__c** fields on **Krow__Krow_Timesheet_Configuration__c** define the acceptable range of total hours. When a user clicks Submit, the system checks the Total Hours field against these thresholds. If the total falls outside the range, the submission is blocked with an error message.

#### Who it's for

Administrators who want to enforce minimum weekly hour requirements (e.g., 40 hours) or cap maximum hours to flag overtime.

#### Why use it

Catches incomplete timesheets before they enter the approval queue and flags unusually high hours that may indicate data entry errors.

#### How to Use It

1. Navigate to **Setup** > **Custom Settings** > **Krow__Krow_Timesheet_Configuration__c** > **Manage**.
2. Set the **Krow__Min_Total_Hours__c** field to the minimum required hours (e.g., 40).
3. Set the **Krow__Max_Total_Hours__c** field to the maximum allowed hours (e.g., 60).
4. Save the custom setting. The validation takes effect immediately on the next submission attempt.

#### Tips

- Leave either field blank to skip that side of the validation (e.g., set only Min to enforce minimum without a maximum cap).
- The validation checks the **Krow__Total_Hours__c** field on the timesheet, which sums all time entries across all projects and tasks for that week.
- This validation runs before the Approval Process is triggered, so it is independent of any custom validation flow.

## 2. Mass Timesheet Approval

### 2.1 Timesheet Approval Tab - Mass Approval Interface

The centralized tool for reviewing and approving multiple timesheets at once.

#### What it does

The **Timesheet Approval** tab in the Klient PSA app provides a dedicated Visualforce page (Mass_Timesheet_Approval) where approvers can search, filter, review, and approve or reject multiple timesheets in a single action. It supports configurable columns, inline comments, grouping, pagination, and saved preferences.

#### Who it's for

Project managers, team leads, resource managers, and anyone designated as a timesheet approver who needs to process multiple timesheets efficiently.

#### Why use it

Eliminates the need to open individual timesheet records for approval. A single interface with filters and bulk actions dramatically reduces the time needed to complete the weekly approval cycle.

![Klient PSA Mass Timesheet Approval page showing the search filter area at the top, the results grid grouped by project in the middle, and the approval status selector with Submit action at the bottom](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-mass-approval-interface-scaled.png)

#### How to Use It

1. Navigate to the **Timesheet Approval** tab in the Klient PSA app.
2. Set your desired search filters (date range, resource, account, project, status, etc.).
3. Click **Search** to load matching timesheets into the results grid.
4. Review the timesheet details in the grid columns.
5. Select the timesheets you want to act on using the checkboxes.
6. Choose **Approved** or **Rejected** from the status dropdown and click the action button to process the selected timesheets.

#### Tips

- Your filter selections, group by choice, and records-per-page setting are automatically saved as user preferences via **Krow__User_Preference__c** records and restored the next time you visit the page.
- If **Krow__Mass_Timesheet_Approval_By_Split__c** is enabled on **Krow__Krow_Configuration__c**, the results grid shows individual timesheet splits instead of whole-week timesheet records.
- The interface uses the **MassTimeSheetFieldSet** field set on **Krow__Timesheet__c** to determine which columns appear in the results grid.

### 2.2 Search Filters

The filter controls at the top of the Mass Timesheet Approval interface.

#### What it does

Provides date range filters (**Start Date** and **End Date**), plus entity filters for **Resource**, **Account**, **Project**, and **Project Owner**. These narrow the result set to the timesheets that need attention.

#### Who it's for

Approvers who manage timesheets for specific projects, accounts, or team members and need to focus their review.

#### Why use it

Large organizations can have hundreds of submitted timesheets. Filters help approvers zero in on their specific responsibilities quickly.

#### How to Use It

1. Set the **Start Date** and **End Date** to define the time period. Defaults to the current month start and end dates.
2. Optionally select a **Resource** from the dropdown to see only that person's timesheets.
3. Optionally filter by **Account**, **Project**, or **Project Owner** to narrow results further.
4. Click **Search** to apply the filters.

#### Tips

- The Resource dropdown only shows resources you have approval authority over, unless **Krow__Allow_Timesheet_Self_Approval__c** is enabled (in which case your own name also appears).
- All filter selections are saved as part of your user preferences and restored automatically next time you visit the page.

### 2.3 Approval Status Filter Dropdown

Filters the results grid by the current approval status of timesheets.

#### What it does

A dropdown that filters timesheets by their **Krow__Approval_Status__c** value. The default value is **My Approvals**, which shows only timesheets where the current user is the designated approver and the status is Submitted.

#### Who it's for

Approvers who want to see only the timesheets waiting for their action, or who need to review previously approved or rejected timesheets.

#### Why use it

The "My Approvals" default ensures approvers see only their actionable items, reducing noise and improving efficiency.

#### How to Use It

1. On the Mass Timesheet Approval page, locate the **Approval Status** dropdown.
2. Select **My Approvals** (default) to see only timesheets assigned to you for approval.
3. Alternatively, select a specific status value (e.g., **Submitted**, **Approved**, **Rejected**) to view all timesheets in that state regardless of who the approver is.

#### Tips

- The "My Approvals" filter is the recommended default for daily approval workflows.
- Use the "Submitted" filter (without the "My" qualifier) when you need visibility into all pending timesheets across the organization.

### 2.4 Results Grid with Configurable Columns

The data table that displays matching timesheet records with customizable column layout.

#### What it does

Displays search results in a table format. The columns are controlled by the **MassTimeSheetFieldSet** field set on the **Krow__Timesheet__c** object. Default displayed fields include Account, Total Bill Amount, and Total Cost Amount. Available fields include Project Owner, Total Billable Hours, Total Hours, Total Non-Billable Hours, Utilization, Week Start Date, and Week End Date.

#### Who it's for

Approvers who need to review time data and administrators who want to customize which columns appear.

#### Why use it

Customizable columns let each organization show the most relevant information for their approval decisions without requiring any code changes.

![Klient PSA Mass Approval results table with a checkbox column, configurable data columns, inline approver comment fields, and the approve/reject status dropdown open below the grid](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-results-grid-status-dropdown-scaled.png)

#### How to Use It

1. After running a search, review the columns displayed in the results grid.
2. To customize columns, navigate to **Setup** > **Object Manager** > **Krow__Timesheet__c** > **Field Sets** > **MassTimeSheetFieldSet**.
3. Drag fields between the **Available** and **In the Field Set** sections to add or remove columns.
4. Save the field set. Changes take effect immediately for all users.

#### Tips

- Adding Week Start Date or Week End Date to the field set will display those columns in the grid.
- When split-level approval is enabled, a separate field set controls which split-level fields appear.
- The grid also includes fixed columns for the selection checkbox, resource name, approver comment, and the approve/reject dropdown that are not part of the field set.

### 2.5 Select All / Individual Checkboxes

Bulk and individual selection controls for timesheet records in the results grid.

#### What it does

Each row has a checkbox for individual selection. A **Select All** checkbox at the top selects or deselects all visible rows on the current page. Selected timesheets are included in the bulk approve or reject action.

#### Who it's for

Approvers processing multiple timesheets who want to approve or reject them in a single action.

#### Why use it

Dramatically speeds up the approval process by allowing batch actions instead of one-at-a-time processing.

#### How to Use It

1. Use the **Select All** checkbox to select every timesheet on the current page.
2. Alternatively, check individual rows to select specific timesheets.
3. With timesheets selected, choose the desired action (Approve or Reject) and click the action button.

#### Tips

- Select All only applies to the current page of results. If you have multiple pages, navigate to each page and repeat the selection.
- You can mix selections -- select all and then uncheck individual rows you want to skip.

### 2.6 Approver Comment Column

An inline editable field for adding comments during the approval action.

#### What it does

Each row includes an **Approver Comment** column where the approver can type a comment before approving or rejecting. This comment is recorded with the Approval Process action and is visible on the timesheet record's approval history.

#### Who it's for

Approvers who want to provide feedback, especially when rejecting timesheets so the submitter knows what to fix.

#### Why use it

Provides context for the approval decision. Rejection comments help team members correct and resubmit timesheets faster.

#### How to Use It

1. In the results grid, click the **Approver Comment** field for any timesheet row.
2. Type your comment.
3. The comment is included when you click the approve or reject action button.

#### Tips

- Comments are particularly valuable for rejections so the submitter can understand and address the issue.
- In split-level mode, approvers can also edit the **Time Comments** field directly on each split row.

### 2.7 Approve/Reject Status Dropdown

The action selector that determines whether selected timesheets are approved or rejected.

#### What it does

A dropdown control that defaults to **Submitted** (no action) and can be changed to **Approved** or **Rejected**. When the action button is clicked, all selected timesheets are processed with the chosen status.

#### Who it's for

Approvers taking action on submitted timesheets.

#### Why use it

Provides a clear, explicit action choice that prevents accidental approvals or rejections.

#### How to Use It

1. Select the timesheets you want to act on using the checkboxes.
2. Change the **Status** dropdown from **Submitted** to either **Approved** or **Rejected**.
3. Optionally add approver comments for individual rows.
4. Click the action button to process all selected timesheets.

#### Tips

- The default value of "Submitted" acts as a safety mechanism -- you must explicitly change the dropdown to take action.
- You can process approvals and rejections separately in two passes if you need to approve some and reject others.

### 2.8 Group By Dropdown

Controls how results are organized in the grid.

#### What it does

A dropdown that groups the results grid by a selected dimension. The default grouping is **Project Resource**, which organizes timesheets under each team member's name.

#### Who it's for

Approvers who want to review timesheets organized by team member, project, or other dimensions.

#### Why use it

Grouping makes it easier to review all timesheets for a specific person or project in one place.

#### How to Use It

1. Locate the **Group By** dropdown on the Mass Timesheet Approval page.
2. Select the desired grouping (default: **Project Resource**).
3. Click **Search** to reload results with the new grouping applied.

#### Tips

- The Group By selection is saved as part of your user preferences and restored on your next visit.
- The default "Project Resource" grouping is ideal for managers who approve timesheets for their direct reports.

### 2.9 Pagination / Records Per Page

Controls how many records are displayed per page in the results grid.

#### What it does

Displays results in pages with a configurable number of records per page. The default is **20 records per page**. Navigation buttons allow moving between pages.

#### Who it's for

Approvers who process large volumes of timesheets and need to control how much data is visible at once.

#### Why use it

Prevents page overload when there are hundreds of pending timesheets, while allowing approvers to increase the page size for faster processing.

#### How to Use It

1. After running a search, use the **Previous** and **Next** buttons to navigate between pages.
2. Adjust the records per page setting to display more or fewer records at once.

#### Tips

- The records per page setting is saved in your user preferences.
- Increasing the page size can speed up approval if you regularly use Select All.

### 2.10 Sheet Icon (View Notes) and Clock Icon (View Time Details)

Quick-access icons for viewing additional timesheet information without leaving the page.

#### What it does

Each row includes two icon buttons: a **Sheet icon** that opens the timesheet notes/comments in a popup, and a **Clock icon** that displays the detailed time entries (day-by-day hours and task breakdowns) in an inline detail view.

#### Who it's for

Approvers who need to review the details behind the summary hours before making an approval decision.

#### Why use it

Provides quick access to supporting detail without requiring the approver to navigate away from the Mass Timesheet Approval page.

#### How to Use It

1. In the results grid, click the **Sheet icon** to view notes and comments.
2. Click the **Clock icon** to expand the time detail view showing daily hours and task-level breakdowns.
3. Review the details and close the popup or collapse the detail view when done.

#### Tips

- Use the Clock icon to verify that hours are distributed correctly across the week before approving.
- The Sheet icon is especially useful for checking if the submitter included any notes or explanations.

### 2.11 Saved User Preferences

Automatic persistence of your filter and display settings between sessions.

#### What it does

The Mass Timesheet Approval page automatically saves your filter selections, group by choice, records per page, billable status filter, and other settings to a **Krow__User_Preference__c** record. When you return to the page, these preferences are restored.

#### Who it's for

Regular approvers who use the same filter settings for their weekly approval routine.

#### Why use it

Saves time by eliminating repetitive filter setup. Approvers can jump straight into reviewing and approving timesheets.

#### How to Use It

1. Configure your preferred filters, group by, and records per page settings.
2. Click **Search** to load results. Your preferences are automatically saved.
3. The next time you visit the Timesheet Approval tab, your preferences are automatically restored.

#### Tips

- Use the **Reset** button (see 2.12) to clear saved preferences and return to default settings.
- Preferences are stored per user, so each approver has their own saved configuration.

### 2.12 Reset Button

Clears all saved preferences and restores the Mass Timesheet Approval page to default settings.

#### What it does

Clicking the **Reset** button clears all saved user preferences and restores the page to its default state: dates reset to the current month (start and end), status filter reset to "My Approvals", group by reset to "Project Resource", and all entity filters are cleared.

#### Who it's for

Approvers who want to start fresh or whose saved preferences have become stale.

#### Why use it

Provides a quick way to return to the standard default view without manually clearing each filter.

#### How to Use It

1. Click the **Reset** button on the Mass Timesheet Approval page.
2. All filters and settings revert to their defaults.
3. Click **Search** to load results with the default configuration.

#### Tips

- Default values after reset: Start Date = current month start, End Date = current month end, Approval Status = My Approvals, Group By = Project Resource, Billable Status = Both.

### 2.13 Task Column

A sortable Task column showing which task each row's time was logged against.

#### What it does

Adds a sortable, resizable **TASK** column to the Mass Timesheet Approval results grid. On the timesheet view a single row can cover several tasks, so every task name on that timesheet is listed. On the By Split view the column shows the one task the split belongs to. Long task lists wrap onto additional lines rather than being cut off.

#### Who it's for

Approvers reviewing time in bulk who need to know what the hours were spent on.

#### Why use it

Lets you judge an entry without opening it. Previously the task was only visible by opening the time details for each row (see 2.10).

#### How to Use It

1. Open the **Timesheet Approval** tab and run a search.
2. The **TASK** column appears in the results grid alongside the existing columns.
3. Click the column header to sort by task.
4. Drag the column edge to resize it.

#### Tips

- On timesheet rows that span several tasks, all task names are listed in the one cell.
- The column appears on both the timesheet view and the By Split view (4.3).
- Cells wrap rather than truncate, so long task names stay readable.

## 3. Individual Approval (Standard Salesforce)

### 3.1 Standard Salesforce Approval Request

The native Salesforce approval interface for processing individual timesheet approvals.

#### What it does

When a timesheet is submitted, Salesforce creates an Approval Request that appears in the approver's standard approval queue. The approver can **Approve**, **Reject**, or **Reassign** the request using the native Salesforce UI.

#### Who it's for

Approvers who prefer the standard Salesforce interface or who need to process individual approval requests outside of the Mass Timesheet Approval tool.

#### Why use it

Leverages the familiar Salesforce approval experience. Useful for ad-hoc approvals or when the Mass Timesheet Approval page is not available.

#### How to Use It

1. Receive an approval notification (email or in-app).
2. Navigate to the timesheet record or click the link in the notification.
3. On the record page, locate the **Approval History** related list.
4. Click **Approve**, **Reject**, or **Reassign** as needed.
5. Optionally add a comment and click **Submit** to complete the action.

#### Tips

- The standard approval interface supports reassignment, which the Mass Timesheet Approval tool does not.
- Delegated approvers (see section 6) can also process approvals through this interface.
- For bulk processing, the Mass Timesheet Approval tool (section 2) is significantly more efficient.

## 4. Split-Level Approval

### 4.1 Enable Split Approval Process Setting

The master switch that activates split-level approval for timesheets.

#### What it does

The **Krow__Enable_Split_Approval_Process__c** checkbox on **Krow__Krow_Configuration__c** enables split-level approval. When enabled, users see rejected timesheet splits and a button to resubmit on the My Timesheet page.

#### Who it's for

Administrators who want approvers to approve or reject individual timesheet splits rather than only the whole timesheet.

#### Why use it

Split-level approval lets the approver of a timesheet approve some of its splits and reject others, so the resource corrects and resubmits only the rejected time. It does not change who approves: each timesheet, with all its splits, goes to the approver your approval process assigns, and that approver sees its splits under **My Approvals**. To send different projects to different approvers, turn on **Enable Project Based Timesheet** (**Krow__Enable_Project_Based_Timesheet__c**) so each project gets its own timesheet, and have your approval process assign the timesheet's **Project Owner** (**Krow__Project_Owner__c**). Project Owner is filled in only when the project's owner is a user, not a queue.

![Mass Timesheet Approval page in split mode showing individual timesheet split rows with Billable/Non-Billable status filter dropdown and multi-select Task Filter Box](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-split-approval-both-filter-scaled.png)

#### How to Use It

1. Navigate to **Setup** > **Custom Settings** > **Krow__Krow_Configuration__c** > **Manage**.
2. Check the **Krow__Enable_Split_Approval_Process__c** checkbox.
3. Save the setting.
4. Also enable **Krow__Mass_Timesheet_Approval_By_Split__c** (see 4.2) if you want the Mass Timesheet Approval page to display split rows.

#### Tips

- This setting controls the My Timesheet experience for rejected splits and resubmission. The Mass Timesheet Approval By Split setting (4.2) controls the approver's view.
- Both settings should typically be enabled together for a complete split-level approval workflow.

### 4.2 Mass Timesheet Approval By Split Setting

Controls whether the Mass Timesheet Approval page shows individual splits or whole timesheets.

#### What it does

The **Krow__Mass_Timesheet_Approval_By_Split__c** checkbox on **Krow__Krow_Configuration__c** switches the results grid from showing whole-week **Krow__Timesheet__c** records to showing individual **Krow__Timesheet_Split__c** records.

#### Who it's for

Administrators enabling split-level approval for their organization.

#### Why use it

Provides granular approval at the task level. Approvers can approve billable time on one task while rejecting non-billable time on another.

#### How to Use It

1. Navigate to **Setup** > **Custom Settings** > **Krow__Krow_Configuration__c** > **Manage**.
2. Check the **Krow__Mass_Timesheet_Approval_By_Split__c** checkbox.
3. Save. The Mass Timesheet Approval page now displays individual split rows.

#### Tips

- When unchecked, week-long Timesheet records (each possibly containing multiple splits) are shown instead.
- The Approval Status picklist values are sourced from **Krow__Timesheet_Split__c.Krow__Approval_Status__c** when enabled, and from **Krow__Timesheet__c.Krow__Approval_Status__c** when disabled.

### 4.3 Individual Timesheet Split Rows in MTA Results

How split records appear in the Mass Timesheet Approval results grid.

#### What it does

When split-level approval is enabled, the results grid shows one row per **Krow__Timesheet_Split__c** record. Each row displays the task name, billable/non-billable hours, time comments, and other split-level fields.

#### Who it's for

Approvers reviewing task-level time entries for accuracy and compliance.

#### Why use it

Gives approvers full visibility into how time was allocated across tasks, enabling more informed approval decisions.

#### How to Use It

1. Ensure **Krow__Mass_Timesheet_Approval_By_Split__c** is enabled.
2. On the Mass Timesheet Approval page, run a search.
3. Review the individual split rows, each showing task-specific time data.
4. Select and approve or reject individual splits as needed.

#### Tips

- Splits from the same parent timesheet can have different approval outcomes -- some approved, some rejected.
- The Billable Hours and Non-Billable Hours fields on each split provide a breakdown of how time was categorized.

### 4.4 Editable Time Comments for Approver in Splits Mode

Allows approvers to edit time comments directly on split records during review.

#### What it does

When viewing split rows in the Mass Timesheet Approval interface, approvers can edit the **Time Comments** field directly on each split row, allowing them to correct or enhance time descriptions before approving.

#### Who it's for

Approvers who need to standardize or correct time entry descriptions for billing or reporting purposes.

#### Why use it

Saves the round-trip of rejecting a timesheet just to fix a comment. Approvers can fix minor description issues and approve in one step.

#### How to Use It

1. In split mode, locate the Time Comments column for a split row.
2. Click into the field and edit the comment text.
3. The updated comment is saved when you process the approval action.

#### Tips

- This feature is only available in split mode. In whole-timesheet mode, use the Approver Comment column (2.6) instead.
- Editing time comments changes the actual data on the split record, not just the approval comment.

### 4.5 Parent Timesheet Auto-Updates When All Splits Approved

Automatic status synchronization between split records and the parent timesheet.

#### What it does

When all **Krow__Timesheet_Split__c** records under a parent **Krow__Timesheet__c** are approved, the parent timesheet's **Krow__Approval_Status__c** automatically updates to "Approved."

#### Who it's for

All users and automated processes that reference the parent timesheet status for reporting, billing, or downstream workflows.

#### Why use it

Maintains data consistency between split-level and timesheet-level approval status without manual intervention.

#### How to Use It

1. This is automatic. Approve all splits under a parent timesheet.
2. Once the last split is approved, the parent timesheet status automatically changes to "Approved."

#### Tips

- If even one split remains unapproved or is rejected, the parent timesheet remains in a non-approved state.
- Reports that filter on parent timesheet status will only show "Approved" once all splits are approved.

### 4.6 Status Filter (Billable / Non-Billable / Both)

Filters split-level results by billable status.

#### What it does

A split-only filter dropdown that limits results to **Billable**, **Non-Billable**, or **Both** (default) timesheet splits.

#### Who it's for

Approvers who need to review billable and non-billable time separately, such as finance teams verifying billable hours before invoicing.

#### Why use it

Enables focused review of billable time entries that directly impact revenue, separate from internal or non-billable time.

#### How to Use It

1. This filter is only visible when **Krow__Mass_Timesheet_Approval_By_Split__c** is enabled.
2. Select **Billable**, **Non-Billable**, or **Both** from the status filter dropdown.
3. Click **Search** to apply the filter.

#### Tips

- The default value is "Both." This filter is saved as part of your user preferences.
- Requires field-level access to **Krow__Billable__c** on **Krow__Timesheet_Split__c**.

### 4.7 Task Filter Box

A multi-select filter for narrowing split results to specific tasks.

#### What it does

A multi-select dropdown that lets approvers filter split-level results by specific **Krow__Task__c** records. The dropdown is populated based on the selected project or the tasks present in the current search results.

#### Who it's for

Approvers managing projects with many tasks who want to focus on specific areas of work.

#### Why use it

When a project has dozens of tasks, the task filter helps approvers review time entries for specific work streams without scrolling through unrelated rows.

#### How to Use It

1. This filter is only visible when **Krow__Mass_Timesheet_Approval_By_Split__c** is enabled.
2. Optionally select a **Project** to populate the task list.
3. In the **Task Filter** dropdown, select one or more tasks.
4. Click **Search** to see only splits associated with the selected tasks.

#### Tips

- The task dropdown shows "Select Tasks" as a placeholder. If no project is selected, the task list is populated from the current search results.
- Task filter works in combination with other filters for precise results.

### 4.8 Scheduled Hours Column

A sortable Scheduled Hours column on the By Split view, showing planned hours beside the hours actually logged.

#### What it does

Adds a sortable **SCHEDULED HOURS** column to the By Split results. For each split it shows how many hours the resource was scheduled to work on that split's date, read from the matching weekday on their Task Assignment Schedule, so planned and actual hours sit side by side.

#### Who it's for

Approvers who approve at split level and need to check logged time against the plan before approving.

#### Why use it

Spot a day where someone logged more or less than they were scheduled for without leaving the approval screen to look up the schedule.

#### How to Use It

1. Turn on **Mass Timesheet Approval By Split** (see 4.2).
2. Open the **Timesheet Approval** tab and run a search.
3. The **SCHEDULED HOURS** column appears next to the logged hours on each split row.
4. Click the column header to sort by scheduled hours.

#### Tips

- The value is matched to the split's date — the Monday figure for a Monday split, and so on across Mon to Sun.
- This column appears on the **By Split** view only; it is not shown on the timesheet view.
- It is blank when the resource has no Task Assignment Schedule covering that day.

## 5. Recall & Resubmission

### 5.1 Recall Button on My Timesheets

Allows team members to pull back a submitted timesheet for editing.

#### What it does

Displays a **Recall** button on the My Timesheets page (and Mobile Timesheet) for timesheets that have been submitted but not yet approved or rejected. Clicking Recall removes the pending approval request and clears the timesheet's **Krow__Approval_Status__c**, which returns it to an editable state.

#### Who it's for

Team members who discover errors in their submitted timesheets and need to make corrections before the approver processes them.

#### Why use it

Provides a self-service mechanism for fixing submission errors without requiring the approver to reject the timesheet first.

![My Timesheets page showing the Recall button available on a timesheet with Submitted status, allowing the user to pull back the submission for editing](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-my-timesheet-recall-scaled.png)

#### How to Use It

1. Navigate to **My Timesheets**.
2. Locate a timesheet with **Submitted** status.
3. Click the **Recall** button.
4. The status is cleared (blank) and the timesheet becomes editable again.
5. Make your corrections and click **Submit** to resubmit.

#### Tips

- The Recall button is only visible when **Krow__Enable_Timesheet_Recall__c** is checked on **Krow__Krow_Timesheet_Configuration__c**.
- You can only recall timesheets in "Submitted" status. Once approved or rejected, they cannot be recalled.
- The Recall button also works on the Mobile Timesheet interface.

### 5.2 Enable Timesheet Recall Setting

The configuration toggle that controls whether the Recall button is available.

#### What it does

The **Krow__Enable_Timesheet_Recall__c** checkbox on **Krow__Krow_Timesheet_Configuration__c** controls whether the Recall button appears. When unchecked (default), the Recall button is hidden.

#### Who it's for

Administrators deciding whether to allow team members to recall their own submissions.

#### Why use it

Accommodates different organizational approaches -- strict submission or flexible self-correction.

#### How to Use It

1. Navigate to **Setup** > **Custom Settings** > **Krow__Krow_Timesheet_Configuration__c** > **Manage**.
2. Check the **Krow__Enable_Timesheet_Recall__c** checkbox.
3. Save. The Recall button appears immediately for all users.

#### Tips

- Default value is unchecked (Recall disabled).
- Enabling Recall is recommended for most organizations as it reduces unnecessary rejection cycles.

### 5.3 Recall Status (Returns to Editable State)

The timesheet state after a recall action is performed.

#### What it does

When recalled with the **Recall** button, the pending approval request is removed and **Krow__Approval_Status__c** becomes blank. The timesheet returns to a fully editable state.

#### Who it's for

Team members who have recalled a timesheet and need to understand the next steps.

#### Why use it

Lets the resource correct a submitted timesheet and submit it again without waiting for the approver to reject it. A timesheet recalled with the Recall button has a blank status, like one that was never submitted; the earlier submission stays in the timesheet's Approval History.

#### How to Use It

1. After clicking **Recall**, the timesheet status is cleared (blank).
2. Edit your time entries as needed.
3. Click **Submit** to resubmit the corrected timesheet.

#### Tips

- Timesheets recalled with the **Recall** button have no status, so on the Mass Timesheet Approval page they appear under the **BLANK** status filter, with timesheets that were never submitted. The **Recalled** status appears only when it is set another way, for example on the Mass Timesheet Approval page or by a recall action in your org's approval process.

### 5.4 Resubmission After Rejection (Split-Level Only)

Resubmit individual rejected splits without resubmitting the entire timesheet.

#### What it does

When **Krow__Enable_Split_Approval_Process__c** is enabled and a split is rejected, the user can view and resubmit only those specific splits after making corrections.

#### Who it's for

Team members whose timesheets have partial rejections at the split level.

#### Why use it

Enables surgical correction and resubmission of only the rejected portions, without disturbing approved splits.

#### How to Use It

1. On **My Timesheets**, rejected splits are indicated with the rejected status.
2. Edit the rejected split entries to correct the issues.
3. Click the **Re-submit Rejected Times** button to resubmit only the rejected splits.

#### Tips

- Requires **Krow__Enable_Split_Approval_Process__c** to be enabled.
- Already-approved splits are not affected by the resubmission.

### 5.5 View Rejected Times / Re-submit Rejected Times Buttons

Dedicated buttons for managing rejected time entries on the My Timesheet page.

#### What it does

The My Timesheet page displays a **View Rejected Times** button and a **Re-submit Rejected Times** button when there are rejected splits for the current week.

#### Who it's for

Team members working with split-level approval who need to address rejected time entries.

#### Why use it

Provides a clear, guided workflow for identifying what was rejected and resubmitting only the corrected entries.

#### How to Use It

1. On **My Timesheets**, click **View Rejected Times** to see which splits were rejected.
2. Review the approver's rejection comments.
3. Make corrections to the rejected time entries.
4. Click **Re-submit Rejected Times** to send the corrected splits back for approval.

#### Tips

- These buttons only appear when **Krow__Enable_Split_Approval_Process__c** is enabled and there are rejected splits.

## 6. Delegated Approval

### 6.1 Delegated Approver Configuration

Configuring a backup approver who can act on behalf of the primary approver.

#### What it does

Salesforce allows each user to designate a **Delegated Approver** in their personal settings. The delegated approver receives the same approval requests and can approve, reject, or reassign on behalf of the primary approver.

#### Who it's for

Approvers who may be unavailable (vacation, out of office) and need someone to cover their approval responsibilities.

#### Why use it

Prevents approval bottlenecks when the primary approver is unavailable.

#### How to Use It

1. Navigate to **Setup** > **Users** > select the approver's user record.
2. In the **Approver Settings** section, set the **Delegated Approver** field.
3. Save the user record.

#### Tips

- This is a standard Salesforce feature, not specific to Klient PSA.
- Combine with the "Approver's delegate may also approve" setting (6.2) in the Approval Process.

### 6.2 "Approver's Delegate May Also Approve" Setting

The Approval Process setting that enables delegated approval.

#### What it does

Within the Salesforce Approval Process definition, the **"The approver's delegate may also approve this request"** checkbox must be enabled for delegated approval to function.

#### Who it's for

Administrators configuring the Timesheet Approval Process.

#### Why use it

This is the Approval Process-level switch that allows delegation. Without it, even a configured delegated approver cannot process the request.

#### How to Use It

1. Navigate to **Setup** > **Approval Processes** > select the Timesheet Approval Process.
2. Edit the approval step(s).
3. Check the **"The approver's delegate may also approve this request"** checkbox.
4. Save.

#### Tips

- Must be enabled in combination with a configured Delegated Approver on the user record (6.1).
- Consider enabling by default to provide a safety net.

## 7. Email Notifications

### 7.1 Timesheet Approval Email (to Approver on Submission)

Notification sent to the designated approver when a timesheet is submitted.

#### What it does

When a team member submits a timesheet, an email notification is automatically sent to the designated approver with the submitter's name, timesheet period, total hours, and a link to the approval request.

#### Who it's for

Approvers who need to be notified when new timesheets are ready for review.

#### Why use it

Ensures approvers are promptly notified of pending approvals, reducing delays in the approval cycle.

#### How to Use It

1. This email is configured as part of the Salesforce Approval Process email alert.
2. When a timesheet is submitted, the email is sent automatically.

#### Tips

- Customize the email template in the Approval Process configuration.

### 7.2 Timesheet Approved Email (to Submitter on Approval)

Confirmation email sent when a timesheet is approved.

#### What it does

When an approver approves a timesheet, an email is sent to the submitter confirming the approval.

#### Who it's for

Team members who want confirmation that their submitted timesheets have been approved.

#### Why use it

Provides closure and confirms no further action is needed for that timesheet period.

#### How to Use It

1. Configured as a Final Approval action in the Salesforce Approval Process.
2. Sent automatically when a timesheet is approved.

#### Tips

- Include the approver's comments in the email template.

### 7.3 Timesheet Rejected Email (to Submitter on Rejection)

Notification sent when a timesheet is rejected.

#### What it does

When an approver rejects a timesheet, an email is sent to the submitter with the rejection reason/comments.

#### Who it's for

Team members who need to know their timesheet was rejected and what to fix.

#### Why use it

Ensures prompt notification of rejections so team members can take corrective action quickly.

#### How to Use It

1. Configured as a Final Rejection action in the Salesforce Approval Process.
2. Sent automatically when a timesheet is rejected.

#### Tips

- Strongly encourage approvers to include detailed rejection comments.
- Include rejection comments in the email template for immediate visibility.

## 8. PTO / Time-Off Integration

### 8.1 Auto-Submission of PTO Timesheets

Automatic submission of timesheets generated from approved PTO requests.

#### What it does

When a PTO request is approved, the associated timesheet entries are automatically created and submitted for approval, eliminating manual entry of PTO hours.

#### Who it's for

Team members whose PTO hours need to be reflected on their timesheets automatically.

#### Why use it

Reduces manual data entry and ensures PTO hours are consistently captured on timesheets.

#### How to Use It

1. Submit and receive approval for a PTO request through the standard Klient PSA time-off workflow.
2. The system automatically creates and submits timesheet entries for the PTO days.

#### Tips

- Auto-submitted PTO timesheets are identified by **Krow__Is_From_PTO__c** being set to true.
- Combine with auto-approval (8.2) to fully automate the PTO timesheet lifecycle.

### 8.2 Auto-Approval of PTO and Holiday Timesheets

Recommended configuration to automatically approve PTO and holiday timesheet entries.

#### What it does

By configuring the Approval Process with criteria that auto-approve timesheets where **Krow__Is_From_PTO__c** or **Krow__Is_From_Holidays__c** is true, these entries bypass the manual approval queue. This is a recommended configuration, not a built-in toggle.

#### Who it's for

Administrators who want to streamline PTO and holiday timesheet processing.

#### Why use it

PTO and holidays are pre-approved through their own workflows. A second approval on the timesheet is typically redundant.

#### How to Use It

1. Navigate to **Setup** > **Approval Processes** for the Timesheet object.
2. Add criteria that checks **Krow__Is_From_PTO__c = true** or **Krow__Is_From_Holidays__c = true**.
3. Configure the Approval Process to auto-approve matching timesheets.

#### Tips

- This is a recommended best practice, not a built-in feature. Requires Approval Process configuration.

### 8.3 PTO Identification in Mass Approval

Fields that identify PTO and holiday timesheets in the approval interface.

#### What it does

The **Krow__Is_From_PTO__c** and **Krow__Is_From_Holidays__c** fields indicate whether the time entry was generated from a PTO request or holiday calendar. These can be added to the MassTimeSheetFieldSet.

#### Who it's for

Approvers who need to distinguish PTO and holiday entries from regular project work during review.

#### Why use it

Helps approvers quickly identify PTO and holiday entries, which typically require less scrutiny.

#### How to Use It

1. Add **Krow__Is_From_PTO__c** and/or **Krow__Is_From_Holidays__c** to the **MassTimeSheetFieldSet** field set.
2. Check these fields when reviewing timesheets in Mass Timesheet Approval.

#### Tips

- If auto-approval is configured (8.2), PTO entries may not appear in the "My Approvals" filter.

## 9. Configuration & Admin Setup

### 9.1 Klient Timesheet Configuration Custom Setting

The central custom setting that controls all timesheet approval behaviors.

#### What it does

**Krow__Krow_Timesheet_Configuration__c** is the primary configuration point for timesheet approval features, containing checkboxes and number fields that control submission, recall, self-approval, sharing, hour validation, and more.

#### Who it's for

System administrators configuring the timesheet approval workflow.

#### Why use it

Centralizes all approval-related configuration in a single location, making it easy to enable or disable features without code changes.

![Salesforce Custom Settings edit page for Krow Klient Timesheet Configuration showing checkboxes for Enable Timesheet Recall, Allow Timesheet Self Approval, Disable Time Approval, and other approval settings](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-timesheet-config-approval-settings-scaled.png)

#### How to Use It

1. Navigate to **Setup** > **Custom Settings**.
2. Find **Klient Timesheet Configuration** and click **Manage**.
3. Click **Edit** on the default organization-level record.
4. Configure the desired approval settings (detailed in sections 9.2-9.7).
5. Click **Save**.

#### Tips

- Key fields: **Krow__Enable_Timesheet_Recall__c**, **Krow__Allow_Timesheet_Self_Approval__c**, **Krow__Disable_Time_Approval__c**, **Krow__Share_Timesheet_with_Manager__c**, **Krow__Share_Timesheet_with_Project_Manager__c**, **Krow__Assigned_Approver_Can_Edit_Record__c**, **Krow__Enable_Project_Based_Timesheet__c**, **Krow__Min_Total_Hours__c**, and **Krow__Max_Total_Hours__c**.
- Some settings are on **Krow__Krow_Configuration__c** instead (e.g., **Krow__Enable_Split_Approval_Process__c** and **Krow__Mass_Timesheet_Approval_By_Split__c**).

### 9.2 Allow Timesheet Self Approval

Controls whether users can approve their own timesheets.

#### What it does

**Krow__Allow_Timesheet_Self_Approval__c** controls whether a user sees their own name in the Resource picklist on the Mass Timesheet Approval page. When enabled, users can search for and approve their own timesheets.

#### Who it's for

Administrators configuring approval policies where self-approval is needed.

#### Why use it

Provides flexibility for organizations where certain users need to approve their own timesheets.

#### How to Use It

1. Navigate to **Setup** > **Custom Settings** > **Krow__Krow_Timesheet_Configuration__c** > **Manage**.
2. Check **Krow__Allow_Timesheet_Self_Approval__c**.
3. Save.

#### Tips

- Default: unchecked. The Salesforce Approval Process itself may also need configuration to allow self-approval.

### 9.3 Disable Time Approval

Completely hides the Submit button and disables the approval workflow.

#### What it does

**Krow__Disable_Time_Approval__c** removes the Submit button from My Timesheets and Mobile Timesheet pages.

#### Who it's for

Organizations that track time but do not require a formal approval workflow.

#### Why use it

Removes the approval overhead while keeping time tracking active.

#### How to Use It

1. Navigate to **Setup** > **Custom Settings** > **Krow__Krow_Timesheet_Configuration__c** > **Manage**.
2. Check **Krow__Disable_Time_Approval__c**.
3. Save.

#### Tips

- Default: unchecked. Affects both desktop and mobile interfaces.

### 9.4 Share Timesheet with Manager

Automatically shares timesheet records with the user's Salesforce manager.

#### What it does

**Krow__Share_Timesheet_with_Manager__c** automatically shares timesheet records with the user's manager (Manager field on the User record).

#### Who it's for

Organizations where the reporting manager needs visibility into timesheets, even if not the designated approver.

#### Why use it

Ensures managers have visibility into their team's time entries for oversight and resource management.

#### How to Use It

1. Navigate to **Setup** > **Custom Settings** > **Krow__Krow_Timesheet_Configuration__c** > **Manage**.
2. Check **Krow__Share_Timesheet_with_Manager__c**.
3. Save.

#### Tips

- Default: unchecked. The Manager field on the User record must be populated.

### 9.5 Share Timesheet with Project Manager

Automatically shares timesheet records with the project manager.

#### What it does

**Krow__Share_Timesheet_with_Project_Manager__c** automatically shares timesheet records with the project manager of the associated project.

#### Who it's for

Organizations where project managers need access to review time entries for their projects.

#### Why use it

Gives project managers the visibility they need to monitor project time consumption.

#### How to Use It

1. Navigate to **Setup** > **Custom Settings** > **Krow__Krow_Timesheet_Configuration__c** > **Manage**.
2. Check **Krow__Share_Timesheet_with_Project_Manager__c**.
3. Save.

#### Tips

- Default: unchecked. Particularly useful when **Krow__Enable_Project_Based_Timesheet__c** is enabled.

### 9.6 Assigned Approver Can Edit Record

Allows the designated approver to edit the timesheet during approval.

#### What it does

**Krow__Assigned_Approver_Can_Edit_Record__c** allows the assigned approver to edit timesheet records during the approval process, overriding the standard record lock.

#### Who it's for

Organizations where approvers need to make minor corrections without rejecting.

#### Why use it

Enables approvers to fix minor issues on the spot, significantly speeding up the approval process.

#### How to Use It

1. Navigate to **Setup** > **Custom Settings** > **Krow__Krow_Timesheet_Configuration__c** > **Manage**.
2. Check **Krow__Assigned_Approver_Can_Edit_Record__c**.
3. Save.

#### Tips

- Default: unchecked. Use with caution as it allows the approver to change the data they are approving.

### 9.7 Enable Project Based Timesheet

Controls whether timesheets are created per project or per user.

#### What it does

**Krow__Enable_Project_Based_Timesheet__c** controls whether individual timesheet records are created per project when saved from My Timesheets. Recommended when the Project Owner is the Approver.

#### Who it's for

Administrators configuring timesheet structure for project-owner-based approval.

#### Why use it

Each project's timesheet can be routed to the correct project owner for approval.

#### How to Use It

1. Navigate to **Setup** > **Custom Settings** > **Krow__Krow_Timesheet_Configuration__c** > **Manage**.
2. Check or uncheck **Krow__Enable_Project_Based_Timesheet__c**.
3. Save.

#### Tips

- Default: checked (project-based timesheets enabled). Changing affects new timesheets only; existing records are not restructured.

### 9.8 Reporting: Submitted List View and Approval Status History

Built-in reporting capabilities for tracking timesheet approval activity.

#### What it does

Klient PSA provides list views on **Krow__Timesheet__c** filtered by **Krow__Approval_Status__c**. Enabling Field History Tracking on this field creates an audit trail of all status changes.

#### Who it's for

Managers, administrators, and compliance teams who need visibility into the approval pipeline and audit history.

#### Why use it

List views provide real-time visibility; field history tracking supports audit and compliance requirements.

#### How to Use It

1. Navigate to **Krow__Timesheet__c** list views and select "Submitted Timesheets" or create a custom view.
2. To enable history tracking: **Setup** > **Object Manager** > **Krow__Timesheet__c** > **Fields & Relationships** > **Set History Tracking** and check **Krow__Approval_Status__c**.

#### Tips

- Create dashboards that show pending approvals by age to identify bottlenecks.
- Field history tracking stores up to 18 months of changes (24 months with Shield Field Audit Trail).

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Submit Button on My Timesheets | Timesheet Submission | Initiate the approval workflow for a weekly timesheet |
| 1.2 | Pre-Submission Validation | Timesheet Submission | Enforce custom business rules before submission |
| 1.3 | Approval Status Field | Timesheet Submission | Track the current approval state of a timesheet |
| 1.4 | Timesheet Locking | Timesheet Submission | Prevent edits to submitted timesheets |
| 1.5 | Min/Max Total Hours Validation | Timesheet Submission | Enforce hour thresholds before submission |
| 2.1 | Mass Timesheet Approval Interface | Mass Timesheet Approval | Bulk review and approve/reject timesheets |
| 2.2 | Search Filters | Mass Timesheet Approval | Narrow timesheets by date, resource, account, project |
| 2.3 | Approval Status Filter | Mass Timesheet Approval | Filter by approval status (default: My Approvals) |
| 2.4 | Results Grid | Mass Timesheet Approval | View timesheet data with customizable columns |
| 2.5 | Select All / Checkboxes | Mass Timesheet Approval | Select timesheets for bulk actions |
| 2.6 | Approver Comment | Mass Timesheet Approval | Add inline comments during approval/rejection |
| 2.7 | Approve/Reject Dropdown | Mass Timesheet Approval | Choose the action to apply |
| 2.8 | Group By Dropdown | Mass Timesheet Approval | Organize results by resource, project, or other |
| 2.9 | Pagination | Mass Timesheet Approval | Control records displayed per page |
| 2.10 | Sheet & Clock Icons | Mass Timesheet Approval | View notes and detailed time entries inline |
| 2.11 | Saved User Preferences | Mass Timesheet Approval | Persist filter and display settings |
| 2.12 | Reset Button | Mass Timesheet Approval | Restore all settings to defaults |
| 2.13 | Task Column | Mass Approval | See which task each row of time belongs to |
| 3.1 | Standard SF Approval | Individual Approval | Approve, reject, or reassign via native SF UI |
| 4.1 | Enable Split Approval | Split-Level Approval | Activate split-level approval |
| 4.2 | MTA By Split Setting | Split-Level Approval | Show individual splits in Mass Approval |
| 4.3 | Split Rows in MTA | Split-Level Approval | Review individual task-level splits |
| 4.4 | Editable Time Comments | Split-Level Approval | Approver edits time comments on splits |
| 4.5 | Parent Auto-Update | Split-Level Approval | Parent status syncs when all splits approved |
| 4.6 | Billable Status Filter | Split-Level Approval | Filter splits by billable status |
| 4.7 | Task Filter Box | Split-Level Approval | Multi-select filter for specific tasks |
| 4.8 | Scheduled Hours Column | Split-Level Approval | Compare planned hours against logged hours per day |
| 5.1 | Recall Button | Recall & Resubmission | Pull back a submitted timesheet |
| 5.2 | Enable Recall Setting | Recall & Resubmission | Toggle Recall button visibility |
| 5.3 | Recall Status | Recall & Resubmission | Returns timesheet to editable state |
| 5.4 | Resubmission After Rejection | Recall & Resubmission | Resubmit only rejected splits |
| 5.5 | Rejected Times Buttons | Recall & Resubmission | View and resubmit rejected entries |
| 6.1 | Delegated Approver | Delegated Approval | Designate a backup approver |
| 6.2 | Delegate May Approve | Delegated Approval | Enable delegation in Approval Process |
| 7.1 | Approval Email | Email Notifications | Notify approver of new submission |
| 7.2 | Approved Email | Email Notifications | Confirm approval to submitter |
| 7.3 | Rejected Email | Email Notifications | Notify submitter of rejection |
| 8.1 | Auto-Submission of PTO | PTO / Time-Off | Auto-submit timesheets from PTO requests |
| 8.2 | Auto-Approval of PTO/Holiday | PTO / Time-Off | Auto-approve PTO entries via Approval Process |
| 8.3 | PTO Identification | PTO / Time-Off | Is From PTO / Is From Holiday fields |
| 9.1 | Timesheet Configuration | Configuration | Central custom setting for all approval toggles |
| 9.2 | Self Approval | Configuration | Let users approve their own timesheets |
| 9.3 | Disable Time Approval | Configuration | Hide Submit button |
| 9.4 | Share with Manager | Configuration | Auto-share with user's manager |
| 9.5 | Share with PM | Configuration | Auto-share with project manager |
| 9.6 | Approver Can Edit | Configuration | Allow approver to edit during approval |
| 9.7 | Project Based Timesheet | Configuration | Create separate timesheets per project |
| 9.8 | Reporting | Configuration | Monitor approval pipeline and audit trail |

**Total Features: 47**
