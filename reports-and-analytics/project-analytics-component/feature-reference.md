---
title: "Project Analytics Component - Feature Reference"
type: "Feature Reference"
feature: "Project Analytics Component"
category: "Reports & Analytics"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LtFKAU"
keywords: "project analytics, feature reference, progress ring, task summary, KPI, budget tracking, hours tracking, margin rate, Salesforce PSA, Agentforce"
---

# Project Analytics Component - Feature Reference

> Comprehensive documentation for all Project Analytics Component capabilities: progress rings, KPI panels, task summary, budget tracking, and configuration options.

*Feature Reference · [Project Analytics Component](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LtFKAU)*

---

Feature Reference

# Project Analytics Component

Comprehensive documentation for all Project Analytics Component capabilities organized by category. This component provides a visual dashboard on the Project record page, displaying progress indicators, key metrics, and task summaries to help project managers and team members monitor project health at a glance.

Visual Indicators

[1.1 % Complete Progress Ring](#feature-1-1) [1.2 % Hours Ring](#feature-1-2) [1.3 Actual vs Budgeted](#feature-1-3) [1.4 Over-Budget Indicator](#feature-1-4) [1.5 Status Colors](#feature-1-5)

Information Panels

[2.1 Project Info Box](#feature-2-1) [2.2 Project Hours Box](#feature-2-2) [2.3 Margin Rate Display](#feature-2-3)

Task Summary

[3.1 Task Summary Card](#feature-3-1) [3.2 Task Modal](#feature-3-2) [3.3 Task Datatable](#feature-3-3) [3.4 Server-Side Sorting](#feature-3-4) [3.5 Pagination Controls](#feature-3-5)

Configuration & Behavior

[4.1 Size Variants](#feature-4-1) [4.2 Hours Calculation](#feature-4-2) [4.3 Custom Field Mapping](#feature-4-3) [4.4 Multi-Currency](#feature-4-4) [4.5 Real-Time Refresh](#feature-4-5) [4.6 Flexipage Placement](#feature-4-6)

---

## Category 1: Visual Indicators

### 1.1 % Complete Progress Ring

A green circular progress ring that visually represents the overall completion percentage of the project.

#### What it does

Displays a green progress ring showing the project completion percentage. The ring fills clockwise based on the value stored in `Krow__Project_Complete__c` on the `Krow__Project__c` record. The percentage value is shown numerically in the center of the ring.

#### Who it's for

Project managers, team leads, and stakeholders who need a quick visual indicator of how far along a project is toward completion.

#### Why use it

Provides an instant, at-a-glance understanding of project progress without needing to drill into task-level details. The green color coding reinforces a positive progress indicator.

#### How to Use It

1. Navigate to a `Krow__Project__c` record page that has the Project Analytics Component placed on it.
2. Locate the green progress ring in the Visual Indicators section of the component.
3. The ring automatically reflects the current value of `Krow__Project_Complete__c`.
4. As tasks are completed and the field updates, the ring fills proportionally.

#### Tips

- The `Krow__Project_Complete__c` field is typically a rollup or formula based on task completion. Ensure your tasks are being marked complete to see accurate progress.
- A ring at 100% indicates all tracked work is complete.
- Combine with the % Hours Ring (1.2) to compare effort spent vs. completion percentage.

![Screenshot of the Project Analytics dashboard showing green completion ring, blue hours ring, project info, and financial metrics](https://klient.com/wp-content/uploads/2026/06/project-analytics-dashboard-progress-rings-kpi-scaled.png)

### 1.2 % Logged to Estimated Hours Ring

A blue circular progress ring that shows the ratio of hours logged against the estimated hours for the project.

#### What it does

Displays a blue progress ring representing the percentage of logged hours relative to estimated hours. The calculation method is configurable via Klient Configuration with three options: Task Estimated Hours, Task Scheduled Hours, or Project Estimated Hours. The percentage is shown numerically in the center of the ring.

#### Who it's for

Project managers and resource planners who need to monitor whether the team is on track with their time budgets and identify potential overruns early.

#### Why use it

Enables early detection of scope creep or underestimation. When this ring approaches or exceeds 100% while the completion ring is still low, it signals that the project may be consuming more effort than planned.

#### How to Use It

1. Navigate to a `Krow__Project__c` record page with the Project Analytics Component.
2. Locate the blue progress ring next to the green completion ring.
3. The ring value is calculated based on your configured Hours Completion Calculation method (see sub-feature 4.2).
4. Compare this ring with the % Complete ring to assess whether effort aligns with progress.

#### Tips

- If the blue ring consistently exceeds the green ring, investigate whether tasks are taking longer than estimated.
- The three calculation methods (Task Estimated, Task Scheduled, Project Estimated) produce different denominators. Choose the method that best matches your planning approach.
- Encourage team members to log time regularly so this indicator stays current.

### 1.3 Actual vs Budgeted Progress Bar

A horizontal progress bar comparing the actual invoiced amount against the expected (budgeted) revenue for the project.

#### What it does

Renders a horizontal bar that visually compares `Krow__Invoiced_Amount__c` (actual) against `Krow__Expected_Revenue__c` (budgeted). The bar fills proportionally, providing a quick financial health indicator. When actuals exceed budget, the bar extends beyond 100% and triggers the Over-Budget Indicator (1.4).

#### Who it's for

Project managers, finance teams, and account managers who need to track project financial performance against budget.

#### Why use it

Financial tracking is critical for project profitability. This bar provides a simple, visual way to see how much of the budget has been consumed without opening financial reports.

#### How to Use It

1. Navigate to the Project Analytics Component on a `Krow__Project__c` record page.
2. Locate the horizontal progress bar in the financial section of the component.
3. The left side represents $0 and the right edge represents the budgeted amount (`Krow__Expected_Revenue__c`).
4. The filled portion represents the current invoiced amount (`Krow__Invoiced_Amount__c`).

#### Tips

- Ensure both `Krow__Invoiced_Amount__c` and `Krow__Expected_Revenue__c` are populated on the project record for accurate display.
- When the bar exceeds 100%, the Over-Budget Indicator (1.4) automatically activates with red styling.
- Use this alongside the Margin Rate Display (2.3) for a complete financial picture.

### 1.4 Over-Budget Indicator

An automatic visual alert that changes the budget bar to red when actual costs exceed the budgeted amount.

#### What it does

Automatically changes the color of the Actual vs Budgeted Progress Bar (1.3) to red when the invoiced amount exceeds 100% of the expected revenue. This provides an unmistakable visual warning that the project has gone over budget. No configuration is needed; the color change is triggered automatically.

#### Who it's for

Project managers, finance leads, and executives who need immediate visibility into projects that have exceeded their financial targets.

#### Why use it

Over-budget projects can erode margins quickly. This automatic indicator ensures that budget overruns are visible the moment they occur, enabling faster corrective action.

#### How to Use It

1. No setup is required. The indicator activates automatically when `Krow__Invoiced_Amount__c` exceeds `Krow__Expected_Revenue__c`.
2. When the progress bar turns red, review the project financials to understand the overrun.
3. Take corrective action such as adjusting scope, renegotiating, or updating the budget.

#### Tips

- The threshold is strictly greater than 100%. At exactly 100%, the bar remains in its default color.
- Use this as a trigger for project review meetings or change order discussions.
- Pair with Margin Rate Display (2.3) to understand the financial impact of the overrun.

### 1.5 Status Color Coding

Configurable color-coded indicators that map project status values to specific colors for quick visual identification.

#### What it does

Applies color coding to the project status display based on a configurable Color Mapping. Each status value (e.g., Active, On Hold, Completed, At Risk) can be assigned a specific color, making it immediately obvious what state a project is in. The mapping is defined in the component configuration.

#### Who it's for

All users viewing the Project Analytics Component, from project managers who need status visibility to executives reviewing project portfolios.

#### Why use it

Color coding leverages visual pattern recognition, enabling users to assess project status in a fraction of a second. Consistent color conventions across projects reduce cognitive load and speed up decision-making.

#### How to Use It

1. The Color Mapping configuration determines which colors map to which status values.
2. When a project's status field is set, the component automatically applies the corresponding color.
3. The color appears on the status indicator within the Project Info Box (2.1).
4. Admins can customize the mapping to align with organizational conventions (see Admin Guide).

#### Tips

- Establish consistent color conventions (e.g., green for Active, red for At Risk, yellow for On Hold) and communicate them to your team.
- The Color Mapping is configured through the component properties. See the Admin Guide for detailed setup instructions.
- Consider accessibility when choosing colors. Avoid relying solely on color to convey status; the text label is always displayed alongside the color.

---

## Category 2: Information Panels

### 2.1 Project Info Box

A summary panel displaying core project metadata including Status, Type, and Billing Type.

#### What it does

Displays a compact information panel showing the project's current Status (with color coding from 1.5), Project Type, and Billing Type. These three fields provide the essential context needed to understand a project's classification and current state without scrolling through record details.

#### Who it's for

All project stakeholders who need quick access to fundamental project attributes, including project managers, account managers, and delivery leads.

#### Why use it

Centralizes the most frequently referenced project metadata in a single, prominent location. Eliminates the need to scan through multiple fields on the record layout to find basic project information.

#### How to Use It

1. Locate the Project Info Box within the Project Analytics Component on the record page.
2. Review the Status field, which displays with color coding based on the Color Mapping configuration.
3. Check the Project Type to understand the nature of the engagement (e.g., Fixed Price, Time and Materials).
4. Review the Billing Type to understand how the project is invoiced.

#### Tips

- The Status field is interactive with color coding. See sub-feature 1.5 for details on customizing status colors.
- This panel is visible in all size variants (Small, Medium, Large) of the component.
- The displayed fields come directly from the `Krow__Project__c` record and update in real time when the record is refreshed.

### 2.2 Project Hours Box

A detailed hours panel showing Estimated, Logged, Scheduled, Billable, and Non-Billable hours.

#### What it does

Displays a panel with five key hour metrics: Estimated Hours, Logged Hours, Scheduled Hours, Billable Hours, and Non-Billable Hours. Each value is clearly labeled and shows the current totals from the `Krow__Project__c` record. This provides a comprehensive view of time allocation and consumption.

#### Who it's for

Project managers tracking time budgets, resource managers monitoring utilization, and finance teams reviewing billable vs. non-billable ratios.

#### Why use it

Time is the primary currency in professional services. This panel consolidates all critical time metrics in one place, enabling quick assessment of whether the project is on track for hours consumption and revenue recognition.

#### How to Use It

1. Navigate to the Project Analytics Component on the project record page.
2. Locate the Project Hours Box, which displays five hour values.
3. Compare Logged Hours against Estimated Hours to assess burn rate.
4. Review the Billable vs. Non-Billable split to understand revenue impact.
5. Check Scheduled Hours to see upcoming planned work.

#### Tips

- A high ratio of Non-Billable to Billable hours may indicate scope issues or internal rework.
- When Logged Hours approach Estimated Hours but the project is not near completion, this is an early warning of a potential overrun.
- The hours values feed into the % Logged to Estimated Hours Ring (1.2).
- Encourage consistent time entry to keep these metrics accurate and actionable.

### 2.3 Margin Rate Display

Shows the project margin percentage with a manual Refresh button for on-demand recalculation.

#### What it does

Displays the project margin rate as a percentage. The value is sourced from a configurable field defined by `Krow__Margin_Percent_API_Name__c` in Klient Configuration. A Refresh button (using the `utility:refresh` Lightning icon) allows users to trigger a recalculation on demand to see the most current margin value.

#### Who it's for

Project managers, delivery leads, and finance teams who need to monitor project profitability in real time.

#### Why use it

Margin is the ultimate measure of project financial health. Displaying it prominently on the project page ensures profitability stays top of mind and enables proactive management of project economics.

#### How to Use It

1. Locate the Margin Rate Display within the Project Analytics Component.
2. The percentage shown reflects the current margin value from the mapped field.
3. Click the Refresh button (`utility:refresh` icon) to trigger a recalculation and see the latest value.
4. Use this value alongside the Actual vs Budgeted bar (1.3) for comprehensive financial monitoring.

#### Tips

- The margin field is configurable via `Krow__Margin_Percent_API_Name__c` in Klient Configuration. See sub-feature 4.3 for details on field mapping.
- If the margin rate appears blank, verify that the mapped field contains a value on the project record.
- The Refresh button only recalculates the margin display. For a full component refresh, see sub-feature 4.5.
- Negative margins indicate the project is losing money and require immediate attention.

---

## Category 3: Task Summary

### 3.1 Task Summary Card

A summary card showing Total Tasks, Open Tasks, and Completed Tasks counts.

#### What it does

Displays a compact card with three clickable task counts: Total Tasks, Open Tasks, and Completed Tasks. Each count is derived from the `Krow__Task__c` records associated with the project. Clicking any count opens the Task Modal (3.2).

#### Who it's for

Project managers who need a quick task health overview, and team members who want fast access to task lists without navigating away from the project page.

#### Why use it

Provides instant visibility into task distribution. A project with many open tasks and few completed ones may need attention. The clickable counts reduce navigation steps to reach detailed task information.

#### How to Use It

1. Locate the Task Summary Card within the Project Analytics Component.
2. Review the three count values: Total, Open, and Completed.
3. Click any count to open the Task Modal (3.2) filtered to that category.

#### Tips

- The counts update in real time when tasks are created, completed, or deleted.
- A high ratio of Open to Completed tasks late in a project timeline may indicate delivery risk.
- Use Total Tasks as a quick scope indicator when comparing projects.

### 3.2 Task Modal

A modal dialog that opens when clicking any task count, displaying a sortable, paginated list of tasks.

#### What it does

Opens a modal window containing a full task datatable when a user clicks any of the task counts on the Task Summary Card (3.1). The modal displays the relevant tasks (Total, Open, or Completed based on which count was clicked) in a structured datatable with sorting and pagination capabilities.

#### Who it's for

Project managers and team members who need to quickly review, sort, and navigate through project tasks without leaving the project record page.

#### Why use it

Eliminates the need to navigate to a separate task list view or related list. The modal provides a focused task review experience directly from the project analytics dashboard.

#### How to Use It

1. On the Task Summary Card (3.1), click any of the three task count values.
2. The Task Modal opens, showing the corresponding task list.
3. Use column headers to sort (see 3.4) and pagination controls to navigate (see 3.5).
4. Click a task name link to navigate directly to the task record.
5. Close the modal by clicking the X button or clicking outside the modal area.

#### Tips

- The modal remembers the context of which count you clicked (Total, Open, or Completed) and filters accordingly.
- The datatable within the modal supports all sorting and pagination features described in sub-features 3.3-3.5.

### 3.3 Task Datatable

A structured table inside the Task Modal displaying Task Name, Status, Due Date, and Owner columns.

#### What it does

Renders a Lightning datatable inside the Task Modal with four columns: Task Name (displayed as a clickable URL link to the task record), Status, Due Date, and Owner. The datatable provides a structured, scannable view of task details with consistent formatting.

#### Who it's for

Project managers reviewing task assignments and status, team leads checking due dates, and anyone needing a quick tabular view of project tasks.

#### Why use it

A structured table format makes it easy to scan across multiple attributes of many tasks simultaneously. The URL link on Task Name allows quick navigation to any specific task for detailed review or updates.

#### How to Use It

1. Open the Task Modal by clicking a count on the Task Summary Card (3.1).
2. Review the four columns: Task Name, Status, Due Date, and Owner.
3. Click any Task Name link to open the full `Krow__Task__c` record in a new view.
4. Use column header clicks to sort (3.4) and pagination controls to navigate (3.5).

#### Tips

- The Task Name column renders as a URL link, providing direct navigation to the task record.
- Due Date formatting follows your Salesforce locale settings.
- The Owner column shows the assigned user, helping identify workload distribution.
- All four columns are sortable via server-side sorting (3.4).

### 3.4 Server-Side Sorting

Click any column header in the Task Datatable to sort tasks by that column, with server-side processing for reliable performance.

#### What it does

Enables sorting of the Task Datatable by clicking on any column header (Task Name, Status, Due Date, or Owner). Sorting is performed server-side, meaning the sort query is sent to Salesforce and results are returned in the correct order. This ensures accurate sorting even across paginated datasets with hundreds of tasks.

#### Who it's for

Anyone using the Task Modal who needs to organize tasks by a specific attribute, such as sorting by Due Date to find urgent tasks or by Owner to review team assignments.

#### Why use it

Server-side sorting guarantees correct ordering across the entire dataset, not just the visible page. This is essential for projects with many tasks where client-side sorting would only reorder the current page of results.

#### How to Use It

1. Open the Task Modal from the Task Summary Card (3.1).
2. Click any column header in the datatable to sort by that column.
3. Click the same column header again to toggle between ascending and descending order.
4. A sort indicator arrow appears on the active sort column.

#### Tips

- Server-side sorting ensures results are accurate across all pages, not just the currently visible page.
- Sorting by Due Date in ascending order surfaces the most urgent tasks first.
- Sorting resets to the first page of results to show the top-sorted items.
- Only one column can be the active sort at a time.

### 3.5 Pagination Controls

Previous/Next navigation buttons with a "Showing X-Y of Z" indicator, displaying 50 tasks per page.

#### What it does

Provides pagination controls at the bottom of the Task Datatable. Includes Previous and Next buttons for navigating between pages, along with a text indicator showing "Showing X-Y of Z" to communicate the current position within the full result set. Each page displays up to 50 task records.

#### Who it's for

Users working on projects with more than 50 tasks who need to browse through the complete task list in manageable chunks.

#### Why use it

Large projects can have hundreds of tasks. Pagination keeps the datatable performant and readable while ensuring every task is accessible. The position indicator helps users understand where they are in the overall list.

#### How to Use It

1. Open the Task Modal from the Task Summary Card (3.1).
2. If the project has more than 50 tasks, pagination controls appear at the bottom of the datatable.
3. Click **Next** to advance to the next page of 50 tasks.
4. Click **Previous** to return to the prior page.
5. The "Showing X-Y of Z" text updates to reflect your current position.

#### Tips

- The page size is fixed at 50 records per page and cannot be changed by end users.
- The Previous button is disabled on the first page; the Next button is disabled on the last page.
- Changing the sort column (3.4) resets pagination to the first page.
- The "Z" in "Showing X-Y of Z" reflects the total count matching the current filter (Total, Open, or Completed).

---

## Category 4: Configuration & Behavior

### 4.1 Size Variants

Three responsive layout options (Small, Medium, Large) controlled by the variantSize property.

#### What it does

Provides three size variants for the Project Analytics Component layout: Small, Medium, and Large. Each variant adjusts the component's layout and information density to fit different page regions. The variant is controlled by the `variantSize` property set in the Lightning App Builder. The default placement uses the Large variant in the subheader region.

#### Who it's for

Salesforce administrators configuring project record pages and deciding how much screen real estate to allocate to the analytics component.

#### Why use it

Different page layouts have different space constraints. Size variants ensure the component delivers value whether placed in a narrow sidebar (Small), a standard column (Medium), or a full-width region (Large).

#### How to Use It

1. Open the Lightning App Builder for the `Krow__Project__c` record page.
2. Select the Project Analytics Component on the page.
3. In the component properties panel, locate the `variantSize` property.
4. Choose Small, Medium, or Large based on the region where the component is placed.
5. Save and activate the page.

#### Tips

- The Large variant is recommended for the subheader region and displays all panels side by side.
- The Small variant is suitable for sidebar placement and stacks panels vertically.
- The Medium variant provides a balance between information density and space usage.
- The default record page (`Krow_Project_Record_Page`) ships with the Large variant in the subheader.

### 4.2 Hours Completion Calculation

Three configurable methods for calculating the % Logged to Estimated Hours Ring: Task Estimated, Task Scheduled, or Project Estimated.

#### What it does

Controls how the denominator (estimated hours) is calculated for the % Logged to Estimated Hours Ring (1.2). Administrators can choose from three options in Klient Configuration: **Task Estimated Hours** (sum of estimated hours from all tasks), **Task Scheduled Hours** (sum of scheduled hours from all tasks), or **Project Estimated Hours** (the estimated hours value set directly on the project record).

#### Who it's for

Salesforce administrators and PMO leads who need to align the hours tracking method with their organization's project planning methodology.

#### Why use it

Different organizations plan hours differently. Some estimate at the task level, others schedule resources, and others set project-level budgets. This setting ensures the analytics reflect your planning approach accurately.

#### How to Use It

1. Navigate to Klient Configuration in Salesforce Setup.
2. Locate the Hours Completion Calculation picklist field.
3. Select one of the three options: Task Estimated Hours, Task Scheduled Hours, or Project Estimated Hours.
4. Save the configuration. The change takes effect immediately on all project analytics components.

#### Tips

- **Task Estimated Hours:** Best when teams estimate effort at the task level during planning.
- **Task Scheduled Hours:** Best when teams use resource scheduling and schedule hours represent planned effort.
- **Project Estimated Hours:** Best when a top-down hours budget is set at the project level.
- This is an org-wide setting. It applies to all projects and all users.
- Changing the method mid-project will alter the ring percentage. Communicate changes to project managers.

### 4.3 Custom Field Mapping

Configurable field mappings for Margin Percent and Actual values via Klient Configuration fields.

#### What it does

Allows administrators to specify which project fields supply the Margin Rate and Actual values displayed in the component. Two configuration fields control this: `Krow__Margin_Percent_API_Name__c` (defines which field provides the margin percentage for display 2.3) and `Krow__Actual_API_Name__c` (defines which field provides the actual cost/revenue value for the budget bar 1.3).

#### Who it's for

Salesforce administrators who need to align the analytics component with custom financial fields or calculation methodologies specific to their organization.

#### Why use it

Organizations often have custom margin and financial fields that differ from defaults. Field mapping ensures the component displays the metrics that matter most to your business without requiring code changes.

#### How to Use It

1. Navigate to Klient Configuration in Salesforce Setup.
2. Locate the `Krow__Margin_Percent_API_Name__c` field and enter the API name of the field you want to use for margin percentage (e.g., `Krow__Margin_Percent__c`).
3. Locate the `Krow__Actual_API_Name__c` field and enter the API name of the field for actual revenue/cost values.
4. Save the configuration. The component will now source data from the specified fields.

#### Tips

- The mapped fields must exist on the `Krow__Project__c` object and be accessible to the running user.
- Enter the field's API name as shown in Object Manager. A field your organization created has no namespace prefix (e.g., `Custom_Margin__c`). For a Klient PSA field the `Krow__` prefix is optional: the component removes it before it queries the field.
- If a mapped field is blank on a project record, the corresponding display will show as empty or zero.
- Test field mappings in a sandbox before deploying to production.

### 4.4 Multi-Currency Support

Automatic currency formatting using the project's ISO currency code for all monetary values.

#### What it does

Automatically detects and applies the correct currency ISO code when displaying monetary values in the component (such as the Actual vs Budgeted progress bar). In multi-currency Salesforce orgs, the component reads the project's currency field and formats all financial displays accordingly (e.g., USD, EUR, CAD).

#### Who it's for

Organizations operating in multiple currencies who need financial metrics displayed in the correct currency for each project.

#### Why use it

Displaying financial values without the correct currency context can lead to confusion and errors. Automatic currency formatting ensures that all monetary values are unambiguous regardless of which currency a project uses.

#### How to Use It

1. Ensure your Salesforce org has Multi-Currency enabled (if applicable).
2. Set the appropriate currency on each `Krow__Project__c` record.
3. The Project Analytics Component automatically reads the currency ISO code and applies correct formatting.
4. No additional configuration is needed in the component itself.

#### Tips

- Currency formatting is automatic. No admin configuration is required within the component.
- In single-currency orgs, the org's default currency is used for all formatting.
- Currency symbols and decimal formatting follow Salesforce locale settings.
- This feature applies to all monetary displays within the component, including the budget bar and any financial values in the information panels.

### 4.5 Real-Time Refresh

Manual refresh button plus automatic refresh via the Lightning refresh handler for keeping data current.

#### What it does

Provides two mechanisms for refreshing the component's data: a manual Refresh button that users can click at any time, and integration with the Lightning refresh handler that automatically refreshes the component when the record page is refreshed (e.g., after editing a field). Both mechanisms ensure the displayed metrics reflect the latest data.

#### Who it's for

All users of the Project Analytics Component who need to see up-to-date metrics after changes are made to the project or its tasks.

#### Why use it

Project data changes frequently as tasks are updated, time is logged, and invoices are processed. Real-time refresh ensures the analytics dashboard always reflects the current state of the project, preventing decisions based on stale data.

#### How to Use It

1. To manually refresh, click the Refresh button on the component.
2. The component also refreshes automatically when the record page is refreshed (via browser refresh or Lightning page refresh).
3. After making changes to tasks, hours, or financial fields, use either refresh method to update the displayed metrics.

#### Tips

- The manual Refresh button refreshes all sections of the component simultaneously.
- The Lightning refresh handler integration means the component stays in sync when other components on the page trigger a refresh.
- For the Margin Rate specifically, use the dedicated Refresh button on the Margin Rate Display (2.3) for a targeted recalculation.
- If data appears stale after editing a related record (e.g., a task), click Refresh as rollup field recalculations may have a slight delay.

### 4.6 Flexipage Placement

Default placement on Krow_Project_Record_Page in the subheader region with the Large variant.

#### What it does

The Project Analytics Component ships with a default placement on the `Krow_Project_Record_Page` Flexipage in the subheader region using the Large size variant. This ensures the component is prominently visible at the top of the project record page out of the box, providing immediate value without requiring admin configuration.

#### Who it's for

Salesforce administrators setting up or customizing project record pages, and organizations deploying Klient PSA for the first time.

#### Why use it

The subheader placement ensures maximum visibility. The Large variant in this region displays all analytics panels (visual indicators, information panels, task summary) in a single horizontal view, giving project managers a complete dashboard without scrolling.

#### How to Use It

1. After installing or upgrading Klient PSA, the component is automatically placed on the `Krow_Project_Record_Page`.
2. To verify or modify, open the Lightning App Builder and select the `Krow_Project_Record_Page`.
3. The component should appear in the subheader region with `variantSize` set to Large.
4. To customize placement, drag the component to a different region and adjust the `variantSize` accordingly.

#### Tips

- The subheader region is ideal for the Large variant because it spans the full page width.
- If you override the default page with a custom page, you will need to manually add the component.
- For custom record pages, match the `variantSize` to the region width: Large for full-width, Medium for two-column, Small for sidebar.
- The component can be placed on any `Krow__Project__c` record page, not just the default one.

---

## Quick Reference Index

| # | Sub-Feature | Category | Description |
| --- | --- | --- | --- |
| 1.1 | % Complete Progress Ring | Visual Indicators | Green ring showing project completion from Krow__Project_Complete__c |
| 1.2 | % Logged to Estimated Hours Ring | Visual Indicators | Blue ring showing hours logged vs estimated with 3 calculation methods |
| 1.3 | Actual vs Budgeted Progress Bar | Visual Indicators | Horizontal bar comparing Krow__Invoiced_Amount__c vs Krow__Expected_Revenue__c |
| 1.4 | Over-Budget Indicator | Visual Indicators | Automatic red color when budget exceeds 100% |
| 1.5 | Status Color Coding | Visual Indicators | Configurable color mapping for project status values |
| 2.1 | Project Info Box | Information Panels | Displays Status, Type, and Billing Type |
| 2.2 | Project Hours Box | Information Panels | Shows Estimated, Logged, Scheduled, Billable, Non-Billable hours |
| 2.3 | Margin Rate Display | Information Panels | Margin percentage with Refresh button (utility:refresh icon) |
| 3.1 | Task Summary Card | Task Summary | Total, Open, Completed counts |
| 3.2 | Task Modal | Task Summary | Sortable modal opened by clicking task counts |
| 3.3 | Task Datatable | Task Summary | Columns: Task Name (URL), Status, Due Date, Owner |
| 3.4 | Server-Side Sorting | Task Summary | Click column headers to sort with server-side processing |
| 3.5 | Pagination Controls | Task Summary | Previous/Next buttons, "Showing X-Y of Z", 50 per page |
| 4.1 | Size Variants | Configuration | Small/Medium/Large layouts via variantSize property |
| 4.2 | Hours Completion Calculation | Configuration | 3 picklist options in Klient Configuration |
| 4.3 | Custom Field Mapping | Configuration | Krow__Margin_Percent_API_Name__c, Krow__Actual_API_Name__c |
| 4.4 | Multi-Currency Support | Configuration | Automatic ISO currency code formatting |
| 4.5 | Real-Time Refresh | Configuration | Manual button + Lightning refresh handler |
| 4.6 | Flexipage Placement | Configuration | Default: Krow_Project_Record_Page, subheader, Large variant |

Total Features: 19
