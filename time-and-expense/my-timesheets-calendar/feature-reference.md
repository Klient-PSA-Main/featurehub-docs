---
title: "My Timesheets Calendar - Feature Reference"
type: "Feature Reference"
feature: "My Timesheets Calendar"
category: "Time & Expense"
published: "2026-07-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tKHKAY"
keywords: "timesheet calendar, calendar integration, Google Calendar, Microsoft Outlook, calendar events, time tracking, OAuth authentication, calendar sync, event management, time entry, Salesforce events"
---

# My Timesheets Calendar - Feature Reference

> Complete documentation of all My Timesheets Calendar capabilities for Klient PSA.

*Feature Reference · [My Timesheets Calendar](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tKHKAY)*

---

Feature Reference

# My Timesheets Calendar

Complete documentation of all My Timesheets Calendar capabilities for Klient PSA.

Calendar View

[1.1 Weekly Calendar View](#feature-1-1) [1.2 Settings Button](#feature-1-2) [1.3 Event Color Coding](#feature-1-3) [1.4 Event Popover](#feature-1-4)

Calendar Settings

[2.1 Settings Panel](#feature-2-1) [2.2 + Add Button](#feature-2-2) [2.3 Close Button](#feature-2-3)

Salesforce Calendar

[3.1 Salesforce Calendar Card](#feature-3-1) [3.2 Salesforce Calendar Toggle](#feature-3-2)

Google Calendar

[4.1 Google Calendar Card](#feature-4-1) [4.2 Google Calendar Toggle](#feature-4-2) [4.3 Status Indicators](#feature-4-3) [4.4 Last Sync Timestamp](#feature-4-4) [4.5 Sync Now Button](#feature-4-5) [4.6 Re Auth Button](#feature-4-6) [4.7 Remove Button](#feature-4-7) [4.8 Google OAuth Authentication](#feature-4-8)

Outlook Calendar

[5.1 Outlook Calendar Card](#feature-5-1) [5.2 Outlook Calendar Toggle](#feature-5-2) [5.3 Outlook Status Indicators](#feature-5-3) [5.4 Outlook Sync Controls](#feature-5-4) [5.5 Microsoft OAuth Authentication](#feature-5-5)

Add Calendar

[6.1 Add Calendar Modal](#feature-6-1)

Time Entry

[7.1 Add to Timesheet Button](#feature-7-1) [7.2 Add to Timesheet Modal](#feature-7-2) [7.3 Automatic Hour Calculation](#feature-7-3) [7.4 Event Linking](#feature-7-4) [7.5 Validation Messages](#feature-7-5)

Connection Management

[8.1 Connect Calendar](#feature-8-1) [8.2 Toggle Calendar Visibility](#feature-8-2) [8.3 Manual Sync](#feature-8-3) [8.4 Re-Authentication](#feature-8-4) [8.5 Remove Connection](#feature-8-5)

Security & Privacy

[9.1 Read-Only Integration](#feature-9-1) [9.2 OAuth 2.0 Security](#feature-9-2) [9.3 Permissions Requested](#feature-9-3) [9.4 Data Handling](#feature-9-4)

---

## 1. Calendar View

### 1.1 Weekly Calendar View

The main calendar displays a weekly time grid showing events from all connected sources

#### What it does

Displays events from Salesforce, Google, and/or Outlook in a unified weekly view with hourly time slots

#### Who it's for

All users who need to log time from calendar events

#### Why use it

See all work events in one place and quickly identify which events need to be logged to timesheets

![Screenshot of My Timesheets Calendar showing weekly grid with hourly time slots and color-coded event blocks](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-f1-calendar-weekly-view-time-slots.png)

#### How to Use It

1. Navigate to **My Timesheet**
2. Click the **gear icon (View Options)** in the top-right corner of the page, then toggle **Calendar**
3. View events in weekly grid format

### 1.2 Settings Button (gear icon)

Located in the top right of the calendar view, opens the Calendar Settings panel

#### How to Use It

1. Click the **gear icon** in the top right corner
2. Settings panel slides in from the right
3. Access calendar connection controls

### 1.3 Event Color Coding

Events are color-coded by timesheet logging status for instant visual feedback

#### What it does

Applies color coding: Blue (not logged), Green (logged and saved), Yellow (added but not saved)

#### Who it's for

Users tracking which events still need to be logged

#### Why use it

Instantly see which events require action without clicking each one

### 1.4 Event Popover

Click any calendar event to see details and access time entry

![Screenshot of event details popover showing event time, title, and Add to Timesheet button](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-f2-event-popover-add-timesheet-button-scaled.png)

#### Displays

- Event title, start and end time
- **Add to Timesheet** button (for blue events)
- Links to Project, Task, Timesheet Detail (for green events)

## 2. Calendar Settings Panel

### 2.1 Settings Panel

Slides in from the right when you click the gear icon, contains cards for each calendar source

![Screenshot of settings panel showing Salesforce, Google, and Outlook calendar cards with toggles, sync buttons, and status indicators](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-f3-calendar-settings-panel-all-calendar.png)

#### Features

- Display all calendar connections
- Show connection status for each calendar
- Toggle visibility on/off
- Manually sync calendars
- Re-authenticate when needed
- Remove calendar connections

### 2.2 + Add Button

Opens the Add Calendar modal to connect Google Calendar or Microsoft Outlook

#### Behavior

- **Enabled:** When no external calendar is connected
- **Disabled:** When already connected (limit: one external calendar per user)

### 2.3 Close Button (X icon)

Closes the settings panel and returns to calendar view

## 3. Salesforce Calendar

### 3.1 Salesforce Calendar Card

Shows your Salesforce Event records, available to all users automatically

![Screenshot of Salesforce calendar card showing active status with green checkmark and toggle switch](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-f4-salesforce-calendar-card-toggle-status-scaled.png)

#### Card Elements

- Salesforce logo
- User name and email
- Status indicator (Active/Inactive)
- Toggle switch

### 3.2 Salesforce Calendar Toggle

Show or hide Salesforce events in the calendar view

#### Behavior

- **Toggle ON:** Events appear, status shows "Active" (green)
- **Toggle OFF:** Events hidden, status shows "Inactive" (red)

## 4. Google Calendar Integration

### 4.1 Google Calendar Card

Appears after connecting Google Calendar via OAuth, shows connection status and controls

![Screenshot of Google Calendar card showing connected account, active status, last sync time, toggle switch, and action buttons](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-f5-google-calendar-card-all-controls-scaled.png)

#### Card Elements

- Google logo
- Connected account name and email
- Status: Active (green), Inactive (red), or Auth Error (red)
- Last Sync timestamp
- Toggle switch
- **Sync Now**, **Re Auth**, and **Remove** buttons

### 4.2 Google Calendar Toggle

Show or hide Google events without disconnecting the calendar

#### Behavior

- **Toggle ON:** Events appear in calendar
- **Toggle OFF:** Events hidden (connection preserved)

### 4.3 Status Indicators

Visual feedback on Google Calendar connection state

- **"✔ Active" (green):** Connected and working normally, events displayed
- **"⛔ Inactive" (red):** Toggled off by user, events hidden
- **"❗Auth Error" (red):** OAuth token expired, re-authentication needed

### 4.4 Last Sync Timestamp

Shows when calendar was last synced with Google

**Examples:** "Just now", "5 minutes ago", "1 hour ago"

### 4.5 Sync Now Button

Manually retrieve latest events from Google Calendar

#### When to use

Just added events in Google Calendar and want to see them in Klient PSA immediately

#### Behavior

- **Enabled:** When calendar is active (toggle on)
- **Disabled:** When calendar is inactive (toggle off)

### 4.6 Re Auth Button

Appears when OAuth token expires, click to re-authenticate

![Screenshot of Google Calendar card showing red Auth Error indicator and Re Auth button](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-f6-google-calendar-auth-error-state.png)

#### How to use

1. Click **Re Auth**
2. Complete OAuth flow in popup
3. Popup shows "Authentication Successful!"
4. Close popup manually
5. Connection restores, events appear again

### 4.7 Remove Button

Permanently disconnects Google Calendar

#### Effects

- Deletes OAuth tokens from Salesforce
- Removes calendar card from settings
- Hides Google events from calendar view
- Does NOT delete past timesheet entries created from Google events

### 4.8 Google OAuth Authentication

Secure authentication using OAuth 2.0

#### Connection flow

1. Click **+ Add** → Select **Google Calendar** → Click **Next**
2. Popup opens with Google sign-in
3. Sign in with Google account
4. Grant calendar read permissions
5. Popup shows "Authentication Successful!"
6. Close popup manually
7. Google Calendar card appears in settings
8. Google events appear in calendar view

#### Permissions requested

- **calendar** - Read calendar events only
- **email** - Email address for account matching
- **profile** - Your name for display

**Security:** Klient PSA never sees your Google password. Read-only access only - cannot create, edit, or delete events.

## 5. Microsoft Outlook Integration

### 5.1 Outlook Calendar Card

Appears after connecting Microsoft Outlook/Office 365, same structure as Google Calendar card with Outlook branding

#### Elements

- Outlook logo
- Account name and email
- Status indicators (Active, Inactive, Auth Error)
- Toggle switch
- Sync Now, Re Auth, Remove buttons
- Last Sync timestamp

### 5.2 Outlook Calendar Toggle

Show or hide Outlook events, works like Google Calendar toggle

### 5.3 Outlook Status Indicators

Same three states as Google Calendar

- **"✔ Active" (green):** Connected and working
- **"⛔ Inactive" (red):** Toggled off
- **"❗Auth Error" (red):** Token expired

### 5.4 Outlook Sync Controls

Same controls as Google Calendar

- **Sync Now:** Retrieve latest Outlook events
- **Re Auth:** Renew token when expired
- **Remove:** Disconnect Outlook permanently

### 5.5 Microsoft OAuth Authentication

Similar OAuth flow to Google Calendar

#### Connection flow

1. Select **Microsoft Office 365** from Add Calendar modal → **Next**
2. Popup opens with Microsoft sign-in
3. Sign in with Microsoft account
4. Grant calendar read permissions (Calendars.Read, User.Read, offline_access)
5. Popup shows "Authentication Successful!"
6. Close popup manually
7. Outlook events appear in calendar

**Security:** Read-only access. Cannot create, edit, or delete events in Outlook calendar.

## 6. Add Calendar Modal

### 6.1 Add Calendar Modal

Opens when you click + Add in settings panel

#### Features

- Header: "Add Calendar"
- Radio buttons for provider selection (Google Calendar, Microsoft Office 365)
- Provider logos for easy identification
- **Cancel** and **Next** buttons

#### How to use

1. Select a provider using the radio button
2. Click **Next**
3. OAuth popup opens for authentication
4. Complete authentication
5. Modal closes after successful connection

**Limit:** Can only connect one external calendar at a time (one per user)

## 7. Time Entry from Events

### 7.1 Add to Timesheet Button

Appears in event popover for blue events (not yet logged)

#### Behavior

- Click to open Add to Timesheet modal with pre-filled time entry form
- Only visible for unlogged events
- Replaced with links to Project/Task/Detail after event is logged and saved

### 7.2 Add to Timesheet Modal

Time entry form with data pre-filled from the calendar event

#### Pre-filled automatically

- **Date:** Event start date
- **Hours:** Calculated from event duration
- **Notes:** Event title and description

#### You must complete

- **Project:** Search or select from dropdown (required)
- **Task:** Search or select (if task tracking is enabled)
- **Account:** Usually auto-populated from project
- **Billable:** Auto-set based on project/task billable flag

#### Task list behavior

- Click into the **Task** dropdown to see every eligible entry for the selected project — no search term required.
- The list is scoped to the project selected above.
- Tasks closed for time entry are excluded, so the list only offers entries you can log time against.

### 7.3 Automatic Hour Calculation

The system calculates hours from event start and end times automatically

**Example:** Meeting from 2:00 PM to 3:30 PM auto-fills 1.5 hours in the timesheet form

You can adjust the calculated hours before saving if your actual work time differs from the scheduled event duration.

### 7.4 Event Linking and Duplicate Prevention

After saving your timesheet, the system links calendar events to their corresponding timesheet entries

#### Visual feedback

- Event changes: Blue → Yellow (added, not saved) → Green (saved)
- **Add to Timesheet** button replaced with links to Project, Task, and Timesheet Detail

**Prevents duplicates:** Once an event is green (logged and saved), you cannot add it to your timesheet again.

### 7.5 Validation Messages

#### "Project is required"

**Appears when:** Trying to add entry without selecting a project

**Solution:** Select a project before clicking Add

#### "You cannot save this Timesheet because a related Project Assignment is closed"

**Appears when:** Selected project's assignment has ended or time entry is closed

**Solution:** Select a different project with an active assignment

## 8. Connection Management

### 8.1 Connect Calendar

Complete workflow for connecting Google or Outlook

#### Steps

1. Click gear icon → **+ Add**
2. Select Google Calendar or Microsoft Office 365
3. Click **Next**
4. Authenticate in popup (sign in and grant permissions)
5. Popup shows "Authentication Successful!" - close manually
6. Calendar card appears in settings
7. Events appear in calendar view

**Limit:** One external calendar per user. To switch providers, remove current calendar first.

### 8.2 Toggle Calendar Visibility

Show or hide events from individual calendars without disconnecting

#### Steps

1. Open settings panel (gear icon)
2. Find the calendar card (Salesforce, Google, or Outlook)
3. Click the toggle switch
4. Events appear or disappear immediately

**Use case:** Hide personal Google events temporarily to focus on Salesforce work events

### 8.3 Manual Sync

Force immediate event retrieval from connected calendars

#### Steps

1. Open settings panel
2. Find calendar card (Google or Outlook)
3. Click **Sync Now**
4. Last Sync timestamp updates to "Just now"

**When to use:** Just added events in external calendar and want to see them immediately in Klient PSA

### 8.4 Re-Authentication

Renew OAuth access when token expires

#### When needed

- Calendar shows "Auth Error" status (red)
- Events stop appearing
- Re Auth button appears on card

#### Steps

1. Click **Re Auth** on the calendar card showing Auth Error
2. Complete OAuth flow in popup
3. Popup shows "Authentication Successful!" - close manually
4. Error clears and events resume appearing

**Preserved after re-auth:** Past timesheet entries, calendar settings, toggle preferences

### 8.5 Remove Connection

Permanently disconnect a calendar

#### Steps

1. Open settings panel
2. Find calendar card to remove
3. Click **Remove**
4. Confirm removal
5. Card disappears, events no longer appear

**Important:** Saved timesheet entries remain in your timesheet even after removing the calendar. Only future event retrieval stops.

## 9. Security & Privacy

### 9.1 Read-Only Integration

Klient PSA can only read calendar events. Cannot create, edit, or delete events in your Google or Outlook calendar.

Creating a timesheet entry from a calendar event does NOT modify the calendar event in any way. Your external calendars remain unchanged.

### 9.2 OAuth 2.0 Security

Authentication uses industry-standard OAuth 2.0 protocol:

- Klient PSA never sees your Google/Microsoft password
- You authenticate directly with the calendar provider
- Tokens are encrypted and stored in Salesforce
- Access can be revoked anytime from your Google/Microsoft account settings

### 9.3 Permissions Requested

#### Google Calendar

- **calendar** - Read calendar events only
- **email** - Email address for account matching
- **profile** - Your name for card display

#### Microsoft Outlook

- **Calendars.Read** - Read calendar events only
- **User.Read** - User profile (name and email)
- **offline_access** - Token refresh capability (avoid repeated sign-ins)

**All permissions are read-only.** No write, edit, or delete access.

### 9.4 Data Handling

#### How calendar data is processed

- Events retrieved on-demand when you view the calendar
- Not stored permanently in Salesforce
- Only the link between calendar event and timesheet entry is stored
- All processing happens within your Salesforce environment
- No data sent to external Klient servers

**Data scope:** Calendar events only. Klient PSA does not access emails, files, contacts, or other Google/Microsoft services.
