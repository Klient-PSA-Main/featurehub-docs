# Jira Time Tracker

**Category:** Jira · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Jira%20Time%20Tracker)

> The Klient PSA Time Tracker for Jira lets consulting teams log time directly from Jira issues to Salesforce PSA — with live project data and Jira context captured automatically.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [eLearning](#elearning) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 5 |
| [FAQ](#faq) | 10 |

## Feature Spotlight

- [Jira Time Tracker](feature-spotlight.md) — The Klient PSA Time Tracker for Jira lets consulting teams log time directly from Jira issues to Salesforce PSA — with live project data and Jira context captur

## Quick Start Guide

- [Jira Time Tracker - Quick Start](quick-start.md) — Start logging time to Klient PSA directly from Jira issues in minutes — connect to Salesforce, log your first entry, and manage your weekly timesheet.

## eLearning

- [Jira Time Tracker - eLearning](elearning.md) — Interactive course on Jira Time Tracker: device-flow connection and token refresh, logging time from a Jira issue with automatic issue attachment, the weekly ti

## Feature Reference

- [Jira Time Tracker - Feature Reference](feature-reference.md) — Complete reference for all Jira Time Tracker capabilities — log time, manage timesheets, handle authentication, and control connections from within Jira issues.

## Admin Guide

- [Jira Time Tracker - Admin Guide](admin-guide.md) — Setup guide for Salesforce administrators — create the Connected App, configure OAuth Device Flow, deploy the Forge app, and assign Klient PSA licenses to users

## Release Notes

- [Jira Time Tracker - Pre-Selection Skip Reasons - Release Notes - 51.11](release-notes/jira-time-tracker-pre-selection-skip-reasons-release-notes-51-11.md) — When a Jira issue's default Klient project or task can't be used, the Log Time form now names the record and explains why instead of silently skipping it.
- [Jira Time Tracker - Edit Project & Task on Timecards - Release Notes - 51.9](release-notes/jira-time-tracker-edit-project-and-task-on-timecards-release-notes-51.md) — In the Jira Time Tracker you can now edit the Project and Task on saved (pre-submit) and rejected timecards, instead of deleting and re-creating the entry.
- [Jira Time Tracker - Default Project & Task Pre-Selection - Release Notes - 51.9](release-notes/jira-time-tracker-default-project-and-task-pre-selection-release-notes.md) — Jira issues can now carry a default Klient Project and Task, so the Log Time form pre-fills the right project and task automatically.
- [🔥 Jira Time Tracker - Multiple Project Roles Support - Release Notes - 51.7](release-notes/jira-time-tracker-multiple-project-roles-support-release-notes-51-7.md)
- [Jira Time Tracker - Release Notes - Baseline](release-notes/jira-time-tracker-release-notes-baseline.md) — Introducing the Klient PSA Time Tracker for Jira — log time and manage timesheets directly from Jira issues, connected to Salesforce in real time.

## FAQ

- [Can I edit or delete a Holiday or PTO entry?](faq/can-i-edit-or-delete-a-holiday-or-pto-entry.md) — No — Holiday (purple) and PTO (cyan) entries are system-managed and read-only. Contact your administrator to correct them in Klient PSA if needed.
- [Can I log time without selecting a task?](faq/can-i-log-time-without-selecting-a-task.md) — Yes — the Task field is optional. Leaving it blank logs time at the project level, suitable for general or administrative project work.
- [Do I need to reconnect every time I open Jira?](faq/do-i-need-to-reconnect-every-time-i-open-jira.md) — No — after the initial setup, your session persists and refreshes automatically. Re-verification is only needed after a manual disconnect or credential reset.
- [Does the app automatically attach the Jira issue to my time entry?](faq/does-the-app-automatically-attach-the-jira-issue-to-my-time-entry.md) — Yes — the Jira issue key, summary, link, and ID are automatically captured and stored with every time entry. No manual input needed.
- [What do I need before I can use the Jira Time Tracker?](faq/what-do-i-need-before-i-can-use-the-jira-time-tracker.md) — You need the Forge app installed in Jira, a Salesforce Connected App with Device Flow configured, and an active Klient PSA license.
- [What do the colored badges on timesheet entries mean?](faq/what-do-the-colored-badges-on-timesheet-entries-mean.md) — Gray=Saved, Blue=Submitted, Green=Approved, Red=Rejected, Orange=Recalled/Re-submitted, Purple=Holiday (read-only), Cyan=PTO (read-only).
- [Why are my project and task dropdowns empty?](faq/why-are-my-project-and-task-dropdowns-empty.md) — Projects are filtered out when Close Time Entry is enabled or the project is archived. Tasks are filtered when their own Close Time Entry is enabled. Verify you
- [Why are the Project and Task fields already filled in and grayed out?](faq/why-are-the-project-and-task-fields-already-filled-in-and-grayed-out.md) — The Jira issue is linked to a Klient PSA task, so fields pre-fill automatically. Use the Change Linked Task toggle to override if needed.
- [Why do I need to enter a verification code in Salesforce?](faq/why-do-i-need-to-enter-a-verification-code-in-salesforce.md) — Because the app runs inside a Jira panel and cannot use standard browser redirects, it uses a code-based verification you complete once in Salesforce.
- [Why don't I see a Role dropdown in the Log Time form?](faq/why-don-t-i-see-a-role-dropdown-in-the-log-time-form.md) — The Role dropdown only appears when the selected project has resource roles configured in Klient PSA. If it's missing, the project doesn't use role-based billin
