---
title: "TIMEY1 - What data sources does TIMEY1 use to fill my timesheet?"
type: "FAQ"
feature: "TIMEY1"
category: "AI Agents"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATn7KAG"
keywords: "Salesforce Timesheet, AI Timesheet Assistant"
---

# TIMEY1 - What data sources does TIMEY1 use to fill my timesheet?

> Timey draws from three sources: your Klient PSA schedule, your connected Google or Outlook calendar, and time you've already logged.

*FAQ · [TIMEY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATn7KAG)*

---

## Question

What data sources does TIMEY1 use to fill my timesheet?

## Answer

TIMEY1 draws from three places already in Salesforce: your Klient PSA schedule (planned hours), your connected Google or Outlook calendar (meetings), and time you've already logged. It consolidates all three into one draft you review before saving. TIMEY1 does not scan email or Slack.

TIMEY1 draws from three places already in Salesforce:

- **Your Klient PSA schedule** — the planned hours on your task assignments.
- **Your calendar** — meetings from the Google or Outlook calendar connected through Klient PSA, plus your standard Salesforce Events.
- **Time you have already logged** — your existing timesheet entries.

It consolidates all three into one draft you review before anything is saved, and the draft's **Source** column tells you which of the three each row came from.

Salesforce Events are read whether or not you have connected an external calendar, so some calendar capability works even with no Google or Outlook connection. With no calendar at all, TIMEY1 still drafts from your schedule and your prior logged time.

**Your personal rules shape the draft as it is built.** If you have taught TIMEY1 rules — skip your lunch meetings, never log anything on Fridays, put standups on a set task — they are applied while the draft is put together, not afterwards, and the reply says what they did, for example *Skipped by your rules: Gym (Mon, Wed)*.

TIMEY1 does not scan email or Slack.
