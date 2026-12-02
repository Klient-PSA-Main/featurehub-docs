# Missing Timesheets

**Category:** Time & Expense · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Missing%20Timesheets)

> Track missing and incomplete timesheets with Klient PSA. Send automated email reminders, generate compliance records, and monitor submission rates with built-in reports and dashboards.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 3 |
| [FAQ](#faq) | 7 |

## Feature Spotlight

- [Missing Timesheets: Automated Timesheet Compliance for Salesforce PSA](feature-spotlight.md) — Track missing and incomplete timesheets with Klient PSA. Send automated email reminders, generate compliance records, and monitor submission rates with built-in

## Quick Start Guide

- [Missing Timesheets - Quick Start Guide](quick-start.md)

## Feature Reference

- [Missing Timesheets - Feature Reference](feature-reference.md)

## Admin Guide

- [Missing Timesheets - Admin Guide](admin-guide.md)

## Release Notes

- [Missing Timesheets - Admin Summary Email Fix - Release Notes - 51.14](release-notes/missing-timesheets-admin-summary-email-fix-release-notes-51-14.md) — Before, a single Missing/Incomplete Timesheet notification run sent the admin one confirmation email per batch of 20 resources, each listing only part of the li
- [Missing Timesheets - Holiday Week Detection Fix - Release Notes - 51.11](release-notes/missing-timesheets-holiday-week-detection-fix-release-notes-51-11.md) — Weeks with a statutory holiday are no longer treated as complete — missing timesheets for the rest of the week are now detected.
- [Missing Timesheets - Release Notes](release-notes/missing-timesheets-release-notes.md)

## FAQ

- [Can I customize the Missing Timesheet notification email content?](faq/can-i-customize-the-missing-timesheet-notification-email-content.md) — Yes, starting with Klient version 50.5. Three email templates are available in the Klient PSA Email Template folder: Missing Timesheet Notification, Incomplete 
- [Does the Missing Timesheet notification account for PTO and holidays?](faq/does-the-missing-timesheet-notification-account-for-pto-and-holidays.md) — Yes, the notification considers PTO and holiday hours when calculating whether a resource has met their weekly requirement. However, if a resource has full-week
- [How do I automate Missing Timesheet notifications to run weekly?](faq/how-do-i-automate-missing-timesheet-notifications-to-run-weekly.md) — Create a Scheduled-Triggered Flow or Autolaunched Flow that invokes the Missing Timesheet Notifications Apex Action (MissingTimesheetNotificationAPI). Set the F
- [How do I exclude a resource from Missing Timesheet notifications?](faq/how-do-i-exclude-a-resource-from-missing-timesheet-notifications.md) — On the Project Resource record, check the Exclude From Missing Timesheet field (Krow__Exclude_From_Missing_Timesheet__c). Resources with this checkbox enabled w
- [How do I set up the Org-Wide Email address for Missing Timesheet notifications?](faq/how-do-i-set-up-the-org-wide-email-address-for-missing-timesheet-notif.md) — Navigate to the Klient Configuration custom setting (Krow__Krow_Configuration__c) and populate the Missing Timesheet Summary Recipient field (Krow__Missing_Time
- [What is the difference between Missing Timesheet Generation and Missing Timesheet Notification?](faq/what-is-the-difference-between-missing-timesheet-generation-and-missin.md) — Missing Timesheet Generation creates tracking records (Krow__Missing_Timesheet__c) via Klient Utilities or a scheduled job. Missing Timesheet Notification sends
- [Why did I receive a Missing Timesheet notification even though I logged 40 hours?](faq/why-did-i-receive-a-missing-timesheet-notification-even-though-i-logge.md) — The notification evaluates submitted hours, not just entered hours. If you logged 40 hours but haven't submitted your timesheet, you'll still receive the notifi
