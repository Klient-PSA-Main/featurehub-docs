---
title: "Project Closure - Admin Guide"
type: "Admin Guide"
feature: "Project Closure"
category: "Project Management"
published: "2026-09-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMJlKAO"
keywords: "project closure setup, close project permission, quick action layout, klient all apex classes, ProjectClosureBatch, klient log, sync row limit, align task limit, batch chain, atomicity"
---

# Project Closure - Admin Guide

> Set up Klient PSA Project Closure: add the Close Project action to your layout, grant Apex access, and understand the volume thresholds, the background job chain, and how a failed cleanup phase is reported.

*Admin Guide · [Project Closure](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMJlKAO)*

---

Admin Guide

# Project Closure

What an administrator needs to set up Project Closure, and what to expect when it runs on a large project.

## Setup

### 1. Add the Close Project action to the layout

The **Close Project** quick action ships on the packaged Klient Project layout. **Orgs using a customized Project layout must add it manually:**

1. Setup → Object Manager → **Klient Project**
2. Page Layouts → your layout
3. **Mobile & Lightning Actions** → drag **Close Project** into the Salesforce Mobile and Lightning Experience Actions section
4. Save

If users report the button is missing after upgrading to 51.12, this is almost always the cause. Note that even where it is present, it sits in the action *overflow* menu rather than the visible action bar.

![The Salesforce Setup Page Layouts list for the Klient Project object, where the Close Project action is added to the layout](https://klient.com/wp-content/uploads/2026/09/project-closure-layout-setup-scaled.png)

### 2. Grant Apex access

Closure runs through Apex. Users who close projects need the **Klient All Apex Classes and VF pages** permission set, which grants access to the closure classes.

### 3. Confirm field access

Closure writes four fields on the Klient Project. The closer needs edit access to all four:

- **Archived**
- **Project Status**
- **Completion Date**
- **Close Time Entry**

Field-level security is enforced — a user without access to these fields cannot close a project.

### 4. No new objects or fields

Project Closure introduces no custom objects and no custom fields. It writes to existing Klient Project fields and cleans up existing assignment and schedule records.

## The status list

**Close the project as** is populated from the org's own **Project Status** picklist, and the server validates the submitted value against currently active values. There is no separate configuration for it — whatever you add to or retire from that picklist is what closers see.

## What runs synchronously and what does not

This is the single most useful thing to understand before closing anything large.

- **The close itself is always synchronous.** Archived, Project Status, Completion Date and Close Time Entry are written in the closer's own transaction, at any project size. The project is closed the moment they confirm
- **Align is always synchronous.** It is never handed to a background job — which is precisely why it has to be *blocked* on large projects rather than deferred
- **Only the cleanup can go asynchronous** — assignment close or delete, both schedule purges, and the optional task cancel. On a small project these also run inline; past the thresholds below, the whole chain is handed to `ProjectClosureBatch`

## How the offload decision is made

Closure is offloaded if **any one** of these is true. They are not a single ceiling.

| Check | Limit | Applies to |
| --- | --- | --- |
| Per-dimension row limit | **8,000** | Open task assignments · open project assignments · future *project*-assignment schedule rows · open future tasks — each counted on its own |
| Purge batch threshold | **9,000** | Future *task*-assignment schedule rows specifically |
| Combined DML budget | **8,000** | The **sum** of all the dimensions above |
| Timesheet-split read | **8,000** | Splits after the cutoff, when the logged-hours exclusion has to run |

### The combined budget is the one that surprises people

A project can sit comfortably under every individual limit and still be offloaded, because the synchronous path writes every dimension in **one** transaction. The measured case: 5,500 open assignments plus 5,500 future schedule rows passes every per-dimension check and then fails on *"Too many DML rows: 10001"*. That exception cannot be caught, so the closure has to decline the synchronous path before it starts.

The budget sits deliberately below Apex's 10,000 ceiling. The headroom absorbs what the counting queries cannot see: the archive write itself, boundary-week trims, rows the managed triggers write during deletes, and schedule rows cascaded by master-detail deletes.

### Align has its own, lower limit

Align must complete in one transaction, so it is disabled — not deferred — above **5,000 tasks** or **8,000 task-schedule rows**. The page explains which limit was hit and directs the closer to Close or Delete. If your teams routinely need to align very large projects, do it through the standalone *Align Schedule with Logged Hours* screen before closing.

### A limit you will not meet

The code also caps **5 large projects per transaction** handing work to background cleanup. It is not reachable from the product: closing one project dispatches exactly one batch, and there is no bulk-close screen. It is self-imposed rather than a platform rule — Salesforce does not reject the sixth `executeBatch`. It is *not* a cap on how much one closure can clean up; that chain runs as many phases as the project needs.

## Atomicity — read this before closing a large project

**A small project closes atomically.** The whole operation runs under one savepoint. If any part fails, everything rolls back and the project is untouched.

**A large project does not, and cannot.** The cleanup runs as a batch and each of its chunks — **2,000 records at a time** — is a separate transaction the savepoint cannot reach. No savepoint can fix that; the platform will not delete 18,000 rows in one transaction.

The practical consequence: on a large project there is a window where the project is archived and locked but its assignments and schedules are still being cleaned up. That is expected. What matters is knowing when the chain did not finish.

### Above 2,000 future schedule rows the preview figures are estimates

This threshold is much lower than the offload limits, so it is reached on moderately sized projects. Above **2,000 future schedule rows** the preview stops netting the protected rows out exactly — it would have to load every row on each keystroke of the date field — and the ON CLOSING panel says so: it cannot check every week, and weeks already carrying logged time are still counted, so fewer weeks will really be removed. Read those figures as an upper bound. Below the cap they are exact.

### When a phase fails

The chain **stops at the first failed phase** rather than chaining onward and compounding the problem. It then writes a **Klient Log** record named **ProjectClosureBatch** recording the phase that failed, the phases that were skipped as a result, and the platform error.

Check Klient Log for `ProjectClosureBatch` records after closing a large project. A closure that completed cleanly writes none.

### Recovering from a failed phase

Fix the underlying cause, then **run Close Project on the project again**. Re-closing an archived project is supported and re-runs the cleanup — that is the supported recovery path. The skipped phases in the log tell you what still needs to run.

## What closure never touches

- **Logged time is never deleted**, in any mode
- **Schedule rows carrying logged hours after the cutoff are never purged**, and there is no setting to override that
- **Assignments that have already started are never deleted** — Delete only removes ones that had not started by the Close Project Date
- **Open financial items are never changed.** Draft invoices, recurring billing schedules, prepayment balances, unbilled expenses and unsubmitted timesheets are reported to the closer but left alone

Two of those generate most of the support questions. **Closing a project does not stop its billing** — recurring schedules keep generating invoices until someone deactivates them. And **closing locks time entry**, so any timesheet still unsubmitted against the project can no longer be submitted.

## Related

- [Project Closure Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMI9KAO)
- [Project Closure Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMGXKA4)
- [Project Closure Release Notes 51.12](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMEvKAO)
