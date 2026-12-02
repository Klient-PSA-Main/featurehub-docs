---
title: "Klient 50.11 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008VoDKAU"
keywords: ""
---

# Klient 50.11 Release Notes

> This release delivers meaningful usability and productivity enhancements across timesheets, workspace personalization, surveys, and planning workflows. My Timesheet now integrates directly with Microsoft Outlook Calendar

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008VoDKAU)*

---

Released on: December 22, 2025

# 🚨🔥💡My Timesheet - Microsoft Calendar Integration

This release introduces support for **Microsoft Outlook Calendar** within the centralized **Calendar Sync Settings** interface. Users can now easily connect, view, and manage their Outlook calendar alongside other calendars — ensuring seamless visibility and synchronization across platforms.

## ⚙️ Access the Calendar Sync Settings

You’ll see a **gear icon (⚙️)** at the top-right corner of your Calendar view.

- Click the icon to open the **Settings panel** from the right side of the screen.
- From this panel, you can view all connected calendars and manage their sync preferences.
- **Salesforce calendar events** for the logged-in user are connected by default.

## ➕ Add a Microsoft Outlook Calendar Integration

Connecting your Microsoft Outlook calendar is quick and secure:

1. Click the **⚙️ Settings** icon in the Calendar view.
2. Select **“+ Add”** inside the settings panel.
3. Choose **Microsoft Outlook Calendar**.
4. Sign in with your Microsoft account and complete the authorization flow.

Once connected, your Outlook calendar will begin syncing automatically.

## ✅ Successful Connection Confirmation

After a successful connection, you’ll see a confirmation message:

>

**“Great! You're now connected to Microsoft Outlook Calendar. To view your events and adjust settings, use the gear icon (⚙️) in the Calendar section. If your events don’t appear right away, try refreshing the My Timesheet page.”**

## 📅 Manage Your Connected Outlook Calendar

After connecting, your Outlook calendar will appear as a card within the **Settings panel**.

Each calendar card displays:

- **Provider**: Microsoft Outlook Calendar
- **Connected email address**
- **Last synced time**
- **Status**: ✅ Active or ⚠️ Error

![Screenshot 2025-12-16 at 9.17.41 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000qoWGV&d=%2Fa%2FN300000GfN5u%2FfhEOSUzPaHTTH5VVlI_fn6cPLDpDpNhl2tGk8zzpHg8&asPdf=false)

You can manage the calendar using the following actions:

- **Toggle visibility** – Show or hide Outlook events in your main calendar view.
- **Sync Now** – Manually fetch the latest events from Outlook.
- **Remove** – Disconnect the calendar and remove its events from the system.

## ⚠️ Resolve Sync Errors or Remove the Connection

If there’s an issue with syncing, the calendar card will display a **⚠️ Error** status.

In this case, you can:

- **Re-authorize** – Sign in again to restore access and resume syncing.
- **Disable** – Remove the Outlook calendar and hide all related events.

This ensures your calendar data remains accurate, up to date, and under your control.

**🚨Upgrade Consideration: Add Remote Site Settings in Salesforce**

1. In Salesforce, go to **Setup** → **Security** → **Remote Site Settings** → **New Remote Site**.
2. Create **two** remote sites:

**A. **Microsoft

