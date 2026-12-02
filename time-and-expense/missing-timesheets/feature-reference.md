---
title: "Missing Timesheets - Feature Reference"
type: "Feature Reference"
feature: "Missing Timesheets"
category: "Time & Expense"
published: "2026-02-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000094afKAA"
keywords: "Salesforce missing timesheet notification, PSA timesheet compliance tracking, automated timesheet reminders Salesforce, missing timesheet report Salesforce PSA, Klient PSA timesheet management, bulk timesheet notification email"
---

# Missing Timesheets - Feature Reference

*Feature Reference · [Missing Timesheets](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000094afKAA)*

---

Feature Reference

# Missing Timesheets

Comprehensive documentation for all Missing Timesheets capabilities organized by category.

Notifications

[1.1 Generate Missing Timesheet Notifications](#feature-1-1) [1.2 Week Start Date Picker](#feature-1-2) [1.3 Time Zone Selector](#feature-1-3) [1.4 Email Results Checkbox](#feature-1-4) [1.5 Missing Timesheet Email](#feature-1-5) [1.6 Incomplete Timesheet Email](#feature-1-6) [1.7 Summary Email to Sender](#feature-1-7) [1.8 Success Modal](#feature-1-8) [1.9 No Resources Found](#feature-1-9)

Record Generation

[2.1 Klient Utilities Run Now](#feature-2-1) [2.2 Missing Timesheet Records](#feature-2-2) [2.3 Weekday vs Weekend Logic](#feature-2-3) [2.4 MissingTimesheetScheduler](#feature-2-4)

Tracking & Reporting

[3.1 Missing Timesheets Tab](#feature-3-1) [3.2 Search Filters](#feature-3-2) [3.3 Missing Timesheets Report](#feature-3-3) [3.4 Missing Timesheets Notifications Report](#feature-3-4) [3.5 Timesheet Validation Dashboard](#feature-3-5)

Resource Configuration

[4.1 Exclude From Missing Timesheet](#feature-4-1) [4.2 Total Weekly Expected Hours](#feature-4-2) [4.3 Work Schedule Integration](#feature-4-3)

Admin Configuration

[5.1 Missing Timesheet Summary Recipient](#feature-5-1) [5.2 Missing Timesheet Notification Template](#feature-5-2) [5.3 Incomplete Timesheet Notification Template](#feature-5-3) [5.4 Notification To Sender Template](#feature-5-4) [5.5 Custom Permission](#feature-5-5) [5.6 Publisher Layout](#feature-5-6)

Flow / API Automation

[6.1 MissingTimesheetNotificationAPI](#feature-6-1) [6.2 Flow Parameters](#feature-6-2) [6.3 Batch Processing](#feature-6-3)

---

## 1. Missing Timesheet Notifications

### 1.1 Generate Missing Timesheet Notifications Global Action

A Global Action that lets administrators and managers send email notifications to resources who have not submitted or completed their timesheets for a given week.

#### What it does

Opens a dialog from the Global Actions menu where you can select a week and time zone, then send automated email notifications to all resources with missing or incomplete timesheets.

#### Who it's for

Project Managers, Resource Managers, and Administrators who need to ensure timely timesheet submission across their teams.

#### Why use it

Eliminates the need to manually track and follow up on missing timesheets. Sends targeted notifications in a single action, improving compliance and saving administrative time.

![The Generate Missing Timesheet Notifications dialog showing Week Start Date picker, Time Zone selector, and Email results checkbox](https://klient.com/wp-content/uploads/2026/07/missing-timesheets-r1-notification-dialog.png)

#### How to Use It

1. Click the **Global Actions** menu (+ icon) in the Salesforce header.
2. Select **Generate Missing Timesheet Notifications** from the list.
3. Fill in the required **Week Start Date** and optional **Time Zone** fields.
4. Optionally check **Do you want to receive the results by email?**
5. Click **Submit** to send notifications to all affected resources.

#### Tips

- The action requires the **Access_to_Generate_Missing_Timesheet_Notifications_Global_Action** custom permission.
- If no time zone is selected, the system processes notifications for all time zones.
- The action is available from any page in Salesforce through the Global Actions menu.

### 1.2 Week Start Date Picker

A required date field in the notification dialog that determines which week to evaluate for missing timesheets.

#### What it does

Accepts a date value that must fall on a Monday. The system validates that the selected date is not in the future and uses it to identify the target week for timesheet evaluation.

#### Who it's for

Administrators and managers running the notification process.

#### Why use it

Ensures notifications target the correct work week and prevents accidental notifications for future periods that have not yet occurred.

#### How to Use It

1. In the **Generate Missing Timesheet Notifications** dialog, click the **Week Start Date** field.
2. Select a date that falls on a **Monday**.
3. The system validates that the date is a Monday and is not in the future. If validation fails, an error message is displayed.

#### Tips

- The date picker only accepts Mondays. Selecting any other day of the week triggers a validation error.
- You cannot select a future week start date; only current or past Mondays are accepted.

### 1.3 Time Zone Selector

An optional combobox that allows you to filter notification processing by a specific Salesforce time zone.

#### What it does

Displays all available Salesforce time zones in a dropdown. When a time zone is selected, only resources in that time zone are evaluated. When left empty, the system processes all time zones.

#### Who it's for

Administrators managing teams across multiple time zones who may need to send notifications for specific regions.

#### Why use it

Provides flexibility to target notifications by time zone, useful for organizations with global teams where work weeks may start on different calendar days depending on region.

#### How to Use It

1. In the notification dialog, click the **Time Zone** combobox.
2. Search or scroll to find the desired time zone and select it.
3. Leave the field empty to process notifications for **all time zones**.

#### Tips

- Help text explains that per-timezone processing determines the work week boundaries based on each resource's time zone setting.
- Selecting a specific time zone is useful when running targeted notifications for regional teams.

### 1.4 Email Results Checkbox

An optional checkbox labeled "Do you want to receive the results by email?" that controls whether the sender receives a summary email after processing.

#### What it does

When checked, sends a summary email to the person who initiated the notification process. The email lists all resources who were notified, with counts of missing and incomplete timesheets.

#### Who it's for

Administrators who want a record of which resources were notified for compliance tracking or follow-up.

#### Why use it

Provides an email audit trail of the notification process, making it easy to verify who was contacted and follow up with specific individuals if needed.

#### How to Use It

1. In the notification dialog, check the **Do you want to receive the results by email?** checkbox.
2. After the process completes, a summary email is sent to the email address configured in your organization settings.

#### Tips

- The results email is sent to the address configured in the **Krow__Missing_Timesheet_Org_Wide_Email_Sender__c** field on Klient Configuration.
- Even without this checkbox, you will still see the success modal with notified resource names.

### 1.5 Missing Timesheet Email

An automated email sent to resources who have submitted no timesheets at all for the selected week.

#### What it does

Sends an email notification to each resource who has zero timesheet entries for the target week, reminding them to submit their timesheets.

#### Who it's for

Resources (team members) who need to be reminded to submit their timesheets.

#### Why use it

Automates the reminder process for completely missing timesheets, reducing the need for manual follow-up emails from managers.

#### How to Use It

1. The email is automatically sent when the **Generate Missing Timesheet Notifications** process runs.
2. Resources with no timesheet entries for the selected week receive this notification.
3. The email template used is defined in the **Krow__Missing_Timesheet_Notification__c** field on Klient Configuration.

#### Tips

- Resources with the **Krow__Exclude_From_Missing_Timesheet__c** checkbox enabled on their Project Resource record are excluded from notifications.
- Customize the email content by modifying the email template referenced in Klient Configuration.

### 1.6 Incomplete Timesheet Email

An automated email sent to resources whose submitted hours are below their required weekly hours.

#### What it does

Sends an email to resources who have submitted some timesheet entries but whose total hours are less than their expected weekly hours. The email shows the hours logged versus the hours required.

#### Who it's for

Resources who have partially completed their timesheets and need to log additional hours.

#### Why use it

Catches partial submissions that might otherwise go unnoticed, ensuring all resources meet their full weekly hour requirements.

#### How to Use It

1. The email is automatically sent during the notification process for resources with partial timesheet entries.
2. The system compares submitted hours against the **Krow__Total_Weekly_Expected_Hours__c** field (or the **Krow__Work_Schedule__c** fallback) on the Project Resource record.
3. The email template is defined in the **Krow__Incomplete_Timesheet_Notification__c** field on Klient Configuration.

#### Tips

- The email body includes both the hours logged and the required hours so resources know exactly how many more hours to enter.
- Set the **Krow__Total_Weekly_Expected_Hours__c** field on each Project Resource to define expected weekly hours per resource.

### 1.7 Summary Email to Sender

A summary email sent to the person who initiated the notification process, listing all resources who were notified.

#### What it does

Delivers a consolidated email to the sender listing every resource who received a missing or incomplete timesheet notification, along with total counts.

#### Who it's for

The administrator or manager who initiated the notification process and needs a summary for follow-up.

#### Why use it

Provides a single-view summary of all notification activity, enabling managers to track compliance trends and follow up with specific individuals.

#### How to Use It

1. Check the **Do you want to receive the results by email?** checkbox in the notification dialog.
2. After the process completes, the summary email is sent automatically.
3. The email template is configured in the **Krow__Missing_Timesheet_Notification_To_Sender__c** field on Klient Configuration.

#### Tips

- The summary includes the count of all notified resources, making it easy to gauge overall timesheet compliance at a glance.
- Use this email as a record for compliance auditing purposes.

### 1.8 Success Modal

A confirmation dialog displayed after the notification process completes successfully.

#### What it does

Shows the names of all notified resources, the total count of notifications sent, and a **Finish** button to close the dialog.

#### Who it's for

The administrator or manager who just ran the notification process and wants immediate confirmation.

#### Why use it

Provides instant feedback that the notification process completed successfully, with a clear list of who was notified before leaving the dialog.

#### How to Use It

1. After submitting the notification request, the modal appears automatically upon completion.
2. Review the list of notified resource names and the total count.
3. Click **Finish** to close the dialog and return to your previous page.

#### Tips

- The success modal appears even if you did not check the email results checkbox, giving you an immediate on-screen summary.
- If no resources needed notification, a different message is shown instead (see 1.9).

### 1.9 No Resources Found

A message displayed when all resources have already submitted their timesheets for the selected week.

#### What it does

Displays an informational message indicating that no resources need to be notified because everyone has already submitted their timesheets for the selected week.

#### Who it's for

Administrators running the notification process who need confirmation that all timesheets are accounted for.

#### Why use it

Provides positive confirmation that timesheet compliance is at 100% for the selected week, eliminating uncertainty about whether the process ran correctly.

#### How to Use It

1. Run the **Generate Missing Timesheet Notifications** action as normal.
2. If all resources have submitted timesheets, the system displays a message confirming that no notifications were needed.

#### Tips

- This message confirms that the process ran successfully and evaluated all eligible resources.
- Resources excluded via the **Krow__Exclude_From_Missing_Timesheet__c** checkbox are not considered in this evaluation.

## 2. Missing Timesheet Record Generation

### 2.1 Klient Utilities Run Now

A manual trigger in Klient Utilities that generates Missing Timesheet records on demand.

#### What it does

In the Klient Utilities page, the **Missing Timesheets Process** section provides a **Run Now** button that immediately generates Krow__Missing_Timesheet__c records for the current or previous week.

#### Who it's for

Administrators who need to generate missing timesheet records outside of the regular scheduled run.

#### Why use it

Allows on-demand record generation for reporting and tracking purposes without waiting for the next scheduled batch run.

#### How to Use It

1. Navigate to **Klient Utilities** in the App Launcher.
2. Locate the **Missing Timesheets Process** section.
3. Click the **Run Now** button.
4. The system generates Krow__Missing_Timesheet__c records for resources who have not submitted timesheets.

#### Tips

- The process applies the same weekday vs weekend logic as the scheduled batch (see 2.3).
- Existing missing timesheet records for the target week are deleted and recreated each time the process runs.

### 2.2 Missing Timesheet Records

The Krow__Missing_Timesheet__c object that stores records identifying resources who have not submitted timesheets.

#### What it does

Creates auto-numbered records (MT-XXXX) that track which resources are missing timesheets for a given week. Each record includes the Project Resource, week start and end dates, the Project Owner, and the User.

#### Who it's for

Administrators and managers who use reports and dashboards to track timesheet compliance across the organization.

#### Why use it

Provides structured data for reporting on timesheet compliance, enabling trend analysis and identification of habitual non-submitters.

#### Key Fields

| Field | API Name | Description |
| --- | --- | --- |
| **Name** | Name | Auto-number (MT-XXXX) |
| **Project Resource** | Krow__Project_Resource__c | Lookup to the Project Resource record |
| **Week Start Date** | Krow__Week_Start_Date__c | Monday of the missing timesheet week |
| **Week End Date** | Krow__Week_End_Date__c | Sunday of the missing timesheet week |
| **Project Owner** | Krow__Project_Owner__c | The owner of the project associated with the resource |
| **User** | Krow__User__c | Lookup to the User record of the resource |

#### Tips

- Records are auto-numbered with the MT- prefix followed by a sequential number.
- Use these records in custom reports and dashboards to track compliance trends over time.

### 2.3 Weekday vs Weekend Logic

The logic that determines which week to evaluate for missing timesheets based on when the process runs.

#### What it does

When the process runs on a **weekday** (Monday through Friday), it evaluates the **previous week**. When the process runs on a **weekend** (Saturday or Sunday), it evaluates the **current week**. The process deletes existing records for the target week and recreates them each time it runs.

#### Who it's for

Administrators who need to understand how the automatic record generation determines the target week.

#### Why use it

Ensures accurate timesheet tracking by evaluating the most relevant week based on typical submission patterns (resources submit current week timesheets over the weekend, previous week timesheets during the work week).

#### How It Works

| Process Runs On | Evaluates | Example |
| --- | --- | --- |
| Monday - Friday | Previous week | Process runs Wednesday Feb 26 → evaluates week of Feb 17-23 |
| Saturday - Sunday | Current week | Process runs Saturday Mar 1 → evaluates week of Feb 24 - Mar 2 |

#### Tips

- Each time the process runs, existing Krow__Missing_Timesheet__c records for the target week are **deleted and recreated**, ensuring the data reflects the latest submission status.
- This refresh behavior means records are always current and do not accumulate stale data.

### 2.4 MissingTimesheetScheduler

A scheduled Apex job that automatically generates missing timesheet records on a recurring basis.

#### What it does

Runs the UtilityBatch Apex class with the **createMissingTimesheets** action on a scheduled cadence. The batch processes records with a batch size of 100.

#### Who it's for

Administrators who want to automate missing timesheet record generation without manual intervention.

#### Why use it

Eliminates the need for manual **Run Now** execution by automatically creating missing timesheet records on a regular schedule, ensuring reports and dashboards always have current data.

#### How to Use It

1. The MissingTimesheetScheduler is a scheduled Apex class that can be configured in **Setup > Apex Classes > Schedule Apex**.
2. Once scheduled, it automatically runs the UtilityBatch with the **createMissingTimesheets** action at the configured interval.
3. The batch size is set to 100 records per execution.

#### Tips

- Verify the scheduler is active in **Setup > Scheduled Jobs** to confirm automatic record generation is running.
- Use the **Run Now** button in Klient Utilities (see 2.1) for ad-hoc execution outside the scheduled cadence.

## 3. Tracking & Reporting

### 3.1 Missing Timesheets Tab

A Visualforce page that provides a dedicated interface for searching and viewing missing timesheet information.

#### What it does

Displays the MissingTimecardPage Visualforce page with the title "Find Missing Timecard". Provides search filters and results to help managers identify resources who have not submitted timesheets.

#### Who it's for

Project Managers and Resource Managers who need a quick way to look up missing timesheets without running full reports.

#### Why use it

Provides a streamlined, purpose-built interface for missing timesheet searches that is faster and simpler than navigating to the Reports tab and running a report.

#### How to Use It

1. Navigate to the **Missing Timesheets** tab in Salesforce (available in the Klient app navigation).
2. The page loads with the "Find Missing Timecard" interface.
3. Use the search filters (see 3.2) to narrow results by date range, resource, or team.

#### Tips

- Add this tab to your app navigation for quick access from the main menu.
- For more advanced analysis, use the Missing Timesheets Report (see 3.3) or the Timesheet Validation Dashboard (see 3.5).

### 3.2 Search Filters

Filter fields on the Missing Timesheets tab that let you narrow your search by date range, resource, and team.

#### What it does

Provides four filter fields: **Start Date**, **End Date**, **Resource**, and **Team**, along with a **Search** button to execute the query.

#### Who it's for

Managers who need to find missing timesheets for specific date ranges, individual resources, or entire teams.

#### Why use it

Enables targeted searches so you can quickly focus on the specific time period, person, or team you need to investigate rather than scrolling through all data.

#### Available Filters

| Filter | Description |
| --- | --- |
| **Start Date** | Beginning of the date range to search |
| **End Date** | End of the date range to search |
| **Resource** | Filter by a specific resource name |
| **Team** | Filter by team or practice area |

#### How to Use It

1. Enter a **Start Date** and **End Date** to define the search period.
2. Optionally filter by **Resource** or **Team** to narrow results.
3. Click **Search** to display matching missing timesheet records.

#### Tips

- Use the date range filter to check compliance across multiple weeks at once.
- Combine the Resource and Team filters for precise searches within a specific group.

### 3.3 Missing Timesheets Report

A pre-built report grouped by week that shows all resources with missing timesheets.

#### What it does

Displays a report grouped by **Week Start Date** (descending) with columns for Week End Date, Name, Resource, and Project Owner. Provides a comprehensive view of timesheet gaps across the organization.

#### Who it's for

Managers, executives, and compliance officers who need a broad view of timesheet submission across teams and time periods.

#### Why use it

Provides a ready-to-use report that requires no configuration, giving an immediate overview of timesheet compliance trends grouped by week.

#### Report Structure

| Column | Description |
| --- | --- |
| **Week Start Date** | Group header (descending order) |
| **Week End Date** | End of the missing week |
| **Name** | Missing Timesheet record name (MT-XXXX) |
| **Resource** | The resource who has a missing timesheet |
| **Project Owner** | The owner of the associated project |

#### How to Use It

1. Navigate to the **Reports** tab in Salesforce.
2. Search for and open the **Missing Timesheets** report.
3. Review the data grouped by week to identify compliance gaps.
4. Use standard Salesforce report filters to narrow results as needed.

#### Tips

- Subscribe to this report to receive it automatically via email on a recurring schedule.
- Add custom filters for specific teams or date ranges to focus on areas of concern.

### 3.4 Missing Timesheets Notifications Report

A report variant that shows missing timesheet notifications filtered to exclude the Sales practice.

#### What it does

Uses the same structure as the Missing Timesheets Report (grouped by Week Start Date descending, with Week End Date, Name, Resource, and Project Owner columns) but includes a filter where Practice is not equal to "Sales".

#### Who it's for

Delivery and operations managers who need to track timesheet compliance for billable resources, excluding sales staff who may not be required to submit timesheets.

#### Why use it

Provides a focused view of missing timesheets for delivery teams, removing noise from sales resources who follow different time tracking requirements.

#### How to Use It

1. Navigate to the **Reports** tab in Salesforce.
2. Search for and open the **Missing Timesheets Notifications** report.
3. Review the filtered data which excludes resources in the Sales practice.

#### Tips

- This report is useful for organizations where sales staff follow different timesheet requirements.
- Customize the filter criteria to exclude additional practices if needed for your organization.

### 3.5 Timesheet Validation Dashboard

A comprehensive dashboard that provides a visual overview of timesheet compliance across multiple dimensions.

#### What it does

Consolidates multiple timesheet compliance components into a single dashboard: Missing Timesheets FlexTable, Not Submitted bar chart, Not Approved chart, Hours per Project breakdown, and Billable vs Non-Billable metrics.

#### Who it's for

Executives, delivery managers, and finance teams who need a high-level view of timesheet health across the organization.

#### Why use it

Provides a single-page visual summary of all timesheet compliance dimensions, making it easy to identify issues at a glance without running multiple individual reports.

#### Dashboard Components

| Component | Type | Purpose |
| --- | --- | --- |
| **Missing Timesheets** | FlexTable | Lists resources with missing timesheets in a flexible table format |
| **Not Submitted** | Bar Chart | Visualizes the count of timesheets not yet submitted |
| **Not Approved** | Chart | Shows timesheets submitted but pending approval |
| **Hours per Project** | Chart | Breaks down logged hours by project |
| **Billable / Non-Billable** | Metrics | Shows the split between billable and non-billable hours |

#### How to Use It

1. Navigate to the **Dashboards** tab in Salesforce.
2. Search for and open the **Timesheet Validation Dashboard**.
3. Review each component to assess overall timesheet compliance and hour distribution.
4. Click into individual components to drill down into the underlying report data.

#### Tips

- Set this dashboard as your Salesforce home page dashboard for daily visibility into timesheet compliance.
- Schedule automatic refreshes to ensure data is always current when you open it.

## 4. Resource Configuration

### 4.1 Exclude From Missing Timesheet

A checkbox on the Project Resource record that exempts a resource from missing timesheet notifications and record generation.

#### What it does

The **Krow__Exclude_From_Missing_Timesheet__c** checkbox on the Krow__Project_Resource__c object, when checked, prevents the resource from being included in the missing timesheet notification process and record generation. Defaults to unchecked (false).

#### Who it's for

Administrators who need to exempt certain resources from timesheet tracking, such as contractors, part-time staff, or executives who are not required to submit timesheets.

#### Why use it

Prevents unnecessary notifications and inaccurate compliance data for resources who are legitimately exempt from timesheet requirements.

#### How to Use It

1. Navigate to the **Project Resource** record for the resource you want to exclude.
2. Check the **Exclude From Missing Timesheet** checkbox.
3. Click **Save**.
4. The resource will no longer receive missing timesheet notifications or appear in missing timesheet records.

#### Tips

- This field defaults to **false** (unchecked), meaning all resources are included by default.
- Review excluded resources periodically to ensure the exemptions are still valid.
- Use a list view on Project Resources filtered by this field to see all excluded resources at a glance.

### 4.2 Total Weekly Expected Hours

A number field on the Project Resource record that defines how many hours a resource is expected to log per week.

#### What it does

The **Krow__Total_Weekly_Expected_Hours__c** field on Krow__Project_Resource__c stores the number of hours a resource is expected to submit each week. This value is used to determine if a timesheet is incomplete (submitted hours are below expected).

#### Who it's for

Administrators and resource managers who need to define different weekly hour expectations for different resources.

#### Why use it

Enables accurate incomplete timesheet detection by comparing actual submitted hours against the expected total, supporting different schedules for full-time, part-time, and variable-hour resources.

#### How to Use It

1. Navigate to the **Project Resource** record.
2. Enter the expected weekly hours in the **Total Weekly Expected Hours** field (e.g., 40 for full-time, 20 for part-time).
3. Click **Save**.
4. The incomplete timesheet notification process will use this value to evaluate whether the resource has logged enough hours.

#### Tips

- If this field is left blank, the system falls back to the **Krow__Work_Schedule__c** value to determine expected hours (see 4.3).
- Set this field for resources with non-standard schedules that differ from their work schedule definition.

### 4.3 Work Schedule Integration

A fallback mechanism that uses the Work Schedule to determine expected weekly hours when Total Weekly Expected Hours is not set.

#### What it does

When the **Krow__Total_Weekly_Expected_Hours__c** field is blank on a Project Resource, the system uses the **Krow__Work_Schedule__c** lookup to determine the resource's expected weekly hours for incomplete timesheet evaluation.

#### Who it's for

Organizations that use Work Schedules to define standard working hours and want those schedules to automatically drive timesheet compliance thresholds.

#### Why use it

Avoids the need to manually set expected hours on every Project Resource by leveraging existing Work Schedule definitions as the default baseline.

#### How It Works

1. The system first checks the **Krow__Total_Weekly_Expected_Hours__c** field on the Project Resource.
2. If the field is blank, the system looks up the associated **Krow__Work_Schedule__c** record.
3. The weekly hours defined in the Work Schedule are used as the expected hours threshold.

#### Tips

- Ensure your Work Schedule records have accurate weekly hour totals for this fallback to work correctly.
- The **Krow__Total_Weekly_Expected_Hours__c** field always takes priority over the Work Schedule when both are populated.

## 5. Admin Configuration

### 5.1 Missing Timesheet Summary Recipient

A configuration field that defines the email address used as the sender and recipient for summary notifications.

#### What it does

The **Krow__Missing_Timesheet_Org_Wide_Email_Sender__c** email field on the Krow__Krow_Configuration__c object specifies the email address that sends and receives the summary notification email.

#### Who it's for

Administrators configuring the missing timesheet notification system.

#### Why use it

Ensures notification emails come from a recognized organizational email address, improving deliverability and making it clear who the notifications are from.

#### How to Use It

1. Navigate to the **Klient Configuration** record (Krow__Krow_Configuration__c).
2. Enter an email address in the **Missing Timesheet Summary Recipient** field (Krow__Missing_Timesheet_Org_Wide_Email_Sender__c).
3. Click **Save**.

#### Tips

- Use an organization-wide email address (e.g., timesheets@yourcompany.com) rather than a personal email.
- This email address must be configured as an Org-Wide Email Address in Salesforce for proper delivery.

### 5.2 Missing Timesheet Notification Template

A configuration field that specifies which email template to use for missing timesheet notifications.

#### What it does

The **Krow__Missing_Timesheet_Notification__c** text field on Krow__Krow_Configuration__c stores the name of the email template used when sending notifications to resources with no timesheets for the target week.

#### Who it's for

Administrators who need to customize the content and branding of missing timesheet notification emails.

#### Why use it

Allows organizations to personalize the notification email content with their own branding, messaging, and instructions specific to their timesheet submission process.

#### How to Use It

1. Create or identify an email template in Salesforce for missing timesheet notifications.
2. Navigate to the **Klient Configuration** record.
3. Enter the email template name in the **Missing Timesheet Notification** field (Krow__Missing_Timesheet_Notification__c).
4. Click **Save**.

#### Tips

- The template name must exactly match the Salesforce email template name (case-sensitive).
- Include clear instructions in your template about how and where to submit timesheets.

### 5.3 Incomplete Timesheet Notification Template

A configuration field that specifies which email template to use for incomplete timesheet notifications.

#### What it does

The **Krow__Incomplete_Timesheet_Notification__c** text field on Krow__Krow_Configuration__c stores the name of the email template used when sending notifications to resources whose submitted hours are below the required amount.

#### Who it's for

Administrators who need to customize the content of incomplete timesheet notification emails.

#### Why use it

Enables tailored messaging for incomplete timesheets, which typically requires different content than missing timesheets (e.g., showing hours logged vs. hours required).

#### How to Use It

1. Create or identify an email template in Salesforce for incomplete timesheet notifications.
2. Navigate to the **Klient Configuration** record.
3. Enter the email template name in the **Incomplete Timesheet Notification** field (Krow__Incomplete_Timesheet_Notification__c).
4. Click **Save**.

#### Tips

- Design this template to show both logged hours and required hours so resources know exactly how many more hours to submit.
- Keep separate templates for missing and incomplete notifications to provide contextually appropriate messaging.

### 5.4 Notification To Sender Template

A configuration field that specifies which email template to use for the summary email sent to the notification initiator.

#### What it does

The **Krow__Missing_Timesheet_Notification_To_Sender__c** text field on Krow__Krow_Configuration__c stores the name of the email template used for the summary email sent to the person who initiated the notification process.

#### Who it's for

Administrators who need to customize the summary email sent to the notification initiator.

#### Why use it

Allows organizations to customize the summary email format to include the information most relevant to their managers and compliance officers.

#### How to Use It

1. Create or identify an email template in Salesforce for the sender summary notification.
2. Navigate to the **Klient Configuration** record.
3. Enter the email template name in the **Notification To Sender** field (Krow__Missing_Timesheet_Notification_To_Sender__c).
4. Click **Save**.

#### Tips

- Include merge fields for the total count of notified resources and a list of resource names for easy reference.
- This template is only used when the sender checks the email results checkbox during the notification process.

### 5.5 Custom Permission

A custom permission that controls access to the Generate Missing Timesheet Notifications global action.

#### What it does

The **Access_to_Generate_Missing_Timesheet_Notifications_Global_Action** custom permission restricts who can use the Generate Missing Timesheet Notifications action. It is included in the Klient PS1-PS4 Admin permission sets.

#### Who it's for

Administrators who need to control which users can send missing timesheet notifications.

#### Why use it

Prevents unauthorized users from sending mass notification emails, ensuring only designated administrators and managers can trigger the notification process.

#### How to Use It

1. Assign the **Klient PS1-PS4 Admin** permission set (or a custom permission set containing the **Access_to_Generate_Missing_Timesheet_Notifications_Global_Action** custom permission) to the appropriate users.
2. Users with this permission will see the **Generate Missing Timesheet Notifications** action in their Global Actions menu.

#### Tips

- The custom permission is included by default in the Klient PS1, PS2, PS3, and PS4 Admin permission sets.
- For custom permission sets, add this custom permission manually under the **Custom Permissions** section of the permission set.

### 5.6 Publisher Layout

The configuration step required to make the Generate Missing Timesheet Notifications global action available to users.

#### What it does

Adding the Global Action to the Publisher Layout in Salesforce Setup makes the **Generate Missing Timesheet Notifications** action appear in the Global Actions menu across the organization.

#### Who it's for

Administrators performing initial setup or adding the global action to an organization for the first time.

#### Why use it

The global action is not visible to users until it is added to the Publisher Layout. This is a required one-time setup step to enable the notification feature.

#### How to Use It

1. Navigate to **Setup > Publisher Layouts**.
2. Edit the Publisher Layout assigned to your users.
3. Drag the **Generate Missing Timesheet Notifications** action from the available actions into the layout.
4. Click **Save**.
5. Users with the required custom permission (see 5.5) will now see the action in their Global Actions menu.

#### Tips

- If users report not seeing the action, verify both the Publisher Layout configuration and the custom permission assignment.
- The action placement in the Publisher Layout determines its position in the Global Actions menu.

## 6. Flow / API Automation

### 6.1 MissingTimesheetNotificationAPI

An Invocable Method that allows Salesforce Flows and other automation tools to trigger missing timesheet notifications programmatically.

#### What it does

Exposes the missing timesheet notification logic as an **@InvocableMethod** labeled "Missing Timesheet Notifications". Accepts a TimesheetRequestWrapper input with timeZone and weekStartDate parameters, enabling automation from Flows, Process Builder, or other Apex code.

#### Who it's for

Administrators and developers who want to automate the notification process using Salesforce Flows or scheduled automation.

#### Why use it

Enables fully automated timesheet notification workflows that run on a schedule or in response to specific events, removing the need for manual action execution.

#### How to Use It

1. In a Salesforce Flow, add an **Action** element.
2. Search for **Missing Timesheet Notifications** in the action list.
3. Configure the input parameters: **weekStartDate** (required) and **timeZone** (optional).
4. Connect the action element in your flow logic and activate the flow.

#### Tips

- Combine with a Scheduled Flow to send automatic notifications every Monday for the previous week.
- The invocable method uses the same underlying logic as the Global Action, ensuring consistent behavior.

### 6.2 Flow Parameters

The input parameters available when calling the MissingTimesheetNotificationAPI from a Flow.

#### What it does

Defines two parameters: **Timezone** (optional, processes all time zones when empty) and **weekStartDate** (required, must be a Monday). These parameters control which resources are evaluated and for which week.

#### Who it's for

Flow builders and administrators configuring automated notification workflows.

#### Why use it

Understanding the available parameters ensures correct Flow configuration and prevents errors when automating the notification process.

#### Parameter Reference

| Parameter | Required | Type | Description |
| --- | --- | --- | --- |
| **weekStartDate** | Yes | Date | The Monday of the week to evaluate. Must be a valid Monday date. |
| **timeZone** | No | String | Salesforce time zone ID (e.g., "America/New_York"). When empty, processes all time zones. |

#### Tips

- Use a Flow formula to calculate the previous Monday dynamically: this ensures the weekStartDate is always correct when running on a schedule.
- Leave the timeZone parameter empty to process notifications for all resources regardless of their time zone setting.

### 6.3 Batch Processing

The batch Apex class that processes missing timesheet notifications in manageable chunks.

#### What it does

The MissingTimesheetNotificationsBatch class processes notification requests in batches of 20 records. It groups and processes resources by time zone to ensure accurate week boundary calculations for each region.

#### Who it's for

Administrators who need to understand the processing behavior and capacity of the notification system.

#### Why use it

Batch processing ensures the notification system can handle large organizations without hitting Salesforce governor limits, processing resources in groups of 20 per batch execution.

#### How It Works

1. When notifications are triggered (via Global Action, Flow, or API), the system creates a batch job.
2. The MissingTimesheetNotificationsBatch class processes resources in batches of **20**.
3. Resources are grouped by time zone to ensure week boundaries are calculated correctly for each region.
4. Notification emails are sent as each batch completes.

#### Tips

- The batch size of 20 is optimized to stay within Salesforce email sending limits per transaction.
- For very large organizations, the batch job may take several minutes to process all resources. Check **Setup > Apex Jobs** to monitor progress.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Generate Missing Timesheet Notifications Global Action | Notifications | Send bulk notifications from Global Actions menu |
| 1.2 | Week Start Date Picker | Notifications | Select target week (must be a Monday, not future) |
| 1.3 | Time Zone Selector | Notifications | Filter notifications by time zone or process all |
| 1.4 | Email Results Checkbox | Notifications | Opt in to receive a summary email after processing |
| 1.5 | Missing Timesheet Email | Notifications | Notify resources with zero timesheets for the week |
| 1.6 | Incomplete Timesheet Email | Notifications | Notify resources whose hours are below required |
| 1.7 | Summary Email to Sender | Notifications | Send consolidated list of notified resources to sender |
| 1.8 | Success Modal | Notifications | Display notified resource names and count on completion |
| 1.9 | No Resources Found | Notifications | Confirm all resources have submitted timesheets |
| 2.1 | Klient Utilities Run Now | Record Generation | Manually trigger missing timesheet record creation |
| 2.2 | Missing Timesheet Records | Record Generation | Auto-numbered MT-XXXX records for compliance tracking |
| 2.3 | Weekday vs Weekend Logic | Record Generation | Determine target week based on day of execution |
| 2.4 | MissingTimesheetScheduler | Record Generation | Automated scheduled record generation via Apex |
| 3.1 | Missing Timesheets Tab | Tracking & Reporting | Visualforce page for searching missing timesheets |
| 3.2 | Search Filters | Tracking & Reporting | Filter by date range, resource, and team |
| 3.3 | Missing Timesheets Report | Tracking & Reporting | Pre-built report grouped by week start date |
| 3.4 | Missing Timesheets Notifications Report | Tracking & Reporting | Filtered report excluding Sales practice |
| 3.5 | Timesheet Validation Dashboard | Tracking & Reporting | Multi-component dashboard for compliance overview |
| 4.1 | Exclude From Missing Timesheet | Resource Configuration | Exempt specific resources from notifications |
| 4.2 | Total Weekly Expected Hours | Resource Configuration | Define expected hours per resource per week |
| 4.3 | Work Schedule Integration | Resource Configuration | Fallback for expected hours when field is blank |
| 5.1 | Missing Timesheet Summary Recipient | Admin Configuration | Configure sender/recipient email for summaries |
| 5.2 | Missing Timesheet Notification Template | Admin Configuration | Set email template for missing timesheet emails |
| 5.3 | Incomplete Timesheet Notification Template | Admin Configuration | Set email template for incomplete timesheet emails |
| 5.4 | Notification To Sender Template | Admin Configuration | Set email template for the sender summary email |
| 5.5 | Custom Permission | Admin Configuration | Control access to the notification global action |
| 5.6 | Publisher Layout | Admin Configuration | Add global action to the Publisher Layout in Setup |
| 6.1 | MissingTimesheetNotificationAPI | Flow / API Automation | Invocable method for Flow-based automation |
| 6.2 | Flow Parameters | Flow / API Automation | Configure timeZone and weekStartDate in Flows |
| 6.3 | Batch Processing | Flow / API Automation | Processes notifications in batches of 20 by timezone |

**Total Features: 30**
