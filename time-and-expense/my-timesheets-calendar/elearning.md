---
title: "My Timesheets Calendar - eLearning"
type: "eLearning"
feature: "My Timesheets Calendar"
category: "Time & Expense"
published: "2026-08-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tNVKAY"
keywords: "elearning, training, calendar integration, time entry, OAuth authentication, Google Calendar, Microsoft Outlook, timesheet training"
---

# My Timesheets Calendar - eLearning

> Interactive course on My Timesheets Calendar: the blue/yellow/green logging colours, connecting Google or Outlook via OAuth, Sync Now versus Re Auth versus Remove, turning an event into a pre-filled timesheet entry with 

*eLearning · [My Timesheets Calendar](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tNVKAY)*

---

My Timesheets Calendar puts your week's meetings next to your timesheet. It pulls events from Salesforce, Google and Outlook into one weekly grid, colours them by whether you have logged them, and turns a meeting into a time entry in two clicks.

It reads your calendar and never writes to it — a point worth being clear about before you connect anything.

## In this course you'll learn

- What the colours mean — the fastest way to see what is unlogged
- How to connect Google or Outlook, and what the limit is
- How to keep a connection healthy when tokens expire
- How to turn an event into a timesheet entry
- Exactly what the integration can and cannot do to your calendar

## Reading the Calendar

The main view is a weekly time grid showing events from every connected source together — Salesforce events plus Google and/or Outlook.

