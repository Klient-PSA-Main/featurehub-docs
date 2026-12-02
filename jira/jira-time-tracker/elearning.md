---
title: "Jira Time Tracker - eLearning"
type: "eLearning"
feature: "Jira Time Tracker"
category: "Jira"
published: "2026-05-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AC4jKAG"
keywords: "jira time tracker training, klient psa jira elearning, jira time tracker course, log time jira training, jira timesheet tutorial course"
---

# Jira Time Tracker - eLearning

> Interactive course on Jira Time Tracker: device-flow connection and token refresh, logging time from a Jira issue with automatic issue attachment, the weekly timesheet and hours summary, approval and holiday badges, and 

*eLearning · [Jira Time Tracker](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AC4jKAG)*

---

Jira Time Tracker puts Klient PSA time entry inside Jira. You log time against the issue you are actually working on, and it lands in Klient PSA with the Jira issue attached — so the billing record and the engineering record point at each other without anyone copying references by hand.

It carries a full weekly timesheet too, so you can review, correct and submit your week without leaving Jira.

## In this course you'll learn

- How the connection to Salesforce works, and why you only authenticate once
- How to log time from an issue, and what gets attached automatically
- How to read your week and the hours summary
- What each approval badge means, and which entries you cannot edit
- How to submit, recall, and disconnect properly

## Getting Connected

There are two layers here, and knowing which is which explains almost every connection problem.

