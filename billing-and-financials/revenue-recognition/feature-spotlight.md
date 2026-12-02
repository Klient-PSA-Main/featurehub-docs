---
title: "Revenue Recognition - Feature Spotlight"
type: "Feature Spotlight"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-03-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PqPKAU"
keywords: "revenue recognition, Salesforce revenue recognition, PSA revenue recognition, deferred revenue, unbilled revenue, month-end close, revenue journal export, contract lines, revenue templates"
---

# Revenue Recognition - Feature Spotlight

> Close the month by contract line in Klient PSA: each line follows its own revenue template, every amount is explained, runs post and reverse with a reason, closed months lock, and posted lines export as a balanced journa

*Feature Spotlight · [Revenue Recognition](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PqPKAU)*

---

Klient Feature Spotlight

# Revenue Recognition: Month-End Revenue Close by Contract Line in Salesforce

Klient PSA - Revenue Recognition calculates what each contract line has earned, explains every amount, and turns the posted month into a balanced journal for your accounting system.

Published on November 10, 2026

Klient PSA - Revenue Recognition is a month-end revenue close workspace in Klient PSA designed for finance teams, controllers and professional services firms on Salesforce that need to recognize revenue by contract line, explain every amount to an auditor, and hand a balanced journal to their accounting system.

Services firms rarely sell one kind of work. A single contract can hold a fixed-fee implementation, a monthly retainer, a block of prepaid hours and a few milestone payments. When revenue is calculated once per project, those lines blur together, and finance ends up rebuilding the numbers in a spreadsheet to answer simple questions: why is this month's amount what it is, what is deferred, and what goes to the ledger?

Klient PSA - Revenue Recognition works one contract line at a time. Each line follows its own revenue template, shows the calculation behind its amount, and posts as part of a dated run that can be reversed with a reason. Posted lines export as a journal for NetSuite, QuickBooks Online, Xero, Sage Intacct or your own format.

Controllers get a close they can explain line by line, and project teams keep working in Klient PSA without re-entering anything for finance.

## How Klient PSA Revenue Recognition Works: Close the Month by Contract Line

Open the Revenue Recognition tab and the current month is already calculated. Each project in revenue recognition is shown with its contract lines grouped by contract, with what each line has billed, what it recognized before, what it earns this period and what stays deferred or unbilled afterwards.

### Recognize Each Contract Line the Way It Was Sold

A revenue template on each contract line sets how it earns revenue: Equal Split, % Complete, Milestones, Time & Materials, Billing Event or Hold. Presets such as "Fixed fee (task %)", "Retainer / Managed services (monthly)", "Subscription / Support (daily)" or "Prepaid hours block" fill in the method and its options in one pick. A % Complete line on a task uses that task's % Complete, so a contract with several deliverables is measured deliverable by deliverable.

### Contract Lines Built From Your Projects

Klient PSA builds each project's contract lines from its proposal or its billing setup and keeps them in sync: fixed fee, milestones and expenses get their own lines, and hourly work is grouped by line, phase or role. Create Contract on a proposal builds or refreshes the contract on demand. When several fixed-price products are sold together, Klient PSA allocates the deal price across them in proportion to their standalone selling prices, the approach ASC 606 and IFRS 15 describe, while invoices keep following each line's price. Clicking again updates the same contract.

### See Why Every Revenue Amount Was Calculated

Click any line to open the Why this amount panel. It shows the method, the service dates, what was earned to date, the cap, what was billed to date and what stays deferred or unbilled after the period, with the calculation written out, for example "62 h of 100 h EAC × 50,000.00". Lines that need a decision, such as a missing template, missing dates or a calculation below what is already recognized, are counted under Needs review and listed in the Exceptions panel.

### Post, Correct and Reverse a Month with a Full Trail

Posting is a deliberate step, and every change carries a reason:

1. **Pick the period**: the page opens on the last day of the current month, and the arrows move from month end to month end.
2. **Review the lines**: filter by account, region, practice or project, and click a line to check its calculation.
3. **Change an amount if needed**: type a new This period amount and give a reason; it is posted as an adjustment.
4. **Post the selected lines**: one run, dated on the Rev Rec Date, with one transaction per line.
5. **Reverse if it was wrong**: Reverse latest run undoes the run with a reason and keeps it in the history as Reversed.

Once an administrator closes a month, nothing dated on or before it can be posted, reversed or changed, so last quarter's numbers stay as they were reported.

### Export a Balanced Revenue Journal to Your Accounting System

Select posted lines and click Export journal. Choose NetSuite, QuickBooks Online, Xero, Sage Intacct, Generic or a custom format your administrator defined, preview the file, and check that debits equal credits for every currency before downloading. Each recognized amount credits Revenue and debits Deferred Revenue for the part already billed and Unbilled Revenue for the rest. Exported lines are stamped, so they are not sent twice by mistake. If your invoices are booked in another system, the export can book all recognition against Deferred Revenue and add an unbilled revenue reclass on the Rev Rec Date.

## Key Benefits of Contract-Line Revenue Recognition for Finance Teams

#### A Close You Can Explain

Every amount comes with its method, inputs and calculation, and each posted line keeps the inputs used at posting time. Questions from auditors and project managers are answered from the record, not from a spreadsheet.

#### Revenue That Matches the Contract

Each contract line follows its own template, cap and service dates, so a retainer, a fixed fee and a block of prepaid hours on one contract are each recognized correctly. Contract lines are built and kept in sync from the project or proposal, so the contract total follows the work that was sold.

#### Contract Value at a Glance

