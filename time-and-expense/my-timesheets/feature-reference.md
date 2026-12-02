---
title: "My Timesheets - Feature Reference"
type: "Feature Reference"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000933VKAQ"
keywords: "my timesheets reference, timesheet features, time entry, comments mode, submit timesheet, custom settings, toolbar toggles, Klient PSA, comment icon missing, notes hidden, greyed out timesheet, column width, timesheet layout, No Group, group rows, timesheet grouping, minimum rows, lavender, purple column, highlighted day, coloured day, colored day, holiday colour, holiday color, PTO colour, PTO color"
---

# My Timesheets - Feature Reference

> Comprehensive reference for all 23 My Timesheets capabilities including grid interface, 8 toolbar toggles, Comments Mode, Submit/Recall, and 50+ custom settings.

*Feature Reference · [My Timesheets](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000933VKAQ)*

---

Feature Reference

# My Timesheets

Comprehensive documentation for all My Timesheets capabilities organized by category.

Main Interface and Navigation

[1.1 Timesheet Grid Interface](#feature-1-1) [1.2 View Options](#feature-1-2) [1.3 Resource Picklist](#feature-1-3) [1.4 Utilization and Hours Metrics](#feature-1-4) [1.5 Custom Timesheet Message](#feature-1-5)

Time Entry and Editing

[2.1 Add Row and New Time Entry](#feature-2-1) [2.2 Inline Hour and Notes Editing](#feature-2-2) [2.3 Copy From Previous Week and Copy From Schedule](#feature-2-3) [2.4 Row Management (Kebab Menu)](#feature-2-4)

Comments Mode

[3.1 Comments Mode](#feature-3-1)

Submit and Approval

[4.1 Submit Timesheet](#feature-4-1) [4.2 Recall Timesheet](#feature-4-2) [4.3 View Rejected Splits](#feature-4-3)

Display and Customization

[5.1 Conditional Formatting and Color Coding](#feature-5-1) [5.2 Column Configuration](#feature-5-2) [5.3 Keyboard Navigation](#feature-5-3) [5.4 Group Rows](#feature-5-4)

Special Entries

[6.1 Holiday and PTO Time Entries](#feature-6-1) [6.2 Timesheet Splits (Month Boundary)](#feature-6-2)

Administration

[7.1 Timesheet Configuration Custom Settings](#feature-7-1) [7.2 Custom Validation Flow](#feature-7-2) [7.3 Timesheet Sharing and Permissions](#feature-7-3) [7.4 Booked-Only Time Entry](#feature-7-4)

---

## 1. Main Interface and Navigation

### 1.1 Timesheet Grid Interface

The core desktop Visualforce page grid for entering weekly time against projects and tasks.

#### What it does

Displays a weekly timesheet grid with project and task rows, day-of-week columns, inline hours entry cells, a **Save** button, column totals per day, and a grand total. Each row represents a unique project/task combination for the selected week.

#### Who it's for

All resources who track time in Klient PSA, including team members, project managers, and contractors.

#### Why use it

Provides a single-page weekly view for fast, efficient time entry without navigating between multiple records. Column and grand totals help verify hours before submission.

![Screenshot of the complete My Timesheets grid showing toolbar, rows, columns, summary bar, and action buttons](https://klient.com/wp-content/uploads/2026/07/main-grid-overview-all-interface-elements-v2-scaled.png)

#### How to Use It

1. Navigate to **App Launcher** → **Klient** → **My Timesheets**.
2. The grid displays the current week by default. Use the **date navigation arrows** to move to a different week.
3. Click into any hour cell at the intersection of a project/task row and a day column.
4. Enter hours as a decimal (e.g., 1.5) or in HH:MM format (e.g., 1:30).
5. Review the **column totals** at the bottom of each day column and the **grand total** on the right.
6. Click **Save** to save all entered hours.

#### Tips

- Unsaved changes are highlighted in yellow so you can easily spot edits before saving.
- Column totals update dynamically as you enter hours, giving you a running daily total.
- The grid supports both decimal (1.25) and time format (1:15) for hour entry.
- When the **Display Timesheets By Alpha When Saved (Krow__Display_Timesheets_By_Alpha_When_Saved__c)** setting is enabled, rows are sorted alphabetically after saving.

### 1.2 View Options

Eight options in the View Options (gear) menu control the visibility and behavior of timesheet components.

#### What it does

Provides eight options that modify the grid display: **Comments Mode** (switches to Comments Mode), **Hide Weekends** (hides Saturday and Sunday columns), **Sch vs Bill Log** (shows SCH/BILL/VAR columns for scheduled hours, billed hours, and variance), **PAS** (shows the Project Assignment Schedule column), **TAS** (shows the Task Assignment Schedule column), **PAS Component** (shows the PAS Component section below the grid), **TAS Component** (shows the TAS Component section below the grid), and **Calendar** (shows or hides the calendar integration panel).

#### Who it's for

All timesheet users who want to customize their weekly view. Managers benefit from Sch vs Bill Log for tracking scheduled versus actual hours.

#### Why use it

Reduces visual clutter by showing only the columns and sections relevant to your workflow. Hide weekends for Monday-to-Friday teams, or show schedule comparisons for project tracking.

![Screenshot of the toolbar area with all 8 toggles labeled: Comments, Hide Weekends, Sch vs Bill Log, PAS, TAS, PAS Component, TAS Component, Calendar](https://klient.com/wp-content/uploads/2026/07/toolbar-toggles-all-8-options-labeled-v2-scaled.png)

#### How to Use It

1. Click the **View Options** (gear) icon on the toolbar above the timesheet grid.
2. Click any option to switch it on or off:

  - **Comments Mode** – Switches the entire grid to Comments Mode for inline day-by-day notes entry (see section 3.1).
  - **Hide Weekends** – Hides the Saturday and Sunday columns, displaying only Monday through Friday.
  - **Sch vs Bill Log** – Adds three columns to each row: **SCH** (scheduled hours), **BILL** (billed hours), and **VAR** (variance between scheduled and billed).
  - **PAS** – Adds a Project Assignment Schedule column showing assigned project hours.
  - **TAS** – Adds a Task Assignment Schedule column showing assigned task hours.
  - **PAS Component** – Shows the PAS Component section below the main grid.
  - **TAS Component** – Shows the TAS Component section below the main grid.
  - **Calendar** – Shows or hides the calendar integration panel. Refer to the My Timesheets Calendar feature documentation for details.

3. Your choices are saved for your user and come back the next time you open My Timesheets.

#### Tips

- The **Hide Weekends** toggle is useful for teams that only work Monday through Friday, freeing up screen space.
- The **Sch vs Bill Log** toggle helps project managers compare planned versus actual hours at a glance.
- PAS and TAS toggles are controlled by the **Enable Project Schedule On Timesheet (Krow__Enable_Project_Schedule_On_Timesheet__c)** and **Enable Task Assignment Schedule On TS (Krow__Enable_Task_Assignment_Schedule_On_TS__c)** custom settings respectively.
- The **Comments Mode** option is controlled by the **Enable Comments Mode in My Timesheet (Krow__Enable_Comments_Mode_in_My_Timesheet__c)** custom setting and must be enabled by an admin before it appears.

### 1.3 Resource Picklist

A dropdown that allows managers to view and edit other resources' timesheets.

#### What it does

Displays a picklist of resources whose timesheets the current user can access. Selecting a different resource loads their timesheet grid, allowing the manager to view or edit hours on their behalf.

#### Who it's for

Project managers and team leads who need to review or enter time for their team members.

#### Why use it

Enables managers to oversee team time entry without requiring each team member to log in, and helps catch missing or incorrect entries before submission.

![Screenshot of the Resource Picklist at the top of My Timesheets with resource names visible](https://klient.com/wp-content/uploads/2026/07/resource-picklist-dropdown-selecting-resources-scaled.png)

#### How to Use It

1. Locate the **resource picklist** at the top of the My Timesheets page.
2. Click the dropdown to see a list of resources you can manage.
3. Select a team member's name from the list.
4. The grid reloads to display that resource's timesheet for the selected week.
5. Edit hours, add rows, or review entries as needed, then click **Save**.

#### Tips

- **Enable Project Manager Picklist (Krow__Enable_Project_Manager_Picklist__c)** adds the resources that have a Project Assignment on a project you manage. You manage a project when your own Project Resource (linked to your User) has a Project Assignment on it with **Owner (Krow__IsOwner__c)** checked, or, from 51.9, when you are the project's record owner. Listed resources do not need a User, so subcontractors without a Salesforce login can appear.
- **Enable Team Picklist (Krow__Enable_Team_Picklist__c)** adds the resources whose User has you as Manager (direct reports only).
- **Enable Resource Picklist (Krow__isManager__c)** lists every resource, so set it only for people who may enter time for anyone.
- Every listed resource must have **Active** and **Timesheet User (Krow__Timesheet_User__c)** checked.
- Both settings can be enabled simultaneously. The picklist will combine resources from both sources.
- If none of these three settings is enabled, the picklist shows only your own resource and cannot be changed.

### 1.4 Utilization and Hours Metrics

A summary bar displaying total hours, billable/non-billable breakdown, and utilization percentage.

#### What it does

Shows a metrics bar with four values: **Total Hours**, **Billable Hours**, **Non-Billable Hours**, and **Utilization %** (billable hours divided by total hours). Updates dynamically as hours are entered.

#### Who it's for

Resources and managers who track billable utilization rates for performance monitoring and project profitability.

#### Why use it

Provides instant visibility into weekly billable versus non-billable time, helping resources and managers monitor utilization targets without running separate reports.

![Screenshot of the summary bar showing Total Hours, Billable Hours, Non-Billable Hours, and Utilization percentage](https://klient.com/wp-content/uploads/2026/07/utilization-hours-metrics-summary-bar-scaled.png)

#### How to Use It

1. The utilization bar appears automatically above the timesheet grid (when enabled).
2. Review the four metrics: **Total Hours**, **Billable Hours**, **Non-Billable Hours**, and **Utilization %**.
3. As you enter or modify hours in the grid, the metrics update in real time.
4. Use the utilization percentage to gauge whether you are meeting your weekly billable targets.

#### Tips

- The utilization bar can be hidden by enabling **Disable Utilization Display On Timesheet (Krow__Disable_Utilization_Display_On_Timesheet__c)** set to **true**.
- Utilization percentage is calculated as: Billable Hours / Total Hours x 100.
- The billable flag on each time entry row determines whether hours count as billable or non-billable.

### 1.5 Custom Timesheet Message

An admin-configurable message displayed above the timesheet grid.

#### What it does

Displays a custom text message above the timesheet grid, configured by administrators through the **Timesheet Message (Krow__Timesheet_Message__c)** custom setting field. Use it for announcements, reminders, or instructions.

#### Who it's for

Administrators who need to communicate timesheet-related announcements, and all resources who see the message when they access My Timesheets.

#### Why use it

Provides a direct communication channel on the timesheet page itself, ensuring resources see important messages like submission deadlines, policy changes, or holiday reminders without relying on email.

#### How to Use It

1. Navigate to **Setup** → **Custom Settings** → **Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c)**.
2. Click **Manage**, then select the appropriate hierarchy level (organization default, profile, or user).
3. Enter your message text in the **Timesheet Message (Krow__Timesheet_Message__c)** field.
4. Click **Save**. The message appears immediately above the grid for all affected users.

#### Tips

- Set the message at the organization level to display it for all users, or at a profile/user level for targeted messaging.
- Clear the field to remove the message. An empty field means no message is displayed.
- Use concise, action-oriented messages such as "Submit timesheets by Friday 5:00 PM" for maximum impact.

## 2. Time Entry and Editing

### 2.1 Add Row and New Time Entry

Add new project/task rows to the timesheet grid using the Add Row button and search dropdowns.

#### What it does

The **Add Row** button inserts a new blank row into the timesheet grid. Dropdown fields allow you to search and select a project, task, account, and role for the new time entry row.

#### Who it's for

All resources who need to log time against projects and tasks not already present in their weekly timesheet.

#### Why use it

Quickly add time entries for any project/task combination without leaving the timesheet page, keeping all weekly time in one view.

![Screenshot of the Add Row area with project and task combo box dropdowns and search functionality](https://klient.com/wp-content/uploads/2026/07/add-row-project-task-search-dropdowns-v2-scaled.png)

#### How to Use It

1. Click the **Add Row** button at the bottom of the timesheet grid.
2. A new blank row appears with dropdown search fields.
3. Click the **Project** dropdown and type to search for the desired project. Select it from the results.
4. Click the **Task** dropdown and select the appropriate task under that project.
5. Optionally, select an **Account** and **Role** if required by your organization's configuration.
6. Enter hours in the day columns for the new row.
7. Click **Save** to save the new time entry.

#### Tips

- The number of blank rows added by default is controlled by **No Of New Rows On My Timesheet (Krow__No_Of_New_Rows_On_My_Timesheet__c)**.
- Project and task fields can be required based on **Project Required (Krow__Project_Required__c)** and **Task Required (Krow__Task_Required__c)** settings.
- Account can be required via the **Account Required (Krow__Account_Required__c)** setting.
- When **Display Assigned Tasks Only (Krow__Display_Assigned_Tasks_Only__c)** is enabled, the task dropdown shows only tasks where the resource has a Task Assignment that is open for time entry. Tasks of a Global Project are always shown to everyone.
- The **Enable Project Typeahead (Krow__Enable_Project_Typeahead__c)** setting enables type-ahead search in the project field for faster selection.

### 2.2 Inline Hour and Notes Editing

Enter hours and notes directly in grid cells with visual indicators for unsaved changes.

#### What it does

Each day cell accepts hour values in decimal (e.g., 1.5) or HH:MM format (e.g., 1:30). A speech bubble icon in each day cell opens a note input for day-specific comments. The icon appears once the cell has hours, or already has a note, so enter the hours first and then click the icon. To write notes without entering hours first, or to see a note box under every day, use [Comments Mode (3.1)](#feature-3-1). Cells with unsaved changes are highlighted in yellow.

#### Who it's for

All resources entering time, especially those who need to add context notes describing what work was performed each day.

#### Why use it

Inline editing keeps you in the grid without pop-ups or page navigation. Notes provide audit trail detail and context for approvers reviewing time entries.

![Screenshot of a grid row with hours entered, speech bubble icon for notes, and yellow highlight for unsaved changes](https://klient.com/wp-content/uploads/2026/07/inline-editing-notes-speech-bubble-yellow-highlight-v2-scaled.png)

#### How to Use It

1. Click into any hour cell in the grid to start editing.
2. Type hours as a decimal (e.g., **2.5**) or in time format (e.g., **2:30**).
3. The cell highlights in **yellow** to indicate unsaved changes.
4. To add a note, enter the hours first, then click the **speech bubble icon** in that day cell. The icon only appears on a cell that has hours or already has a note.
5. Enter your note in the text area that appears and click away or press Tab to close it.
6. A filled speech bubble icon indicates that a note exists for that day.
7. Click **Save** to persist all hours and notes. The yellow highlighting clears upon successful save.

#### Tips

- Notes can be made mandatory using the **Notes Required (Krow__Notes_Required__c)** custom setting.
- Comments can be disabled entirely via **Disable Comments (Krow__Disable_Comments__c)**.
- The yellow highlight is a visual safety net ensuring you do not accidentally navigate away without saving.
- Hour values are stored as decimals regardless of input format. Entering 1:30 is stored as 1.5.

### 2.3 Copy From Previous Week and Copy From Schedule

Two buttons to pre-populate timesheet rows from the previous week's entries or from the project schedule.

#### What it does

**Copy From Previous Week** copies the project/task rows from the prior week's timesheet into the current week; Holiday and PTO rows, and rows on archived projects or projects closed for time entry, are skipped. **Copy From Schedule** adds one row for each project, task and role that has a Task Assignment Schedule for the resource in that week. Hours are copied too only when **Copy Time Entries (Krow__Copy_Time_Entries__c)** is checked; it is off by default, so only the rows are added.

#### Who it's for

Resources with consistent weekly assignments who want to avoid re-adding the same rows manually each week.

#### Why use it

Saves significant time by pre-populating rows, reducing repetitive data entry. Especially useful for resources working on the same projects week after week.

#### How to Use It

1. On an empty or partially filled timesheet, click **Copy From Previous Week** to import rows from the prior week.
2. The grid populates with the same project/task rows as last week. With **Copy Time Entries (Krow__Copy_Time_Entries__c)** off (the default), only the rows are added; with it on, last week's hours are copied too.
3. Alternatively, click **Copy From Schedule** to populate rows based on your assigned project and task schedule.
4. Enter hours for the current week in the pre-populated rows.
5. Click **Save** to save your time entries.

#### Tips

- Both buttons appear at the bottom of the grid next to **Add Row**.
- If last week had no timesheet entries, **Copy From Previous Week** will not add any rows.
- **Copy From Schedule** adds a row for each Task Assignment Schedule the resource has in that week.
- **Copy Time Entries (Krow__Copy_Time_Entries__c)** controls whether hours are copied too: last week's hours for **Copy From Previous Week**, and scheduled hours for **Copy From Schedule**. When it is off, only the rows are added.

### 2.4 Row Management (Kebab Menu)

A three-dot menu on each row providing quick actions: view project, view task, view timesheet, and delete row.

#### What it does

Each timesheet row has a **kebab menu** (three-dot icon) that provides context actions: **View Project** (opens the project record), **View Task** (opens the task record), **View Timesheet** (opens the timesheet record, conditional on configuration), and **Delete Row** (removes the row from the grid).

#### Who it's for

All resources who need quick navigation to related records or who want to remove incorrectly added rows.

#### Why use it

Provides direct navigation to project and task details without leaving the timesheet, and offers a clean way to remove unwanted rows.

![Screenshot of the three-dot kebab menu expanded showing View Project, View Task, View Timesheet, Delete Row options](https://klient.com/wp-content/uploads/2026/07/kebab-menu-expanded-all-options-v2-scaled.png)

#### How to Use It

1. Locate the **three-dot icon** (kebab menu) on the right side of any timesheet row.
2. Click the icon to expand the context menu.
3. Select an action:

  - **View Project** – Opens the project record in a new tab.
  - **View Task** – Opens the task record in a new tab.
  - **View Timesheet** – Opens the timesheet record (available when **Enable View Timesheet Button (Krow__Enable_View_Timesheet_Button__c)** is enabled).
  - **Delete Row** – Removes the row from the grid. Unsaved rows are removed immediately; saved rows require confirmation.

#### Tips

- The **View Timesheet** option only appears when **Enable View Timesheet Button (Krow__Enable_View_Timesheet_Button__c)** is set to **true**.
- Deleting a row does not delete the underlying timesheet record if it has already been saved. It removes it from the current grid view.
- Use **View Project** or **View Task** for quick access to project details, budgets, or task descriptions without navigating away from timesheets.

## 3. Comments Mode

### 3.1 Comments Mode

A toggle-activated alternative grid view that replaces hour cells with inline day-by-day notes fields for detailed time entry documentation.

#### What it does

Switches the entire timesheet grid to Comments Mode, replacing hour input cells with inline text fields for day-by-day notes. The grid retains project/task comboboxes, a status column with approval icons, **Add Row**, **Copy From Previous Week**, **Copy From Schedule** buttons, and column/grand totals. Each day column shows a text input for entering detailed comments about work performed.

#### Who it's for

Resources and organizations that require detailed daily descriptions of work performed alongside time entries, such as consulting firms or teams with strict audit requirements.

#### Why use it

Provides a dedicated view optimized for entering detailed notes for every day and every project/task, rather than using the small speech bubble pop-ups on the standard grid. Ideal for teams where notes are mandatory or reviewed during approvals.

![Screenshot of Comments Mode showing full grid with inline notes per day, status column, and project/task comboboxes](https://klient.com/wp-content/uploads/2026/07/comments-mode-full-grid-inline-notes-v2-scaled.png)

#### How to Use It

1. Click the **Comments** toggle on the toolbar to switch to Comments Mode.
2. The grid reloads with text input fields for each day column instead of hour-only cells.
3. Click into any day cell and type your notes describing the work performed.
4. The **status column** displays icons indicating the approval status of each row (e.g., submitted, approved, rejected).
5. Use **Add Row**, **Copy From Previous Week**, or **Copy From Schedule** to manage rows just as in the standard grid.
6. Click **Save** to save all notes.
7. Toggle **Comments** off to return to the standard hour-entry grid.

#### Tips

- Comments Mode must be enabled by an administrator via the **Enable Comments Mode in My Timesheet (Krow__Enable_Comments_Mode_in_My_Timesheet__c)** custom setting before the toggle appears.
- Hours entered in the standard grid are preserved when switching to Comments Mode and back.
- Comments Mode is a full desktop grid experience, not a simplified mobile view.
- The column and grand totals still display hour sums even in Comments Mode, so you can verify total hours while editing notes.

## 4. Submit and Approval

### 4.1 Submit Timesheet

Submit the weekly timesheet for approval, locking rows from further editing.

#### What it does

The **Submit** button saves all pending changes and submits the timesheet for approval. Upon submission, all rows become locked (read-only), preventing further edits until the timesheet is rejected or recalled. Approved rows stay read-only. Supports custom validation flows that can run pre-submission checks.

#### Who it's for

All resources who enter time and need to submit it for manager or project manager approval.

#### Why use it

Formalizes the time entry process by routing timesheets through an approval workflow, ensuring hours are reviewed and approved before being used for billing or reporting.

![Screenshot of the Submit/Recall buttons and rows showing locked status icons after timesheet submission](https://klient.com/wp-content/uploads/2026/07/submit-button-locked-rows-after-submission-scaled.png)

#### How to Use It

1. Complete all time entries for the week and verify the totals.
2. Click the **Submit** button on the toolbar.
3. If a custom validation flow is configured (see section 7.2), it runs first. If validation fails, submission is blocked and an error message is displayed.
4. On successful submission, all timesheet rows become locked and the status changes to **Submitted**.
5. The approver receives a notification to review the timesheet.

#### Tips

- The **Submit** button is hidden when **Disable Time Approval (Krow__Disable_Time_Approval__c)** is set to **true**. In this configuration, timesheets do not go through an approval process.
- The **Allow New Time Entry After Submit (Krow__Allow_New_Time_Entry_After_Submit__c)** setting controls whether users can add new rows after submission.
- Minimum and maximum hour thresholds can be enforced before submission using **Min Total Hours (Krow__Min_Total_Hours__c)** and **Max Total Hours (Krow__Max_Total_Hours__c)**.
- The **Allow Timesheet Self Approval (Krow__Allow_Timesheet_Self_Approval__c)** setting determines whether users can approve their own timesheets.

### 4.2 Recall Timesheet

Recall a submitted timesheet to make corrections before it is approved.

#### What it does

The **Recall** button pulls back a submitted timesheet, clearing its approval status and unlocking the rows for editing. Only available when the timesheet is in Submitted status and recall is enabled.

#### Who it's for

Resources who need to correct errors or add missing time entries after submitting their timesheet but before it has been approved.

#### Why use it

Provides a self-service way to fix mistakes without asking a manager to reject the timesheet, reducing back-and-forth communication.

#### How to Use It

1. Navigate to the week with the submitted timesheet.
2. Verify the timesheet status is **Submitted** (not yet approved).
3. Click the **Recall** button on the toolbar.
4. The timesheet's approval status is cleared and rows become editable again.
5. Make your corrections and click **Submit** again when ready.

#### Tips

- The **Recall** button only appears when **Enable Timesheet Recall (Krow__Enable_Timesheet_Recall__c)** is set to **true** and the timesheet status is Submitted.
- Once a timesheet has been approved, it cannot be recalled and stays read-only on My Timesheets. Approved time that is not invoiced can still be corrected on Mass Timesheet Operations.
- After recalling, the timesheet's approval status is cleared and the previous submission is cancelled.

### 4.3 View Rejected Splits

View and resubmit rejected timesheet splits directly on the timesheet grid.

#### What it does

When the organization is configured to approve timesheets by split (rather than by whole timesheet), individual splits can be rejected. The **Re-submit Rejected Times** button displays a count of rejected splits and allows the resource to view and resubmit them inline on the grid.

#### Who it's for

Resources in organizations that use split-based timesheet approval, where individual time entries or date ranges can be independently approved or rejected.

#### Why use it

Allows resources to quickly identify which specific time entries were rejected, make corrections, and resubmit only the affected splits without resubmitting the entire timesheet.

#### How to Use It

1. If any splits have been rejected, the **Re-submit Rejected Times** button appears on the toolbar showing the count of rejected entries (e.g., "Re-submit Rejected Times (3)").
2. Click the button to view the rejected splits highlighted on the grid.
3. Review the rejected entries and make any necessary corrections.
4. Click **Re-submit Rejected Times** to resubmit the corrected entries for approval.

#### Tips

- This feature only applies when the organization is configured for split-based approval, not whole-timesheet approval.
- The count in parentheses on the button reflects the current number of rejected splits.
- Rejected splits remain editable so you can correct the issues identified by the approver before resubmitting.

## 5. Display and Customization

### 5.1 Conditional Formatting and Color Coding

Automatic color coding of hour cells based on configurable thresholds.

#### What it does

Applies color-coded backgrounds to hour cells in the timesheet grid based on threshold values. Cells change color to indicate whether entered hours meet, exceed, or fall below expected levels, providing an at-a-glance visual indicator of time entry status.

#### Who it's for

Resources and managers who want instant visual feedback on daily hour totals, helping to quickly identify under-reported or over-reported days.

#### Why use it

Eliminates the need to manually compare hour values against targets. Color coding provides immediate visual cues that make it easy to spot outliers in a full week of time entries.

![Screenshot of the grid showing color-coded cells based on hour thresholds with different colors for over/under](https://klient.com/wp-content/uploads/2026/07/conditional-formatting-color-coded-hour-cells-scaled.png)

#### How to Use It

1. Conditional formatting is configured by administrators (see section 7.1 for custom settings).
2. Once configured, color coding is automatically applied to hour cells as values are entered.
3. Review the color of each cell to quickly assess whether daily hours are within expected ranges.

#### Tips

- Color coding thresholds are defined by administrators in the timesheet configuration custom settings.
- The **Enable Max Hour Per Day Limit (Krow__Enable_Max_Hour_Per_Day_Limit__c)** setting can enforce a maximum hours-per-day value that ties into the visual formatting.
- Conditional formatting works alongside column totals, so you get both color cues and numeric validation.

### 5.2 Column Configuration

Configurable columns on the timesheet grid with coachmarks for user guidance.

#### What it does

Administrators can configure which columns appear on the timesheet grid, including optional columns for project, task, account, role, milestone, and billable flag. Coachmarks (tooltips) can be displayed on column headers to guide users on what information to enter.

#### Who it's for

Administrators who want to tailor the timesheet layout to their organization's needs, and resources who benefit from a streamlined grid showing only relevant fields.

#### Why use it

Simplifies the timesheet by hiding unnecessary columns, reducing clutter and potential confusion. Coachmarks help new users understand what each column represents.

![Klient Timesheet Configuration custom settings page with the column-related settings highlighted: Disable Account, Disable Notes, Disable Milestone, Disable Task, Disable Project, and Disable Billable Flag](https://klient.com/wp-content/uploads/2026/07/column-configuration-panel-customizing-grid.png)

#### How to Use It

1. Administrators configure visible columns through **Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c)** custom settings.
2. Individual columns can be shown or hidden using settings such as:

  - **Disable Project (Krow__Disable_Project__c)** – Hides the project column.
  - **Disable Task (Krow__Disable_Task__c)** – Hides the task column.
  - **Disable Account (Krow__Disable_Account__c)** – Hides the account column.
  - **Disable Milestone (Krow__Disable_Milestone__c)** – Hides the milestone column.
  - **Disable Billable Flag (Krow__Disable_Billable_Flag__c)** – Hides the billable checkbox column.

3. The **Split Project Task Fields (Krow__Split_Project_Task_Fields__c)** setting controls whether project and task appear as separate columns or a combined field.
4. Hover over column headers to see coachmark tooltips (when configured).

#### Tips

- The **Project Task Field Length (Krow__Project_Task_Field_Length__c)** setting controls the width of the project/task column in the grid.
- The **Make Billable Flag Read Only (Krow__Make_Billable_Flag_Read_Only__c)** setting makes the billable checkbox visible but non-editable by users.
- Use **Collapse Tasks On Timesheet (Krow__Collapse_Tasks_On_Timesheet__c)** to initially collapse task details for a cleaner view.
- Custom fields added to the **Timesheet Detail Fieldset** appear as columns between **Task** and the day columns. A long text field takes as much width as its content needs and pushes the day columns to the right. Each user can drag the right edge of a column header to resize it, and that width is remembered for them.

### 5.3 Keyboard Navigation

Full keyboard navigation support for efficient grid cell navigation.

#### What it does

Supports keyboard-driven navigation across the timesheet grid. Use the Tab key to move between cells, Enter to confirm values, and keyboard shortcuts for common actions like saving and submitting. All interactive elements (buttons, toggles, menus) are keyboard accessible.

#### Who it's for

Power users who prefer keyboard-driven workflows, and users who rely on keyboard navigation for accessibility.

#### Why use it

Significantly speeds up time entry by allowing users to move through the grid without using a mouse. Improves accessibility for users who cannot use a mouse.

#### How to Use It

1. Click into any cell in the timesheet grid to start.
2. Press **Tab** to move to the next cell in the row, or **Shift+Tab** to move to the previous cell.
3. Enter hour values and press **Tab** to advance to the next day column.
4. Use **Tab** to navigate to interactive elements such as the **Save**, **Submit**, **Add Row**, and **Copy From Previous Week** buttons.
5. Press **Enter** or **Space** to activate buttons and toggles when focused.

#### Tips

- Keyboard navigation works across hour cells, note speech bubbles, kebab menus, toolbar toggles, and action buttons.
- The billable checkbox can be toggled via keyboard when focused.
- Keyboard navigation is available in both the standard grid and Comments Mode.

### 5.4 Group Rows

Collapsible grouping of the weekly grid by Billable, Project and Task, with subtotals on every section.

#### What it does

Groups the timesheet rows into collapsible sections from the **Group Rows** toolbar icon, which opens a flyout holding three independent toggles: **Group by Task**, **Group by Project** and **Group by Billable**. Each section header carries a chevron, an entry count, and per-day and week subtotals. Grouping is calculated in the browser from the rows already on screen.

#### Who it's for

Resources filling in a week that spans several projects, and approvers reading a submitted week.

#### Why use it

Read a week by shape rather than row by row — how much went to one project, or how the week splits between billable and non-billable work, without adding up scattered rows by eye.

![My Timesheets weekly grid for 21-27 September 2026 with the Group Rows flyout open showing Group by Task off and Group by Project and Group by Billable on, and the grid below grouped into a Billable section of six entries holding Acme 1 - Agentforce Implementation and Smile - Agile Custom Development with three tasks each, and a Non-Billable section of three entries holding HR - Roxanne - Employee Onboarding with three tasks, every section and project showing per-day and week subtotals](https://klient.com/wp-content/uploads/2026/09/my-timesheets-group-by-billable-nested-tiers-v3.png)

#### How to Use It

1. Click the **Group Rows** icon in the toolbar to open its flyout.
2. Switch on any combination of **Group by Task**, **Group by Project** and **Group by Billable**.
3. Click a section header, or its chevron, to collapse or expand that section.
4. Use **Expand All** in the toolbar to open or close every section at once.

#### How the tiers nest

**Billable** is the outermost tier, then **Project**, then **Task**. With all three switched on the outline is three tiers deep. **Billable** sections are ordered ahead of **Non-Billable**.

Billable groups as a parent rather than as part of a combined label so that one **Billable** total and one **Non-Billable** total always exist. A combined label would produce a separate section per project within each, leaving no single figure to read against the billable and non-billable split shown in the **Logged Hours** tooltip at the top of the page.

#### Which rows get a section

Every project, and every task within it, gets its own section, even when it has only one row. There is no minimum number of rows.

Rows that cannot be grouped are listed under a section called **No Group**: a new row with no project or task selected yet, or (when **Group by Task** is on, or your org requires a task) a row with a project but no task. The **No Group** header shows only the section name, so its Account and Project columns are blank.

#### Column order follows the grouping

| Active grouping | Name columns, left to right |
| --- | --- |
| Group by Project (with or without Task) | Project, Task, Account |
| Group by Task only | Task, Project, Account |
| Group by Billable only, or grouping off | Account, Project, Task — the standard order |

Whichever of Project or Task is the outer tier leads the grid; Project is always the outer of the two. Billable owns no name column, so on its own it leaves the order alone. The Billable checkbox, the day columns and the week total never move.

#### Tips

- The chosen toggles are saved per user. Collapsed sections stay collapsed while you move between weeks, and all sections open again when the page is reloaded.
- Changing a row's **Billable** checkbox moves that row to the matching section straight away.
- Holiday and PTO rows are not grouped and render last. Section subtotals leave them out; the week and footer totals still include them.
- Grouping is hidden while **Comments Mode** is on.
- **Group by Billable** is shown only when the Billable column is shown — see **7.1 Timesheet Configuration Custom Settings** for **Disable Billable Flag** (`Krow__Disable_Billable_Flag__c`).

## 6. Special Entries

### 6.1 Holiday and PTO Time Entries

Read-only rows for holidays and paid time off (PTO) that appear automatically on the timesheet.

#### What it does

Automatically inserts read-only, greyed-out rows on the timesheet for company holidays and PTO days. These rows show the hours allocated for holidays or PTO and cannot be edited by the resource, ensuring accurate tracking of non-working time.

#### Who it's for

All resources, so they can see how holidays and PTO affect their weekly hours, and managers who need visibility into non-working time during approvals.

#### Why use it

Provides a complete picture of the work week including non-working time. Resources do not need to manually track holidays or PTO, and the read-only nature prevents accidental edits.

#### How to Use It

1. Holiday and PTO rows appear automatically when the week includes company holidays or approved PTO.
2. These rows are displayed in a **greyed-out style** to distinguish them from regular time entries.
3. Hours in holiday/PTO rows are read-only and cannot be modified on the timesheet.
4. The hours from these rows are included in the **Total Hours** displayed in the utilization bar (when applicable).

#### Tips

- Holiday rows are controlled by the **Include Holidays on Timesheets (Krow__Include_Holidays_on_Timesheets__c)** custom setting.
- PTO rows are controlled by the **Include PTO on Timesheets (Krow__Include_PTO_on_Timesheets__c)** custom setting.
- The **Enable Holiday Time Edit (Krow__Enable_Holiday_Time_Edit__c)** setting can allow users to modify holiday hours when enabled.
- A whole day column is shaded light lavender when the Holidays row or the Time Off row has hours on that day. The color is the same for holidays and time off, and it cannot be changed. To see which one it is, look at the row that has hours in that column: a palm-tree icon at the left of the row (labelled **PTO**) means Time Off, a house icon means Holidays.

### 6.2 Timesheet Splits (Month Boundary)

Automatic timesheet splitting when a week spans two calendar months.

#### What it does

When **Enable Timesheet Split By Month (Krow__Enable_Timesheet_Split_By_Month__c)**, in **Klient Configuration (Krow__Krow_Configuration__c)**, is checked, a week that spans two months is saved as two timesheets, one per month. A row with hours in both months is saved as two rows. Each saved row belongs to one month, and the days of the other month are greyed out on it. When the setting is off (the default), the week stays one timesheet.

#### Who it's for

All resources and finance teams who need month-accurate time allocation for billing, revenue recognition, or monthly reporting.

#### Why use it

Ensures hours are correctly attributed to the right calendar month for financial reporting, billing cycles, and utilization calculations without requiring manual splitting by the resource.

#### How to Use It

1. Enter hours as usual; on save, a row with hours in both months becomes one row per month.
2. On a saved row, the other month's days are greyed out.
3. To log the first days of the new month for a project and task whose row holds only last month's days, click **Add Row**, pick the same project and task, and enter only the new month's days.
4. If **Add Row** is missing because the week is already submitted or approved, check **Allow New Time Entry After Submit (Krow__Allow_New_Time_Entry_After_Submit__c)**.

#### Tips

- When using split-based approval, each month's portion can be approved independently.
- Reports and dashboards can filter by timesheet split to get accurate monthly totals.
- The split occurs based on the calendar month boundary of each day in the week.

## 7. Administration

### 7.1 Timesheet Configuration Custom Settings

Over 50 configurable fields on the Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c) custom setting that control all aspects of timesheet behavior.

#### What it does

The **Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c)** hierarchy custom setting contains 50+ fields that control timesheet grid behavior, column visibility, approval workflows, data entry rules, and display options. Settings follow a hierarchy: organization defaults, profile overrides, and user-level overrides.

#### Who it's for

Salesforce Administrators responsible for configuring and maintaining the My Timesheets experience for their organization.

#### Why use it

Provides granular control over every aspect of the timesheet experience without code changes. Different settings can be applied at the organization, profile, or user level for maximum flexibility.

![Screenshot of Setup Custom Settings page for Klient Timesheet Configuration showing org/profile/user hierarchy](https://klient.com/wp-content/uploads/2026/07/custom-settings-klient-timesheet-configuration-scaled.png)

#### How to Use It

1. Navigate to **Setup** → **Custom Settings**.
2. Find **Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c)** and click **Manage**.
3. To set organization-wide defaults, click **New** (or **Edit**) at the **Default Organization Level Value**.
4. To override for a specific profile, click **New** next to **Profile** and select the target profile.
5. To override for a specific user, click **New** next to **User** and select the target user.
6. Configure the desired fields and click **Save**.

Key configuration fields include:

| Category | Field (API Name) | Purpose |
| --- | --- | --- |
| Grid Display | Krow__Disable_Project__c, Krow__Disable_Task__c, Krow__Disable_Account__c, Krow__Disable_Milestone__c, Krow__Disable_Billable_Flag__c | Show or hide grid columns |
| Data Entry | Krow__Project_Required__c, Krow__Task_Required__c, Krow__Account_Required__c, Krow__Milestone_Required__c, Krow__Notes_Required__c | Enforce required fields on time entries |
| Entry Access | Krow__Only_Allow_Time_On_Booked_Assignments__c | Restrict which task assignments accept time entry, based on assignment status |
| Approval | Krow__Disable_Time_Approval__c, Krow__Enable_Timesheet_Recall__c, Krow__Allow_Timesheet_Self_Approval__c, Krow__Allow_New_Time_Entry_After_Submit__c | Control approval workflow behavior |
| Display | Krow__Disable_Utilization_Display_On_Timesheet__c, Krow__Exclude_Timesheet_Weekends__c, Krow__Display_Timesheets_By_Alpha_When_Saved__c | Visual display options |
| Schedule | Krow__Enable_Project_Schedule_On_Timesheet__c, Krow__Enable_Schedule_On_Timesheet__c, Krow__Enable_Task_Assignment_Schedule_On_TS__c | PAS and TAS toggle availability |
| Hours | Krow__Min_Total_Hours__c, Krow__Max_Total_Hours__c, Krow__Enable_Max_Hour_Per_Day_Limit__c, Krow__Enable_Full_Week_Entry__c | Hour entry constraints |
| Manager | Krow__Enable_Project_Manager_Picklist__c, Krow__Enable_Team_Picklist__c, Krow__Timesheet_Admin__c | Manager resource picklist and admin access |
| Features | Krow__Enable_Comments_Mode_in_My_Timesheet__c, Krow__Enable_View_Timesheet_Button__c, Krow__Punch_Time__c | Enable or disable specific features |
| Special | Krow__Include_Holidays_on_Timesheets__c, Krow__Include_PTO_on_Timesheets__c, Krow__Enable_Holiday_Time_Edit__c, Krow__Custom_Validation_Flow__c | Holiday/PTO handling and custom validation |
| Sharing | Krow__Share_Timesheet_with_Manager__c, Krow__Share_Timesheet_with_Project_Manager__c | Timesheet record sharing |

#### Tips

- **Warning:** Profile-level and user-level custom setting records do NOT inherit values from the organization default. When you create a profile or user override, you must set ALL fields, not just the ones you want to change. Unset fields default to blank/false, not to the organization value.
- Start with the organization default settings, then create profile or user overrides only when specific groups need different behavior.
- Test configuration changes in a sandbox before deploying to production.
- The **Run Auto Save Process (Krow__Run_Auto_Save_Process__c)** setting can enable automatic saving of timesheet entries.
- The **Order Task Option By Project (Krow__Order_Task_Option_By_Project__c)** setting controls how tasks are sorted in the task dropdown.

### 7.2 Custom Validation Flow

An admin-defined Salesforce Flow that runs custom validation logic when a timesheet is submitted.

#### What it does

The **Custom Validation Flow (Krow__Custom_Validation_Flow__c)** setting allows administrators to specify a Salesforce Flow by API name. When a resource clicks **Submit**, this Flow runs first, performing custom validation checks. If the Flow returns an error, submission is blocked and the error message is displayed to the user.

#### Who it's for

Salesforce Administrators who need to enforce business-specific validation rules beyond the standard timesheet settings, such as minimum billable percentage, mandatory notes for certain projects, or project-specific hour caps.

#### Why use it

Enables organizations to implement custom business rules that are checked at submission time without modifying Klient code. Flows provide a declarative way to add complex validations.

#### How to Use It

1. Create a Salesforce Flow that contains your custom validation logic. The Flow should accept timesheet data as input and return a success/failure result.
2. Navigate to **Setup** → **Custom Settings** → **Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c)**.
3. Click **Manage** and edit the appropriate hierarchy level.
4. Enter the Flow API name in the **Custom Validation Flow (Krow__Custom_Validation_Flow__c)** field.
5. Click **Save**. The Flow will now run whenever a user clicks **Submit**.

#### Tips

- The Flow runs before the timesheet submission is processed. If the Flow returns a failure, the submission is cancelled and the user sees the error message defined in the Flow.
- Test your custom validation Flow thoroughly in a sandbox before configuring it in production.
- For building the Flow, refer to Salesforce's Flow Builder documentation. The Klient Admin Guide for My Timesheets may contain additional guidance on the expected Flow input and output parameters.
- Leave the **Custom Validation Flow (Krow__Custom_Validation_Flow__c)** field blank if no custom validation is needed.

### 7.3 Timesheet Sharing and Permissions

Configuration for sharing timesheet records with managers and project managers via Salesforce sharing reasons.

#### What it does

Controls how timesheet records are shared with managers and project managers using Salesforce OWD (Organization-Wide Default) sharing rules and custom sharing reasons. Two sharing reasons are defined: **Manager Sharing (Krow__Manager_Sharing__c)** and **Project Manager Sharing (Krow__Project_Manager_Sharing__c)**, which grant record-level access to the appropriate users.

#### Who it's for

Salesforce Administrators who need to control which managers and project managers can view and edit timesheet records for their team members.

#### Why use it

Ensures that managers can access their team members' timesheets for review and approval while maintaining proper data security. Sharing reasons provide clear audit trail of why records are shared.

#### How to Use It

1. Navigate to **Setup** → **Custom Settings** → **Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c)**.
2. Click **Manage** and edit the appropriate hierarchy level.
3. Enable the sharing settings as needed:

  - **Share Timesheet with Manager (Krow__Share_Timesheet_with_Manager__c)** – Shares timesheet records with the resource's manager (based on the User hierarchy).
  - **Share Timesheet with Project Manager (Krow__Share_Timesheet_with_Project_Manager__c)** – Shares timesheet records with the project managers of projects the resource has logged time against.

4. Click **Save**. Sharing rules are applied automatically when timesheets are created or saved.

#### Tips

- These sharing settings are essential when the OWD for the Timesheet (Krow__Timesheet__c) object is set to **Private**. Without them, managers would not be able to see their team's timesheets.
- The sharing reasons **Manager Sharing (Krow__Manager_Sharing__c)** and **Project Manager Sharing (Krow__Project_Manager_Sharing__c)** are visible in the record's sharing details for audit purposes.
- Both settings can be enabled simultaneously to share with both managers and project managers.
- Sharing is handled automatically by the system when timesheets are saved. No manual sharing action is required by the resource.

### 7.4 Booked-Only Time Entry

An organization-wide rule that keeps time entry open only on task assignments that are actually booked, so pipeline, tentative, or closed work cannot absorb hours.

#### What it does

The **Only Allow Time On Booked Assignments (Krow__Only_Allow_Time_On_Booked_Assignments__c)** checkbox on the **Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c)** hierarchy custom setting controls how the **Close Time Entry (Krow__Closed_for_Time_Entry__c)** gate on **Task Assignment (Krow__Task_Assignment__c)** is maintained. **Status (Krow__Status__c)** on a task assignment offers four values, in this order: **Pipeline**, **Soft Booked**, **Booked** (the default), and **Closed**. The checkbox ships unchecked, and while it is unchecked only **Status = Closed** closes an assignment for time entry, and that close is one-way: no status change ever reopens it. When the checkbox is checked, any status other than **Booked** closes the assignment, a blank status included, and returning the status to **Booked** reopens it from any status, including **Closed**.

#### Who it's for

Salesforce Administrators in organizations that staff work as pipeline or soft-booked before it is confirmed, and who need actual hours to land only on the assignments that have been committed.

#### Why use it

Keeps actuals aligned with confirmed bookings without asking managers to maintain a second flag: the assignment status they already manage drives the time-entry gate. Because the gate is the existing **Close Time Entry (Krow__Closed_for_Time_Entry__c)** flag, every surface that captures time honors it with no separate configuration.

![Setup Custom Settings page for Klient Timesheet Configuration, with the Only Allow Time On Booked Assignments checkbox highlighted in the Default Organization Level Value field list and shown checked, and the hierarchy table below listing a System Administrator profile-level override and a user-level override.](https://klient.com/wp-content/uploads/2026/09/my-timesheets-a5-only-allow-time-on-booked-assignments-2-scaled.png)

#### How to Use It

1. Navigate to **Setup** → **Custom Settings** → **Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c)**.
2. Click **Manage** and edit the appropriate hierarchy level (organization, profile, or user).
3. Check **Only Allow Time On Booked Assignments (Krow__Only_Allow_Time_On_Booked_Assignments__c)** and click **Save**. No permission set change is required.
4. Manage work as usual on **Task Assignment (Krow__Task_Assignment__c)**: set **Status (Krow__Status__c)** to **Pipeline** or **Soft Booked** while the assignment is tentative, and to **Booked** once it is confirmed.
5. Each status change maintains **Close Time Entry (Krow__Closed_for_Time_Entry__c)** on that assignment: moving away from **Booked** closes it, moving back to **Booked** reopens it.
6. To close a single assignment by hand instead, tick **Close Time Entry (Krow__Closed_for_Time_Entry__c)** on the assignment record directly. Both directions act only on a genuine **Status (Krow__Status__c)** change, so editing any other field on the assignment never touches the checkbox and a manually ticked value survives unrelated edits.

What a resource sees on an assignment that is closed for time entry:

- The task is filtered out of the task pickers, so the resource cannot add a new timesheet row for it at all.
- On a row that is already in the grid, hours cannot be saved. The message is "You cannot save this Timesheet Detail because a related Task Assignment is closed for time entry." — at split level, "...this Timesheet Split...".
- The **Close Time Entry (Krow__Closed_for_Time_Entry__c)** gate itself does not block notes edits or deletion. A separate approval lock does: once the entry's splits are Submitted, Re-submitted, or Approved, every edit is blocked, notes included, and on a Recalled or Rejected split even a notes-only edit is validated.
- Time already captured while the assignment was **Booked** can still be submitted for approval after the status changes.

#### Tips

- Enabling the setting is forward-only. It does not retroactively close assignments that are already in a non-Booked status; each one takes on the behavior the next time its **Status (Krow__Status__c)** changes.
- **Limitation:** a status round-trip clears a manual close. Taking an assignment from **Booked** to **Soft Booked** and back to **Booked** leaves **Close Time Entry (Krow__Closed_for_Time_Entry__c)** cleared, because Klient does not record who closed the assignment.
- On insert, an assignment created directly in a non-Booked status is closed, but an assignment created as **Booked** keeps whatever **Close Time Entry (Krow__Closed_for_Time_Entry__c)** value was supplied, so a data load can still deliberately ship a closed **Booked** assignment.
- Every surface that captures time honors the gate: My Timesheets, the timesheet calendar, Quick Time Entry, the task side panel, the mobile timesheet, Mass Timesheet Operations, and the Jira app.
- In **Mass Timesheet Operations**, re-tasking time onto an assignment re-locks that assignment for time entry once the move completes, so a bulk move cannot leave a tentative assignment permanently open.
- This lock is independent of the submission lock covered in **4.1 Submit Timesheet** and **4.2 Recall Timesheet**. Recalling a timesheet unlocks rows that submission locked, but it does not reopen an assignment that is closed for time entry; only the assignment's **Status (Krow__Status__c)** or its **Close Time Entry (Krow__Closed_for_Time_Entry__c)** checkbox does that.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Timesheet Grid Interface | Main Interface and Navigation | Weekly time entry in project/task rows with day columns and totals |
| 1.2 | View Options | Main Interface and Navigation | Show/hide grid components with the 8 options in the View Options (gear) menu |
| 1.3 | Resource Picklist | Main Interface and Navigation | Managers view and edit other resources' timesheets |
| 1.4 | Utilization and Hours Metrics | Main Interface and Navigation | View total, billable, non-billable hours and utilization percentage |
| 1.5 | Custom Timesheet Message | Main Interface and Navigation | Display admin-configured announcements above the grid |
| 2.1 | Add Row and New Time Entry | Time Entry and Editing | Add new project/task rows with search dropdowns |
| 2.2 | Inline Hour and Notes Editing | Time Entry and Editing | Enter hours and day notes directly in grid cells |
| 2.3 | Copy From Previous Week and Copy From Schedule | Time Entry and Editing | Pre-populate rows from prior week or project schedule |
| 2.4 | Row Management (Kebab Menu) | Time Entry and Editing | Quick actions: view project/task, view timesheet, delete row |
| 3.1 | Comments Mode | Comments Mode | Full grid with inline day-by-day notes for detailed documentation |
| 4.1 | Submit Timesheet | Submit and Approval | Submit timesheet for approval and lock rows |
| 4.2 | Recall Timesheet | Submit and Approval | Recall submitted timesheet to make corrections |
| 4.3 | View Rejected Splits | Submit and Approval | View and resubmit individually rejected time entries |
| 5.1 | Conditional Formatting and Color Coding | Display and Customization | Color-coded hour cells based on configurable thresholds |
| 5.2 | Column Configuration | Display and Customization | Show/hide and configure timesheet grid columns |
| 5.3 | Keyboard Navigation | Display and Customization | Full keyboard navigation for grid cells and actions |
| 5.4 | Group Rows | Display and Customization | Group the week by Billable, Project and Task with subtotals |
| 6.1 | Holiday and PTO Time Entries | Special Entries | Read-only rows for holidays and PTO on the timesheet |
| 6.2 | Timesheet Splits (Month Boundary) | Special Entries | Automatic splitting when week spans two calendar months |
| 7.1 | Timesheet Configuration Custom Settings | Administration | 50+ fields controlling all timesheet behavior at org/profile/user level |
| 7.2 | Custom Validation Flow | Administration | Admin-defined Flow for custom submit-time validation |
| 7.3 | Timesheet Sharing and Permissions | Administration | Share timesheet records with managers via OWD sharing reasons |
| 7.4 | Booked-Only Time Entry | Administration | Restrict time entry to task assignments in Booked status |

**Total Features: 23**