![The Salesforce connection setup form inside the Jira issue panel, with fields for organization URL, client ID and client secret.](https://klient.com/wp-content/uploads/2026/05/jira-time-tracker-q1-credential-entry-screen.png)

#### Org credentials — set once, shared by everyone

An administrator creates a Salesforce **Connected App** and the org URL, Client ID and Client Secret are stored once for the whole Jira instance.

These are shared. One person entering them correctly sets it up for the entire team.

#### Your own session — per user

Each user authenticates individually using **OAuth 2.0 Device Flow**: the app shows a short-lived verification code and a URL, you enter the code in Salesforce to grant access, and the app exchanges it for tokens.

Device flow is used because embedded panels like Jira cannot run a normal browser redirect. Your access and refresh tokens are stored separately from the shared org credentials.

#### Why you rarely see this again

**Automatic token refresh** renews your access token in the background when it expires, so the connection stays alive without you re-authenticating.

And when your session does eventually need renewing, **auto-initiate device flow** notices the org credentials already exist and jumps you straight to the verification step — you never re-enter the org details.

## Logging Time From an Issue

The Log Time form is deliberately short. Only two things are actually required.

![The Klient PSA Time Tracker Log Time form inside a Jira issue with a project selected, the optional task dropdown, the date set to today, the hours field and the Log Hours button.](https://klient.com/wp-content/uploads/2026/05/jira-time-tracker-q2-log-time-form-filled.png)

- **Project** — required. A searchable list of open, non-archived Klient PSA projects you have access to. Type to filter.
- **Task** — optional. Tasks in the selected project that are open for time entry. **Leave it blank and the time logs at project level**, which is a legitimate choice, not an incomplete entry.
- **Role** — optional, and only appears when the project has roles configured. Use it when you bill under a specific role.
- **Date** — defaults to today, and can be changed for retroactive entries.
- **Hours** — decimals, so **1.5** means one hour thirty.
- **Notes** — optional free text, visible on the entry card and in Klient PSA reports. Worth writing when the time will end up in a client-facing bill.

![The complete Log Time form showing every field including the optional Role dropdown and the Notes text area.](https://klient.com/wp-content/uploads/2026/05/jira-time-tracker-f1-log-time-full-form.png)

### Two things happen without you doing anything

**The Jira issue is attached automatically.** Every entry logged from an issue captures that issue's key, summary, URL and internal ID and stores them with the time entry in Klient PSA. That is what creates the link between the billing record and the engineering work.

**A linked task pre-fills the form.** If a Klient PSA task has been linked to the Jira issue via its Jira Task ID field, the project and task fields fill themselves in. When that happens, logging time is just hours and submit.

## Your Week Inside Jira

The **My Timesheet** tab in the panel shows a full weekly view — a 7-day navigation bar across the top, and every entry for the selected week below. Click any day to jump to its week.

![The My Timesheet view inside Jira showing time entry cards with project names, Jira issue keys, billable and approval status badges, and the hours summary panel.](https://klient.com/wp-content/uploads/2026/05/jira-time-tracker-s2-timesheet-weekly-entries-Wrapped.png)

### The hours summary

A banner at the top aggregates the week into three numbers: **total**, **billable** and **non-billable** hours. That is your quick check on whether the week is both complete and billable enough, without opening Klient PSA.

### Entry cards

Each entry is a card showing the project, task, Jira issue reference, billable status, approval status, notes, and its action buttons. Entries logged from a Jira issue display the issue key and summary directly on the card — so an audit of "what did I actually bill this client for" is readable at a glance.

### Correcting entries

- **Edit** opens a modal with the entry's current values — change hours, notes or billable status, and it saves straight back to Klient PSA.
- **Delete** removes an entry permanently, after a confirmation step.

Both work without leaving Jira, which is the point of the panel.

## Badges — What You Are Looking At

Two kinds of badge appear on entries, and they mean different things.

### Approval status

Every entry carries a colour-coded approval badge:

- **Saved** — grey. Recorded but not yet sent for approval.
- **Submitted** — blue. With your manager, awaiting a decision.
- **Approved** — green. Done.
- **Rejected** — red. Needs your attention.
- **Recalled** — orange. You withdrew it before approval.
- **Re-submitted** — orange. Sent back after a correction.

### Holiday and PTO

Holiday entries show a **purple** badge and PTO entries a **cyan** one. These are generated for you rather than logged by you, and they are **read-only** — no Edit or Delete buttons appear on them.

So if an entry has no action buttons, it is not a bug: it is holiday or PTO, and it is managed outside this panel.

## Submitting, Recalling, Disconnecting

### Submit

Submitting the week moves every **Saved** entry to **Submitted** and routes them for manager approval in Klient PSA. Review the week in the My Timesheet tab first — the hours summary is the fastest sanity check.

### Recall

**Recall** withdraws a submitted timesheet before it has been approved, returning the entries to an editable state so you can correct and resubmit.

One caveat worth knowing: the Recall button only appears if your organization has enabled the recall feature. If you cannot see it, that is a configuration decision, not a missing capability in the app.

![The Salesforce Setup Connected App configuration showing the OAuth settings, the selected scopes and the Device Flow checkbox enabled.](https://klient.com/wp-content/uploads/2026/05/jira-time-tracker-a1-connected-app-oauth.png)

### Two very different disconnects

#### Disconnect User — affects only you

Clears your own access and refresh tokens while leaving the shared org credentials intact. Everyone else keeps working.

This is the right tool for switching Salesforce accounts or fixing a problem with your own session.

#### Disconnect from App — affects everyone

A full reset: it removes the org URL, Client ID, Client Secret *and* every user's tokens. **Every user in the Jira instance will have to authenticate again**, and someone will have to re-enter the org credentials.

Reserve it for genuinely switching to a different Salesforce org. Reaching for it to fix one person's login is the classic mistake here — that is what Disconnect User is for.

Your Salesforce session has expired. What do you have to re-enter?

- The org URL, Client ID and Client Secret, then the verification code
- Just the verification code — the app detects the saved org credentials and jumps straight to device-flow verification
- Nothing; sessions never expire
- Your Salesforce username and password in the Jira panel

Org credentials are stored once for the whole Jira instance; only your personal tokens expire. Auto-initiate device flow spots the existing org settings and takes you directly to verification. (The app never asks for your Salesforce password — that is the point of device flow.)

One user cannot authenticate and asks you to fix it. Which action is appropriate?

- Disconnect from App, so everything is cleanly reset
- Disconnect User — it clears only that person's tokens and leaves everyone else connected
- Delete and recreate the Salesforce Connected App
- Ask them to submit their timesheet first

Disconnect User clears one person's access and refresh tokens while preserving the shared org credentials. Disconnect from App wipes the org credentials and *every* user's session, forcing the whole team to re-authenticate — far too blunt for a single login problem.

You must select a task before you can log time from a Jira issue.

- True
- False

False. Project is required; task is optional. Leaving the task blank logs the time at project level, which is a valid choice. Role is also optional and only appears when the project has roles configured.

An entry on your timesheet has a purple badge and no Edit or Delete buttons. What is it?

- A rejected entry awaiting correction
- A Holiday entry — system-generated and read-only
- An entry that has already been approved
- An entry logged by a different user

Holiday entries carry a purple badge and PTO entries a cyan one. Both are generated for you and are read-only, which is why no action buttons appear. Approval states use their own colours — rejected is red, approved green.

What is captured automatically when you log time from a Jira issue? Select all that apply.

- The Jira issue key and summary
- The issue URL and its internal ID
- The project and task, if a Klient PSA task is linked to that issue
- The number of hours you worked
- A billing narrative for the client

The issue key, summary, URL and internal ID attach to every entry logged from an issue, creating the link between engineering work and the billing record — and a task linked via its Jira Task ID pre-fills project and task. Hours and notes are still yours to enter.