Each service contract shows its own Contract Revenue dashboard: contract value, recognized, left to recognize, deferred and unbilled revenue, and revenue by contract line month by month. Finance and account teams see where a contract stands without building a report.

#### A Journal Ready for the Ledger

The posted month leaves Klient PSA as a balanced journal in the format your accounting system expects. There is no manual rebuilding of entries and no re-keying of deferred or unbilled balances.

## How Controllers Use Klient PSA Revenue Recognition at Month-End

Consider a controller closing October for a portfolio of fixed-fee projects, retainers and prepaid hour blocks.

#### The Traditional Workflow

Without contract-line recognition, the close usually looks like this:

1. Export project, time and invoice data into a spreadsheet.
2. Calculate each engagement's revenue by hand, one billing model at a time.
3. Chase project managers to explain amounts that look wrong.
4. Build deferred and unbilled entries manually and key them into the ledger.
5. Hope no one edits a closed month afterwards.

The numbers are slow to produce, hard to explain and easy to change after the fact.

#### With Klient PSA - Revenue Recognition

The same close happens on one page in Salesforce:

1. Open the Revenue Recognition tab: October is already calculated by contract line.
2. Review the lines that need attention, change an amount with a reason if needed, and post.
3. Export the posted lines as a balanced journal and import it into the ledger.

The month is closed with a reason behind every change and a locked period behind every report.

### What Changes

Revenue Recognition keeps its tab in Klient PSA, but the work on it changes. Revenue is calculated per contract line rather than per project, amounts load as soon as the page opens, and every posted month can be explained, reversed with a reason, locked and exported.

Contract lines are built from the project or its proposal, with the price allocated across bundled products, and each service contract gets a Contract Revenue dashboard. Existing revenue templates keep working and receive a matching preset, so teams can adopt the new methods one contract at a time. The first month can show different amounts than before, because each line is now measured on its own.

The result is a month-end close that finance can run, explain and hand to the ledger from Salesforce, with project data coming straight from the work delivered in Klient PSA.

## Frequently Asked Questions About Revenue Recognition in Klient PSA

### How does Klient PSA calculate % Complete revenue for each contract line?

A % Complete line earns its amount multiplied by its progress, and the template decides how progress is measured. By default a line on a task uses that task's % Complete, and a line without a task uses the project's % Complete; other presets measure approved hours or cost against the estimate at completion, or a progress % finance approves. For example, a line worth 50,000.00 whose task is 40% complete has earned 20,000.00. Progress percentages and estimates are read as they are today, while time, expenses and milestones count up to the Rev Rec Date. See the [Revenue Recognition Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2).

### Can I correct or undo a posted revenue recognition run?

Yes: the latest run can be reversed with a reason, and older months are corrected with an adjustment in the next open month. Reverse latest run gives each line of the run a reversal transaction and keeps the run in the history as Reversed, so you can post the month again. For example, if a line on an earlier run was posted again in a later month, reverse the later run first. Months on or before the closed-through date can't be reversed at all. See the [Revenue Recognition Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PjxKAE).

### Which accounting systems can import the Klient PSA revenue journal?

The journal export has built-in formats for NetSuite, QuickBooks Online, Xero and Sage Intacct, plus a Generic layout and custom formats you define. Your administrator maps the Revenue, Deferred Revenue and Unbilled Revenue GL accounts once in Account Code Mappings, and can add a custom format by listing its columns there. For example, a controller can export October's posted lines as one file per currency and check the Balanced line in the preview before downloading. See the [Revenue Recognition Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM) and the [Account Code Mapping object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXAnKAO).

### Do I have to create contract lines by hand for revenue recognition?

No, once automatic contracts are turned on, Klient PSA builds the contract lines from the proposal or the project and keeps them in sync. Lines are built for projects with Include in Rev Rec checked, and each new line gets a revenue template from the project's default or its billing method. For example, raising a project's Expected Revenue updates its contract line amount on save. Orgs that upgrade start with automatic contracts switched off until an administrator turns them on; existing projects then get their lines the next time they are saved, or all at once when an administrator runs **Build contract lines for revenue recognition projects (backfill)** on the Klient Utilities tab. See the [Contract Line object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFoXKAW).

### How do I see deferred revenue, unbilled revenue and the revenue forecast?

Each line on the Revenue Recognition page shows what stays deferred or unbilled after the period, and the Forecast button opens the Revenue Recognition dashboard in Klient Insights. Deferred means billed more than recognized, and unbilled means recognized more than billed; each service contract also shows its Recognized To Date, Deferred Revenue and Unbilled Revenue. For example, the dashboard's deferred revenue roll-forward shows the opening balance, what was billed, what was recognized and the closing balance for each month. See the [Klient Insights Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000caTt0AI).

### Screenshots

![Revenue Recognition tab in Lines view showing KPI chips, period picker, state pill and contract lines grouped by contract](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-lines-view-month-close.png) ![Why this amount panel showing Method, Estimate at completion, Earned to date, Cap, Billed to date and Unbilled after this period](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-why-this-amount-panel.png) ![Export journal dialog for posted revenue lines with Generic format selected and a preview showing debits equal to credits](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-export-journal-generic.png)

### Related documentation

#### Getting started

- [Revenue Recognition Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PjxKAE)
- [Revenue Recognition eLearning](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QEbKAM)

#### Reference

- [Revenue Recognition Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)
- [Contract Line object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFoXKAW)
- [Service Contract object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFmvKAG)

#### Administration

- [Revenue Recognition Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM)
- [Account Code Mapping object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXAnKAO)

#### Related features

- [Klient Insights Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000caTt0AI)
- [Generate Invoice Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KkHKAU)

Revenue Recognition Feature Spotlight, Klient PSA
