---
title: "Klient 50.8 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000007heXKAQ"
keywords: ""
---

# Klient 50.8 Release Notes

> This release delivers comprehensive improvements across timesheet management, project scheduling, and calendar integration. The redesigned My Timesheet features modern aesthetics with intelligent color-coded performance 

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000007heXKAQ)*

---

Released on: October 9, 2025

# My Timesheet Beautification & Conditional Formatting

The My Timesheet experience has been transformed with a comprehensive redesign focused on visual clarity, modern aesthetics, and intelligent data visualization. This enhancement includes three major improvements: a modernized interface with refined header styling and intuitive field-level interactions; color-coded daily hour totals that provide instant visual feedback on time tracking compliance; and smart utilization indicators in the header that dynamically display performance status using pill-styled metrics. Together, these improvements enable users to quickly assess their time tracking accuracy, utilization performance, and workload distribution at a glance, while enjoying a cleaner, more professional interface that aligns with modern design standards.

**Key Enhancements:**

- **Modern Interface Design:** Streamlined white header with subtle 1px divider, consistent input field styling, and Salesforce-style blue hover effects on individual fields (removing distracting row-level hover)
- **Daily Performance Indicators:** Automatic color-coding of daily hour totals (green for meeting target, yellow for under-logged, red for over-logged) to identify time tracking discrepancies instantly
- **Target-Based Utilization Metrics:** Redesigned header pills with conditional formatting that displays Total Utilization and Logged Hours in dynamic colors based on individual target utilization: red when below target by 20% or exceeding target, yellow when within 20% of target, and green when meeting target. Standard metrics (Week Hours, Billable/Non-Billable Hours and Utilization) maintain consistent grey styling for easy differentiation.

![Screenshot 2025-10-06 at 5.57.44 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kvLrf&d=%2Fa%2FN300000E793J%2FGITq66m7NhHqmB1ewcX0ibwu64PL4SyESd1GZfUCYXA&asPdf=false)

This update significantly improves the user experience by reducing cognitive load and enabling faster decision-making. Users can now identify time tracking issues and utilization gaps within seconds, leading to more accurate timesheets, better resource utilization visibility, and improved compliance with billing requirements.

# 🔥💡Klient Project Transpose

Managing project schedules just became dramatically simpler. A new "Transpose Project" button has been added to Klient Project records, providing instant access to powerful timeline adjustment tools. This feature eliminates tedious manual work of recalculating and updating task dates when timelines shift. With a single click, the intuitive modal opens and guides project managers through intelligently shifting entire project schedules or specific task branches while automatically maintaining all relationships, durations, and dependencies. The system validates selections and confirms exactly how many tasks were updated—transforming hours of schedule maintenance into minutes of guided decision-making.

**Key Features:Flexible Transposition Scope**

- Transpose entire project timeline in one action
- Target specific parent tasks with their children and all dependent tasks
- WBS-ordered task selector for easy parent task identification

**Two Powerful Transposition Methods**

*Option 1: Transpose to Specific Date*

- Select target date using date picker
- System automatically calculates offset from earliest task start date
- All affected tasks shift by the calculated number of days

![Screenshot 2025-10-06 at 7.21.41 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kveOF&d=%2Fa%2FN300000E7Nfl%2F1QzhrsE39jbZs1m2V3PBHTkSxcR9IHagLvTfHyqsIZA&asPdf=false)

![Screenshot 2025-10-06 at 7.23.54 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kvaxI&d=%2Fa%2FN300000E77xa%2FzmSvyycxZGdVdRnRTw5C_zvGr85eMnToDlul4KOPsCA&asPdf=false)

*Option 2: Transpose by Number of Days*

- Choose time value: 1-10 days, 1-8 weeks, or 1-12 months
- Select time unit: Days / Weeks / Months
- Set direction: Earlier or Later
- System applies precise duration shift to all affected tasks

![Screenshot 2025-10-06 at 7.23.08 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kvsHY&d=%2Fa%2FN300000E7Niz%2F9jbj0kzmxmCg5NQh8RivFTZPsfb4AK5TTf6wtmeKTFI&asPdf=false)

