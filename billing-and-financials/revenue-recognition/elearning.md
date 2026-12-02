---
title: "Revenue Recognition - eLearning"
type: "eLearning"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-08-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QEbKAM"
keywords: "revenue recognition training, PSA eLearning, revenue templates course, Klient PSA training"
---

# Revenue Recognition - eLearning

> Interactive course on Revenue Recognition in Klient PSA for controllers and finance leads: how contract lines, revenue templates and the monthly close fit together, choosing a template type and preset, reading the Revenu

*eLearning · [Revenue Recognition](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QEbKAM)*

---

This course teaches you to close revenue every month in Klient PSA. You will follow two people through a month-end: **Dana**, the controller who owns the close, and **Leo**, the finance lead who sets up how each kind of work earns revenue. By the end you can choose the right revenue template for a contract, read the Revenue Recognition page, change and post the month, reverse a mistake, lock the period, and send the journal to your accounting system.

## In this course you'll learn

- Explain how contract lines, revenue templates and the monthly close fit together
- Pick the right template type and preset for fixed-fee, time and materials, milestone, subscription and retainer work
- Read the Revenue Recognition page: period, KPIs, the grid, exceptions and the **Why this amount** panel
- Change an amount with a reason, post the month, reverse the latest run and understand the period lock
- Export the posted revenue as a balanced journal for NetSuite, QuickBooks Online, Xero, Sage Intacct or a generic file
- Create a contract from a proposal, understand standalone selling price allocation, keep contract lines in sync with the project, and follow revenue in the Monthly view and the Klient Insights dashboards

Most lessons end with a link to go deeper. The **Additional Resources** screen at the end collects them all.

## What Revenue Recognition does in Klient PSA

Invoicing tells you what you have billed. Revenue recognition tells you what you have *earned*. The two rarely match in a given month: a fixed-fee project may be invoiced 50% up front while only 20% of the work is done, and a time and materials project may have a month of approved hours that are not invoiced yet. Klient PSA calculates what each piece of work has earned, lets finance review it, and posts it as revenue transactions you can send to your accounting system.

Three building blocks make that work:

#### 1. Contract lines

Each **contract line** on a project's service contract is one revenue line. It carries the amount sold, the service dates and, optionally, the task it covers. Klient PSA can build and maintain these lines for you from the project and its approved proposal (lesson 6).

#### 2. Revenue templates

The **Revenue Template** on each contract line decides *how* that line earns revenue: evenly over time, by progress, by milestones, by hours delivered, by what was invoiced, or not until a release date. The template on the contract line is the one that counts; the project's Revenue Template is only the default for new lines.

#### 3. The monthly close

On the **Revenue Recognition** page you pick the last day of the month, review what every line earned, change amounts where needed, and post. Posted revenue lands on the contract line and project, appears in the Monthly view and the Insights dashboard, and can be exported as a journal.

### When does a project appear?

A project shows on the page only when all of these are true:

- **Include in Rev Rec** is checked on the project
- The project is not **Archived** and is not a project template
- At least one of its contract lines has a **Revenue Template**

💡 If a project is missing on close day, check those three things first. Nothing in Klient PSA ticks Include in Rev Rec for you.

### Earned to date, minus what is already recognized

Every calculation is cumulative. For each line, Klient PSA works out what it has earned by the date you choose, then subtracts what was already recognized. The difference is **This period**. So if a timesheet is approved late or a milestone is completed a week after the close, nothing is lost: it is picked up in the next open month as a catch-up, and earlier months are never rewritten.

The rest of the course follows the work in order: set up the templates (lesson 2), read the page (lesson 3), close the month (lesson 4), send the journal (lesson 5), then keep the contracts in sync and report (lesson 6).

*A real use case: on the first working day of the month, Dana opens Revenue Recognition with the month already selected. Leo set up the templates months ago, so her job is to review the lines that need attention, post, and hand the journal to accounting before lunch.*

📌 [Revenue Recognition Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)

## Revenue templates and the 6 template types