![The My Timesheets calendar showing a weekly time grid from Monday to Friday with Salesforce events plotted at their times, including recurring daily standups and longer working sessions, and a gear icon for calendar settings.](https://klient.com/wp-content/uploads/2026/08/my-timesheets-calendar-e1-weekly-grid-scaled.png)

### The colours are the whole system

#### Blue — not logged

An event you have not turned into time yet. Blue is your to-do list: scan the week and every blue block is time you have not accounted for.

Only blue events offer the **Add to Timesheet** button, which is how the interface stops you logging the same meeting twice.

#### Yellow — added but not saved

You have created the entry but not saved the timesheet. Yellow means "in progress" — the work is half done and will not survive if you walk away.

#### Green — logged and saved

Done. The event is linked to a real timesheet entry.

Clicking any event opens a popover with its title, start and end time, links to the related project, task and timesheet detail, and — for blue events — the button to log it.

![The popover that opens when a calendar event is clicked, showing the event title, its start and end date and time, and an Add to Timesheet button.](https://klient.com/wp-content/uploads/2026/08/my-timesheets-calendar-e3-event-popover.png)

## Connecting a Calendar

The gear icon in the top right opens the **Calendar Settings** panel, which shows a card for each source.

![The Calendar Setting panel opened from the gear icon, showing an Add button and a card for the Salesforce Calendar listing the signed-in user and a status of Active.](https://klient.com/wp-content/uploads/2026/08/my-timesheets-calendar-e2-calendar-settings.png)

- **Salesforce** is always there — your Salesforce Event records, available automatically with no connection needed.
- **Google Calendar** and **Microsoft Office 365** are added through **+ Add**.

Connecting runs a standard OAuth flow: choose the provider, sign in with that provider in a popup, and grant access. You never enter your Google or Microsoft password into Klient PSA.

**One external calendar at a time.** Once Google or Outlook is connected, the + Add button is disabled — so it is Google *or* Outlook, not both.

### Toggles hide, they do not disconnect

Each card has a toggle. Turning it off hides that source's events while **preserving the connection** — useful when a personal calendar is cluttering the view. Status shows Active in green when on, Inactive in red when toggled off.

## Keeping the Connection Healthy

Three controls on each external calendar card, and knowing which to reach for saves a lot of confusion.

#### Sync Now — when events are missing

Forces an immediate retrieval. Use it when you have just added something in Google or Outlook and want it in Klient PSA straight away rather than waiting.

The **Last Sync** timestamp on the card tells you how stale the view is — "just now", "5 minutes ago", "1 hour ago".

#### Re Auth — when the status turns red with an auth error

OAuth tokens expire. When they do, the card shows an **Auth Error** and events stop appearing. A **Re Auth** button appears — click it, complete the sign-in in the popup, and the connection resumes.

"My calendar stopped working" is nearly always this. It is not a broken integration; it is an expired token.

#### Remove — permanent disconnection

Deletes the stored tokens, removes the card, and hides that calendar's events.

Importantly, it **does not delete timesheet entries you already saved**. Your logged time is real time — it does not evaporate because you disconnected the calendar it came from.

## Turning an Event Into Time

1. Click a **blue** event to open its popover.
2. Click **Add to Timesheet**.
3. The modal opens **pre-filled** from the event: the date from its start, the hours calculated from its duration, and notes from its title and description.
4. Choose the **project** — this is the one thing the calendar cannot know.
5. Adjust anything that needs adjusting, then add it.
6. Save the timesheet.

Hours are worked out automatically: a meeting from 2:00 to 3:30 pre-fills **1.5 hours**. You can override it — a meeting you left early is still your call.

![The Add to Timesheet modal pre-filled from the calendar event: Hours reads 1.00 calculated from the event duration, Date reads the event date, and Notes carries the event title, while Project and Task are left for the user to select.](https://klient.com/wp-content/uploads/2026/08/my-timesheets-calendar-e4-add-to-timesheet-modal-scaled.png)

### It will not let you double-log

Once saved, the event is **linked** to its timesheet entry and turns green, and the Add to Timesheet button disappears. The colour progression **blue → yellow → green** is the duplicate prevention: an event that already produced time cannot quietly produce it again.

### Two messages you will meet

- **"Project is required"** — you tried to add without selecting a project. Select one and retry.
- A message about not being able to save the timesheet — the week is locked, typically because it has been submitted or approved.

## What It Can and Cannot Do

Worth knowing before you connect a personal calendar.

- **It is read-only.** Klient PSA can read your events. It **cannot create, edit or delete anything** in your Google or Outlook calendar. Logging time from an event does not change the event.
- **It never sees your password.** Authentication is OAuth 2.0 — you sign in with the provider directly, and Klient PSA receives a token, not credentials.
- **The permissions are narrow.** Read access to calendar events, your email address for account matching, and your name for display on the card. Nothing else.
- **Events are not warehoused.** They are retrieved on demand when you view the calendar rather than being permanently stored in Salesforce. What *is* stored is the link between an event and the timesheet entry it produced — which is exactly what duplicate prevention needs.

An event shows yellow. What does that mean?

- It is logged and saved
- The entry has been added but the timesheet has not been saved yet
- The calendar connection has an authentication error
- The event has not been logged at all

Blue means not logged, yellow means added but unsaved, green means logged and saved. Yellow is work in progress — walk away without saving and it does not persist.

A user says their Google events have stopped appearing and the card shows a red Auth Error. What should they do?

- Click Remove and connect Google again from scratch
- Click Re Auth and complete the sign-in popup — the OAuth token has expired
- Click Sync Now to force a refresh
- Toggle the calendar off and on again

Expired tokens are the usual cause of a calendar that "stopped working". Re Auth renews access in place. Sync Now cannot help when the token is invalid, and Remove is a heavier action than the situation needs.

Removing a calendar connection also deletes the timesheet entries you created from its events.

- True
- False

False. Remove deletes the stored OAuth tokens and stops events appearing, but saved timesheet entries are untouched. Logged time is real work — it does not disappear because the calendar it came from was disconnected.

A meeting ran from 9:00 to 10:30. What does the Add to Timesheet modal pre-fill for hours?

- 1 hour, rounded down
- 1.5 hours, calculated from the event's start and end times — and you can adjust it
- Nothing; hours are always entered manually
- 2 hours, rounded up to the nearest slot

Hours come straight from the event duration, so 9:00 to 10:30 gives 1.5. It is a starting point rather than a rule — if you left early, override it. The one thing the calendar cannot infer is the project, which is why that field is required.

Which of these is true of the calendar integration? Select all that apply.

- It is read-only — it cannot create, edit or delete events in Google or Outlook
- Klient PSA never sees your Google or Microsoft password
- Events are retrieved on demand rather than permanently stored in Salesforce
- Only one external calendar can be connected at a time
- Logging time from an event updates the event in your calendar

The integration reads and never writes, authenticates through OAuth without handling your password, and stores only the link between an event and its timesheet entry — which is what prevents double-logging. Google or Outlook, not both.
