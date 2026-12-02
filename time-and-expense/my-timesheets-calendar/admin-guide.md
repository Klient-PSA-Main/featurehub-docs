---
title: "My Timesheets Calendar - Admin Guide"
type: "Admin Guide"
feature: "My Timesheets Calendar"
category: "Time & Expense"
published: "2026-02-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tLtKAI"
keywords: "admin guide, setup, configuration, Remote Site Settings, Lightning Web Security, OAuth configuration, Google Calendar setup, Microsoft Outlook setup, troubleshooting, calendar integration"
---

# My Timesheets Calendar - Admin Guide

> Setup, configuration, and troubleshooting guide for Salesforce administrators.

*Admin Guide · [My Timesheets Calendar](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tLtKAI)*

---

Admin Guide

# My Timesheets Calendar

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)
- [3. Upgrade Considerations](#upgrade)
- [4. Security & Privacy Information](#security)

---

## 1. Setup Steps

### Step 1: Add Remote Site Settings

▼

**Why:** Allows Klient PSA to communicate with Google Calendar API and Microsoft Graph API for retrieving calendar events

My Timesheets Calendar connects to external calendar services. Salesforce requires Remote Site Settings to authorize outbound API calls to these services.

**Choose which calendar provider(s) to support:**

- **Google Calendar only:** Create the 2 Google remote sites (Part A)
- **Microsoft Outlook only:** Create the 2 Microsoft remote sites (Part B)
- **Both providers:** Create all 4 remote sites (Part A + Part B)

#### Part A: Google Calendar Remote Site Settings

Create these two remote sites if you want to support Google Calendar connections:

1. Navigate to **Setup → Security → Remote Site Settings**
2. Click **New Remote Site**
3. Create the first Google remote site:

  - **Remote Site Name:** Google_APIS
  - **Remote Site URL:** https://www.googleapis.com
  - **Active:** ✅ (checked)
  - Click **Save**

4. Click **New Remote Site** again
5. Create the second Google remote site:

  - **Remote Site Name:** Google_Auth
  - **Remote Site URL:** https://oauth2.googleapis.com
  - **Active:** ✅ (checked)
  - Click **Save**

| Remote Site Name | Remote Site URL | Purpose |
| --- | --- | --- |
| Google_APIS | https://www.googleapis.com | Google Calendar API access |
| Google_Auth | https://oauth2.googleapis.com | Google OAuth token exchange |

#### Part B: Microsoft Outlook Remote Site Settings

Create these two remote sites if you want to support Microsoft Outlook/Office 365 connections:

1. Navigate to **Setup → Security → Remote Site Settings** (if not already there)
2. Click **New Remote Site**
3. Create the first Microsoft remote site:

  - **Remote Site Name:** Microsoft
  - **Remote Site URL:** https://login.microsoftonline.com
  - **Active:** ✅ (checked)
  - Click **Save**

4. Click **New Remote Site** again
5. Create the second Microsoft remote site:

  - **Remote Site Name:** Microsoft_APIS
  - **Remote Site URL:** https://graph.microsoft.com
  - **Active:** ✅ (checked)
  - Click **Save**

| Remote Site Name | Remote Site URL | Purpose |
| --- | --- | --- |
| Microsoft | https://login.microsoftonline.com | Microsoft OAuth authentication |
| Microsoft_APIS | https://graph.microsoft.com | Microsoft Graph API (calendar access) |

![Screenshot showing Remote Site Settings list with active remote sites for Google and/or Microsoft calendar integration](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-a1-remote-site-settings-page-calendar.png)

### Step 2: Enable Lightning Web Security

▼

**Why:** Provides stronger namespace isolation, improved performance, and better compatibility with modern JavaScript and third-party libraries required by calendar components

#### Procedure

1. Navigate to **Setup → Quick Find box**
2. Search for **Session Settings**
3. Click **Session Settings**
4. Scroll to the **Lightning Web Security** section
5. Check the box: **"Use Lightning Web Security for Lightning web components and Aura components"**
6. Click **Save**

![Screenshot showing Session Settings page with Lightning Web Security checkbox checked](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-a2-session-settings-lightning-web-security.png)

### Step 3: Test Calendar Connection

▼

**Why:** Validates that Remote Site Settings and Lightning Web Security are configured correctly

Test the complete workflow with a real user account to ensure calendar connections work.

#### Test with Google Calendar (if you created Google remote sites)

1. Log in to Salesforce as a test user
2. Navigate to **My Timesheet** and click the **Calendar toggle** at the bottom
3. Click **gear icon** → **+ Add**
4. Select **Google Calendar** → Click **Next**
5. Popup window opens with Google sign-in
6. Sign in with Google account
7. Grant calendar read permissions
8. Popup shows **"Authentication Successful!"**
9. **Close the popup manually** (click X or close button)
10. Verify Google Calendar card appears in settings
11. Verify Google events appear in calendar view
12. Click a Google event and verify **Add to Timesheet** workflow

#### Test with Outlook Calendar (if you created Microsoft remote sites)

1. Follow similar steps with **Microsoft Office 365** option
2. Verify Outlook events appear in calendar view
3. Test **Add to Timesheet** workflow

![Screenshot of calendar with events displayed after successful OAuth setup and Remote Site Settings configuration](https://klient.com/wp-content/uploads/2026/07/my-timesheets-calendar-a3-test-user-calendar-view-successful-scaled.png)

## 2. Troubleshooting

### Common Issues

#### Issue: "Auth Error" appears after connecting calendar

**Cause:** Remote Site Settings may be missing or inactive, or OAuth token expired

**Solution:**

1. Verify Remote Site Settings for that provider are created and active
2. User clicks **Re Auth** button and completes OAuth flow again
3. Verify Remote Site URLs match exactly (no typos)
4. Verify Lightning Web Security is enabled

#### Issue: Calendar events not appearing

**Cause:** Calendar may be toggled off, sync issue, or missing Remote Site Settings

**Solution:**

- Verify calendar toggle is "Active" (green) in settings panel
- Click **Sync Now** to force manual sync
- Verify Remote Site Settings are created and active
- Check that events exist in current week range

#### Issue: OAuth popup fails with error

**Cause:** Missing or incorrect Remote Site Settings

**Solution:**

1. Verify Remote Site Settings for chosen provider:

  - Google: Both Google_APIS and Google_Auth created and active
  - Microsoft: Both Microsoft and Microsoft_APIS created and active

2. Verify URLs match exactly
3. User retries authentication

#### Issue: Lightning Web Security not enabled

**Cause:** Lightning Web Security setting not turned on

**Solution:**

1. Navigate to Setup → Session Settings
2. Enable "Use Lightning Web Security for Lightning web components and Aura components"
3. Save and refresh browser

## 3. Upgrade Considerations

### Lightning Web Security Required

Enabling Lightning Web Security is required for My Timesheets Calendar to function. This setting affects all Lightning Web Components and Aura components in your org, not just Klient PSA.

#### Impact

- Stronger security and performance for all LWC components
- May require testing other custom LWC components in your org
- Recommended by Salesforce for modern Lightning components

**Best Practice:** Enable Lightning Web Security in a sandbox first and test all custom components before enabling in production.

### Remote Site Settings for Calendar Providers

Create Remote Site Settings for the calendar provider(s) your organization uses:

- **Google Calendar:** Requires 2 remote sites (Google_APIS, Google_Auth)
- **Microsoft Outlook:** Requires 2 remote sites (Microsoft, Microsoft_APIS)
- **Both providers:** Requires all 4 remote sites

## 4. Security & Privacy Information

**For IT Administrators evaluating calendar integration**

### Security Commitments

✅ **Read-Only Access** - Can only read calendar events. Cannot modify, delete, or create events.

✅ **No Data Leaves Salesforce** - Calendar data processed within your Salesforce environment only.

✅ **No Password Access** - OAuth 2.0 authentication. Klient never sees your Google/Microsoft password.

✅ **You Stay in Control** - Google/Microsoft admin can revoke access anytime with immediate effect.

✅ **Minimal Permissions** - Read-only calendar access and basic profile (name, email) only.

### Google Calendar Permissions

- `calendar` - Read calendar events
- `email` - Email address for account matching
- `profile` - User name for display

### Microsoft Outlook Permissions

- `Calendars.Read` - Read calendar events
- `User.Read` - User name and email
- `offline_access` - Refresh token (avoid repeated sign-ins)
- `openid` - OAuth authentication
- `profile` - User name for display

**Data Scope:** Calendar events only (read-only). No access to emails, files, contacts, or other Microsoft 365/Google Workspace data.

**Compliance:** Klient Inc. (Canadian company) committed to privacy legislation compliance. Data processed within customer's Salesforce environment.
