---
title: "SKILL Migration1: PSA Data Migration into Klient PSA, Rehearsed Before It Goes Live"
type: "Feature Spotlight"
feature: "SKILL Migration1"
category: "AI Agents"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk9R0AQ"
keywords: "data migration, PSA data migration, Salesforce data migration, migrate to Klient PSA, Certinia migration, Smartsheet migration, timesheet migration, Klient migration template, Claude Code"
---

# SKILL Migration1: PSA Data Migration into Klient PSA, Rehearsed Before It Goes Live

> SKILL Migration1 is a guided data migration skill for Klient PSA, designed for operations leaders, PMOs and Salesforce admins who need to move years of projects, plans, people and timesheets out of another tool without l

*Feature Spotlight · [SKILL Migration1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk9R0AQ)*

---

Klient Feature Spotlight

# SKILL Migration1: PSA Data Migration into Klient PSA, Rehearsed Before It Goes Live

A guided data migration for Salesforce teams moving projects, plans, people and timesheets from Certinia, Smartsheet, Asana or a spreadsheet into Klient PSA.

Published on November 19, 2026

SKILL Migration1 is a guided data migration skill for Klient PSA, designed for operations leaders, PMOs and Salesforce admins who need to move years of projects, plans, people and timesheets out of another tool without losing a single record or a single hour.

A migration is a hundred small decisions that look like one export. Your old tool says "Done" where Klient PSA says "Completed". Contractors who left last year still carry the hours behind last year's margins. Two projects have a task called "Design". When those decisions are made silently, nobody trusts the numbers on go-live day.

SKILL Migration1 turns them into a conversation in Claude Code. It reads where your data lives, asks each decision once with the row count beside it, records your answer, rehearses everything in your Salesforce sandbox and loads production only after you sign off.

## How SKILL Migration1 Moves Your Data into Klient PSA

You describe where your data is today. The skill extracts it, maps every column to a Klient PSA field, checks it against your org and loads it in the order Klient PSA needs, with a reconciliation after every load.

### See the Migration Map Before You Move

Ask "show me the migration from Smartsheet" and the skill draws a one-page map: every column of the source tool, the Klient PSA field it lands in, and what stays behind. Click any column to see what happens to it on the way.

### Every Record Remembers Where It Came From

Each migrated project, task, assignment and timesheet carries a key back to its source record. Running the load again updates the same records instead of creating copies, and a rollback removes exactly what the migration created, never the work your team added in Klient PSA.

### A Sandbox Pilot, a Rehearsal, Then Production

The migration follows the same path for every customer:

1. **Scope**: decide what to bring and how far back: open work only, open work plus a history window, or everything.
2. **Map and decide**: confirm how each status, role and billing type maps, and who each person is in Klient PSA.
3. **Pilot**: load one to three real projects into your sandbox and check them as a project manager, a team member and finance.
4. **Rehearse**: run the whole migration in the sandbox, timed, so you know exactly how long the cutover takes.
5. **Go live**: load production on the day you choose, reconcile the totals, and sign off.

## Benefits of a Guided Data Migration for PSA Teams on Salesforce

#### Numbers You Can Defend

Every load ends with a reconciliation of record counts, hours and amounts, from the source tool to Klient PSA, project by project. Hours of people you chose not to migrate are shown as a number you sign off.

#### Nothing Reaches Production Untested

Your live Klient PSA is only loaded after the sandbox pilot, the full rehearsal and your go-ahead are recorded. The skill refuses a production load without them.

#### Large Histories Without Surprises

Before each load the skill counts the Salesforce API calls it needs against what your org has left today and keeps a reserve for your other users. Years of timesheets come in on a schedule you can plan.

## How Operations Teams Migrate to Klient PSA with SKILL Migration1

A professional services firm is moving from Smartsheet plans and Harvest timesheets to Klient PSA, with two years of history to keep.

#### The Traditional Workflow

A spreadsheet-driven import, one object at a time:

1. Export every sheet and time report to CSV.
2. Rebuild columns by hand to match Salesforce field names.
3. Look up record Ids with VLOOKUP to link tasks to projects.
4. Load with Data Loader and fix the error files row by row.
5. Discover duplicates and missing hours after go-live.

Weeks of manual work, and no way to prove the totals match.

#### With SKILL Migration1

One guided conversation:

1. Say where the data is and confirm the mapping decisions.
2. Check the pilot and the timed rehearsal in your sandbox.
3. Approve the cutover and read the reconciliation.

Every decision recorded, every total reconciled, and a clean way back if something looks wrong.

### What Changes for Your Team

Your team starts working in Klient PSA with its real projects and its real history, instead of an empty system and a spreadsheet of what used to be.

Your Champions onboard and train in production while the migration is rehearsed in the sandbox, so both move forward at the same time.

On go-live day, the old tool becomes read-only and every number in Klient PSA has already been checked twice: once in the sandbox, once in production.

### Screenshots

![Animation of Certinia, Smartsheet, Asana and other tools draining through SKILL Migration1 into Klient PSA projects, time and billing](https://klient.com/wp-content/uploads/2026/11/klient-skill-migration1-data-draining-from-old-tools-into-klient-psa.gif)

Data from the tools you are leaving flows through SKILL Migration1 into Klient PSA.

![Certinia, Smartsheet, Asana, Microsoft Project and Excel flowing into Klient PSA projects, tasks, assignments and timesheets](https://klient.com/wp-content/uploads/2026/11/klient-skill-migration1-old-tools-flowing-into-klient-psa-objects.png)

One migration path for every tool you are leaving.

![Migration map showing ChurnZero objects and columns on the left, Klient PSA objects and fields on the right, with the migration steps above](https://klient.com/wp-content/uploads/2026/11/klient-skill-migration1-migration-map-churnzero-columns-to-klient-psa-fields.png)

The migration map: every source column and the Klient PSA field it lands in.

### Related Documentation

- [SKILL Migration1 - Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk4b0AA)
- [SKILL Migration1 - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk2z0AA)
- [SKILL Migration1 - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk1N0AQ)

SKILL Migration1 Feature Spotlight, Klient PSA
