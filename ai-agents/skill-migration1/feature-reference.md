---
title: "SKILL Migration1 - Feature Reference"
type: "Feature Reference"
feature: "SKILL Migration1"
category: "AI Agents"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk2z0AA"
keywords: "data migration, PSA data migration, Salesforce data migration, migrate to Klient PSA, Certinia migration, Smartsheet migration, timesheet migration, Klient migration template, Claude Code"
---

# SKILL Migration1 - Feature Reference

> All 19 SKILL Migration1 capabilities, from the migration map and value mapping to load mode, the API budget, reconciliation and rollback.

*Feature Reference · [SKILL Migration1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk2z0AA)*

---

Feature Reference

# SKILL Migration1

Every SKILL Migration1 capability, grouped by stage of the migration: what it does, who it is for, and how to use it.

Getting Started

[1.1 Guided Nine-Stage Migration](#feature-1-1) [1.2 Supported Sources](#feature-1-2) [1.3 Migration Map](#feature-1-3)

Mapping and Decisions

[2.1 Scope Options](#feature-2-1) [2.2 Value Mapping](#feature-2-2) [2.3 People Matching](#feature-2-3) [2.4 Lookups by Name](#feature-2-4) [2.5 Decision Log and Sign-offs](#feature-2-5)

Checks and Loading

[3.1 Data Profile](#feature-3-1) [3.2 Checks Before Every Load](#feature-3-2) [3.3 Source Keys and Updates in Place](#feature-3-3) [3.4 Load Mode](#feature-3-4) [3.5 Timesheet History](#feature-3-5)

Large Volumes

[4.1 API Budget](#feature-4-1) [4.2 Timed Rehearsal](#feature-4-2) [4.3 Resume and Multi-Day Cutover](#feature-4-3)

Proof and Recovery

[5.1 Reconciliation](#feature-5-1) [5.2 Walkthrough and Sign-off](#feature-5-2) [5.3 Rollback and Prune](#feature-5-3)

---

## 1. Getting Started

### 1.1 Guided Nine-Stage Migration

A migration in nine stages, each ending with a decision you record.

#### What it does

Takes you through scope, making Klient PSA ready, extraction, mapping, checks, a sandbox pilot, a full rehearsal, the production cutover and sign-off.

#### Who it's for

Operations leaders and Salesforce admins, or a Klient consultant working beside them.

#### Why use it

Nobody has to remember the order. Claude never runs ahead of a sign-off, and every decision is written to a decision log.

#### How to Use It

1. Say *"Migrate our [tool] data into Klient"* in Claude Code.
2. Answer who is running the migration, the customer name and a short code for this migration.
3. Follow the stages Claude lists. Six of them end with a recorded sign-off: scope, mapping, pilot, rehearsal, cutover go-ahead and final sign-off.

#### Tips

- The short code (for example `SS` or `CERT`) is used on every migrated record. Never reuse one.

### 1.2 Supported Sources

Bring data from the tool you are leaving, or from the Klient migration template.

#### What it does

Reads the Klient migration template (Excel), Certinia, Smartsheet, Asana, Microsoft Project, exports from Monday, Wrike, ClickUp and Jira, daily time trackers (Harvest, Toggl, Clockify, Replicon, QuickBooks Time, Tempo), Unanet through column maps, and Excel or CSV exports from any other tool.

#### Who it's for

The person who owns the old tool's data.

#### Why use it

Several sources can feed one migration, for example plans from Smartsheet and time from Harvest.

#### How to Use It

1. Tell Claude where the data lives today.
2. Claude explains how to export it, or which API token it needs (Smartsheet and Asana).
3. Extract plans before time, so time entries find their tasks.

#### Tips

- Extracting a source again replaces what it brought before. Anything that disappeared is listed, and removed from Klient PSA only after your yes.

### 1.3 Migration Map

A one-page picture of where every column of your old tool lands in Klient PSA.

#### What it does

Draws your tool's objects and columns, the Klient PSA objects and fields, and a line for every column showing how it moves: kept as the record's key, copied with its values mapped, linked to another record, or decided per person.

#### Who it's for

Anyone deciding whether, and how, to migrate. It works before a migration starts.

#### Why use it

Everyone sees what moves and what stays behind before a single record is loaded.

![Migration map showing ChurnZero objects and columns on the left, Klient PSA objects and fields on the right, with the migration steps above](https://klient.com/wp-content/uploads/2026/11/klient-skill-migration1-migration-map-churnzero-columns-to-klient-psa-fields.png)

#### How to Use It

1. Ask *"Show me the migration from [tool]"*.
2. Click a column to see where it goes and why.
3. Read the list of columns that stay behind, with the reason for each.

#### Tips

- A source column not yet confirmed on a real account is marked with a question mark.
- Once your data is extracted, the map uses your real columns and can be checked against your sandbox.

## 2. Mapping and Decisions

### 2.1 Scope Options

Decide what to bring and how far back.

#### What it does

Walks a table of every kind of data (accounts, people, projects, plans, assignments, timesheets, expenses, billing) and recommends one of three scopes: open work only, open work plus a history window, or everything.

#### Who it's for

Operations leaders and finance.

#### Why use it

History is expensive to move. Choosing the window up front keeps the migration fast and the trends you need.

#### How to Use It

1. Count each kind of data from your old tool's own reports.
2. Pick a scope and a cutoff date.
3. Decide what happens to past invoices, billing schedules still to invoice, currency, and time still open at cutover.

#### Tips

- Past invoices are usually not recreated: your accounting system already has them.

### 2.2 Value Mapping

Every status, role and billing type in your data gets an explicit Klient PSA value.

#### What it does

Lists every distinct value in your data with its row count, beside the values your org allows, for example *"Complete (312 tasks) becomes Completed"*.

#### Who it's for

The person who knows what each value meant in the old tool.

#### Why use it

Nothing is guessed. A new value that appears later stops the build until you decide it.

#### How to Use It

1. Claude walks the values field by field.
2. Confirm or change each mapping.
3. Claude builds the load files only when every value is confirmed.

### 2.3 People Matching

Each person in your data is matched to a Klient PSA resource, or given an explicit decision.

#### What it does

Matches people by email automatically and suggests name matches for you to confirm. For everyone else you choose: create a new resource, use a placeholder (for people who left), or skip.

#### Who it's for

Resource managers and operations.

#### Why use it

Hours of people you skip are shown as a number you accept, so the totals never drift silently.

#### How to Use It

1. Claude lists the automatic matches and the suggestions.
2. Confirm each suggested match.
3. Choose create, placeholder or skip for everyone else, or set one default for a large team.

#### Tips

- People who already have a resource in production from onboarding are matched to it.

### 2.4 Lookups by Name

References to accounts, roles, billing types, projects and users are resolved against your org.

#### What it does

Finds each name your data refers to in your Klient PSA org and lists the ones that are ambiguous or missing.

#### Who it's for

Salesforce admins.

#### Why use it

An ambiguous name becomes a question for you, never a pick made on your behalf.

#### How to Use It

1. Claude lists the names it could not resolve.
2. Tell it which record each one means, or create the missing value in Klient PSA first.

### 2.5 Decision Log and Sign-offs

Every decision and every sign-off is written down with who made it.

#### What it does

Records six sign-offs (scope, mapping, pilot, rehearsal, cutover go-ahead, final) and every other decision, with the name and role of the person, in a decision log.

#### Who it's for

Project sponsors and anyone auditing the migration later.

#### Why use it

You can show exactly why the data looks the way it does, months after go-live.

#### How to Use It

1. When you approve a stage, tell Claude your name and role.
2. Ask Claude for the decision log at any time.

## 3. Checks and Loading

### 3.1 Data Profile

A list of what to clean or decide before mapping.

#### What it does

Reports names longer than Klient PSA allows (80 characters), tasks that end before they start, people without an email, and dates it cannot read.

#### Who it's for

The owner of the source data.

#### Why use it

Problems are fixed once, in the source, instead of row by row in error files.

#### How to Use It

1. Claude profiles the extracted data.
2. Clean the issues in the source tool or the export.
3. Extract again.

#### Tips

- Never edit the load files by hand. Fix the source and rebuild.

### 3.2 Checks Before Every Load

Zero blockers before anything is written to your org.

#### What it does

Checks the exact load files against your org: required values, lookups, timesheet rules such as 24 hours per day, active flows and triggers on the loaded objects, projects created by hand that the source also holds, and the API calls the load needs.

#### Who it's for

Salesforce admins.

#### Why use it

Errors are found in a report, not in your live data.

#### How to Use It

1. Claude runs the checks and lists blockers and warnings.
2. For each active flow or trigger, decide: pause it for the load, or accept it.
3. For each project that already exists in Klient PSA, decide: skip it from the source, or load it and retire the hand-made one.

#### Tips

- The checks are tied to the exact files. Any rebuild means checking again.

### 3.3 Source Keys and Updates in Place

Every migrated record remembers where it came from.

#### What it does

Stores a key made of your migration code and the source record's id (for example `SS:4821`) on each project, task, assignment and timesheet. Loads update the record with that key, or create it if it does not exist.

#### Who it's for

Salesforce admins.

#### Why use it

Running a load again never creates copies, and a rollback can find exactly what the migration created.

#### How to Use It

1. The key field is checked in Stage 2. If your org already has one (from the Klient PSA package or an earlier migration), it is reused.
2. Otherwise Claude shows what it would add (a `Klient_Migration_Id__c` text field and a `Klient_Migration` permission set) and creates them only after your yes.

### 3.4 Load Mode

Klient PSA automation is paused during a load and restored exactly afterwards.

#### What it does

Saves the current value of four Klient PSA package switches that would create records or recalculate during a load, switches them for the load, and puts back the exact previous values after.

#### Who it's for

Salesforce admins.

#### Why use it

The load does not trigger automatic records, emails or recalculations your team would have to clean up.

#### How to Use It

1. Claude turns load mode on before the load and off after it.
2. If a session ends with load mode on, the next session deals with it first.

#### Tips

- Your own flows, triggers and integrations are listed by the checks, and you decide on each.

### 3.5 Timesheet History

Daily time from your old tool becomes weekly Klient PSA timesheets.

#### What it does

Groups time entries by person, task and week (using your org's week start), and loads them in small batches that Klient PSA's timesheet automation handles safely.

#### Who it's for

Finance and operations, who rely on historical hours.

#### Why use it

Utilization and margin history survives the move, with totals reconciled at three levels.

#### How to Use It

1. Claude starts at 5 weekly rows per batch.
2. During the rehearsal it tries larger batches (up to 25) and keeps the largest size with no errors.

#### Tips

- Free-text time notes can be left out when they are not needed.

## 4. Large Volumes

### 4.1 API Budget

Every load is measured against what your org's API allowance has left today.

#### What it does

Counts the Salesforce API calls a load needs, compares them with what the org has left in its daily allowance, and keeps a 20% reserve for your other users and integrations.

#### Who it's for

Salesforce admins.

#### Why use it

A large history never locks your org out of its own API.

#### How to Use It

1. Claude sizes the timesheet load in Stage 1, in rows and API calls.
2. If it is close to the allowance, plan a temporary limit increase from Salesforce for the cutover.

### 4.2 Timed Rehearsal

The full migration, run in the sandbox exactly as production will run it.

#### What it does

Loads everything into the sandbox, measures the speed, tunes batch sizes and parallel loading, and projects the production duration from the real numbers.

#### Who it's for

Project sponsors planning the cutover weekend.

#### Why use it

You plan go-live with real durations instead of estimates.

#### How to Use It

1. Claude runs the rehearsal and reports the time each step took.
2. Review the reconciliation and walk through a sample.
3. Sign off the rehearsal.

### 4.3 Resume and Multi-Day Cutover

An interrupted load continues from where it stopped.

#### What it does

Skips everything that already succeeded. A production load that the API allowance cannot finish in one day is refused unless you accept a cutover over several days.

#### Who it's for

Salesforce admins.

#### Why use it

Interruptions cost minutes, not a restart.

#### How to Use It

1. Say *"continue the migration"* in a new session.
2. For a multi-day cutover, record the decision before the load starts.

## 5. Proof and Recovery

### 5.1 Reconciliation

Proof that what arrived in Klient PSA matches the source.

#### What it does

Compares record counts, hours at three levels, amounts and the plan hierarchy between the source and Klient PSA, project by project, and lists records Klient PSA created on its own.

#### Who it's for

Finance and project sponsors.

#### Why use it

Go-live starts with numbers everyone has already agreed on.

#### How to Use It

1. Claude reconciles after every load.
2. Review the differences it reports, with their reasons.

### 5.2 Walkthrough and Sign-off

A person checks real records in Klient PSA before every sign-off.

#### What it does

Guides you through the migrated projects as a project manager, a team member and finance.

#### Who it's for

Champions and the Adoption Committee.

#### Why use it

Problems a report cannot see are caught before production.

#### How to Use It

1. Open the projects Claude lists.
2. Check plans, assignments, time and billing.
3. Report findings. Fixes go into the source or the mapping, and the load runs again in place.

### 5.3 Rollback and Prune

Take back exactly what the migration created.

#### What it does

Previews, then deletes only records carrying your migration code. A project where your team has since added work is kept and reported. Prune removes records that no longer exist in the source.

#### Who it's for

Salesforce admins.

#### Why use it

You can undo a load without touching anything your team created in Klient PSA.

#### How to Use It

1. Ask Claude to roll back, in the sandbox or production.
2. Review the preview: records and API calls.
3. Confirm. Nothing is deleted without your explicit yes.

#### Tips

- Run prune after a new load, never before.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Guided Nine-Stage Migration | Getting Started | A migration in nine stages, each ending with a decision you record. |
| 1.2 | Supported Sources | Getting Started | Bring data from the tool you are leaving, or from the Klient migration template. |
| 1.3 | Migration Map | Getting Started | A one-page picture of where every column of your old tool lands in Klient PSA. |
| 2.1 | Scope Options | Mapping and Decisions | Decide what to bring and how far back. |
| 2.2 | Value Mapping | Mapping and Decisions | Every status, role and billing type in your data gets an explicit Klient PSA value. |
| 2.3 | People Matching | Mapping and Decisions | Each person in your data is matched to a Klient PSA resource, or given an explicit decision. |
| 2.4 | Lookups by Name | Mapping and Decisions | References to accounts, roles, billing types, projects and users are resolved against your org. |
| 2.5 | Decision Log and Sign-offs | Mapping and Decisions | Every decision and every sign-off is written down with who made it. |
| 3.1 | Data Profile | Checks and Loading | A list of what to clean or decide before mapping. |
| 3.2 | Checks Before Every Load | Checks and Loading | Zero blockers before anything is written to your org. |
| 3.3 | Source Keys and Updates in Place | Checks and Loading | Every migrated record remembers where it came from. |
| 3.4 | Load Mode | Checks and Loading | Klient PSA automation is paused during a load and restored exactly afterwards. |
| 3.5 | Timesheet History | Checks and Loading | Daily time from your old tool becomes weekly Klient PSA timesheets. |
| 4.1 | API Budget | Large Volumes | Every load is measured against what your org's API allowance has left today. |
| 4.2 | Timed Rehearsal | Large Volumes | The full migration, run in the sandbox exactly as production will run it. |
| 4.3 | Resume and Multi-Day Cutover | Large Volumes | An interrupted load continues from where it stopped. |
| 5.1 | Reconciliation | Proof and Recovery | Proof that what arrived in Klient PSA matches the source. |
| 5.2 | Walkthrough and Sign-off | Proof and Recovery | A person checks real records in Klient PSA before every sign-off. |
| 5.3 | Rollback and Prune | Proof and Recovery | Take back exactly what the migration created. |

**Total Features: 19**
