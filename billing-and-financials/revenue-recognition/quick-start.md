---
title: "Revenue Recognition - Quick Start Guide"
type: "Quick Start Guide"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-03-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PjxKAE"
keywords: "revenue recognition, Salesforce revenue recognition, PSA revenue recognition, deferred revenue, unbilled revenue, month-end close, revenue journal export, contract lines, revenue templates"
---

# Revenue Recognition - Quick Start Guide

> Close the month's revenue in Klient PSA: open Revenue Recognition, pick the period, review the lines and what needs review, check and change an amount with a reason, post the lines, and export them as a journal.

*Quick Start Guide · [Revenue Recognition](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PjxKAE)*

---

Quick Start Guide

# Revenue Recognition

Close the month's revenue in Salesforce: Klient PSA calculates what each contract line earned, you review and adjust it, post it, and export it as a journal for your accounting system. This guide walks you through one month-end close.

### In This Guide

- [1. Open the page and pick the period](#getting-started)
- [2. Review, adjust and post](#basic-usage)
- [3. Export the journal](#export)
- [4. Key Features](#key-features)
- [5. Quick Reference](#quick-reference)
- [6. Troubleshooting](#troubleshooting)

---

## 1. Open the page and pick the period

### Task 1: Open Revenue Recognition for the month you close

1. Click the **App Launcher** (grid icon).
2. Search for **Revenue Recognition** and open it. The lines load on their own, for the last day of the current month.
3. Use the **Previous month** and **Next month** arrows, or click **This month**, to pick the period. The date shown is the **Rev Rec Date**: revenue is recognized up to and including that day.
4. To pick another day, click the date and choose a **Rev Rec Date**.
5. Optional: click **Filters**, choose an **Account**, **Region**, **Practice** or **Project**, and click **Apply filters**.

The pill next to the date tells you where the month stands: **Draft, not posted**, **Posted**, **Posted · N open** or **Reversed**.

### Optional: Create or refresh the contract from the proposal

If your projects don't get contract lines automatically, build them from the proposal the customer accepted, before the month-end close.

1. Open the proposal.
2. Click **Create Contract**.
3. Read the message, for example **Contract {name} created with N lines.**

The button is always visible: click it again after the proposal changes and it updates the same contract.

## 2. Review, adjust and post

### Task 2: Review the lines and what needs review

1. Read the totals at the top: **To recognize this period**, **Lines**, **Needs review** and **Recognized before**.
2. Scroll the lines. They are grouped by contract, and each row shows its **Method**, **Line total**, **Billed**, **Recognized before**, **This period**, **After** and **Deferred / unbilled**.
3. Click **Needs review** to open the exceptions.
4. Click an exception, for example **No template**, **Missing dates**, **No EAC**, **Unassigned delivery** or **Negative**, to show only those lines.
5. Click **All lines** to see every line again.

Lines that need a decision are listed first, then the largest amounts. Lines with nothing left to recognize are hidden; turn on **All projects** to see them.

![Revenue Recognition tab in Lines view showing KPI chips, period picker, state pill and contract lines grouped by contract](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-lines-view-month-close.png)

### Task 3: Check why an amount is what it is, and change it if needed

1. Click a line (or its **Method**) to open **Why this amount**.
2. Read the calculation, for example "62 h of 100 h EAC × 50,000.00", and the facts behind it: **Method**, **Service dates**, **Earned to date**, **Cap**, **Billed to date** and **Deferred after this period**.
3. If the source data is wrong (dates, estimates, template), fix it on the project or contract line, then click **Retrieve** (refresh icon) to recalculate.
4. To change the amount for this month only, type the new value in **This period**.
5. Enter why in **Reason (required)**.

The line shows **Calculated $X** next to your amount; click **Undo** to go back to the calculation. A changed amount is posted as an adjustment with its reason.

### Task 4: Post the lines

1. Select the lines to post with their checkboxes, or use the checkbox on a contract to select all its lines.
2. Check the selected total at the bottom of the page.
3. Click **Post N lines**.
4. In the confirmation, check the totals and the list **Changed amounts, posted as adjustments**.
5. Click **Post N lines** to confirm.

Klient PSA records one run for the date, with one transaction per line, and updates **Recognized To Date** on each project and contract line. Posted lines move to the **Posted for {period}** section.

![Post lines confirmation dialog showing the run date, total and a changed amount with its reason listed as an adjustment](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-post-lines-confirmation.png)

## 3. Export the journal

### Task 5: Export the posted lines as a journal (and reverse a run if something is wrong)

1. Expand **Posted for {period}**.
2. Select the posted lines to export, or use **Select all N posted lines for the journal export**.
3. Click **Export journal**.
4. Choose the **Format** your accounting system imports, for example **NetSuite**, **QuickBooks Online**, **Xero**, **Sage Intacct** or **Generic**.
5. Read the invoices setting line: **Invoices are booked from Klient** or **Invoices are booked in another system**. Your administrator sets it once for the whole org. When invoices are booked elsewhere, your administrator tells you whether to also check **Add the unbilled revenue reclass on the Rev Rec Date (reverse it the next day)**.
6. Check the **Preview**: each currency should show **Balanced**.
7. Keep **Mark as exported** checked so the lines are not exported twice by mistake.
8. Click **Download and mark N lines as exported**, then import the file into your accounting system.

Posted something by mistake? Before you export, click **Reverse latest run**, enter a **Reason for the reversal (required)** and click **Reverse N lines**. Each line gets a reversal transaction and you can post the month again. A reversal can't be undone.

## 4. Key Features

#### Calculated per contract line

Each line's revenue template sets the method: equal split over the service dates, % complete, milestones, time and materials, billing events or hold.

#### Needs review first

Lines with an exception, a negative calculation or an amount above what's left are counted and listed first, so nothing slips through.

#### Why this amount

Every amount shows its calculation and inputs. Posted lines keep the inputs used at posting, for audit.

#### Journal export

Posted lines become a balanced revenue, deferred revenue and unbilled revenue journal for your accounting system.

## 5. Quick Reference

| Action | How |
| --- | --- |
| Change the period | **Previous month** / **Next month** arrows, or click the date |
| See what needs a decision | Click **Needs review** or **Exceptions** |
| See finished lines too | Turn on **All projects** |
| See revenue month by month | Switch to **Monthly** |
| Choose columns | Click the **Columns and order** icon |
| Download what you see | Click **Download this view (CSV)** |
| Open the forecast and deferred revenue roll-forward | Click **Forecast** |
| Close the Why panel or a dialog | Press Esc |

## 6. Troubleshooting

### Common Issues

#### Issue: A project is not on the page

**Cause:** The project has nothing left to recognize this period, or it is not set up for revenue recognition.

**Solution:**

1. Turn on **All projects** and check your **Filters**.
2. If it is still missing, ask your administrator to check **Include in Rev Rec** on the project and the **Revenue Template** on its contract lines.

#### Issue: Post lines stays disabled

**Cause:** No line is selected, a changed amount has no reason, or the period is closed.

**Solution:**

1. Read the hint next to the button, for example "Add a reason for N changed amount(s) to post."
2. If it says "Closed through {date}", pick a later date: that period is locked.

#### Issue: A line shows "Calculated -$X"

**Cause:** The calculation is lower than what is already recognized, for example after a progress estimate went down. Klient PSA prefills 0.

**Solution:**

1. Open **Why this amount** to see what changed.
2. Leave 0, or enter the negative amount with a reason if this is a real reversal.

#### Issue: Reverse latest run is refused

**Cause:** Only the latest run of a line can be reversed, and nothing can be reversed on or before the closed date.

**Solution:**

1. Reverse the later runs first, as the message lists them.
2. Or correct the amount with a changed **This period** and a reason in the next open period.

### Related documentation

#### Getting started

- [Revenue Recognition - Feature Spotlight](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PqPKAU)
- [Revenue Recognition - eLearning](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QEbKAM)

#### Reference

- [Revenue Recognition - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)
- [Contract Line object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFoXKAW)
- [Service Contract object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFmvKAG)

#### Administration

- [Revenue Recognition - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM)

#### Related features

- [Klient Insights - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000caTt0AI)
- [Generate Invoice - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KkHKAU)