- **Remote Site Name:** `Microsoft`
- **Remote Site URL:** [https://login.microsoftonline.com](https://login.microsoftonline.com)
- **Active:** ✅

** B. **Microsoft_APIS

- **Remote Site Name:** `Microsoft_`APIS
- **Remote Site URL: **`[https://graph.microsoft.com](https://graph.microsoft.com)`
- **Active:** ✅

# 🚨💡🔥 My Timesheet: Time Entry Enhancements, Locale Support, Color Mapping & UI Improvements

This release introduces key improvements to the My Timesheet experience, including enhanced time entry flexibility, accurate locale-based formatting, clearer visual indicators through updated color mapping, and better page usability with resizable columns and a new kebab menu for quick actions. These updates streamline time entry and make the timesheet interface more intuitive and customizable for all users.

**1. Enhanced Time Entry Support for hh:mm Format**

Users can now enter time in hh:mm format (e.g., 1:30 for 1.5 hours) in addition to the existing decimal format. The system automatically converts hh:mm entries to decimal hours and respects the user's locale settings, displaying values with a decimal point (1.5) or comma (1,5) accordingly.

**Key highlights of this enhancement:**

- **Flexible Input:** Users can enter time as 1:30 (hh:mm) or 1.5/1,5 (decimal).
- **Smart Conversion:** Minutes exceeding 60 convert automatically (e.g., 1:75 → 2.25).
- **Available Everywhere:** Supported across My Timesheet, Quick Time, and Task Side Panel.
- **Coachmark:** Introduces supported formats; can be dismissed permanently.

![Screenshot 2026-01-11 at 5.25.26 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000sKWUU&d=%2Fa%2FN300000HMIe1%2FZyb65aNbNh.N9a.qpgAnzbvEDS7GkBsCCIM6i20rkbs&asPdf=false)

**2. Enhanced Locale Support Across My Timesheet**

My Timesheets now correctly follow the user's locale settings for number formatting. Previously, time entries in My Timesheets used a hardcoded decimal point format, causing issues for users whose locales use a comma as the decimal separator.

With this fix:

- Time entries now accept and display decimal values using either a point (0.5) or comma (0,5), based on the user’s locale.
- This locale support has also been extended to Quick Time Entry, the Time tab in Task Side Panel, and the Timesheet Approval tab.

**3. Advanced Color Mapping Options for Timesheet Insights**

A new **"My Timesheet Colors"** section has been added to the Color Mapping Page, allowing you to configure visual indicators for timesheet tracking:

- **Daily Total Cell Color:** Provides at-a-glance visibility into your daily logged hours compared to your work schedule. Cells display **Red** when logged hours are below scheduled hours, **Green** when they match exactly, and **Dark Green** when you exceed your scheduled hours.
- **Utilization Color:** Helps you monitor your utilization against targets with a three-tier color system. Utilization displays **Red** when below target, **Green** when within the defined target range, and **Dark Green** when exceeding the upper target threshold.

These color mappings update dynamically as time entries are added or modified, persist across sessions, and reflect correctly for users with varying work schedules and utilization targets.

![Screenshot 2026-01-11 at 2.22.42 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000sKKYA&d=%2Fa%2FN300000HMGp7%2FNzsNtsv1TtaQwG_uZSa6ly827rpixv8KbE4luhfbxEY&asPdf=false)

**Upgrade Consideration**: As custom settings are not upgradable, existing users will need to manually configure these color mappings after upgrading. Navigate to the Color Mapping page or update the Klient Configuration custom setting to set your preferred colors for Daily Total Cell and Utilization indicators.

**4. Resizable Columns for Personalized Timesheet Layouts**

Users can now adjust column widths directly by dragging the right edge of any column header. A horizontal resize cursor appears on hover, providing clear feedback before resizing. Widths update in real time while dragging and automatically save to user preferences, ensuring a personalized and consistent layout across sessions.

![NewGIF10-ezgif.com-optimize (1).gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000sKWsf&d=%2Fa%2FN300000HMIfd%2FTstlnbPxpTQaSp2bpvl7xPtudyI5ZsgC5iGy.83AGzc&asPdf=false)

**5. Kebab Menu for Quick Access to Timesheet Actions**

A new kebab menu (three-dot icon) has been added to the Status column of each timesheet row, offering fast access to frequently used actions.

﻿

**Menu options include:**

- **View Project:** Opens the associated Project record.
- **View Task:** Navigates to the related Task record.
- **View Timesheet:** Opens the Timesheet Detail page.
- **Delete Row:** Removes the timesheet row from the current view.

These quick actions enhance navigation efficiency and streamline workflows without leaving the My Timesheet page.

![Screenshot 2025-12-16 at 7.42.22 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000qoety&d=%2Fa%2FN300000Gew46%2FJKzOe6JC7zY6ut8IVHU6frzQ49S9kp.0sYVnTzmCvrQ&asPdf=false)

# Workspace: Assignment UI Usability Improvements

The Assignment UI has been enhanced with several usability improvements:

- **Keyboard Navigation:** You can now navigate through the Assignment UI using keyboard controls, allowing for faster and more efficient assignment management without relying on the mouse.
- **Header Updates:** The Assignment UI header now displays user avatars consistent with the Assignee Column in the grid, features a repositioned green pencil icon for editing, and includes improved font styling with bold emphasis on the PA status for better readability.
- **Email Notifications for Assignments:** When adding a new project assignment or updating an existing one (role or resource changes), you now have the option to notify resources by email using the "Notify by email" checkbox, ensuring your team stays informed of assignment changes automatically.

![NewGIF8-ezgif.com-optimize.gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000qohgb&d=%2Fa%2FN300000Gef4t%2FHH2HdCr5jvjiHe_ClXCVAgvdHYq4MYggiivkssfWSpo&asPdf=false)

# Workspace: New Themes

You can now personalize the visual appearance of your Workspace with the new theme selector:

- **Theme Selection Interface:** A new theme selector icon is available next to the search icon in the Workspace interface. Hovering over the icon displays a "Theme" tooltip, and clicking it opens a dropdown with four theme options: Terrace (Default), Dark and Material. The currently active theme is clearly indicated, and the selector supports full keyboard navigation for accessibility.

- **Instant Theme Application:** Selecting a theme instantly applies the visual changes across all Workspace views including Gantt, Timeline, and Assignment UI without requiring a page refresh. All interface elements maintain full functionality and visual consistency after the theme change.

- **Theme Preference in Presets:** Your selected theme can now be saved as part of a Workspace preset, allowing you to maintain your preferred visual experience without re-selecting the theme each time. Multiple presets can store different theme preferences, and theme settings are preserved when exporting or importing presets.

![NewGIF7-ezgif.com-optimize (3).gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000qoVPI&d=%2Fa%2FN300000GefmP%2F0kJQpTx_NuHdx98Js1frnfvCFQMlpGkQbB16RHSTEwo&asPdf=false)

# 🚨Survey as Form

You can now generate and manage **public survey links** directly from a new **Survey Distribution LWC page**.

### **New Fields on **

- **Klient Survey - Survey Distribution URL** (`Survey_Distribution_URL__c`)

  -  Stores the URL used to distribute the survey to respondents.

- **Klient Survey Response - Survey Link Type** (`Survey_Link_Type__c`)

  -  Indicates whether the link is a general survey link or a distribution-specific link.

#### Admin (LWC) Experience

- **Survey Distribution URL **is generated for the new Survey Created.
- Copy/share the URL with participants

#### Participant Experience

- Participants open the link, **enter their email**, and click **Start Survey**
- They are taken to the **same survey selected by the admin** for distribution

### **Key Behaviors**

- Surveys created through **Configure Survey** will **automatically populate** the Survey Distribution URL on the Survey record **when “Survey Site URL” Custom Setting is configured**.
-  If the setting is not configured, the URL remains blank.
- Accessing the Distribution URL opens a **Survey Start page** where respondents must enter their email before starting.
- **Auto-save** is enabled so respondent progress is retained even if they don’t submit.

### **Generate Distribution URL for Existing Surveys**

- For surveys created earlier, **Survey Distribution URL** may be **blank**.
- In the **Klient Survey** list view, a **Generate Distribution URL** button is available (added via **Object Manager → Search Layouts → List View Buttons**).
- When clicked, the system generates a **Survey Distribution URL** for surveys where the field is empty.

**🚨Upgrade Consideration: **Add the **Generate Distribution URL** button from **Object Manager → Klient Survey → List View Buttons**.

![Screenshot 2025-12-17 at 5.01.58 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000qu30T&d=%2Fa%2FN300000GhGLF%2FhzrHWutjDXOYFa40j6s_EPJTmIwqygtLi7G.T7jqvdk&asPdf=false)

# Improve It v50.11

## Resource Planner : Clearer Filter Visibility

We’ve made filters easier to see and manage in both the Global and Project Resource Planners.

### **What’s New**

- **Filter Labels:** When any filter is applied, clear labels now appear showing the filter name and number of selected items.
- **Quick Remove:** Each label includes an **X** button to remove filters individually.
- **Clear All:** A new **Clear All** option removes all filters at once.
- **Preset Support:** Filter labels update automatically when switching presets.

![Screenshot 2025-12-29 at 12.41.03 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000rXHYE&d=%2Fa%2FN300000Gx377%2Fx3nO79UVDL7Csedh.WBWJNawTBIuB5_7djn1Rz8qRIw&asPdf=false)

## Kanban: Currency, Percentage, and Milestone Indicators on Cards

Kanban cards now surface key delivery signals at a glance. Cards display financial values with currency symbols, percentage complete with a visual progress bar, and milestone indicators with color-coded status information. This makes project status, progress, and financial context immediately clear without opening the record.

**Milestone indicators display with the following color coding:**

- **Pink**: Open milestone task
- **Green**: Closed/completed milestone task
- **Black**: Open milestone task with milestone payment
- **Green with black border**: Closed/completed milestone task with milestone payment

This color-coded system allows users to quickly identify milestone status and payment information at a glance. The update applies to both Project and Global Kanban boards, providing consistent visual indicators across all Kanban views.

![rtaImage.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWGI&feoid=00N1P00000A2Spm&refid=0EMN300000XOwFx)

## Kanban: Display All Assignees on Cards

Kanban cards now display all task assignees instead of only the task owner, giving you complete visibility into resource assignments at a glance. The task owner appears first and is highlighted, consistent with the Workspace view. This enhancement applies to both Project and Global Kanban boards.

![Screenshot 2025-12-16 at 6.45.53 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000qoz8o&d=%2Fa%2FN300000GeiE1%2FAzUzr.fbubvArHetCKO3DSLGijOcEcV5Nk7p5joKl8U&asPdf=false)

## Quick Time Entry : Picklist Dropdown Usability Improvement

We’ve improved how custom picklist fields behave in **Quick Time Entry**

- Custom picklist dropdowns now open cleanly without forcing you to scroll the entire time entry layout just to see the options.
- For longer lists, scrolling is now contained inside the picklist options only, keeping the rest of the time entry layout stable.

## Task Side Panel : Task Assignment Scheduling

You can now manage **Task Assignment Schedules directly from the Task side panel. **![Screenshot 2025-12-11 at 3.26.02 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000qS6xN&d=%2Fa%2FN300000GVIp3%2FKdHkwEDFaDUGWYIiXUkv2IOZFoke3FqESAZnr2_7xA4&asPdf=false)

From the **options dropdown**, select **“Task Assignment Schedule”** to open the same **New Schedule** modal used in the Resource Planner. You can:

- Create or edit **time-based** or **standard** task assignment schedules.
- See **Task Assignment dates** prefilled by default (editable).
- Use the same fields, validations, and behavior as **New Schedule in Resource Planner.﻿**![Screenshot 2025-12-11 at 3.26.20 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000qS4UD&d=%2Fa%2FN300000GVIqf%2FIwCm3GCrycS8i2QR344LpUllTKwDVwWU.ZHgUCoeLf8&asPdf=false)

Scheduling from the side panel behaves the same as in the Resource Planner.

## Kanban: Preset Coachmark Guide

A helpful coachmark guide is now displayed on the Kanban board to assist you in discovering the preset feature. The coachmark appears when no presets have been created or when all existing presets are deleted, and can be dismissed by selecting "Don't show" or by creating your first preset.

![Screenshot 2025-12-16 at 6.54.53 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000qofRq&d=%2Fa%2FN300000Gejhx%2Fu7gE_LdjHMNLRLYautN_W0xhxAUbp18Nr7L.IkavamI&asPdf=false)

## My Timesheet Calendar : Sync Update (Google & Outlook)

We’ve improved how Google and Outlook calendar integrations work to reduce clutter and prevent duplicate events in Salesforce.

**What’s improved:**

- When Google or Outlook is synced, events are now **shown only in the Timesheet Calendar.**
- Google and Outlook Calendar events are **no longer created or saved in the Salesforce Calendar.**
- The **external calendar event ID** is stored on the Timesheet Detail record for reliable tracking.

# Operation Fix it v50.11

## 🚨Quickbook : Class Mapping on Invoice Line Items

We’ve introduced an enhancement to the **QuickBooks Online (QBO) integration** to ensure invoice **Class** values are applied accurately and consistently when invoices are posted from Klient.

####

#### Overview

Previously, even if a **Class** was defined on the QBO Product & Service item, QBO did not automatically apply it when invoices were posted via the API. This resulted in invoices being created without a Class.

﻿

#### What’s New

- A new lookup field has been added to **Invoice Line Items**:

  - **Entity Account Code Mapping** (`Krow__Entity_Account_Code_Mapping__c`)

- This field enables explicit mapping of a **QBO Class (ClassRef)** at the invoice line level.

#### How It Works

- **Product & Service (ItemRef)** continues to be populated using the existing **Account Code Mapping**
- **Class (ClassRef)** is now populated from the **Entity Account Code Mapping**, ensuring the intended Class is applied in QBO

#### Summary

- When a valid QBO Class is mapped, the **Class is correctly set** on the invoice line in QuickBooks
- If the mapped Class is invalid, the system **prevents posting** and displays a validation error
- If no Class is mapped, the invoice is posted successfully **without a Class value🚨Upgrade Consideration: **Select Object Manager → Invoice Line Item → Page Layout and add **Entity Account Code Mapping **field**. **

## Side Task Panel : Missing Scrollbar

We’ve fixed an intermittent issue where the **vertical scrollbar would sometimes be missing in the Side Task Panel**, making content at the bottom inaccessible.

## My Timesheet : Date Format Consistency

We’ve fixed an issue in **My Timesheet** where date formats could appear inconsistent when users were on different locales (US vs EMEA). The **date picker** and the **date format in the My Timesheet column headers** are now fully **aligned and consistent**, ensuring a clear and unified date display across the Timesheet UI regardless of user locale.

![Screenshot 2025-12-16 at 10.24.23 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000qqBRH&d=%2Fa%2FN300000GfbX3%2FYWB7V7eATmxulKsS5_7aQXcR4Iu20TwE41D8SfKQoFg&asPdf=false)

## Workspace: Improved Handling of Project Workspaces with 1,000+ Tasks

Resolved an error that prevented users from viewing Project Workspaces with over 1,000 tasks. When a large project workspace is accessed, the system now displays a helpful toast message prompting users to apply filters, enabling them to continue working with the workspace by viewing filtered subsets of tasks.

## 🚨My Timesheet Calendar : Events Sync Failure

This update stabilizes calendar sync behavior and reduces cases where events stop syncing intermittently.

**Fix summary:**

- Improved sync reliability to prevent unexpected sync interruptions.
- Ensured calendar connections continue syncing consistently over time.

**🚨Upgrade consideration: **To ensure compatibility with recent changes, users must remove their existing Google sync integration and re-add it. This step is necessary for the new updates to take effect properly.

**Action Required:**

1. Remove your current Google sync connection
2. Re-authenticate and add the Google sync integration

## Workspace: CSV Export Column Fix

Resolved an issue where exporting the Workspace grid to CSV included columns that were previously added but no longer visible in the current view. The CSV export now correctly includes only the columns currently displayed in the grid.

## My Timesheet: Loading Fix for Users Without Work Schedule

Resolved an issue where My Timesheet failed to load for users who did not have a work schedule assigned. The system now defaults to zero hours when no work schedule record is found, allowing the timesheet to load correctly for all users.

## Workspace: Scheduled Hours Column Now Displays Correct Values on Project Rows

Fixed an issue where the Scheduled Hours column on the project row in Workspace displayed values from the Planned Hours field instead of the actual Scheduled Hours. This caused confusion when projects were not set to Sync Project/Task Schedules, as the project row total did not match the sum of task values in that column. The project row now correctly displays the Scheduled Hours value, ensuring consistency between project and task totals.

## My Timesheet : Unexpected Refresh While Adding Timesheet

We’ve fixed an issue where the page could **unexpectedly refresh while adding a Timesheet**, causing the newly added Timesheet line to **go blank before saving**.

**Fix summary:**

- Prevented unintended page refresh during Timesheet creation
- Ensured newly added Timesheet entries remain intact until saved

## 🚨 Public Workspace : Issues Fixed & Improvements

We’ve made improvements to the **Public Project Workspace** experience:

- Fixed an issue where an unnecessary **scroll bar appeared at the bottom of the page**
- Added support for **Site Templates**, allowing configuration of the **logo and background color**
- Resolved an issue where **Assignee images were breaking or not displaying correctly**

![Screenshot 2025-12-29 at 12.45.59 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000rXIIz&d=%2Fa%2FN300000Gx2Cg%2FvzevlfXhR..mKquT1YQE9KwC_wE_nN.GOUWAlWArucQ&asPdf=false)

These updates improve layout stability, branding flexibility, and overall visual consistency in the **Public Project Workspace**.

**🚨Upgrade Consideration: **Use **Quick Find → Site**, click the **Site label**, select **Edit**, and add the **Site Template**.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