![Screenshot 2025-10-06 at 7.24.38 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kvglH&d=%2Fa%2FN300000E7Nkb%2FqbpB4.APOqcIFeo0UlSdzvZhlP2R5lvo0MPcQb5wQHw&asPdf=false)

**Automation Ready**

- Available as invocable Apex action (Transpose Project Dates)
- Integrate with Salesforce Flows
- Automate schedule adjustments based on triggers or conditions
- Build sophisticated project management workflows

Project Transpose dramatically reduces schedule maintenance time while eliminating calculation errors and maintaining schedule integrity. Teams can respond faster to timeline changes and leverage Flow automation for sophisticated project management workflows, improving both efficiency and delivery predictability.

**Upgrade Consideration:**

Existing customers will need to manually add the "Transpose Project" button to their Klient Project page layouts to access this functionality.

# 🚨🔥💡My Timesheet - Calendar Integration & Sync Settings

This release introduces a centralized **Calendar Sync Settings** interface, allowing users to easily connect, view, and manage external calendar integrations — starting with **Google Calendar**. The new design streamlines the process of syncing events and maintaining visibility across platforms.

## ⚙️ Access the New Calendar Settings

You’ll now see a **gear icon (⚙️)** at the **top-right corner** of your Calendar view.

Click it to open the new **Settings panel** from the right side of your screen.

From here, you can view all your connected calendars and manage their settings.

Salesforce calendar events of the logged-in user are connected by default.

![Screenshot 2025-10-16 at 4.34.56 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000lVn9U&d=%2Fa%2FN300000EQIip%2F1yJ7nH72AoCiPzRYmOy8J9DcvLkPaclSYz5iHRGoP0I&asPdf=false)

## ➕ Add a New Calendar Integration

Connecting your external calendar is simple:

1. Click the **⚙️ Settings** icon.
2. Select **“+ Add”** inside the settings panel.
3. Choose **Google Calendar**.
4. Follow the secure sign-in and authorization steps.

![Screenshot 2025-10-16 at 4.37.20 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000lVlPP&d=%2Fa%2FN300000EQM1d%2F6JEjggvu.KnQ04sakCtLwohsNh1feTwLw942l2BCPIs&asPdf=false)

Once you’re connected, you’ll see a confirmation message:

>

“Great! You're now connected to Google Calendar. To view your events and adjust settings, look for the gear icon (:gear:) in the Calendar section. If your events don't appear right away, try refreshing the My Timesheet page.”

## ![Screenshot 2025-10-17 at 1.12.56 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000lbL5d&d=%2Fa%2FN300000ETGu9%2FCKCd90EJkqCpP3qEbWvL.x5KyPPXOVcEYZKbfa2y5gY&asPdf=false)

## 📅 Manage Your Connected Calendars

After connecting a calendar, you’ll see it listed inside the Settings panel.

Each connected calendar appears as a **card** showing:

- Provider (e.g., Google Calendar)
- Connected email
- Last synced time
- Status (✅ Active or ⚠️ Error)

You can also:

- **Toggle visibility** – Show or hide that calendar’s events in your main view.
- **Sync Now** – Instantly fetch your latest events.
- **Remove** – Disconnect the calendar and clear its events.

Events from the current week are synced.

![Screenshot 2025-10-17 at 1.13.11 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000lbL7F&d=%2Fa%2FN300000ETGvl%2FxrQXTfHx2oSYFD9WcNNdH_Ykn_qDoCi2zTRON.CFOmc&asPdf=false)

## ⚠️ Fix or Remove Broken Connections

If something goes wrong during sync, you’ll see a **⚠️ Error** status on that calendar’s card.

When this happens, you’ll have two options:

- **Re-authorize** – Sign in again to restore the connection.
- **Disable** – Remove the calendar and hide its events.

This helps you keep your event data accurate and up to date.

**🚨Upgrade Consideration :**

# Enable Google Calendar Sync — Salesforce Prereqs

## 1) Add Remote Site Settings in Salesforce

1. In Salesforce, go to **Setup** → **Security** → **Remote Site Settings** → **New Remote Site**.
2. Create **two** remote sites:
3. **A. Google_APIS**

