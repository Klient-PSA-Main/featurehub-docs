---
title: "My Timesheets Calendar - Quick Start Guide"
type: "Quick Start Guide"
feature: "My Timesheets Calendar"
category: "Time & Expense"
published: "2026-02-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tIfKAI"
keywords: "timesheet calendar, calendar integration, Google Calendar, Microsoft Outlook, calendar events, time tracking, quick start, connect calendar, OAuth authentication, calendar sync"
---

# My Timesheets Calendar - Quick Start Guide

> Get started with My Timesheets Calendar in 5 minutes. This guide walks you through connecting an external calendar and creating your first timesheet entry from a calendar event.

*Quick Start Guide · [My Timesheets Calendar](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tIfKAI)*

---

Quick Start Guide

# My Timesheets Calendar

Get started with My Timesheets Calendar in 5 minutes. This guide walks you through connecting an external calendar and creating your first timesheet entry from a calendar event.

---

## Task 1: Access My Timesheets Calendar

### Navigate to the calendar view

1. Open the **App Launcher** (waffle icon in Salesforce navigation bar)
2. Search for **My Timesheet**
3. Click **My Timesheet** to open the timesheet page
4. Click the **Calendar** toggle at the bottom of the timesheet to switch to calendar view

**What you'll see:** A weekly calendar view. If you have Salesforce events, they will appear immediately. The calendar displays the current week with your configured week start day (typically Sunday or Monday).

![Screenshot showing My Timesheet navigation with Calendar tab selected and weekly calendar view](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-q1-my-timesheet-page-calendar-tab-scaled.png)

## Task 2: Connect Your Calendar

### Connect Google Calendar or Microsoft Outlook

1. Click the **gear icon** (settings) in the top right of the calendar view
2. The Calendar Settings panel slides out from the right
3. Click the **+ Add** button
4. Select **Google Calendar** or **Microsoft Office 365**
5. Click **Next**
6. A popup window opens for authentication
7. Sign in with your Google or Microsoft account
8. Grant calendar read permissions when prompted
9. The popup shows **"Authentication Successful!"**
10. **Close the popup manually** (click the X or close button)
11. Your connected calendar appears in the settings panel

![Screenshot of settings panel showing Add Calendar modal with Google and Outlook options](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-q2-calendar-settings-panel-add-calendar-scaled.png)

**Troubleshooting:**

- If the popup window doesn't open, check your browser's popup blocker
- If authentication fails, verify you're using the correct account credentials
- If you see "Auth Error," contact your administrator to verify OAuth configuration

## Task 3: View Calendar Events

### See events from all connected calendars

**Understanding event colors:**

- **Blue:** Events not yet logged to your timesheet
- **Green:** Events already logged to your timesheet
- **Yellow:** Events added to timesheet but not yet saved

**Steps to toggle calendars:**

1. Click the **gear icon** to open settings
2. Find the calendar card (Salesforce, Google, or Outlook)
3. Click the **toggle switch** to show or hide that calendar's events
4. The calendar view updates immediately

![Screenshot of weekly calendar showing blue, green, and yellow events with legend](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-q3-calendar-view-color-coded-events.png)

## Task 4: Create Timesheet Entry from Calendar Event

### Click any calendar event to create a timesheet entry

1. Click any **blue event** (not yet logged) in the calendar
2. A popover appears with event details
3. Review the event information: title, start and end time, duration
4. Click the **Add to Timesheet** button
5. The Add to Timesheet modal opens
6. The form is pre-filled with:

  - **Date:** Event start date
  - **Hours:** Calculated from event duration (e.g., 2:00 PM - 3:30 PM = 1.5 hours)
  - **Notes:** Event title and description

7. Select the **Project** (search or dropdown)
8. Select the **Task** (optional, if enabled)
9. Verify or adjust the **Hours** if needed
10. Review the **Billable** checkbox (auto-set based on project/task)
11. Click **Add**
12. The entry is added to your timesheet
13. The calendar event changes to **yellow** (added but not saved)

![Screenshot of time entry form showing date, hours, and notes pre-filled from calendar event](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-s2-add-timesheet-modal-pre-filled.png)

**After saving your timesheet:**

- The event changes to **green** (logged)
- The **Add to Timesheet** button is replaced with links to the project and timesheet detail

## Task 5: Manage Calendar Connections

### Use the settings panel to sync calendars, re-authenticate, or remove connections

**Manual sync:**

1. Open settings panel (gear icon)
2. Find the calendar card (Google or Outlook)
3. Click **Sync Now**
4. The **Last Sync** timestamp updates

**Re-authenticate (if an "Auth Error" appears):**

1. Open settings panel
2. Find the calendar card showing "Auth Error"
3. Click **Re Auth**
4. Complete authentication in the popup window
5. The error clears and sync resumes

**Remove calendar connection:**

1. Open settings panel
2. Find the calendar card to remove
3. Click **Remove**
4. Confirm removal
5. The calendar card disappears
6. Events from that calendar are no longer displayed
7. **Note:** Saved time entries remain in your timesheet even if the calendar is removed

![Screenshot of connected calendar card with Sync Now, Re Auth, and Remove buttons](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-q5-calendar-settings-panel-sync-controls-scaled.png)

## Next Steps

- **View Complete Feature List:** See all calendar capabilities in the My Timesheets Calendar Feature Reference
- **Admin Setup:** If OAuth connections aren't working, administrators should review the My Timesheets Calendar Admin Guide for OAuth app configuration
- **Submit Timesheet:** After adding entries from calendar events, submit your timesheet as usual. Calendar-created entries behave identically to manually entered time
