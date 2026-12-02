# SKILL Migration1

**Category:** AI Agents · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=SKILL%20Migration1)

> SKILL Migration1 is a guided data migration skill for Klient PSA, designed for operations leaders, PMOs and Salesforce admins who need to move years of projects, plans, people and timesheets out of another tool without l

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 3 |
| [FAQ](#faq) | 7 |

## Feature Spotlight

- [SKILL Migration1: PSA Data Migration into Klient PSA, Rehearsed Before It Goes Live](feature-spotlight.md) — SKILL Migration1 is a guided data migration skill for Klient PSA, designed for operations leaders, PMOs and Salesforce admins who need to move years of projects

## Quick Start Guide

- [SKILL Migration1 - Quick Start Guide](quick-start.md) — Start a migration into Klient PSA in Claude Code, see the migration map, decide what comes over, check the sandbox pilot and go live.

## Feature Reference

- [SKILL Migration1 - Feature Reference](feature-reference.md) — All 19 SKILL Migration1 capabilities, from the migration map and value mapping to load mode, the API budget, reconciliation and rollback.

## Admin Guide

- [SKILL Migration1 - Admin Guide](admin-guide.md) — Install Python and the Salesforce CLI, add SKILL Migration1 to Claude Code, and prepare the sandbox, the loading user, the Migration Id field and the API allowa

## Release Notes

- [SKILL Migration1 - Sandbox and Production Procedure - Release Notes - 1.1.1](release-notes/skill-migration1-sandbox-and-production-procedure-release-notes-1-1-1.md) — The migration now follows the Klient implementation path: your team onboards in production, the sandbox is refreshed from production before the pilot, and the c
- [SKILL Migration1 - Migration Map - Release Notes - 1.1.0](release-notes/skill-migration1-migration-map-release-notes-1-1-0.md) — You can now ask "show me the migration from Smartsheet", or any other tool, and get a one-page map of every source column and the Klient PSA field it lands in, 
- [SKILL Migration1 - Data Migration into Klient PSA - Release Notes - 1.0.0](release-notes/skill-migration1-data-migration-into-klient-psa-release-notes-1-0-0.md) — Move projects, plans, people, assignments, timesheets and expenses from the tool you are leaving into Klient PSA, with a guided migration in Claude Code that re

## FAQ

- [Can I undo a migration made with SKILL Migration1?](faq/can-i-undo-a-migration-made-with-skill-migration1.md) — Yes. A rollback first shows a preview of the records and API calls, then deletes, after your explicit yes, only records carrying this migration's key. Anything 
- [How long does SKILL Migration1 take to migrate a large history?](faq/how-long-does-skill-migration1-take-to-migrate-a-large-history.md) — The timed rehearsal in your sandbox measures it, and the cutover plan uses those real durations. Timesheets drive the time: each API call writes 5 to 25 weekly 
- [What do I need installed to use SKILL Migration1?](faq/what-do-i-need-installed-to-use-skill-migration1.md) — Claude Code, Python 3.9 or later, and the Salesforce CLI logged in to your Klient PSA sandbox and production. Every read and write goes through the Salesforce C
- [What does SKILL Migration1 add to our Salesforce org?](faq/what-does-skill-migration1-add-to-our-salesforce-org.md) — At most a Migration Id text field (Klient_Migration_Id__c, External ID, unique) on the migrated objects that have no key field yet, and a Klient_Migration permi
- [Which tools can I migrate from with SKILL Migration1?](faq/which-tools-can-i-migrate-from-with-skill-migration1.md) — Certinia, Smartsheet, Asana, Microsoft Project, Monday, Wrike, ClickUp, Jira, Unanet, daily time trackers (Harvest, Toggl, Clockify, Replicon, QuickBooks Time, 
- [Why rehearse the migration in a sandbox when we onboard in production?](faq/why-rehearse-the-migration-in-a-sandbox-when-we-onboard-in-production.md) — Your team learns and works in production; your data is rehearsed in the sandbox first, so what reaches production is already checked. Refresh the sandbox from p
- [Will anything change in my live Klient PSA before I approve the migration?](faq/will-anything-change-in-my-live-klient-psa-before-i-approve-the-migrat.md) — No. SKILL Migration1 loads production only after the sandbox pilot and the full rehearsal are signed off and you give the cutover go-ahead. It refuses a product
