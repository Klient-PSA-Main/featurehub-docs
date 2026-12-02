---
title: "TIMEY1 - AI Timesheet Assistant - Release Notes - Baseline"
type: "Release Notes"
feature: "TIMEY1"
category: "AI Agents"
published: "2026-08-07"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATTlKAO"
keywords: "Salesforce Timesheet, AI Timesheet Assistant"
---

# TIMEY1 - AI Timesheet Assistant - Release Notes - Baseline

> TIMEY1 is now available, an AI timesheet assistant built into Klient PSA on Salesforce Agentforce. It drafts your whole week from your Klient PSA schedule, your connected calendar and time you have already logged, labell

*Release Notes · [TIMEY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ATTlKAO)*

---

Release Baseline — New

# TIMEY1

Your AI timesheet assistant in Klient PSA — draft your whole week in one step, then review and submit.

#### What's New

TIMEY1 is now available — an AI timesheet assistant built into Klient PSA. Instead of rebuilding your week from memory on Friday, you ask TIMEY1 to fill your timesheet and it drafts one from your schedule, your calendar, and time you have already logged. Nothing saves until you review it and confirm.

### Key Capabilities

- **Draft your whole week in one step** — TIMEY1 consolidates your schedule, your calendar, and your already-logged time into a single weekly preview, with every row labelled by where it came from.
- **Turn meetings into time entries** — meetings from your connected calendar are matched to the right project and task automatically, and TIMEY1 remembers it when you correct a match.
- **Log, fix, and submit by chatting** — log hours on any day, adjust any row by its number, ask about your hours and utilization, and submit for approval without leaving the conversation.
- **Works in English and French** — TIMEY1 detects the language of each message and replies in the same one.

![TIMEY1 chat showing a weekly timesheet draft with logged, scheduled and calendar rows across day columns, an unmatched calendar event listed separately, and a total split into new and existing hours](https://klient.com/wp-content/uploads/2026/08/timey1-fill-my-timesheet-week-draft.png)

#### Access

Open the TIMEY1 chat where your administrator placed it — your Home page, the utility bar, an app page, or a record page — and say **"Fill my timesheet"**, or use one of the four starter buttons. TIMEY1 works on the current week unless you name a different one.

#### 🚨 Upgrade Considerations 🚨

- **Install Klient PSA first** — TIMEY1 depends on it, and the wrong order fails with dependency errors.
- **Assign the permission set additively.TIMEY Agent Permissions** grants agent and Apex access only, so it must sit alongside a user's existing Klient PSA permission sets, never replace them.
- **Enable Agentforce and activate the agent.** TIMEY1 consumes Salesforce Flex Credits when it runs.
- **Calendar features reuse your existing Klient PSA calendar connection** — nothing TIMEY-specific to configure. Without one, TIMEY1 still drafts from your schedule.
- **No data model changes.** TIMEY1 adds no custom objects or fields, and installing it leaves time already logged untouched.

*Release Baseline — August 2026*