- **Remote Site Name:** `Google_APIS`
- **Remote Site URL:** `[https://www.googleapis.com](https://www.googleapis.com/)`
- **Active:** ✅

1. **B. Google_Auth**

- **Remote Site Name:** `Google_Auth`
- **Remote Site URL:** `[https://oauth2.googleapis.com](https://oauth2.googleapis.com/)`
- **Active:** ✅

## 2) Open a Support Ticket to Enable Google Services

After adding both remote sites, please create a support ticket with the following details so we can enable the Google Calendar services for your org:

**Subject:** Enable Google Calendar services for our Salesforce org

**Body template:**

- **Salesforce Domain URL:** `<your Salesforce My Domain URL here>`
- (Example: `[https://yourdomain.my.salesforce.com](https://yourdomain.my.salesforce.com/)` or `[https://yourdomain.my.site.com](https://yourdomain.my.site.com/)`)
- **Confirmation:** Remote Site Settings created for:

  - `[https://www.googleapis.com](https://www.googleapis.com/)`
  - `[https://oauth2.googleapis.com](https://oauth2.googleapis.com/)`

- **Org Details (optional but helpful):**

  - Salesforce Edition & Instance:
  - Sandbox or Production:
  - Admin contact name & email:

# 🚨💡QuickBooks : Purchase Record Integration enhancements

Introduced several major updates to make Klient’s QuickBooks integration more reliable, configurable, and user-friendly:

**Controlled Syncing of Purchase Records**

- Admins can enable/disable this new pull-based sync through a Get Expense from Purchase flag. The flag is default off.

![Screenshot 2025-09-18 at 12.22.33 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000k7Lel&d=%2Fa%2FN300000DcidF%2FrA3OQY3BSs1IrKiWEdh2rgQ.e53h_WpNWHCvH6rQiMI&asPdf=false)

- Klient now pulls records from QuickBooks for new and updated Purchase Records on demand via the **Get QB Purchase Record** button from expense list view, replacing the older webhook-based method.

![Screenshot 2025-09-18 at 3.05.47 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000k7QzN&d=%2Fa%2FN300000Dcgze%2FHzZ7KRpm5XqkTm3bwAHVdkFratjY7Vxs0YxluTDie8o&asPdf=false)

- Syncs include only records since the last run, with clear completion messages for users.
- Failures are logged with detailed messages.
- If no date is entered, clicking **Run Now** will automatically use a default range from **today** back to the past **six months.Configurable Receipt File Sync**

- A new admin setting allows control over whether receipt files (PDFs, images) are sent to QuickBooks during expense sync.
- When turned off, no attachments are sent, keeping QuickBooks free of unnecessary files.
- The flag is default on.

![Screenshot 2025-09-18 at 12.39.39 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000k7KUF&d=%2Fa%2FN300000Dcier%2FPp3ki1X3db0fQ.oFSYNSVhSOJ7gg9dz_p1ToOo80x6s&asPdf=false)

**Automatic Vendor Creation**

- When pushing Expenses to QuickBooks, Klient now checks whether the associated Vendor exists.
- If not found, the Vendor is automatically created in QuickBooks.
- The new QuickBooks Vendor ID is synced back to the Project Resource in Klient for accurate future reference.
- Duplicate creation is prevented, and errors are logged clearly without blocking other expense processing.

These updates enhance reliability, streamline manual setup, and provide administrators with greater flexibility in managing QuickBooks integrations.

**🚨Upgrade Consideration :**

1. Select object manager -> Expense.
2. Click on the List View Button Layout
3. Edit the List view to add a **'Get QB Purchase Record'** button.

![Screenshot 2025-10-10 at 12.50.19 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000lAjnD&d=%2Fa%2FN300000EGShq%2Fq6JYlnND3hGykZa21gjHXd9Jfw8FatowkoTSWKDoRac&asPdf=false)

# Improve It v50.8

## Workspace: Improve Task Status Synchronization for Parent-Child Tasks- C- 00013396

