---
title: "Revenue Recognition - Revenue Recognition v2 - Release Notes - 51.15"
type: "Release Notes"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-11-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBZR0A2"
keywords: "revenue recognition, Salesforce revenue recognition, PSA revenue recognition, deferred revenue, unbilled revenue, month-end close, revenue journal export, contract lines, revenue templates"
---

# Revenue Recognition - Revenue Recognition v2 - Release Notes - 51.15

> Close the month by contract line: every amount is explained, posted with a trail and exported as a balanced journal.

*Release Notes · [Revenue Recognition](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBZR0A2)*

---

Release 51.15 — New

# Revenue Recognition: Revenue Recognition v2

Close the month by contract line: every amount is explained, posted with a trail and exported as a balanced journal.

![Revenue Recognition tab in Lines view showing KPI chips, period picker, state pill and contract lines grouped by contract](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-lines-view-month-close.png)

### What's new

- **Contract lines built for you** — from the project or its proposal, kept in sync, with the price split by standalone selling price.
- **Every amount explained** — click a line to see how it was calculated, what was billed and what stays deferred or unbilled.
- **Post and correct with a trail** — change an amount with a reason, post the month, reverse the latest run if it was wrong.
- **A journal your ledger accepts** — NetSuite, QuickBooks Online, Xero, Sage Intacct or Generic, always balanced.
- **Contract Revenue dashboard** — on every service contract: value, recognized, left to recognize, deferred, unbilled.

**Where to find it:** App Launcher > Revenue Recognition (same tab as before). Finance users only: the Klient Billing And Invoicing permission sets, or legacy Krow Admin and Krow Mini.

### What changes for you

**Users will notice:** the first month can differ from the old page, because each contract line is now measured on its own.

- **Runs posted before 51.15** stay as booked history: never exported again, reversed outside Klient.
- **Revenue posted before 51.15 and invoiced after it** stays in Unbilled: clear it with one manual journal. The journal export names those lines.
- **Posted runs are reversed, not deleted.** Only a Draft run can be deleted.
- **For every org:** parent % Complete keeps 2 decimals; a Revenue Template rule checks Billing Event templates; milestones no longer stay marked Invoiced without being billed; Xero Get Payments works in multi-currency orgs; Create Contract on a proposal stays visible and never bills an invoiced amount twice.

#### 🚨 Upgrade Considerations 🚨

**Before you start** (Klient admin, once):

1. **Admin action:** on the Klient Utilities tab, run "Recalculate Invoiced Amount on contract lines" before the first invoice run.
2. **Admin action:** for automatic contract lines, clear Default Contract Grouping (Setup → Custom Settings → Klient Configuration; upgrades set it to Off), then run the contract line backfill on Klient Utilities.
3. **Admin action:** users on permission sets made in your org need the RevRec* Apex classes added (the Billing And Invoicing sets include them).
4. **Admin action:** add the new Revenue Template fields to your Revenue Template page layout (or Lightning record page): Preset, Progress Measure, Convention, Cap, Recognize Unused at Expiry, In Use. Upgrades don't change a page layout already in your org.
5. **Admin action:** add the values Milestones, Time & Materials and Hold to the Template Type picklist of Revenue Template (Setup → Object Manager → Revenue Template → Fields & Relationships → Template Type). Upgrades don't add picklist values.

*Setup, limits and every detail: [Revenue Recognition Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM) · [Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)*

*Release 51.15*
