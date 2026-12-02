---
title: "Sage Intacct Connector - Inbound Expense Sync - Release Notes - 51.9"
type: "Release Notes"
feature: "Sage Intacct Connector"
category: "Accounting Connectors"
published: "2026-07-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ASr3KAG"
keywords: "Sage Intacct, inbound expense sync, expense import, Get Expense from Intacct, Accounting_System_Expense_Id, Import Mapped Expenses Only, circular sync, expense report, 51.9"
---

# Sage Intacct Connector - Inbound Expense Sync - Release Notes - 51.9

> Release 51.9 adds inbound expense sync to the Sage Intacct Connector: pull approved Sage Intacct Expense Reports into Klient as Expense records, on a schedule or on demand, with a circular-sync guard and error logging.

*Release Notes · [Sage Intacct Connector](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ASr3KAG)*

---

Release 51.9 — Feature Update

# Sage Intacct Connector: Inbound Expense Sync

The Sage Intacct Connector now syncs inbound — pulling approved Expense Reports from Sage Intacct into Klient as Expense and Expense Line records. Until now the connector pushed data one way (Klient → Intacct); release 51.9 adds the reverse direction for expenses, so costs entered in Sage flow into Klient automatically without double entry.

#### What's New

Approved Sage Intacct Expense Reports are now imported into Klient as Expense records with their line items. Enable it with a single new toggle, run it on a schedule or on demand, and rely on a built-in circular-sync guard to prevent duplicates. Each imported record captures its Sage Intacct ID for cross-reference and de-duplication.

1

New Toggle to Enable

2

Ways to Run (Scheduled + On-Demand)

6 mo

On-Demand Lookback

## What You Can Do Now

#### Pull Approved Expenses from Sage Intacct

Approved Expense Reports in Sage Intacct are imported into Klient as Expense records with their line items. Each imported expense captures the Sage `RECORDNO` in `Accounting_System_Expense_Id__c` (lines capture `Accounting_System_Expense_Line_Id__c`) for cross-reference and de-duplication. Only **Approved** reports are imported — Draft, Submitted, Rejected, and Paid are skipped.

#### Run It Your Way — Scheduled or On Demand

Inbound expense sync runs inside the existing `IntacctIntegrationScheduler` / `IntacctSyncBatch` pipeline, so it rides along with your current scheduled bi-directional sync. For ad-hoc pulls, the new **Get Expense From Intacct** button on the Expense list view and the Klient Utilities page fetches the last 6 months on demand.

#### Incremental After the First Run

The first sync pulls all eligible approved reports. After that, each run only pulls reports created or modified since the last successful sync timestamp, so records are never re-pulled or duplicated.

#### Accurate Field Mapping

Expense header fields (resource, report date, description, currency, total, Sage ID) and line fields (expense type via account code, pre-tax amount, amount, date, project, department, billable, line ID) are mapped automatically. If a resource can't be matched, the expense is skipped and logged; if a project can't be matched, the line still imports without a project link.

#### No Circular Sync

Expenses that originated in Intacct (`Accounting_System_Expense_Id__c` populated) are excluded from the outbound push, and Klient-originated expenses get `Krow__Intacct_Expense_Id__c` populated after their push so they're never re-sent. Bi-directional sync is safe to run on a schedule — each expense exists exactly once in both systems.

#### Errors You Can See

Failed imports create a `Log__c` record (`Integration_Type__c = 'Intacct'`, the Sage `RECORDNO`, and the error message), and `Sync_Result__c` on the expense records the outcome. Successful syncs don't generate log noise — only failures are logged — and a failed line never aborts the rest of the report.

R1

Pending capture

**Title:** Get Expense From Intacct button on the Expense list view for on-demand inbound sync

**Alt:** Expense list view showing the Get Expense From Intacct button that pulls approved Sage Intacct expense reports into Klient

**Filename:** R1.png

**Location:** App Launcher → Expenses list view (button visible when Get Expenses from Intacct is enabled)

### Optional: Import Mapped Expenses Only

A new **Import Mapped Expenses Only** setting, when enabled, skips any line whose project and expense type aren't both known to Klient. If every line on a report is skipped, the expense itself isn't created — keeping Klient clean of partially-mapped records.

### Fixes Included in 51.9

- Parent Expense record details now populate correctly alongside lines
- Resolved duplicate line items created when re-running "Get Expense from Sage" after a successful outbound push
- Fixed an expense date error under the German (Germany) locale

#### 🚨 Upgrade Considerations 🚨

- **Inbound sync is OFF by default.** Enable the new **Get Expenses from Intacct** checkbox (`Get_Expense_from_Intacct__c` on the `Intacct_Integration__c` custom setting) — it sits alongside the existing `Sync_Expense__c` field. No code change is needed to activate or halt it.
- **Add the new button.** The **Get Expense From Intacct** button must be added to the Expense list view and the Klient Utilities page. It is only visible when `Get_Expense_from_Intacct__c = true`.
- **Mappings must exist.** Expense Type (via Account Code) and Project/Resource (via Intacct IDs) mappings must be configured for lines to import. Unmapped lines are logged, not imported.
- **Approved only.** Only Approved Sage Intacct Expense Reports are pulled inbound.
- **Optional strict mode.** The new **Import Mapped Expenses Only** custom setting changes creation behavior — enable it only if you want unmapped lines (and fully-unmapped expenses) skipped rather than partially imported.

## Documentation

The following documentation is available for the Sage Intacct Connector:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation of all capabilities
- **Admin Guide** — Setup, permissions, and troubleshooting