Now that you know the template decides how a line earns, here is what Leo chooses from. Revenue templates live under **App Launcher > Revenue Templates**. Each template has a **Template Type** (the method), a **Revenue Source** (the basis), and a few options.

### The basis: Revenue Source

- **Contract Line Amount** — the amount sold on the contract line. The usual choice.
- **Invoiced Amount** — what has been invoiced on the line so far. Required for Billing Event templates.

### The six template types

#### Equal Split — spread evenly over the service dates

Recognizes the basis evenly between the line's start and end dates (the project's dates when the line has none). **Convention** chooses how:

- **Monthly** (default) — a month counts once the date passes the start-day anniversary, and the line reaches 100% in its last month. A line from 15 January to 15 March, looked at on 16 February, has earned 2 of 3 months.
- **Daily** — basis × elapsed days ÷ service days.

*Who uses it: subscriptions, support contracts and monthly retainers.*

#### % Complete — basis × progress

Earns the basis in proportion to progress. **Progress Measure** chooses what progress means:

- **Tasks % complete** (default) — the % Complete of the line's task, or of the project when the line has no task
- **Hours** — approved hours ÷ estimated hours at completion
- **Cost** — actual cost ÷ estimated cost at completion
- **Approved %** — a percentage finance enters on the contract line in **Approved Progress %**

Progress is read as it stands **today**, not as of the Rev Rec Date. Time, expenses and milestones are dated; task and project percentages and estimates are not. Close each month on time and the difference does not matter.

*Who uses it: fixed-fee implementation projects.*

#### Milestones — milestones achieved by the period end

Recognizes each milestone task completed on or before the Rev Rec Date, at its **Milestone Payment** amount or its **Milestone % Payment** share of the line, up to 100%. A line with no milestones under it but with a task recognizes 100% when that task is complete (the **Point-in-time delivery** preset).

*Who uses it: projects paid on sign-offs, go-lives or deliverables.*

#### Time & Materials — what was delivered to date

Recognizes approved billable time and approved billable expenses dated on or before the Rev Rec Date. With a retainer that rolls over, unused monthly hours carry forward for a number of months and what expires is recognized as breakage.

*Who uses it: hourly consulting, prepaid hour blocks and retainers with rollover.*

#### Billing Event — what was invoiced to date

Recognizes exactly what has been invoiced on the line. Its Revenue Source must be **Invoiced Amount**.

*Who uses it: work where your policy is to recognize when you bill.*

#### Hold — nothing until the release date

Recognizes nothing until the line's **Release Date**, then the full basis.

*Who uses it: work that cannot be recognized until acceptance.*

### Presets: start from a ready-made setup

The **Preset** list fills in the template type and its options for you. The options stay editable afterwards.

- **Subscription / Support (daily)** — Equal Split, daily
- **Retainer / Managed services (monthly)** — Equal Split, monthly
- **Retainer with rollover** — Time & Materials with rollover; unused hours recognized at expiry
- **Time & Materials** — Time & Materials, no cap
- **Time & Materials (capped)** — Time & Materials, capped at the line's Not-to-Exceed Amount
- **Fixed fee (hours %)** — % Complete by hours
- **Fixed fee (task %)** — % Complete by task progress
- **Fixed fee (approved %)** — % Complete by the percentage finance approves
- **Milestones** — Milestones
- **Point-in-time delivery** — Milestones, the line's own task is the event
- **Billing event** — Billing Event, Revenue Source set to Invoiced Amount
- **Prepaid hours block** — Time & Materials; unused balance recognized at expiry

### Cap, floor and the In Use lock