Enhanced task status synchronization for parent-child task relationships in Workspace. When a parent task is marked as "Completed," all associated child tasks are automatically updated to "Completed" status as well. This improvement ensures seamless status inheritance and maintains data consistency when managing linked tasks, providing an efficient workflow for handling task hierarchies without requiring manual refresh operations.

## 💡Global Workspace: Added a New Toggle to Hide Template Projects and Tasks- C- 00013737

Added a new toggle option "Hide Template Projects" to the Global Workspace that allows users to easily hide project and task templates from their workspace view. This enhancement eliminates the need to create custom filters for viewing only active projects. The toggle identifies and hides both project templates (Krow__Project_Template__c) and task templates (Krow__Task_Template__c), providing a cleaner workspace experience focused on real projects.

![Screenshot 2025-10-07 at 2.01.13 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kz5bN&d=%2Fa%2FN300000E9Ni5%2F3eNka_OwNqIcWcVViM7MDQTpZxCfVmbyxn8oUQUn9t0&asPdf=false)

## Workspace: Keyboard Shortcut for Workspace Shortcut Legends

Added keyboard shortcuts to access and manage the Shortcut Legends popup in Workspace. Users can now press F1 (Windows) or the Mac equivalent to open the Shortcut Legends popup, and press ESC to close it. The shortcut has been added to the General section of the legends as the first row entry: "Open the Shortcut Legends - F1". This enhancement provides quick access to keyboard shortcut reference without requiring mouse navigation.

![Screenshot 2025-10-06 at 5.08.44 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kvJ57&d=%2Fa%2FN300000E6zNK%2FGs1RmYGUKxStjjjPE1jsFm4BETAH50RSY4flqMdYBL0&asPdf=false)

## Calendar Event Popup Enhancements for Time Entries

Calendar event popups now display comprehensive timesheet information when viewing logged Time Entries. The enhanced popup includes the Account name, start/end times, and clickable links to the associated Project, Task, and Timesheet Detail records for quick navigation. A "Saved in Timesheet" indicator confirms the entry status. Fields with no data are automatically hidden, keeping the popup clean and focused on relevant information.

![Screenshot 2025-10-06 at 5.18.59 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kvVFt&d=%2Fa%2FN300000E73qj%2F.i4Xm3aDoe.E1E8yfFCpKqgUzr35GfckFDVjTuTPcLE&asPdf=false)

## Invoice PDF : Translatable Label for "BILL TO" - C - 00013820

Updated the invoice PDF to replace the hardcoded “BILL TO” text with a custom label. This allows the label to be translated into different languages, ensuring consistency with other translatable components of the PDF and improving localization support.

# Operation Fix It v50.8

## Workspace: Textarea Modal Input Focus Enhancement- C- 00012230

Fixed an issue where Textarea modals in Workspace would open without proper focus or edit mode enabled. Now when users double-click on a Text Area field in the Workspace grid (such as task Sync Message field), the modal automatically opens with the text input focused and ready for immediate text entry, eliminating the need for users to manually click into the edit area before typing.

## 💡Task Side Panel: Real-time TA Hours Update After Schedule Alignment- C- 00013758

Enhanced the task side panel to automatically refresh and display updated scheduled hours immediately after using the "Align Scheduled with Logged Hours" function. This improvement provides real-time visibility of the alignment impact on time allocation (TA) hours without requiring users to manually close and reopen the side panel. Users can now see the updated scheduled hours totals instantly after performing the alignment operation.

## Task Side Panel: Consistent Time Logging Restrictions for Archived Projects- C- 00013751

Enhanced the Task Side Panel to prevent time logging on archived projects, maintaining consistency with existing restrictions found in My Timesheets and Quicktime component. When users attempt to access the Time tab for tasks belonging to archived projects, the panel now displays a clear message: "You cannot enter time against an archived project" instead of allowing time entry. This improvement ensures data integrity by preventing both new time entries and edits to existing time entries on archived projects.

![Screenshot 2025-10-06 at 5.05.42 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kvKsO&d=%2Fa%2FN300000E70L0%2FBle2vP4GCOPFLuWzPe4OZsozGVPAWusvstgWhHulLTQ&asPdf=false)

## Resource Planner : Smarter Task Scheduling Validation - C - 00013567

