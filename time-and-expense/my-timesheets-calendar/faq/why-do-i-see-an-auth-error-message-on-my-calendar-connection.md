---
title: "Why do I see an Auth Error message on my calendar connection?"
type: "FAQ"
feature: "My Timesheets Calendar"
category: "Time & Expense"
published: "2026-11-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tVZKAY"
keywords: "auth error, authentication error, oauth error, re-authenticate, calendar connection error, calendar notification, missing calendar items, calendar events not showing, Outlook events not showing, Google events not showing, Microsoft calendar, re-authentication notification"
---

# Why do I see an Auth Error message on my calendar connection?

> Auth Error appears when your Google or Outlook access token expires or becomes invalid.

*FAQ · [My Timesheets Calendar](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008tVZKAY)*

---

## Question

Why do I see an Auth Error message on my calendar connection?

## Answer

Auth Error appears when your Google or Outlook access token expires or becomes invalid. Auth Error only shows on the calendar card in Calendar Setting (the gear icon at the top of the Calendar panel on My Timesheets). Klient PSA does not send a notification or email when a calendar connection needs re-authenticating, so the usual first sign is that your Google or Outlook events stop appearing on the My Timesheets calendar. When that happens, open Calendar Setting and check the status on the card. Your events are read live from your calendar provider and are not stored in Salesforce, so once you re-authenticate, events from earlier weeks appear again. While the card shows Auth Error, a Re Auth button takes the place of Sync Now on that card. Click Re Auth to re-authenticate with your calendar provider. This re-establishes the connection without losing your calendar settings or past timesheet entries.

Question: Why do I see an Auth Error message on my calendar connection? Answer: Auth Error appears when your Google or Outlook access token expires or becomes invalid. Auth Error only shows on the calendar card in Calendar Setting (the gear icon at the top of the Calendar panel on My Timesheets). Klient PSA does not send a notification or email when a calendar connection needs re-authenticating, so the usual first sign is that your Google or Outlook events stop appearing on the My Timesheets calendar. When that happens, open Calendar Setting and check the status on the card. Your events are read live from your calendar provider and are not stored in Salesforce, so once you re-authenticate, events from earlier weeks appear again. While the card shows Auth Error, a Re Auth button takes the place of Sync Now on that card. Click Re Auth to re-authenticate with your calendar provider. This re-establishes the connection without losing your calendar settings or past timesheet entries.