- **Cap** — *Basis* (default: never more than the basis), *Not-to-exceed amount* (the line's Not-to-Exceed Amount) or *No cap*. A line that hits it shows the exception **Capped**.
- **Floor** — always on. This period never goes below 0 on its own. When the calculation comes out lower than what is already recognized, Klient PSA prefills 0 and flags the line **Negative** so a person decides.
- **Recognize Unused at Expiry** — Time & Materials only: on the line's Expiry Date, the unused prepaid balance is recognized.
- **In Use** — checked automatically once a posted run used the template. Its method settings are then locked, for everyone. To change how it recognizes revenue, clone it and use the copy on new lines. The name stays editable.

### Decide, then reveal

Read each contract, pick a preset in your head, then open the item.

#### A 12-month support contract invoiced annually in advance.

**Subscription / Support (daily)**. Revenue is earned evenly day by day, whatever the invoicing schedule; the gap shows as deferred revenue.

#### A fixed-fee implementation with a solid hours estimate on every task.

**Fixed fee (hours %)**. Approved hours against the estimate at completion are the most objective progress measure. Without estimates the line shows **No EAC** and earns nothing.

#### Hourly consulting with a budget the client will not exceed.

**Time & Materials (capped)**, with the budget in the line's **Not-to-Exceed Amount**. Hours above the cap are not recognized.

#### A fixed fee where the project manager's progress estimate is not trusted, and finance agrees a percentage each month.

**Fixed fee (approved %)**. Finance enters the agreed figure in **Approved Progress %** on the contract line before the close.

*A real use case: Leo sets up one template per preset the firm actually sells, with plain names such as "Fixed fee by hours". New contract lines then pick the right one by default, and Dana never has to ask which method a line uses: the Method column tells her.*

⚙️ [Revenue Recognition Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM)

## The Revenue Recognition page

With the templates in place, it is close day. Dana opens **App Launcher > Revenue Recognition**. The page calculates as soon as it opens, for the last day of the current month. Nothing is written until she posts: what she sees first is a draft.

The screenshot shows the Lines view. Click any image in this course to enlarge it.

![Revenue Recognition tab in Lines view showing KPI chips, period picker, state pill and contract lines grouped by contract](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-lines-view-month-close.png)

### The period

The period picker shows the **Rev Rec Date** as a full date, for example *31 October 2026*: revenue is recognized up to and including that day. The arrows jump from month end to month end, **This month** comes back to the current month, and clicking the date lets you type another one. Next to it, the state pill tells you where the month stands:

- **Draft, not posted** — nothing is posted for this date yet
- **Posted** — a run is posted for this date
- **Posted · N open** — a run is posted, and N lines still have an amount to post
- **Reversed** — the run of this date was reversed; you can post again

### The four KPIs

#### To recognize this period

The total of **This period** across the lines on screen, one total per currency. This is what you are about to post.

#### Lines

How many contract lines are in the view.

#### Needs review

Lines with an exception to act on, a negative calculation, or an amount above what is left to recognize. Click it to open the exceptions.

#### Recognized before

What these lines had already recognized before this period.

### The grid

Lines are grouped under their contract, with the account, the number of lines and the contract's total for the period. Each row shows the product, task or project it belongs to, then these columns:

- **Method** — the template type, for example *% Complete 25%* or *Equal Split*. Click it to see why.
- **Line total** — what the line recognizes in total
- **Billed** — what has been invoiced on the line
- **Recognized before** — with a progress bar
- **This period** — the amount to post; you can change it
- **After** — recognized before plus this period
- **Deferred / unbilled** — *Deferred* when billed is ahead of recognized, *Unbilled* when recognized is ahead of billed
- **Exported** — when a posted line was sent in a journal

The **Columns and order** icon hides or shows columns; your choice is remembered in your browser. Lines needing a decision come first, then the largest amounts. Click a column title to sort.

### Narrow it down

- **Filters** — by Account, Region, Practice or Project. Filters also apply to posting, the CSV, reversal and the journal export.
- **All projects** — also shows lines with nothing left to recognize this period, which are hidden by default
- **Exceptions** — opens the list of exceptions with a count for each

### Exceptions: what needs a person

#### Negative

The calculation is below what is already recognized. 0 is prefilled. If this is a real reversal, enter the negative amount with a reason.

#### Capped

Earned reached the cap; nothing above it is recognized. Often expected, so it does not count in Needs review.

#### Unassigned delivery

Time or expenses on the project match no contract line. Add a line for that task, or move the work.

#### No EAC

Progress by hours or cost needs an estimate at completion on the tasks.

#### Missing dates

The line needs a start and an end date.

#### No template

The line has no revenue template, so nothing is calculated.

#### On hold

The line is on hold until its release date.

### Why this amount

Click any row, or its Method, and the **Why this amount** panel explains the number in plain words, for example "62 h of 100 h EAC × 50,000.00". It lists the method, the service dates, the estimate at completion, earned to date, the cap, recognized before, billed to date and what is deferred or unbilled after this period, with links to the project, the contract line and the template.

![Why this amount panel showing Method, Estimate at completion, Earned to date, Cap, Billed to date and Unbilled after this period](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-why-this-amount-panel.png)

💡 The page itself is in English only.

*A real use case: Needs review shows 4. Dana clicks it, sees one "No EAC" line, and sends the project manager a note to add estimates. The other three are negatives on a project whose amount was lowered; the Why panel shows why, and she leaves them at 0.*

📌 [Revenue Recognition Quick Start](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PjxKAE)

## Close the month: change, post, reverse, lock

Dana has reviewed the lines. Now she commits the month.

### Change an amount, with a reason

Type a new figure in **This period**. The row is selected automatically, the original shows as *Calculated $X* with an **Undo** link, and a **Reason (required)** box appears. You cannot post a changed amount without a reason. A changed amount is posted as an **Adjustment**; an unchanged one as a **Recognition**.

### Post the lines

1. Select the lines to post: one by one, by contract with the contract checkbox, or all at once.
2. Click **Post N lines** in the footer.
3. Read the confirmation: the date, the totals per currency, any line above what is left to recognize, and the list **Changed amounts, posted as adjustments** with each reason.
4. Click **Post N lines** to confirm.

![Post lines confirmation dialog showing the run date, total and a changed amount with its reason listed as an adjustment](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-post-lines-confirmation.png)

Posting creates one revenue recognition run for the date and one transaction per line. **Recognized To Date** goes up on each contract line and project, and the posted lines move into a **Posted for {period}** section you can expand. Only lines selected *and* visible on screen are posted, and two people posting the same lines at once cannot post them twice.

### Reverse the latest run

If a run was wrong, click **Reverse latest run** on the posted month. The dialog lists every line of the run and asks for a **Reason for the reversal (required)**.

![Reverse the run dialog listing the run's lines and the required Reason for the reversal field](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-reverse-latest-run.png)

- A run is reversed **as a whole**, including lines outside your current filters (the dialog tells you how many).
- Each line gets a reversal transaction and Recognized To Date goes back down. The run stays in the history as *Reversed*, and you can post the month again.
- Only the **latest** run of a line can be reversed. To correct an older month, post an adjustment in the next open period.
- A reversal can't be undone. If you reversed by mistake, post the period again.

### Lock the period

Once the books are closed, your administrator sets **Revenue Closed Through** in the Klient Configuration custom setting (in Setup; there is no Klient screen for it). From then on, nothing can be posted or reversed on or before that date, and transactions dated in it can't be edited or deleted. The page shows a **Closed through** badge and the date picker starts the day after.

💡 There is no separate permission for the lock: anyone who can edit custom settings can move the date. Agree with your administrator who changes it, and when.

*A real use case: Dana posts October on 2 November. On 5 November a manager approves a forgotten timesheet. Dana does not reopen October: the hours are picked up automatically in November's calculation, and once the auditors sign off, the administrator sets Revenue Closed Through to 31 October.*

📌 [Revenue Recognition Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)

## Export the journal to accounting

October is posted. The last step is to get it into the general ledger. The journal export is in the same Lines view, in the **Posted for {period}** section.

1. Expand **Posted for {period}** and tick the posted lines, or use its select-all.
2. Click **Export journal**.
3. Choose the options, check that the **Preview** says *Balanced*, and download.

![Export journal dialog for posted revenue lines with Generic format selected and a preview showing debits equal to credits](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-export-journal-generic.png)

### The options

#### Format

NetSuite, QuickBooks Online, Xero, Sage Intacct or Generic, plus any custom format your administrator has defined. Generic is the default.

#### Lines

**Detailed** gives one journal entry per transaction line. **Summarized** gives one journal per run and currency, with one set of lines per project.

#### Currencies, date format and separator

One file per currency or a currency column (formats without a currency column always get one file per currency), the date format your system expects, and comma or semicolon.

#### Which transactions

The lines you selected, or **All matching the filters**: a date range, a run, an entry type, and **Not exported only** or **Include already exported**.

#### Invoices booked in another system

A setting for the whole org, shown read-only in the dialog: your administrator sets it (Account Code Mapping **INVOICES_BOOKED_ELSEWHERE** = Yes) when your invoices reach the ledger from another system, not from Klient PSA. You can then tick **Add the unbilled revenue reclass on the Rev Rec Date (reverse it the next day)**.

#### Mark as exported

Stamps each line with its export date, so it shows in the **Exported** column and is not exported again by mistake. Leave it on.

### What the journal books

For each recognized amount, the journal credits **Revenue**. The debit goes to **Deferred revenue** for the part that was already billed ahead, and to **Unbilled revenue** for the rest. Negative amounts swap the sides, and a reversal mirrors the line it reverses. Debits equal credits for every entry and every file, and the preview shows it.

When invoices are booked in another system (the org setting), every recognized amount debits **Deferred revenue**, because the other system's invoices credit that account; Deferred revenue then holds billed minus recognized. The optional reclass adds one entry per currency on the Rev Rec Date, journal **RECLASS_{yyyyMMdd}_{currency}**: debit Unbilled revenue, credit Deferred revenue, for what each contract earned beyond what was billed, netted per contract. Klient PSA exports only this entry, with "reverse on" the next day in its memo; book the reversal on the next day in your accounting system (for example as an auto-reversing journal).

⚙️ **Before your first export:** your administrator maps the three GL accounts in **Account Code Mappings** (Klient Object = Revenue Recognition, with rows REVENUE, DEFERRED_REVENUE and UNBILLED_REVENUE). If one is missing, the dialog names it and will not export. When invoices are booked in another system and you do not add the reclass, UNBILLED_REVENUE is not needed.

💡 **Download this view (CSV)** in the top bar is not the journal: it is a spreadsheet of the lines on screen, for review.

*A real use case: Dana selects October's posted lines, picks the format of the firm's ERP, checks the preview is balanced and downloads with Mark as exported on. Next month the export defaults to Not exported only, so October can't go in twice.*

⚙️ [Account Code Mapping object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXAnKAO)

## Contracts that stay in sync, and reporting

The close only works if the contract lines are right. This lesson shows how Klient PSA keeps them right, then where to follow revenue over time.

### Contract lines built for you

Klient PSA builds and updates a project's contract lines automatically when both of these are true:

- Klient Configuration **Default Contract Grouping** is not *Off* (orgs that upgrade start with *Off*; your administrator turns it on)
- The project has **Include in Rev Rec** or **Create Contract** checked

The lines come from the project's approved proposal when there is one, otherwise from the project's billing type and **Expected Revenue**. Milestone tasks with a payment get their own line. Hourly work follows **Contract Grouping**: one line, a line per phase, or a line per role. When the project, its proposal or its milestones change, the lines follow, so the contract total keeps matching Expected Revenue. Existing projects get their lines the next time they are saved or when Create Contract is ticked; to build them all at once, your administrator runs **Build contract lines for revenue recognition projects (backfill)** on the Klient Utilities tab.

### A contract straight from the proposal

On a proposal, **Create Contract** builds the project's contract from the proposal lines. The button is always visible.

- Fixed Fee, Milestone and Expense proposal lines each become a contract line; hourly lines are grouped by **Contract Grouping**.
- Clicking again updates the same contract. Lines that are invoiced or recognized stay where they are, and lines you added by hand are kept.
- If another proposal of the project already has the contract, the click is refused and nothing changes.

Create Contract never changes a filled-in Expected Revenue: when the lines don't add up to it, the message tells you the difference.

### Standalone selling price allocation

When two or more fixed-price revenue lines of a contract have a **Standalone Selling Price**, Klient PSA splits their combined Contract Line Amount across them in proportion to their standalone selling prices and stores the result in **Allocated Amount** (read-only; any rounding difference goes to the line with the largest standalone selling price). Revenue is recognized on Allocated Amount. Time & Materials and Billing Event lines, lines without a template and lines without a standalone selling price keep their own amount.

Invoices still follow the Contract Line Amount, so the difference shows as deferred or unbilled revenue on the line. Finance can edit the Standalone Selling Price; the value you enter is kept when the contract syncs.

*A real use case: a deal sells an implementation at 60,000 (standalone price 80,000) and a year of support at 40,000 (standalone price 20,000). The 100,000 is allocated 80,000 to the implementation and 20,000 to support, so the implementation earns more revenue than it invoices and support less.*

### What finance keeps control of

- The **Revenue Template** on a line, once set, is never overwritten. A new line takes the project's Revenue Template as its default.
- Finance fields stay as you set them: Not-to-Exceed Amount, Hold Revenue and Release Date, Expiry Date, Approved Progress %, Rollover Months, Rollover Cap % and Standalone Selling Price.
- Amounts and dates on automatic lines come from the source. Change them on the project or proposal, not on the line.

### Guard rails

- A line with invoiced or recognized revenue is never deleted, and lines are never rebuilt in a way that would count revenue twice: the project keeps its lines and says why.
- When the amount, dates or template of a line with posted revenue change, a new segment starts after the last posted period. An Equal Split line then spreads only what is left over the remaining term, with no catch-up.
- Line-level billing rules (a Time & Expense line on a task inside a fixed-fee project, a not-to-exceed amount on invoicing) apply only to projects with Include in Rev Rec or Create Contract.

The service contract itself shows **Recognized To Date**, **Deferred Revenue** (billed, not yet recognized) and **Unbilled Revenue** (recognized, not yet billed).

### Following revenue over time

#### Monthly view

Switch the page from **Lines** to **Monthly** to see **Recognized per month** for the 12 months ending with the Rev Rec Date, **By project** or **By contract line**, built from posted transactions with reversals netted out. Below it, **Runs in these 12 months** lists each run with its status, who posted it and its total. A run shows **Draft** while a background run is not finished yet.

*Who uses it: the controller checking that every month was posted once.*

#### Revenue Recognition dashboard

Click **Forecast** on the page, or open **Klient Insights** > templates > Finance > **Revenue Recognition**. It shows Recognized this month and this year, Left to recognize, Deferred revenue, Unbilled revenue, Posted, not exported, revenue by month (posted, then projected), and the **Deferred revenue roll-forward** month by month.

*Who uses it: the finance lead at the monthly review and for the forecast.*

#### Contract Revenue dashboard

Open a service contract to see its **Contract Revenue** dashboard above its contract lines, or open **Klient Insights** > templates > Finance > **Contract Revenue** and pick the contract. It shows Contract value, Recognized, Left to recognize (remaining performance obligation), Deferred revenue, Unbilled revenue, revenue by month (posted, then projected), contract value by method, value, invoiced and recognized by line, the roll-forward, and revenue by contract line month by month.

*Who uses it: the account manager or controller answering "where does this contract stand?"*

![Service contract record page showing its contract lines and the Contract Revenue dashboard with contract value, recognized, left to recognize, deferred and unbilled revenue](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-contract-revenue-dashboard.png)

*A real use case: at the board meeting, Leo opens the Revenue Recognition dashboard instead of a spreadsheet. The roll-forward shows deferred revenue falling as the large implementation progresses, and the projection shows the next three months.*

📌 [Klient Insights Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000caTt0AI)

## Best practices

What separates a two-hour close from a two-day one is mostly done before close day. These are the habits of teams whose revenue is right the first time.

#### Close every month, in order, on time

The calculation is cumulative and % Complete progress is read as of today, so posting each month promptly keeps every month's figure close to what was really earned that month.

#### Clear Needs review before you post

Every No EAC, Missing dates, No template and Unassigned delivery line is revenue that is wrong or missing. Fix the input at the source, then come back; the page recalculates.

#### Use presets, and name templates the way you sell

A preset sets the method and options consistently. Clone a template that is In Use instead of building a new one from scratch.

#### Write reasons an auditor can read

"Client accepted phase 2 on 28 Oct" beats "adj". The reason is stored on the transaction and shown in the Why panel.

#### Correct older months with an adjustment, not a reversal chain

Reverse only the latest run when it was simply wrong. For anything older, adjust in the next open period.

#### Lock the period once the books are closed

Ask your administrator to set Revenue Closed Through after each close, so nobody can post into a closed month by mistake.

#### Export with Mark as exported on

It is what stops the same revenue going into your ledger twice.

## FAQ

#### My project doesn't show on the Revenue Recognition page. What should I check?

Include in Rev Rec must be checked on the project, the project must not be Archived or a template, and at least one contract line must have a Revenue Template. Lines with nothing left to recognize are also hidden by default: turn on **All projects**.

#### I changed the project's Revenue Template but the amounts didn't change. Why?

The method comes from the Revenue Template on each contract line. The project's template is only the default for new lines. Change the template on the contract line instead.

#### A line shows "Calculated -$X" and 0 in This period. Is something broken?

No. The calculation is lower than what is already recognized, for example because the amount was lowered. Klient PSA never posts a negative on its own. Leave 0, or enter the negative amount with a reason if this is a real reversal.

#### I re-opened last quarter on a % Complete project and got a different number. Why?

% Complete progress is read as it stands today, not as of the Rev Rec Date. What was posted at the time is frozen on the transaction and shown in the Why panel of the posted line.

#### I get "Revenue is closed through ..." when I try to post. What should I do?

That month is locked by Revenue Closed Through. Post in the next open month; the calculation catches up automatically. Only your administrator can move the lock.

#### Why can't I edit the Template Type on a template?

The template is **In Use**: a posted run used it, so its method is locked. Clone it and use the copy.

#### The journal export says to set up the GL account first. What does that mean?

Your administrator needs to add Account Code Mapping rows with Klient Object = Revenue Recognition for REVENUE, DEFERRED_REVENUE and UNBILLED_REVENUE, each with its GL account in Account Code.

## Additional Resources

Questions? Ask your organization's Klient administrator, or ask KLARA on the [Feature Hub Support page](https://krowsoftware.my.site.com/featurehub/support).

🎓 eLearning📌 Knowledge article⚙️ Admin only

### Getting started

- 📌 [Revenue Recognition Feature Spotlight](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PqPKAU)
- 📌 [Revenue Recognition Quick Start](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PjxKAE)

### Reference

- 📌 [Revenue Recognition Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)
- 📌 [Contract Line object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFoXKAW)
- 📌 [Service Contract object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFmvKAG)

### Administration

- ⚙️ [Revenue Recognition Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM)
- ⚙️ [Account Code Mapping object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXAnKAO)

### Related features

- 📌 [Klient Insights Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000caTt0AI)
- 📌 [Generate Invoice Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KkHKAU)

Dana is closing October, but a new fixed-fee project is missing from the Revenue Recognition page. Its contract line has a revenue template and the project is active. What is the most likely cause?

- The project has no invoice yet
- Include in Rev Rec is not checked on the project
- The Rev Rec Date is not the last day of the month
- The project's Revenue Template is blank

A project appears only when Include in Rev Rec is checked, it is not archived or a template, and a contract line has a Revenue Template. Invoices are not needed, and the project's own template is only a default for new lines.

Leo sets up a template for a 12-month support contract invoiced once a year in advance. Which preset fits best?

- Billing event
- Subscription / Support (daily)
- Fixed fee (task %)
- Milestones

Support is earned evenly over the service period, so Equal Split by day is right. The annual invoice simply shows as deferred revenue that falls every month.

Match each template type to how it earns revenue.

- Equal SplitEvenly over the service dates
- % CompleteBasis times progress
- MilestonesMilestones completed by the period end
- Time & MaterialsApproved time and expenses delivered to date
- HoldNothing until the release date

The template type is the method. Billing Event, the sixth type, recognizes what was invoiced to date.

Leo needs to change how an existing template recognizes revenue, but Template Type can't be edited. What should he do?

- Untick In Use, edit the template, then tick it again
- Ask an administrator to edit it
- Clone the template and use the copy on the lines that need the new method
- Reverse every run that used it

Once a posted run has used a template it is In Use, and its method settings are locked for everyone, administrators included. Cloning keeps posted history consistent.

Which of these does the Needs review count include? Select all that apply.

- A % Complete line by hours with no estimate at completion
- A line whose calculation is below what is already recognized
- A line where This period is above what is left to recognize
- A line that is posted for the period with nothing left

Needs review counts lines with an exception to act on (such as No EAC), a negative calculation, or an amount above what is left. A fully posted line needs nothing.

Dana changes the This period amount on one line from 12,000 to 9,000. What else must she do before she can post it?

- Change the contract line amount to match
- Enter a reason for the changed amount
- Ask an administrator to approve the change
- Nothing, it posts like any other line

A changed amount needs a reason; it is posted as an Adjustment and listed in the confirmation under Changed amounts, posted as adjustments.

After posting November, Dana notices September was wrong. She can reverse the September run directly.

- True
- False

Only the latest run of a line can be reversed. To correct an older month, post an adjustment in the next open period.

Put Dana's month-end close in order.

- Pick the last day of the month as the Rev Rec Date
- Review the lines in Needs review and fix the inputs
- Change amounts where needed, with a reason
- Select the lines and post
- Export the journal with Mark as exported
- Have the administrator set Revenue Closed Through

Review before you post, post before you export, and lock the period last, once the books are closed.

Dana exports October's journal. A line recognized 10,000 this month, and 6,000 of it had already been invoiced ahead of recognition. How is it booked?

- Debit Revenue 10,000, credit Deferred revenue 10,000
- Debit Deferred revenue 6,000 and Unbilled revenue 4,000, credit Revenue 10,000
- Debit Unbilled revenue 10,000, credit Revenue 10,000
- Nothing is booked until the line is fully invoiced

Revenue is credited with the full amount. The part already billed ahead comes out of Deferred revenue, and the rest is recognized ahead of billing, so it goes to Unbilled revenue.

Leo wants contract lines to be built and kept in sync automatically for a project. Which of these are needed? Select all that apply.

- Default Contract Grouping in Klient Configuration is not Off
- Include in Rev Rec (or Create Contract) is checked on the project
- The project has at least one invoice
- The project is a template

Automatic contract lines need the org switch on and the project in revenue recognition (or Create Contract ticked). Template projects never get contracts.

Leo clicks Create Contract again on a proposal after adding two proposal lines. What happens?

- A second contract is created for the project
- The same contract is updated: the new lines are added
- Nothing: the button is hidden once a contract exists
- The old contract lines are deleted, even the invoiced ones

Create Contract is always visible and updates the project's one contract in place. Lines that are invoiced or recognized are never removed.

A contract has two fixed-price lines: an implementation sold at 60,000 with a standalone selling price of 80,000, and support sold at 40,000 with a standalone selling price of 20,000. What does Klient PSA recognize revenue on for the implementation line?

- 60,000, its Contract Line Amount
- 80,000, its Allocated Amount
- 100,000, the whole deal
- 70,000, the average of the two prices

The 100,000 sold is split in proportion to standalone selling prices (80,000 and 20,000), so the implementation's Allocated Amount is 80,000. Invoices still follow the 60,000 Contract Line Amount, and the difference shows as unbilled revenue.