Fixed an issue where users encountered an error *"Task Time outside Task End Date"* when double-clicking a week cell in the Resource Planner for tasks ending on a Friday with no scheduled hours. Validation now runs on save and only considers scheduled hours, preventing unnecessary errors.

## Quickbook Integration : Reliable QBO Invoice Posting for Large Customer Lists (>2,000) - C - 00013889

Fixed an issue where posting an invoice to QuickBooks Online in orgs with more than 2000 of customers failed to sync. Invoice posting now works reliably even with very large customer lists.

## Workspace: Include Billable Flag in Gantt Copy/Paste Operations- C- 00013902

Fixed an issue where the Billable flag was not being copied when duplicating tasks through Gantt copy/paste operations. When copying and pasting tasks using the right-click menu, the Billable flag status is now properly preserved in the newly created task, regardless of whether the Billable column is visible in the Workspace view. This fix ensures accurate billing information is maintained during task duplication and prevents potential invoicing discrepancies.

## Workspace: Image Paste Functionality in RTA Fields on Workspace

Fixed an issue where pasting images directly into Rich Text Area (RTA) fields on Workspace was not working properly. Users can now successfully paste images directly from their clipboard into RTA fields, providing a seamless content editing experience without requiring additional steps or workarounds.

## Workspace: Task Constraint Date Display Issue in Grid- C- 00013871

Fixed a display issue where Task Constraint Date values were showing incorrect dates in the Workspace grid. The issue occurred because the backend stores this as a date/time field, but the grid was not properly formatting the display. Task Constraint Date values now display correctly in the grid, showing the accurate dates as intended.

![Screenshot 2025-10-06 at 5.32.39 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kvacA&d=%2Fa%2FN300000E74DK%2FL2t2jG7EPrWX4__20.mxZygnxleI2G6PkLP9NbIDqbU&asPdf=false)

## Quick time entry : Custom picklist field support - C - 00014000

We resolved an issue where custom fields configured for timesheet entry appeared and worked in **My Timesheets** but did not render in **Quick Time**. With this fix, those custom fields now display and validate consistently across both entry experiences.

## Workspace: Lag Display Persistence Between Workspace Views

Fixed an issue where deleting lag values in Editable Workspace would not properly update the display in Project Workspace. Lag deletions made in Editable Workspace now properly synchronize and reflect accurately in Project Workspace view, ensuring consistent data display across all workspace interfaces.

## Expense Line : Issue with French (Canada) Locale - C - 00014063

We resolved an issue where expense amounts entered using the **French (Canada)** number format were sometimes saved incorrectly due to differences in separators. The system now correctly interprets the local formatting, ensuring expense lines are recorded and calculated accurately across currencies.

## Global Kanban : Error When Using Custom Project Filters - C - 00014065

Resolved an issue where the Global Kanban view would throw an error if grouped by **Project** and a **custom project filter** was saved to a preset. The error no longer occurs, and custom filters now work consistently.

## Workspace : When Using "Owned or Assigned to Me" Custom Filter - C - 00014087

Resolved an issue where applying the **"Owned or Assigned to Me"** custom filter in workspace tasks caused an error due to data limits. The filter now works correctly, and tasks load as expected.

## Workspace: Task Paste Label Correction: "Paste All Visible Fields"- C- 00013881

The task paste feature now displays "Paste All Visible Fields" instead of "Paste All Fields" to accurately reflect that only fields visible in your current view are pasted. This clarification prevents confusion when hidden fields don't transfer, allowing users to adjust their column visibility before pasting to ensure all required fields are included.

![Screenshot 2025-10-06 at 6.17.45 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000kvhqb&d=%2Fa%2FN300000E7BZm%2Fmw7cQH0FwrKi6vCModd8SGMTl5RSNCTeccQVEsqH4sg&asPdf=false)

## Workspace: Date Picker Fix for Planned Start and Due Dates

Resolved an issue with the date picker for Planned Start Date and Planned Due Date fields. Users can now select dates properly without encountering display or selection issues. The date picker now opens, displays, and saves dates correctly, ensuring accurate task planning and scheduling.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
