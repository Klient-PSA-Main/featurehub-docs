---
title: "My Timesheets Calendar - Release Notes"
type: "Release Notes"
feature: "My Timesheets Calendar"
category: "Time & Expense"
published: "2026-02-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tFRKAY"
keywords: "timesheet calendar, calendar integration, time entry, Google Calendar, Outlook calendar, OAuth, calendar-based time tracking"
---

# My Timesheets Calendar - Release Notes

> My Timesheets Calendar brings calendar-based time entry to Klient PSA. View events from Salesforce, Google Calendar, and Microsoft Outlook in a unified weekly calendar view, and create timesheet entries directly from cal

*Release Notes · [My Timesheets Calendar](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tFRKAY)*

---

Baseline Release - February 2026

# My Timesheets Calendar

Calendar-based time entry for Klient PSA

#### What's New

My Timesheets Calendar brings calendar-based time entry to Klient PSA. View events from Salesforce, Google Calendar, and Microsoft Outlook in a unified weekly calendar view, and create timesheet entries directly from calendar events with automatic hour calculation.

## Key Capabilities

### Unified Calendar View

**Description:** View all your calendar events in one place within Klient PSA. The calendar retrieves and displays events from three sources: Salesforce Events (meetings, tasks, activities), Google Calendar (when connected via OAuth), and Microsoft Outlook/Office 365 Calendar (when connected via OAuth).

![Screenshot showing unified calendar with Salesforce, Google, and Outlook events in weekly view with color-coded status](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-r1-my-timesheets-calendar-weekly-view.png)

Events are color-coded by status:

- **Blue:** Events not yet logged to timesheet
- **Green:** Events already logged to timesheet
- **Yellow:** Events added to timesheet but not yet saved

### One-Click Time Entry from Calendar Events

Click any calendar event to open a popover with event details and an **Add to Timesheet** button. The time entry form pre-fills: Date (event start date), Hours (calculated from event duration), and Notes (event title and description).

![Screenshot of calendar event click popover with event details and Add to Timesheet button](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-f2-event-popover-add-timesheet-button-scaled.png)

Select the project and task, verify the auto-calculated hours, and add the entry to your timesheet. The system prevents duplicate logging by tracking which events have already been converted to timesheet entries.

### Google Calendar Integration

Connect your Google Calendar using secure OAuth 2.0 authentication. After connecting:

- Klient PSA retrieves your calendar events automatically
- Toggle visibility on/off without disconnecting
- Manually refresh anytime with the **Sync Now** button
- View last sync timestamp
- Re-authenticate if token expires

The integration is read-only—Klient PSA retrieves your Google Calendar events but never writes data back to Google.

### Microsoft Outlook/Office 365 Integration

Connect your Outlook Calendar using secure OAuth 2.0 authentication. After connecting:

- Klient PSA retrieves your calendar events automatically
- Toggle visibility on/off without disconnecting
- Manually refresh anytime with the **Sync Now** button
- View last sync timestamp
- Re-authenticate if token expires

The integration is read-only—Klient PSA retrieves your Outlook events but never writes data back to Microsoft.

### Flexible Calendar Management

Manage your calendar connections through the settings panel (gear icon):

![Screenshot of settings panel showing Google, Outlook, and Salesforce calendar cards with sync controls](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-f4-salesforce-calendar-card-toggle-status-scaled.png)

- Connect one external calendar (Google or Outlook) per user
- Remove calendar connections anytime
- Toggle Salesforce, Google, and Outlook calendars on/off independently
- View connection status and authentication state
- Manually refresh or wait for automatic retrieval

## User Benefits

#### Eliminate Double Entry

Stop entering the same information in your calendar and your timesheet. Calendar events become timesheet entries with one click.

#### Accurate Hour Tracking

Automatic hour calculation from event start/end times reduces errors and ensures accurate billing.

#### Unified View

See events from Salesforce, Google, and Outlook in one place without switching between applications.

#### Flexible Integration

Choose Google Calendar or Outlook Calendar based on your preference. Toggle visibility on/off without disconnecting.

#### Upgrade Considerations

- **New Feature - No Migration Required:** This is a new feature with no impact on existing timesheets or calendar data.
- **Admin Setup Required:** Administrators must create Remote Site Settings for Google and/or Microsoft calendar APIs and enable Lightning Web Security before users can connect external calendars.
- **One External Calendar Per User:** Each user can connect one external calendar provider (Google or Outlook) at a time.

## Technical Details

**Components:**

- timesheetCalendar (Lightning Web Component)
- timeEntryTimesheetCalendar (Lightning Web Component)
- TimesheetCalendarController (Apex)
- GoogleOAuthController (Apex)
- MicrosoftOAuthController (Apex)

**Custom Objects:**

- Krow__Timesheet_Cal_Configs__c (Hierarchical Custom Setting)
- Krow__User_Preference__c

## Documentation

The following documentation is available for My Timesheets Calendar:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation
- **Admin Guide** — Setup, permissions, and troubleshooting
