---
title: "Revenue Recognition - Feature Reference"
type: "Feature Reference"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-10-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2"
keywords: "revenue recognition, Salesforce revenue recognition, PSA revenue recognition, deferred revenue, unbilled revenue, month-end close, revenue journal export, contract lines, revenue templates"
---

# Revenue Recognition - Feature Reference

> Complete reference for Revenue Recognition in Klient PSA: the month-close page, posting and reversing runs, how each contract line earns revenue, automatic contract lines, and the revenue journal export.

*Feature Reference · [Revenue Recognition](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)*

---

Feature Reference

# Revenue Recognition

Complete reference for Revenue Recognition in Klient PSA: the Revenue Recognition page, posting and reversing runs, how each contract line earns revenue, automatic contract lines and the revenue journal export.

Revenue Recognition calculates, for every contract line, the revenue earned up to the date you choose (the **Rev Rec Date**) and lets finance post what is left to recognize as a revenue recognition run. Posted runs form the ledger that feeds Recognized To Date, Deferred Revenue and Unbilled Revenue on projects and service contracts, the Klient Insights dashboards and the journal export. It all runs inside Salesforce, on your projects, timesheets, expenses, milestones and invoices.

The Revenue Recognition page

[1.1 Period and Rev Rec Date](#feature-1-1) [1.2 KPI chips and Needs review](#feature-1-2) [1.3 Lines grid and columns](#feature-1-3) [1.4 Filters and All projects](#feature-1-4) [1.5 Exceptions panel](#feature-1-5) [1.6 Why this amount panel](#feature-1-6) [1.7 Monthly view and runs](#feature-1-7) [1.8 Download this view (CSV)](#feature-1-8) [1.9 Forecast button](#feature-1-9)

Month close

[2.1 Change an amount](#feature-2-1) [2.2 Post lines](#feature-2-2) [2.3 Reverse latest run](#feature-2-3) [2.4 Period lock](#feature-2-4) [2.5 Late changes and catch-up](#feature-2-5)

How revenue is calculated

[3.1 Contract lines are the revenue lines](#feature-3-1) [3.2 Revenue templates and Template Types](#feature-3-2) [3.3 Presets](#feature-3-3) [3.4 Cap, floor, hold and expiry](#feature-3-4) [3.5 Revenue Source](#feature-3-5) [3.6 In Use lock](#feature-3-6) [3.7 Rounding and multi-currency](#feature-3-7)

Contracts and billing

[4.1 Contract lines kept in sync](#feature-4-1) [4.2 Proposal Create Contract](#feature-4-2) [4.3 Line billing types and not-to-exceed caps](#feature-4-3) [4.4 Totals on project and contract](#feature-4-4) [4.5 Standalone selling price allocation](#feature-4-5)

Reporting and accounting

[5.1 Export journal](#feature-5-1) [5.2 Custom journal formats](#feature-5-2) [5.3 Revenue Recognition dashboard](#feature-5-3) [5.4 Contract Revenue dashboard](#feature-5-4)

---

## 1. The Revenue Recognition page

Open the page from the **App Launcher** > **Revenue Recognition**. The header reads **Revenue Recognition** with the subtitle **Month close · by contract line**. The page has four areas:

- **Top bar**: the KPI chips and the tool buttons **Retrieve** (refresh), **Download this view (CSV)**, **Open full screen** and the theme toggle **Switch to dark** / **Switch to light**. The (i) help icon summarizes the month close in one paragraph.
- **Command bar**: the view switch **Lines** | **Monthly**, the **Forecast** button, the period picker, the state pill, the **Closed through** badge, **Reverse latest run**, **Exceptions**, the column chooser, **All projects** and **Filters**.
- **Grid**: one row per contract line, grouped by service contract.
- **Footer**: the selection count and totals, and the **Post lines** button.

The page loads the lines automatically when it opens and whenever you change the period, the filters or **All projects**; the **Retrieve** icon recalculates on demand. Retrieving only calculates (a draft): nothing is written until you post.

### 1.1 Period and Rev Rec Date

The period picker sets the Rev Rec Date: revenue is recognized up to and including that day.

#### What it does

Chooses the date every line is calculated to. The page shows the date (for example **31 October 2026**), the period state and, when earlier periods are closed, a **Closed through** badge.

#### Who it's for

Finance teams who close the month; project and practice leaders previewing a month.

#### Why use it

One date drives the calculation, the posted run, the journal date and the period lock, so what you review is what you post.

![Revenue Recognition tab in Lines view showing KPI chips, period picker, state pill and contract lines grouped by contract](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-lines-view-month-close.png)

#### How to Use It

1. Open **App Launcher** > **Revenue Recognition**. The Rev Rec Date defaults to the last day of the current month.
2. Click the **Previous month** or **Next month** arrow to move one month end, or **This month** to come back.
3. To pick a specific day, click the date label. In the popover, set **Rev Rec Date**. The hint reads **Usually the last day of the period you close.**
4. Read the state pill next to the date (below).

#### State pill

- **Draft, not posted**: Nothing is posted for this date yet.
- **Posted**: A run is posted for this date and nothing is left to post.
- **Posted · N open**: A run is posted for this date, and N lines still have an amount to post.
- **Reversed**: The run of this date was reversed. You can post again.

The state is worked out only from transactions dated exactly on the Rev Rec Date, for the lines in your current filters.

#### Closed through badge

- When your administrator has set a period lock, the badge **Closed through {date}** appears, with the tooltip **No posting or reversal on or before this date (Klient Configuration)**.
- The date popover then reads **Revenue is closed through {date}. Post on {next day} or later.** and you cannot pick a date on or before the closed date.
- If you open a closed period with the arrows, a warning reads **Revenue is closed through {date}, so {period} can't be posted. Choose a date after it.** and posting is disabled. See [2.4 Period lock](#feature-2-4).

#### Tips

- Use a month-end date for a normal close. The arrows always land on month ends.
- An earlier month is not distorted by later runs: what was posted after the Rev Rec Date is left out of Recognized before.
- **Open full screen** hides the Salesforce header. The light or dark theme you pick is shared with the Resource Planner.
- The page is shown in English.
- If the page does not load, the message reads **Revenue Recognition could not be loaded. Refresh the page; if it happens again, ask your administrator to check your Klient PSA permissions.**

### 1.2 KPI chips and Needs review

Four chips in the top bar summarize the period before you look at a single line.

#### What it does

Shows what is to be recognized this period, how many lines are in scope, how many need a decision, and what was already recognized before this period.

#### Who it's for

Anyone closing or reviewing the month, especially controllers who sign off the close.

#### Why use it

See at a glance whether the month looks normal; **Needs review** jumps to the lines that need a person.

#### The chips

- **To recognize this period**: The sum of **This period** for the lines shown, one total per currency.
- **Lines**: The number of contract lines shown.
- **Needs review**: Lines with an exception to act on, a negative calculation, or an amount above what is left to recognize. Click it to open the Exceptions panel. The **Capped** exception alone does not count here.
- **Recognized before**: The sum of what the lines had recognized before this period (as of the Rev Rec Date).

#### How to Use It

1. Check **To recognize this period** against your expectation for the month.
2. If **Needs review** is above zero, click it. The Exceptions panel opens (see [1.5 Exceptions panel](#feature-1-5)).
3. Resolve or accept each flagged line, then post.

#### Tips

- Amounts in different currencies are never added together: each chip shows one total per currency.
- The chips follow your filters, so filter by practice or account to see that part of the business.

### 1.3 Lines grid and columns

The Lines view lists one row per contract line, grouped under its service contract.

#### What it does

Shows, for each contract line, its method, total, billed amount, what was recognized before, the amount for this period, the balance after it and whether the line is deferred or unbilled. You choose and order the columns.

#### Who it's for

Revenue accountants and controllers reviewing the close line by line.

#### Why use it

Each row shows its context, and lines needing a decision come first.

#### Contract groups

- Each service contract has a header row with the contract name (or **No contract**), the subtitle **Account · N lines**, the contract's total for **This period** and a checkbox **Select every line of {contract}**.
- Each row shows the product name (or the task name, or the project) as its title, with the project or account, the contract line name and the task or source underneath.

#### Columns

- **Contract lines**: The line, with the number of lines in the header. Always shown.
- **Method**: The template type and progress, for example **% Complete 25%**, **Equal Split** or **No template**. Click it to open **Why this amount**.
- **Line total**: What the line recognizes in total: the contract line amount, or the amount invoiced so far for Billing Event lines.
- **Billed**: What was invoiced on the line.
- **Recognized before**: What the line recognized before this period, with a progress bar and the % of its total.
- **This period**: The amount to recognize for this period. Editable (see [2.1 Change an amount](#feature-2-1)). Always shown.
- **After**: Recognized before plus This period.
- **Deferred / unbilled**: Billed minus After, labelled **Deferred** (billed more than recognized after this period) or **Unbilled** (recognized more than billed after this period). Equal amounts mean billed and recognized are equal.
- **Exported**: When a posted line was exported in a journal: a date, **Not exported**, or a dash for open rows (only posted lines are exported).

#### Row tags

- **Calculated -$X**: the calculation is lower than what is already recognized. 0 is prefilled; enter the amount if this is a real reversal.
- **Posted $X**: something was already posted on this date and more remains to post.
- **Over by $X**: This period is above what is left to recognize on the line.
- Exception names (for example **Unassigned delivery** or **On hold**), listed with commas.

#### Posted and read-only rows

- A line already posted on this date with nothing left is read-only and shown **Posted $X**. Its tooltip gives the entry type, the date and the reason, and says **Reverse the latest run to change it.** These rows move into a collapsible section **Posted for {period} · N lines · click to show/hide**, with its total. This is also where you select lines for the journal export.
- A line posted in a later period is read-only and shown **Posted on {date}**, with the tooltip **This line is already posted in a later period. Reverse that run first to post it here.**
- A line in a run that is still being written shows **In a background run not finished yet (Draft) for {date}** and is read-only until that run finishes.

#### How to Use It

1. Click the **Columns and order** icon. In **Show columns**, tick or untick **Method**, **Line total**, **Billed**, **Recognized before**, **After**, **Deferred / unbilled** and **Exported**. **Contract lines** and **This period** always show.
2. Click a column title to sort by it. Click again to reverse the order, and a third time to return to the default order.
3. Click **Reset columns and order** to go back to the default columns and sort.
4. Click a row (or its **Method** cell) to see why the amount is what it is.

#### Tips

- The default order is **Needs review first, then the largest amounts**: lines needing a decision (a negative calculation or an exception) come first, then the largest This period amounts.
- Your column choice and sort are remembered in your browser.
- Lines that are fully recognized with nothing to post (for example an Equal Split line after its end date, or a % Complete line at 100%) are hidden unless something was posted on that date. Use **All projects** to show them. Lines with an exception stay visible even at 0.
- One load shows up to 2,000 lines. Above that the page shows **Showing 2,000 of {N} lines. Filter by account, practice or project to see the rest.** The **Region** filter narrows the lines too. If you need every line in one pass, contact Klient Support.
- In a large org the page loads projects in steps and shows **Loading N of M projects…** until every project is in; the lines and totals are then complete. If loading stops with projects still pending, the page says **N projects could not be loaded: too much history to read in one call alongside the others. Filter by project to load each one on its own.**
- When nothing is left, the page shows **Nothing to recognize for {period}** and explains why: either the period is posted (use **All projects** or the Monthly view) or no project in scope has a contract line with a revenue template and **Include in Rev Rec** checked.

### 1.4 Filters and All projects

Narrow the page to an account, region, practice or project, or widen it to lines with nothing left to recognize.

#### What it does

**Filters** limits every part of the page to the lines of the chosen projects. **All projects** adds the lines that have nothing left to recognize this period.

#### Who it's for

Practice or regional finance leads; anyone looking for one project's lines.

#### Why use it

Split a large close into pieces; totals, posting and export follow what you see.

#### How to Use It

1. Click **Filters**.
2. Choose an **Account**, **Region**, **Practice** and/or **Project**.
3. Click **Apply filters** (or **Cancel**). The button shows **Filters (N)** and each filter appears as a chip, for example **Account: {name}**.
4. Click the × on a chip (**Remove the Account filter**) to remove it.
5. Click **All projects** to include projects with nothing left to recognize this period. Click it again to hide them.

#### Tips

- Filters apply to the Lines view, the Monthly view, what can be posted, the CSV download, the reverse dialog and the journal export.
- Filters work on the contract line's project, so a filter by account shows the lines of that account's projects.
- A run is always reversed as a whole, even when part of it is outside your filters (see [2.3 Reverse latest run](#feature-2-3)).

### 1.5 Exceptions panel

Lists the lines that need attention, by exception, and filters the grid to one exception at a time.

#### What it does

Counts the lines per exception and shows only the lines with the exception you click.

#### Who it's for

Revenue accountants and controllers who must explain or fix unusual lines before posting.

#### Why use it

Problems such as missing dates, unassigned time or a negative calculation are found before posting, not in the audit.

#### How to Use It

1. Click **Exceptions (N)** in the command bar, or the **Needs review** chip.
2. Read the summary: **No exceptions: every line is calculated normally.** or **N lines have an exception. Click one to show only those lines.**
3. Click an exception button (it shows its count) to show only those lines. Click **All lines** to show every line again.
4. Fix the cause (see the table), click **Retrieve**, and check the line again.

#### Each exception and what to do

| Exception | Meaning | What to do |
| --- | --- | --- |
| **Negative** | The calculation is below what is already recognized. 0 is prefilled. | Find why earned revenue went down (a lower amount, lower progress, a removed milestone). If it is a real reversal, type the negative amount in This period with a reason and post it; otherwise leave 0. |
| **Capped** | Earned reached the cap; nothing above it is recognized. | Usually nothing. If the line should recognize more, raise the contract line amount or the **Not-to-Exceed Amount**, or change the template's **Cap**. |
| **Unassigned delivery** | Time or expenses on this project match no contract line. | Add a contract line for that task, or move the work to a task a line covers. |
| **No EAC** | Progress by hours or cost needs an estimate at completion on the tasks. | Enter estimates on the tasks the line covers. |
| **Too much history** | The project has too much approved time and expenses to calculate in one go. The line shows no amount, and the Why panel says **This project has too much approved time and expenses to calculate in one go, so nothing is calculated for it yet. The page prepares its history in the background (a few minutes); retrieve again afterwards.** | These lines are not posted yet. The page shows **Preparing history for N projects — retrieve again in a few minutes.** Preparing needs create access on Logs. |
| **Missing dates** | The line needs a start and an end date. | Add a start and an end date to the contract line (or to the project). |
| **No template** | The line has no revenue template, so nothing is calculated. | Choose a revenue template on the contract line. |
| **On hold** | The line is on hold until its release date. | Nothing until the hold ends. To release it, set the **Release Date** or untick **Hold Revenue** on the contract line. |

#### Tips

- If no line has the selected exception, the grid reads **No line has this exception**.
- Lines hidden by the exception filter are not posted: the footer warns **N selected lines are hidden by the exception filter and won't be posted.**
- **Unassigned delivery** is not an error: the work is still in your projects, it is just not attached to a revenue line yet.

### 1.6 Why this amount panel

Explains, for one line, how the amount for the period was calculated and from which inputs.

#### What it does

Opens a side panel with the amount, a one-line explanation (for example **62 h of 100 h EAC × 50,000.00** or **4 of 12 months × 120,000.00**) and every fact behind it. For posted lines it also shows what was frozen at posting.

#### Who it's for

Revenue accountants, controllers, auditors and project managers who need to understand or defend a number.

#### Why use it

Every amount is explainable in one click, which shortens reviews and audits and builds trust in the close.

![Why this amount panel showing Method, Estimate at completion, Earned to date, Cap, Billed to date and Unbilled after this period](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-why-this-amount-panel.png)

#### How to Use It

1. Click a row, or its **Method** cell (tooltip **Why this amount**).
2. Read the header **Why this amount · {period}** and the answer **To recognize for {period}** (or **Posted for {period}**), with **Calculated $X** when the amount was changed.
3. Review the facts (below).
4. Use **Open the project**, the contract line link or the template link to fix an input. They open in a new tab.
5. Press Escape or close the panel to return to the grid.

#### Facts shown

- **Method**: The method family and template type, with a short help: Ratable "Spread evenly over the service dates", Progress "Basis × progress", Achievement "Milestones achieved by the period end", Delivered "What was delivered (or invoiced) to date", Hold "Nothing until the release date".
- **Preset**: The template's preset.
- **Line total**: The basis, **From the contract line amount** or **From the invoiced amount**.
- **Service dates**: The dates used, with **Monthly spread** or **Daily spread** for Equal Split.
- **Segment**: **Since {date}** when the line changed after posting: the amount recognized when the contract changed is kept, and the rest is spread from then.
- **Estimate at completion**: The estimate used for hours or cost progress, with the **Actual**.
- **Earned to date**: What the line has earned as of the Rev Rec Date.
- **Cap**: **None** or the cap amount; **Reached: earned is limited to the cap** when hit.
- **Recognized before**: What was recognized before this period.
- **This period**: The amount, with **Changed from $X** when edited.
- **Billed to date**: What was invoiced on the line.
- **Deferred after this period** / **Unbilled after this period**: The balance after posting, or **Deferred / unbilled: None**.

#### Posted lines

- The panel shows **Posted $X for {period}** (with **, then reversed** if the run was reversed), an **Open the transaction** link, the entry type and reason.
- **Frozen inputs** shows the explanation saved at posting, with **As of**, **Line total**, **Earned**, **Recognized before**, **Calculated** and **Posted**. These do not change if the project changes later.

#### Tips

- When a line has an exception, the panel explains it in plain words and says what to do (the same guidance as in [1.5 Exceptions panel](#feature-1-5)).
- **No calculation for this line.** means the line has no template or cannot be calculated yet.

### 1.7 Monthly view and runs

Shows what was recognized per month over 12 months, and the list of runs.

#### What it does

Builds a 12-month table from posted transactions (reversals net out), by project or by contract line, and lists every run in those months with its status and total.

#### Who it's for

Controllers, finance leaders and project managers who want the month-by-month history.

#### Why use it

Check trends and confirm what each run posted without building a report.

#### How to Use It

1. Click **Monthly** in the view switch. The title reads **Recognized per month**, with the 12 months ending with the Rev Rec Date month.
2. Choose **By project** or **By contract line**. Columns are **Project**, one per month and **12 months**, with a **Total** row when every row has the same currency.
3. Scroll to **Runs in these 12 months**: date, status (**Posted**, **Reversed**, or **Draft** for a background run not finished yet, which counts as not posted), run name (the latest marked **· latest**), number of lines, posted by and date, and total.
4. Click **Lines** to go back to the grid.

#### Tips

- Runs are team-wide: everyone with Revenue Recognition access sees, exports and reverses every run, whoever posted it. No sharing setup is needed.
- The Monthly view follows your filters.
- Empty states: **Nothing was posted in these 12 months for the lines in scope.** and **No runs in these 12 months.**
- Above 40,000 transactions the view reads **Too many lines for the monthly view: filter by account or practice.**

### 1.8 Download this view (CSV)

Downloads the lines on screen, with their amounts and explanations, as a CSV file.

#### What it does

Creates **revenue-recognition-{yyyy-mm-dd}.csv** with one row per line, using the amounts typed on screen.

#### Who it's for

Finance teams who keep a close workpaper or share the review in a spreadsheet.

#### Why use it

Keep evidence of what was reviewed before posting, including the explanation for every amount.

#### How to Use It

1. Set the period and filters.
2. Click the **Download this view (CSV)** icon in the top bar.
3. Open the file. Columns: Project, Contract line, Account, Template, Method, % used, Currency, Basis, Billed, Recognized, This period, After, Billed ahead of recognition (line), Recognized ahead of billing (line), Exceptions, Why.

#### Tips

- This CSV is a review file, not a journal. To send posted revenue to your accounting system, use [5.1 Export journal](#feature-5-1).
- If the file cannot be built, the message reads **The CSV could not be created.**

### 1.9 Forecast button

Opens the Revenue Recognition dashboard in Klient Insights in a new tab.

#### What it does

Opens the forecast by month and the deferred revenue roll-forward (see [5.3 Revenue Recognition dashboard](#feature-5-3)).

#### Who it's for

Finance leaders and controllers planning the coming months.

#### Why use it

Move from this month's close to the outlook in one click.

#### How to Use It

1. Click **Forecast** in the command bar.
2. The dashboard opens in a new browser tab.

#### Tips

- If the link is not ready, the message reads **The link to the revenue forecast is not ready yet. Try again in a moment.**

## 2. Month close

### 2.1 Change an amount

Override the calculated amount for a line before posting, with a reason.

#### What it does

Lets you type a different **This period** amount. The change is posted as an **Adjustment** with your reason, next to the calculated amount, so the audit trail shows both.

#### Who it's for

Controllers and revenue accountants who apply judgement, for example a partial acceptance or a real reversal.

#### Why use it

Accounting judgement stays inside the system with its justification, instead of in a side spreadsheet.

#### How to Use It

1. Click the **This period** cell of a line and type the new amount (typing replaces the value). Use digits, for example 30000.00.
2. The row is selected automatically and shows **Calculated $X**, an **Undo** link and a **Reason (required)** box.
3. Type the reason (up to 255 characters).
4. To go back to the calculated amount, click **Undo**.
5. Post the line (see [2.2 Post lines](#feature-2-2)).

#### Tips

- A changed amount cannot be posted without a reason: the footer reads **Add a reason for N changed amount(s) to post.**
- An entry that is not a number shows **"{text}" isn't an amount. Use digits, for example 30000.00.**
- To post a real negative (for example after a contract reduction), type the negative amount with a reason. A negative calculation is never posted automatically.
- If the new amount is above what is left to recognize, the row shows **Over by $X** and the confirmation dialog warns you.

### 2.2 Post lines

Posts the selected lines as one revenue recognition run dated on the Rev Rec Date.

#### What it does

Creates one run (a **Revenue Recognition Summary**) and one transaction (a **Revenue Recognition Detail**) per selected line, and updates **Recognized To Date** on each contract line, project and service contract.

#### Who it's for

Controllers and revenue accountants who close the month.

#### Why use it

Posting makes the review a permanent record that feeds balances, dashboards and the journal export.

#### How to Use It

1. Select lines with their checkboxes, the **Select every line of {contract}** checkbox of a contract, or the select-all checkbox in the header.
2. Check the footer: **N selected · {totals}**.
3. Click **Post N lines**.
4. Review the confirmation dialog **Post N lines for {date}?**: the totals per currency, any line over what is left to recognize, and the list **Changed amounts, posted as adjustments** (line, calculated → new amount, reason).
5. Click **Post N lines** to confirm, or **Cancel**.
6. Read the result: **{date}: N lines posted.** A large selection is posted in several steps (**Posting N of M lines…**) but stays one run with one date. Lines with **Too much history** are left out: **…, N not posted: too much history to calculate in one go.**

#### What a run creates

| Record | Contents |
| --- | --- |
| **Revenue Recognition Summary** (the run) | One per currency. **Status** = Posted, **Posted On**, **Posted By**, **Recognized Date** (the Rev Rec Date) and the run total. |
| **Revenue Recognition Detail** (the transaction) | One per posted line: the amount recognized this period, the total recognized after it, **Billed To Date** (invoiced on the line at posting), **Entry Type**, **Reason** and **Calculation Inputs** (the inputs frozen at posting, shown in the Why panel). |

**Posted lines are locked:** amounts, dates and Calculation Inputs change only through Post, Reverse or the journal export. Edits are refused: **Posted amounts are set by revenue recognition. Post an adjustment or reverse the run instead.** / **Exported On, Entry Type, Reverses and Calculation Inputs are set by revenue recognition and the journal export only. Post an adjustment or reverse the run instead.**

#### Entry Types

- **Recognition**: The posted amount equals the calculation.
- **Adjustment**: You changed the amount; the reason is saved.
- **Expiry breakage**: The unused prepaid balance recognized at the line's expiry date (shown as **Breakage** in the journal export filter). A prepaid line first posted after its expiry gets both in one run: a **Recognition** for what was delivered by the expiry date, then an **Expiry breakage** for the rest.
- **Reversal**: Created when a run is reversed; it cancels the line it reverses.

#### Messages

- **Post lines** is disabled when nothing is selected, while the page loads, when the date is closed, or when a changed amount has no reason. Footer hints: **Select the lines to post.** / **Closed through {date}: nothing can be posted for {period}.**
- Over-basis warning in the dialog: **More than what's left to recognize: {project} ({line}) over by $X. Cancel and fix the amount, unless this is intended.**
- Partly posted: **…N lines posted; M selected lines were not posted (no longer in the calculation for this date: retrieve again).**
- **Already posted on or after {date}: {lines}. Reverse that run first, or post a later date.**
- **Revenue is closed through {date}. Choose a Rev Rec Date after it.**
- **None of the selected lines are available any more. Retrieve again.**
- **The lines could not be posted.** (with the reason when known).

#### Tips

- Only the selected lines visible on screen are posted. Lines hidden by the exception filter are left out.
- You can post a period in several passes (for example one practice at a time). The state pill then shows **Posted · N open** until every line is posted.
- Two people posting the same lines at the same time cannot post them twice.
- Only finance users see revenue recognition: the Klient Billing And Invoicing Admin, User or Read Only permission sets (in the Klient Admin, User and User Read Only groups) or the legacy Krow Admin and Krow Mini sets. Admin and User post; Read Only views only. Some invoice-item saves run one more query in orgs that may use revenue recognition (see the Admin Guide, Known limits).
- Templates used by a posted run are marked **In Use** (see [3.6 In Use lock](#feature-3-6)).
- If a post is wrong, use **Reverse latest run** with a reason, then post again.
- When not every line fits one load, use **Preview in background** (posts nothing) or **Post in background**. The run stays Draft until every step succeeds; running the date again posts only lines not posted yet.
- A line invoiced after its revenue was posted gets a 0.00 billing catch-up transaction, so the journal moves the amount from Unbilled to Deferred Revenue.

### 2.3 Reverse latest run

Undoes the latest posted run for the lines in your filters, with a reason.

#### What it does

Adds a **Reversal** transaction for each line of the run, lowers Recognized To Date by those amounts and sets the run's **Status** to Reversed. The run stays in the history.

#### Who it's for

Controllers who must correct a run posted with the wrong date, lines or amounts.

#### Why use it

Corrections are visible and justified instead of deleted, which keeps a clean audit trail.

#### How to Use It

1. Go to a posted period (the state pill shows **Posted**). **Reverse latest run** appears only when the period is posted and not closed.
2. Click **Reverse latest run**.
3. Review the dialog **Reverse the run of {date}?**: the run name, number of lines, who posted it and when, the total per currency, and the lines (**{project} · {line}**, with **Changed amount: {reason}** or **Outside your filters** notes).
4. Enter the **Reason for the reversal (required)** (up to 255 characters).
5. Click **Reverse N lines**.
6. Read the result: **Run {name} of {date} reversed: N lines back to their earlier recognized amount.** You can post the period again.

#### Rules

- The run offered is the latest posted run on or before the Rev Rec Date that posted a line in your current filters, whoever posted it.
- A run is reversed as a whole. If part of it is outside your filters, the dialog says **N lines of this run are outside your filters. A run is reversed as a whole, so they are reversed too.** A run posted in several currencies is also reversed as a whole.
- Only the latest run of a line can be reversed. If a later run exists: **Only the latest run of a line can be reversed. Later runs exist for: {lines}. Reverse those first, or correct this period with an adjustment in the next open period.**
- No reversal on or before the closed date: **Revenue is closed through {date}, so the run of {date} can't be reversed.**
- **This run is already reversed.** appears for a run that was already reversed.
- No run to reverse: **There is no posted run on or before this date for the lines in your filters.**
- A reversal can't be undone; post the period again if needed.

#### Tips

- A single posted transaction line can't be deleted: **A transaction line can't be deleted on its own. Reverse its run instead (a Draft run can be deleted as a whole).** A posted run can't be deleted either: **A posted run stays as history and can't be deleted: reverse it instead (Reverse latest run on the Revenue Recognition page), then post its date again if needed. Only a Draft run can be deleted.**
- Reversed transactions and their reversals can't be deleted: **This transaction line is part of a reversal and can't be deleted. Post an adjustment instead.**
- For a mistake in an older, already followed period, post an adjustment in the next open period instead of reversing.
- The dialog lists up to 2,000 lines; the count is always exact.
- A run with more than 2,000 lines is reversed in the background: **This run has more lines than one step can reverse: it is reversed in the background, and the page shows the result when it is done.** Deleting such a run also finishes in the background.

### 2.4 Period lock (Revenue Closed Through)

Prevents any posting, reversal or change of revenue recognition dated on or before a closed date.

#### What it does

The **Revenue Closed Through** date in Klient Configuration blocks posting, reversing, editing and deleting revenue recognition records dated on or before it.

#### Who it's for

Controllers who close the books; Salesforce administrators who set the date.

#### Why use it

Once a month is reported, its revenue cannot move. Late changes land in the next open period instead.

#### How to Use It

1. After closing a month, ask your Salesforce administrator to set **Revenue Closed Through** to that month's last day. It is set in Setup, in the **Klient Configuration** custom setting (see the Admin Guide). There is no Klient screen for it.
2. On the Revenue Recognition page, the badge **Closed through {date}** appears and closed dates can no longer be picked.
3. To reopen a period, the administrator changes or clears the date.

#### What is blocked

- Posting and reversing on or before the date.
- Changing amounts, dates or links of revenue recognition transactions and runs dated on or before it: **Revenue is closed through {date}: revenue recognition dated on or before it can't be changed. Post an adjustment in the next open period.**
- Deleting them (the same message ends with **can't be deleted**).

#### Tips

- There is no separate permission for the lock: anyone who can edit custom settings (usually administrators) can change it. Agree internally who moves the date.
- Changes to projects, time or milestones after the lock are not lost: they are caught up in the next open period (see [2.5 Late changes and catch-up](#feature-2-5)).

### 2.5 Late changes and catch-up

Every line is calculated cumulatively, so late time, late milestones and contract changes are handled in the next open period.

#### What it does

Calculates what each line has earned to date, then posts the difference with what is already recognized. When the terms of a line with posted revenue change, a new segment starts.

#### Who it's for

Controllers and revenue accountants dealing with late approvals, change orders and contract amendments.

#### Why use it

Closed periods are never restated; corrections appear where they happen, with their explanation.

#### Cumulative calculation

- **This period = earned to date − recognized to date**, for every method.
- Time approved late, a milestone completed late, an invoice or a change of project dates simply shows up as a larger (or smaller) amount in the first open period: a catch-up, not a restatement.
- If earned to date drops below what is recognized, 0 is prefilled and the line is flagged **Negative** (see [3.4 Cap, floor, hold and expiry](#feature-3-4)).

#### Segments when a posted line changes

- When the **Contract Line Amount**, the line's start or end date, or its **Revenue Template** changes on a line that already has recognized revenue, a segment opens automatically.
- **Segment Start Date** = the day after the line's latest posted run; **Segment Opening Recognized** = what was recognized so far. Both are read-only on the contract line.
- Equal Split lines then spread only the remaining amount over the remaining term, from the segment start (prospective, no catch-up). The Why panel shows **Segment: Since {date}**.
- Other methods keep their cumulative catch-up.

#### Tips

- Lowering a line's amount below what is already recognized gives 0 with **Negative** and **Capped** flags. Post the negative with a reason only if revenue must really go back down.
- A line already posted in a later month cannot be posted in an earlier one: it shows **Posted on {date}**.

## 3. How revenue is calculated

### 3.1 Contract lines are the revenue lines

Each contract line of a project in revenue recognition is one revenue line, measured by its own revenue template.

#### What it does

Decides which contract lines appear on the page and attributes each project's time and expenses to the right line.

#### Who it's for

Finance teams and administrators setting up projects.

#### Why use it

A project can mix methods (a subscription, a fixed fee, time and materials) because each line carries its own method.

#### Which lines appear

A contract line appears when all of these are true:

- It belongs to a project.
- The project has **Include in Rev Rec** checked.
- The project is not **Archived** and is not a project template.
- The line has a **Revenue Template**.

The method always comes from the contract line's **Revenue Template**. The project's **Revenue Template** is only the default for new contract lines (see [4.1 Contract lines kept in sync](#feature-4-1)). Changing the project's template does not change lines that already have one.

#### Service dates

A line uses its own **Contract Line Start Date** and **Contract Line End Date** when both are set; otherwise it uses the project's start and end dates.

#### Delivery attribution and Unassigned delivery

For lines measured by delivery (Time & Materials, and % Complete by hours or cost), time and expenses are attributed in this order:

1. If the project has only one revenue line, it takes everything.
2. A line on a task covers that task and its sub-tasks; the most specific line wins.
3. Lines grouped by role take the time of their project role.
4. The project's only line without a task takes the rest.
5. Anything left is flagged **Unassigned delivery** on every line of the project. It is not an error, but it needs review: add a line for that task, or move the work.

#### How to Use It

1. On the project, check **Include in Rev Rec**.
2. Make sure the project has contract lines (built automatically or by **Create Contract**; see [4. Contracts and billing](#category-4)).
3. On each contract line, check the **Revenue Template**.
4. Open the Revenue Recognition page: the lines appear for the period.

#### Tips

- To take a finished project off the page, uncheck **Include in Rev Rec** or archive the project. Fully recognized lines are hidden anyway unless you click **All projects**.
- Only approved, billable time and expenses count as delivery.

### 3.2 Revenue templates and Template Types

A revenue template sets how a contract line earns revenue. Its **Template Type** has six values.

#### What it does

Defines the method (spread over time, by progress, by milestone, by delivery, by invoice, or on hold) and its options. Templates are reused across many contract lines.

#### Who it's for

Controllers and administrators who define revenue policy; finance teams who assign templates to contract lines.

#### Why use it

Apply your revenue policy consistently, line by line.

#### Revenue Template fields

**Revenue Template Name**, **Template Type**, **Revenue Source**, **Preset**, **Progress Measure**, **Convention**, **Cap**, **Recognize Unused at Expiry**, **In Use** (read-only).

#### The six Template Types

| Template Type | Method | How it earns revenue |
| --- | --- | --- |
| **Equal Split** | Ratable | Spreads the basis evenly over the service dates. **ConventionMonthly** (the default when blank): a month counts once the date passes the start-date anniversary, and the line reaches 100% on its last month (for example, 15 January to 15 March, as of 16 February = 2 of 3 months). **Daily**: basis × elapsed days ÷ service days, both inclusive. |
| **% Complete** | Progress | Basis × progress %, between 0 and 100. The **Progress Measure** chooses what measures progress (see below). |
| **Milestones** | Achievement | Sum of the milestones completed on or before the Rev Rec Date. |
| **Time & Materials** | Delivered | Approved billable time and approved billable expenses dated on or before the Rev Rec Date, attributed to the line. |
| **Billing Event** | Delivered (invoiced) | Recognizes what was invoiced on the line to date. The invoiced amount is the line total. |
| **Hold** | Hold | Nothing until the line's **Release Date**, then the full basis. |

#### Equal Split details

- A line is not listed before its service start date.
- After its end date it stays listed at 100% until it is fully recognized.
- After a contract change, only the remainder is spread from the segment start (see [2.5 Late changes and catch-up](#feature-2-5)).

#### % Complete and the Progress Measure

- **Tasks % complete** (default): The **% Complete** of the line's task when the line has a task; otherwise the project's **% Complete** (calculated by the project's **Completion % Method**).
- **Hours (actual ÷ estimate at completion)**: Approved actual hours ÷ the estimated hours of the leaf tasks the line covers.
- **Cost (actual ÷ estimate at completion)**: Approved actual cost ÷ the scheduled cost of the leaf tasks the line covers.
- **Approved % (entered in the run)**: The contract line's **Approved Progress %**, entered by finance.

- With hours or cost and no estimate, the line gets the **No EAC** exception and earns 0.
- Nothing new is earned before the line's service start date.
- **Progress is read as of today.** Task %, project %, **Approved Progress %** and estimates are always their current values, not their values on the Rev Rec Date. Time, expenses and milestones are dated. So if you recalculate an earlier month for a % Complete line, it uses today's progress. Close each month on time, and use the Why panel's frozen inputs to see the progress used when a line was posted.
- A parent or phase task's % Complete is the average of its sub-tasks with 2 decimals (50 / 0 / 0 gives 16.67, not 16). Since 51.15 this applies to every project in every org.

#### Milestones details

- A milestone is worth its **Milestone Payment** amount, or its **Milestone % Payment** share of the line (for example 20/25/25/20/10 recognizes 20, 45, 70, 90 and 100%, in any order). Total recognition is capped at 100%.
- A milestone with a negative amount lowers the basis. The result is never below 0.
- A Milestones line with a task but no milestone under it is a single event: 100% when its own task is complete (the **Point-in-time delivery** preset).
- Milestones and Equal Split lines need service dates; otherwise the line is flagged **Missing dates**.

#### Time & Materials details

- Counts approved, billable time (at its bill amount) and approved, billable expense lines, dated on or before the Rev Rec Date.
- **Rollover (retainers)**: with the **Retainer with rollover** preset or **Rollover Months** on the line, the basis is split into monthly allotments (basis ÷ term months). Delivery uses the oldest allotment first. Unused allotment carries over for the number of **Rollover Months**, limited by **Rollover Cap %**; what expires is recognized as breakage. The last month absorbs rounding.
- **Prepaid hours**: with **Recognize Unused at Expiry** and an **Expiry Date** on the line, the unused prepaid balance is recognized on the expiry date (see [3.4 Cap, floor, hold and expiry](#feature-3-4)).

#### How to Use It

1. Open **App Launcher** > **Revenue Templates** > **New**.
2. Enter the **Revenue Template Name**.
3. Choose a **Preset** (recommended; see [3.3 Presets](#feature-3-3)) or a **Template Type**.
4. Adjust the options if needed (**Progress Measure**, **Convention**, **Cap**, **Recognize Unused at Expiry**, **Revenue Source**).
5. Click **Save**.
6. Set the template on the contract lines (or as the project's default **Revenue Template**).

#### Validation messages

- **The {Preset} preset uses the {type} method. Change the preset or clear it.**
- **Progress Measure applies only to % Complete templates.**
- **Convention applies only to Equal Split templates.**
- **A not-to-exceed cap needs a Time & Materials, Billing Event or % Complete template.**
- **Recognizing the unused balance at expiry applies only to Time & Materials templates.**
- **Choose Invoiced Amount for a Billing Event template, and Contract Line Amount or Invoiced Amount as the Revenue Source.**

### 3.3 Presets

Twelve ready-made presets set the Template Type and its options in one choice.

#### What it does

Choosing a **Preset** fills **Template Type**, **Progress Measure**, **Convention**, **Cap**, **Recognize Unused at Expiry** and, when needed, **Revenue Source**.

#### Who it's for

Administrators and controllers creating revenue templates.

#### Why use it

Common contracts are set up correctly without knowing every option.

#### The 12 presets

| Preset | Template Type | Other settings | Typical use |
| --- | --- | --- | --- |
| **Subscription / Support (daily)** | Equal Split | Convention Daily, Cap Basis | Subscriptions, support and maintenance spread by day. |
| **Retainer / Managed services (monthly)** | Equal Split | Convention Monthly, Cap Basis | Monthly retainers and managed services. |
| **Retainer with rollover** | Time & Materials | Cap Basis, Recognize Unused at Expiry on, rollover calculation on | Retainers whose unused hours carry over for a few months. |
| **Time & Materials** | Time & Materials | Cap No cap | Pure time and materials work. |
| **Time & Materials (capped)** | Time & Materials | Cap Not-to-exceed amount | T&M with a not-to-exceed amount. |
| **Fixed fee (hours %)** | % Complete | Progress Measure Hours, Cap Basis | Fixed fee measured by hours against the estimate. |
| **Fixed fee (task %)** | % Complete | Progress Measure Tasks, Cap Basis | Fixed fee measured by task or project % complete. |
| **Fixed fee (approved %)** | % Complete | Progress Measure Approved %, Cap Basis | Fixed fee measured by a progress % approved by finance. |
| **Milestones** | Milestones | Cap Basis | Revenue when milestones are completed. |
| **Point-in-time delivery** | Milestones | Cap Basis (the line's task is the event) | Revenue at delivery of one deliverable. |
| **Billing event** | Billing Event | Cap Basis, Revenue Source Invoiced Amount | Revenue as invoiced. |
| **Prepaid hours block** | Time & Materials | Cap Basis, Recognize Unused at Expiry on | Prepaid hour blocks that expire. |

#### How presets behave

- After choosing a preset, the options stay editable.
- When you create a template, options you already filled in are kept. When you change the preset on an existing template, its options are overwritten.
- Changing **Template Type** by hand clears the preset, removes options that do not apply, and sets that type's default preset.
- A template saved with only a Template Type gets its default preset: % Complete → **Fixed fee (task %)**, Equal Split → **Retainer / Managed services (monthly)**, Billing Event → **Billing event**, Milestones → **Milestones**, Time & Materials → **Time & Materials**.
- If **Revenue Source** is blank, the preset fills **Contract Line Amount**.
- There is no preset for **Hold**: choose the Template Type directly.

#### Tips

- Templates that existed before presets get one automatically: % Complete → Fixed fee (task %), Equal Split → Retainer / Managed services (monthly), Billing Event → Billing event. Their Revenue Source is not changed. Review the first close after the upgrade, because cap, floor and segment rules can give different amounts than before.
- Create one template per preset you use; contract lines built automatically pick a template by preset (see [4.1 Contract lines kept in sync](#feature-4-1)).

### 3.4 Cap, floor, hold and expiry

Modifiers that limit, hold back or release revenue on a line.

#### What it does

Keeps revenue within the contract value or a not-to-exceed amount, never posts a negative without a person, holds revenue until release, and recognizes unused prepaid balances at expiry.

#### Who it's for

Controllers and contract managers handling caps, acceptance clauses and prepaid hours.

#### Why use it

Contract terms are respected automatically, and unusual cases are flagged for review instead of posted silently.

#### Cap (template field Cap)

- **Basis** (default): Never recognizes more than the line's basis.
- **Not-to-exceed amount**: Caps at the contract line's **Not-to-Exceed Amount** (or the basis when that field is blank). Allowed on Time & Materials, Billing Event and % Complete templates.
- **No cap**: No limit.

When the cap is reached, the line gets the **Capped** exception and the Why panel shows **Reached: earned is limited to the cap**. The cap does not apply to Hold.

#### Floor (always on)

- **This period** never goes below 0 automatically.
- If earned to date is lower than what is already recognized, 0 is prefilled, the row shows **Calculated -$X** and the **Negative** exception.
- To post the negative, type it in This period with a reason (it is posted as an Adjustment).

#### Hold (contract line Hold Revenue and Release Date)

- Check **Hold Revenue** on a contract line to recognize nothing on it (for example for an acceptance clause or collectability doubts). The line shows **On hold**.
- On the **Release Date**, everything earned so far is caught up in that period.
- The **Hold** Template Type works the same way for a whole template: 0 until the line's Release Date, then the full basis.

#### Expiry (Recognize Unused at Expiry and Expiry Date)

- On a Time & Materials template with **Recognize Unused at Expiry** checked, the unused prepaid balance (cap or basis minus earned) is recognized on or after the contract line's **Expiry Date**.
- That part is posted with the Entry Type **Expiry breakage**.

#### Other contract line fields

**Approved Progress %** (used by Fixed fee (approved %)), **Rollover Months** and **Rollover Cap %** (the most of a month's hours that can carry over) are described in [3.2](#feature-3-2).

#### How to Use It

1. Open the contract line (from the service contract's **Contract Lines** related list).
2. Set **Not-to-Exceed Amount**, **Hold Revenue** and **Release Date**, **Expiry Date**, **Approved Progress %** or the rollover fields as needed.
3. Click **Save**, then **Retrieve** on the Revenue Recognition page.

#### Tips

- These contract line fields belong to finance: automatic contract syncs never overwrite them.

### 3.5 Revenue Source

Sets the basis a template recognizes: the contract line amount or the invoiced amount.

#### What it does

Chooses what the line total is: **Contract Line Amount** (the value sold on the line) or **Invoiced Amount** (what was invoiced on the line).

#### Who it's for

Controllers and administrators defining templates.

#### Why use it

Recognize against the contract value for most methods, or against invoices when revenue follows billing.

#### Values

| Revenue Source | Basis | Use with |
| --- | --- | --- |
| **Contract Line Amount** | The contract line's **Contract Line Amount**, or its **Allocated Amount** when the contract is allocated by standalone selling price (see [4.5](#feature-4-5)). | Equal Split, % Complete, Milestones, Time & Materials, Hold. |
| **Invoiced Amount** | The contract line's **Invoiced Amount**. | Required for Billing Event; also allowed for other types. |

#### How to Use It

1. On the revenue template, choose **Revenue Source**, or let the preset fill it.
2. For a Billing Event template, choose **Invoiced Amount**.

#### Tips

- Revenue is always recognized from contract lines, never from the project's **Expected Revenue**, which feeds the contract lines instead (see [4.1 Contract lines kept in sync](#feature-4-1)).
- An older Billing Event template set to Contract Line Amount keeps working until it is edited; when edited, choose Invoiced Amount.

### 3.6 In Use lock

Once a posted run has used a template, its method settings are locked.

#### What it does

Checks **In Use** automatically when a run using the template is posted, and then refuses changes to how the template recognizes revenue.

#### Who it's for

Administrators and controllers maintaining templates.

#### Why use it

Posted revenue stays consistent with the rules that produced it.

#### Locked fields

**Template Type**, **Revenue Source**, **Preset**, **Convention**, **Progress Measure**, **Cap** and **Recognize Unused at Expiry**. The name and owner stay editable.

#### How to Use It

1. To change the method of an In Use template, open it and click **Clone**. The copy starts unlocked (**In Use** unchecked).
2. Change the settings on the copy and save it.
3. Set the copy on the contract lines that should use the new rules. A segment starts on lines that already have posted revenue (see [2.5 Late changes and catch-up](#feature-2-5)).

#### Messages

- **This template is used by posted revenue, so how it recognizes revenue can't change. Clone it and use the copy instead.**
- **This template is used by posted revenue, so it stays In Use. Clone it to change how it recognizes revenue.** (In Use cannot be unchecked, by anyone, administrators included.)
- Delete refused: **This template is used by posted revenue, so it can't be deleted. Clone it to change how it recognizes revenue.** (In Use) or **This template is used by N contract line(s). Give them another template first, then delete it.**

### 3.7 Rounding and multi-currency

How amounts are rounded and how currencies are kept apart.

#### What it does

Rounds every amount to 2 decimals and keeps one total, one run and one journal file (or column) per currency.

#### Who it's for

Finance teams in multi-currency organizations; anyone reconciling cents.

#### Why use it

Rounding never accumulates over months, and currencies are never added together by mistake.

#### Rounding

- Every earned amount and every This period amount is rounded to 2 decimals, half up. Posted amounts are rounded to 2 decimals.
- Because the calculation is cumulative, rounding never accumulates: an Equal Split line reaches its basis exactly on its last day or month.

#### Multi-currency

- Each line uses its contract line's currency. Revenue is never converted.
- Invoice items and expenses in another currency are converted to the contract line's currency for its **Invoiced Amount** and the not-to-exceed cap, with the same rates as the roll-up. An amount is re-converted only when its source changes, with a safety net when the rate drifts by more than 5 %.
- A run posted with several currencies creates one run (summary) per currency, and is reversed as a whole.
- KPI chips, the footer, the dialogs and the Monthly view totals show one total per currency and never add currencies together.
- In a single-currency organization, the project's currency is used and one run is created per post.
- In the journal export, choose one file per currency or a currency column (see [5.1 Export journal](#feature-5-1)).

## 4. Contracts and billing

### 4.1 Contract lines kept in sync

Klient PSA builds each project's service contract and contract lines from its billing setup and keeps them up to date.

#### What it does

Creates, updates and removes contract lines when the project, its approved proposal, its milestones or its billing change, so revenue recognition always has current lines.

#### Who it's for

Project managers and project accountants who set up projects; finance teams who rely on accurate contract lines.

#### Why use it

Contract lines match what was sold and how the project is billed.

#### When lines are kept in sync

Automatic sync runs when a project is saved and all of these are true:

- Klient Configuration **Default Contract Grouping** is not **Off**.
- The project is **Billable** and is not a project template.
- The project has **Include in Rev Rec** or **Create Contract** checked.
- The person saving can create and edit service contracts and contract lines (otherwise the sync is skipped).

On a new install, **Default Contract Grouping** is blank, which means on. Upgrading to 51.15 sets it to **Off** (a value an admin already chose is kept), so nothing changes until an administrator clears it or picks Line, Phase or Role (see the Admin Guide). If the upgrade can't set it, the admin who installed gets an email. Once it is on, existing projects get their lines the next time they are saved, or with **Create Contract**.

#### Building lines for existing projects

- An administrator opens the Klient Utilities tab, finds **Build contract lines for revenue recognition projects (backfill)**, picks a project or leaves it blank for all, clicks **Preview** (the count and a warning), then **Yes, build N project(s)**. A summary email follows.
- It covers billable projects with **Include in Rev Rec** or **Create Contract**, keeps lines already invoiced or recognized, and never creates or deletes billing. Your own validation rules or flows on contract lines may run; a project they stop is listed as failed in the email.
- With **Default Contract Grouping** still **Off**, the lines are built, but later project saves don't keep them up to date, except on Create Contract projects.
- It needs create and edit access to service contracts and contract lines.

#### What triggers a sync

- Creating a project with a billing type, or cloning or importing one.
- Changing the project's **Billable**, **Billing Type**, **Expected Revenue**, **Project Budget**, start or end date, **Contract Grouping**, Account, **Revenue Template**, **Include in Rev Rec** or **Create Contract**. Checking Include in Rev Rec later builds the contract.
- Changing the source proposal (project, Contract Grouping, dates, billing type, account, status, contract) or adding, editing or deleting its proposal lines.
- Adding a Project Billing, or changing its **Invoiced** flag or project (amount and date edits do not resync).
- Changing milestone tasks (deleting a milestone removes its line).

#### Where the lines come from

1. **The proposal**: the proposal that already has the contract, else the newest **Approved** or **Client Accepted** proposal, else the proposal you clicked **Create Contract** on. Draft proposals don't change the contract.
2. **The project itself**: its billing type and **Expected Revenue**.

- Fixed fee, milestone and expense scope map one to one.
- Milestone tasks with a **Milestone Payment** get their own line (Unit Milestone, amount = the payment, dates = the task's start and due dates), unless a proposal line covers that task.
- Lines built from the project share its **Expected Revenue** (minus milestone lines and lines added to the budget by hand), so the contract total equals Expected Revenue. The same applies to **Project Budget** and budgeted cost.
- A fixed-fee project with milestone payments and no Expected Revenue gets Expected Revenue = the sum of its milestone payments.

#### Contract Grouping: One line, By phase, By role

Hourly (Time & Expense) work is grouped by **Contract Grouping**: the project's value, else the proposal's, else Klient Configuration **Default Contract Grouping**, else one line.

| Contract Grouping | Lines created |
| --- | --- |
| **One line** | One line for the hourly work. |
| **By phase** | One line per top-level task. Each line carries its phase task, so time under that phase is attributed to it. Also applies to fixed-fee projects: one line per top-level task with revenue, measured by its own task %. |
| **By role** | One line per project role, weighted by scheduled revenue. Time is attributed by the project role on the time entry. |

Product, price book, discount, markup and sale price on a grouped line are copied only when every grouped line agrees; otherwise they are left blank.

#### Default Revenue Template on a new line

- A line that already has a **Revenue Template** keeps it; syncs never overwrite it.
- A new line (or a line without a template) gets the template set by its source (for example a subscription template on a product line), else the project's **Revenue Template**.
- Otherwise a template is picked from the line's billing method, but only if a template with that preset exists in your organization (none is created): milestone lines → **Milestones**; task-measured product lines → **Fixed fee (task %)**; Time & Expense → **Time & Materials**; Fixed Fee, Installment or Immediate → **Fixed fee (hours %)**; % Complete → **Fixed fee (task %)**; Retainer or Recurring → **Retainer / Managed services (monthly)**.

#### What you can edit on a contract line

| Who owns it | Fields | Where to change it |
| --- | --- | --- |
| The contract sync (overwritten on every sync) | Scope Key, Billing Type, Unit, Task, Contract Line Amount, start and end dates, Hours, Quantity, Budgeted Cost, Description, Product, Price Book, Discount %, Markup %, Sale Price, Add to Budget | At the source: the project, the proposal or the milestone task. A product line's Task is kept once set. |
| Finance (never overwritten) | **Revenue Template** (once set), **Not-to-Exceed Amount**, **Hold Revenue**, **Release Date**, **Expiry Date**, **Approved Progress %**, **Rollover Months**, **Rollover Cap %**, **Standalone Selling Price**, invoiced and recognized totals | On the contract line. |
| Read-only | **Scope Key**, **Segment Start Date**, **Segment Opening Recognized**, **Allocated Amount** | Set by Klient PSA. |

#### Guard rails

- One contract per project. Lines are matched by **Scope Key**, so re-syncs update lines in place and never duplicate them. Lines that existed before are adopted when their task, billing type and unit match. The single project line that 51.14 created is replaced by the detailed lines, unless it is invoiced or recognized.
- A line whose scope is gone is deleted only if nothing is invoiced or recognized on it. Otherwise it is kept: **Kept contract line {X} (no longer in the billing setup, but invoiced or recognized).**
- **Never counting revenue twice**: if the project's lines would change shape (for example one line ↔ a line per phase) while a line that would go away is recognized or invoiced, the project keeps its lines and the sync says: **{Project} keeps its contract lines: line {X} is recognized or invoiced, and the new lines would count that revenue twice. Reverse it first, or change the lines by hand.**
- Changing the amount, allocated amount, dates or template of a line with posted revenue opens a new segment (see [2.5 Late changes and catch-up](#feature-2-5)).
- Contract lines created by the sync have **Add to Budget** off, so Expected Revenue and budget are never counted twice.
- Invoiced Project Billing is never deleted. When a sync removes a line that held non-invoiced billing, billing is rebuilt for the new lines so the project is still invoiced (not for projects billed by milestones).
- Retainer billing built from a contract line keeps **Bill On Overage**, **Excess Rate** and **Pre-Paid Hours Limit** from the billing type.
- Each build is all or nothing; an error is shown on the saved record. In a bulk save, one failing project does not block the others.

#### The project Create Contract checkbox

- Checking **Create Contract** builds the contract, also on an existing project.
- A project created with Create Contract checked gets its Project Billing from the contract lines. Other projects keep billing from the project; automatic lines never create billing.
- With **Default Contract Grouping** = **Off**, Create Contract keeps its 51.14 behaviour: errors are logged without blocking the save, and non-billable projects and project templates get no contract. If the user lacks the access Create Contract needs, the Project Billing it would replace is kept (nothing is deleted).
- With automatic lines on, syncs from proposal, billing, task and project edits run a moment later in the background; Create Contract and new projects build at once.

#### How to Use It

1. Set up the project as usual (billing type, Expected Revenue, dates, milestones), or approve its proposal.
2. Optionally set **Contract Grouping** on the project or proposal.
3. Check **Include in Rev Rec** and save. The service contract and its lines are built or updated.
4. Open the service contract and check each line's **Revenue Template** and finance fields.

### 4.2 Proposal Create Contract

Builds or updates the project's contract from a proposal, on demand.

#### What it does

Builds the project's one service contract from the proposal lines, rebuilds non-invoiced Project Billing from them and removes old lines that no longer match (only lines created with the contract; lines added by hand are kept).

#### Who it's for

Sales operations, project managers and project accountants turning an accepted proposal into a contract.

#### Why use it

Start from exactly what the customer accepted.

#### How to Use It

1. Open the proposal.
2. Click **Create Contract**. The button is always visible: click it again to update the same contract.
3. Read the message (below).

#### Messages

- **Contract {name} created with N lines.**
- **Contract {name} already matches this proposal. Nothing changed.** Clicked again, nothing to do.
- **Contract {name} updated from this proposal (the project already had it): N lines added, N lines updated, N lines removed.** The existing contract was refreshed.
- **Kept N line(s) that no longer matches the proposal because it is invoiced or recognized: check it is not counted twice.** Review those lines.
- **Kept N line(s) added to the contract by hand (a change order)…** Hand-added lines are never removed.
- **N line(s) with recognized revenue changed: a new revenue segment starts after the last posted period.** See [2.5](#feature-2-5).
- **Contract lines total {amount}; the project's Expected Revenue is {amount} ({difference} less/more). Expected Revenue was not changed.** Create Contract never changes a filled-in Expected Revenue: fix the lines or update it yourself.
- **Project is not available for this proposal.** Link the proposal to a project.
- **The project must be billable (and not a template) to have a contract.** Check Billable on the project.
- **There is nothing to put on the contract: the proposal has no lines.** Add proposal lines.
- Another proposal of the project already has the contract: the click is refused with a message naming that proposal, and nothing is written. Click Create Contract on that proposal.
- With **Default Contract Grouping** = **Off** (the 51.14 behaviour), a second click on a proposal that already made the contract is refused with a message and changes nothing.

#### Tips

- You need create and edit access to service contracts and contract lines, delete access to contract lines, edit access to the proposal's contract, and to each field the build writes. Otherwise a message lists the missing fields.

### 4.3 Line billing types and not-to-exceed caps on invoices

Contract lines on tasks can bill differently from the project, and a not-to-exceed amount caps what is invoiced.

#### What it does

Supports blended billing (for example time and materials inside a fixed-fee project) and capped billing, directly from contract lines, when generating invoices.

#### Who it's for

Billing teams and project accountants who invoice mixed or capped contracts.

#### Why use it

Invoices follow the contract without workarounds, and nothing is billed above an agreed maximum.

#### Scope

These rules apply only to projects with **Include in Rev Rec** or **Create Contract** checked. Every other project invoices exactly as before.

#### Line billing types (task trees)

- A contract line on a task covers that task and all its sub-tasks; the nearest line wins.
- Time under a **Time & Expense** line is invoiced as time, even on a Fixed Fee or Retainer project.
- Time under any other line (fixed fee, milestone…) is not invoiced as time.
- Time no line covers follows the project's billing type. Projects without task lines are unchanged.
- Retainer billing leaves time under a Time & Expense line out of its hours and amounts.

#### Not-to-exceed caps (T&E maximum)

- A Time & Expense line's **Not-to-Exceed Amount** caps its time and expenses overall (already invoiced plus this run, oldest first).
- The entry that crosses the cap is billed for what still fits, with the note **Partly billed: X of Y h. The rest is over the not-to-exceed amount of N on contract line L.** Cap notes go to staff on the invoice's Chatter feed (or a Log record when feeds are off), never to the invoice Notes the customer PDF prints.
- An expense that crosses the cap is billed for the part that fits, with the invoice note **Expense of {date} partly billed: X of Y. Z left off, over the not-to-exceed amount of N on contract line L.** The expense stays open: the rest is billed on a later invoice once there is room. It is never billed twice, and a write-down of a fully billed expense is not billed again.
- Entries entirely above the cap are not put on the invoice; they stay billable.
- An invoice the cap leaves with nothing to bill is kept, so no invoice number is skipped, with the note **This invoice has nothing to bill: the not-to-exceed amount was already reached. It was kept so no invoice number is skipped; cancel it instead of deleting it.**
- Known limits: a write-down on a partly billed capped expense, and the rest of a capped time entry, are not tracked. Review them by hand.
- The project's and the contract line's **Invoiced Amount** show what was billed.
- The Create Batch Invoice page shows a message per line: **{Line}: N of time/expenses not billed (K entries left out), over the not-to-exceed amount of N on contract line L.**

#### Other invoice rules on these projects

- **Prepaid revenue limit**: a retainer Project Billing that bills overage and has no **Pre-Paid Hours Limit** covers time up to its contract line's **Not-to-Exceed Amount** (by default, the retainer amount). Time above it is overage.
- **Negative milestones**: a completed milestone with a negative **Milestone Payment** creates a negative fixed-fee item (a credit) on the invoice, when the milestone is created or completed after the 51.15 upgrade. An invoice whose total ends below zero is not sent to Xero or QuickBooks: **Not sent to Xero: this invoice totals below zero; record it as a credit note in Xero.**
- **Invoiced Amount** on a contract line counts the items of its task and sub-tasks, the same rule as the cap.

#### How to Use It

1. Add a contract line on the task (or phase) that bills differently, with its own **Billing Type**.
2. To cap time and expenses, set **Not-to-Exceed Amount** on the Time & Expense line.
3. Generate invoices as usual and read the not-to-exceed messages, if any.

#### Tips

- Line billing types replace the old workaround of putting time on hold for billing.

### 4.4 Totals on project and contract

Revenue recognition keeps recognized, deferred and unbilled totals on projects, service contracts and contract lines.

#### What it does

Updates **Recognized To Date** from the posted transactions and shows deferred and unbilled revenue next to what was invoiced.

#### Who it's for

Finance leaders, project managers and account managers who need the revenue position of a project or contract.

#### Why use it

Use the totals in list views, reports and dashboards without exporting anything.

#### Fields

| Object | Field | Meaning |
| --- | --- | --- |
| Contract Line | **Invoiced Amount** | Sum of the invoice items attributed to the line (each time and expense item counts on exactly one line). A Time & Expense line includes its invoiced expenses. |
| Contract Line | **Allocated Amount** | The revenue basis after standalone selling price allocation (see [4.5](#feature-4-5)); blank when the line is not allocated. |
| Contract Line | **Recognized To Date** | Recalculated from the line's posted revenue recognition transactions, including reversals. |
| Service Contract | **Total Contract Amount** | Sum of the lines' Contract Line Amount (the sold price, not the allocated amount). |
| Service Contract | **Total Billed** | Sum of the lines' Invoiced Amount. |
| Service Contract | **Recognized To Date** | Sum of the lines' Recognized To Date. |
| Service Contract | **Deferred Revenue** | Billed but not yet recognized: Total Billed minus Recognized To Date, when positive. |
| Service Contract | **Unbilled Revenue** | Recognized but not yet billed: Recognized To Date minus Total Billed, when positive. |
| Project | **Invoiced Amount** | Total invoiced, after discounts and before taxes. Expense items count only when their expense line is invoiced. On projects with Include in Rev Rec or Create Contract, milestones billed on account invoices count on their project. |
| Project | **Recognized To Date** | Revenue recognized to date, from posted transactions. |
| Project | **Deferred Revenue** | Invoiced Amount minus Recognized To Date. Can be negative (unbilled) on the project. |
| Project | **Revenue Backlog** | Total Billable Amount minus Recognized To Date. |

#### How to Use It

1. Open a project or service contract to see its totals.
2. Add the fields to list views or reports for a portfolio view.

#### Tips

- A service contract is never both deferred and unbilled: one of the two is always 0.
- Recognized totals change only when a run is posted or reversed, not when you retrieve.
- These Invoiced Amount rules apply to projects with Include in Rev Rec or Create Contract. For invoices created before release 51.15, an administrator runs **Recalculate Invoiced Amount on contract lines (Revenue Recognition)** in Klient Utilities once, right after upgrading and before the first invoice run (see the Admin Guide).

### 4.5 Standalone selling price allocation

Splits a contract's price across its fixed-price lines in proportion to their standalone selling prices (ASC 606 / IFRS 15).

#### What it does

When two or more fixed-price revenue lines of a contract have a **Standalone Selling Price**, their summed Contract Line Amount is split in proportion to those prices into **Allocated Amount**, which becomes the revenue basis.

#### Who it's for

Controllers and revenue accountants who allocate bundled or discounted deals.

#### Why use it

A bundle discount is spread fairly, so each product recognizes its share of the price, not its invoice amount.

#### Rules

- Allocated Amount = the lines' total Contract Line Amount × this line's SSP ÷ their total SSP. Rounding cents go to the line with the largest SSP.
- Time & Materials and Billing Event lines, lines without a revenue template and lines without an SSP keep their own Contract Line Amount as the basis.
- Allocation is recalculated whenever a contract line is added, changed or removed. **Allocated Amount** is read-only.
- Invoices still follow the **Contract Line Amount**, so the difference shows as deferred (allocated below the price) or unbilled (allocated above it).
- Milestone payments on an allocated line are scaled by the same ratio. The Why panel shows **{X} allocated by standalone selling price (sold at {Y}, SSP {Z})**.
- Contracts without standalone selling prices recognize the Contract Line Amount.

#### How to Use It

1. Fill **Standalone Selling Price** on the contract lines. Finance can change it; syncs keep the value entered.
2. Check **Allocated Amount** on each line, or the **Contract Revenue** dashboard (see [5.4](#feature-5-4)).

## 5. Reporting and accounting

### 5.1 Export journal

Exports posted revenue recognition as a balanced journal file for your accounting system.

#### What it does

Builds a CSV journal in the format of NetSuite, QuickBooks Online, Xero, Sage Intacct, a generic layout or your own format, with debits and credits to your GL accounts, and marks the lines as exported.

#### Who it's for

Accountants who book revenue in the general ledger.

#### Why use it

The ledger matches the close without retyping, every entry balances, and nothing is exported twice by mistake.

![Export journal dialog for posted revenue lines with Generic format selected and a preview showing debits equal to credits](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-export-journal-generic.png)

#### How to Use It

1. On the Lines view, go to a posted period and expand **Posted for {period}**.
2. Tick the posted lines to export, or **Select all N posted lines for the journal export**. The bar shows **N selected · {total} · N already exported**.
3. Click **Export journal**.
4. Choose the options (below) and check the **Preview**.
5. Leave **Mark as exported** checked (recommended).
6. Click **Download and mark N lines as exported** (or **Download CSV** / **Download N CSV files**).
7. Read the result: **Journal exported: N lines in {file}, marked as exported.**
8. Import the file in your accounting system.

#### Options

- **Format**: **NetSuite**, **QuickBooks Online**, **Xero**, **Sage Intacct**, **Generic** (default), and your custom formats shown as **{name} (custom)**.
- **Lines**: **Detailed**: one journal entry per transaction line. **Summarized**: one journal per run and currency, one set of lines per project.
- **Currencies**: **One file per currency** or **Currency column**. Formats without a currency column always give one file per currency ("{format} has no currency column: one file per currency.").
- **Date format**: **2026-10-31 (yyyy-MM-dd)**, **10/31/2026 (MM/dd/yyyy)**, **31/10/2026 (dd/MM/yyyy)**.
- **Separator**: **Comma ( , )** or **Semicolon ( ; )**.
- **Which transactions**: **Selected lines (N)**, with the checkbox **Also include earlier months not exported yet**; or **All matching the filters**, with **From**, **To**, **Run** (**All runs in the period** or one run), **Entry type** (**All**, **Recognition**, **Adjustment**, **Reversal**, **Breakage**) and quick picks **This month**, **Last month**, **This quarter**, **Year to date**. The page filters also apply.
- **Exported**: **Not exported only** (default) or **Include already exported**.
- **Invoices setting** (read-only): **Invoices are booked from Klient: recognition is split between Deferred and Unbilled Revenue.** or **Invoices are booked in another system: all recognition is booked against Deferred Revenue.** It is a setting for the whole org, not a choice in the dialog: an administrator sets it with the Account Code Mapping **INVOICES_BOOKED_ELSEWHERE** (Account Code = Yes or No; see the Admin Guide).
- **Add the unbilled revenue reclass on the Rev Rec Date (reverse it the next day)**: Available only when invoices are booked in another system. Adds a reclass entry for what was earned but not billed.
- **Mark as exported**: Stamps **Exported On** on each line, so it shows as exported and is not exported again by mistake.

#### Preview

- Shows **First N of M rows**, the summary (**N transaction lines → E journal entries, R rows · F files**), a balance check per currency (**Balanced** or **Not balanced**, with debits and credits), the first 10 rows and the GL accounts used.
- A live count shows the lines and total that will be exported.

![Export journal dialog with invoices booked in another system, the unbilled revenue reclass option ticked and a balanced preview](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-export-journal-invoices-elsewhere-reclass.png)

#### Journal rules

- For each transaction line with a positive amount: **debit Deferred Revenue** for the part that was billed ahead (up to what was billed beyond what was recognized before), **debit Unbilled Revenue** for the rest, and **credit Revenue** for the full amount.
- Negative amounts use the same accounts with the sides swapped. A reversal mirrors the line it reverses.
- **Billing catch-up**: when billing on a line grew since its previous transaction, the part of the revenue earned before that is now billed moves **debit Deferred Revenue / credit Unbilled Revenue**, also on a 0.00 billing catch-up transaction; the reverse when an invoice is credited.
- Debits equal credits for every entry and every file.
- The journal date is the transaction's Rev Rec Date.
- Journal id: Detailed uses the transaction name; Summarized uses the run name (with the currency in multi-currency organizations). QuickBooks ids are trimmed to 21 characters.
- Memo: Detailed "{Entry type} {project} / {contract line}: {reason}"; Summarized "Revenue recognition {project}" (up to 255 characters).
- Sage Intacct, Generic and custom formats credit a task's own revenue GL account when one is mapped; QuickBooks Online, Xero and NetSuite always credit the Revenue account.
- A reversed line and its reversal are left out together (they net to zero), unless the reversed line was already exported.
- Lines posted before release 51.15 are never exported, so revenue already booked in your ledger is not booked twice.
- **Invoices booked in another system**: every recognition debits Deferred Revenue (credits it for a negative amount), so Deferred Revenue works as the clearing account against the other system's invoices.
- **Unbilled revenue reclass**: one extra entry per currency on the Rev Rec Date, journal **RECLASS_{yyyyMMdd}_{currency}**, debit Unbilled Revenue / credit Deferred Revenue for what each contract earned beyond what was billed on it, netted per contract. Its memo reads **Unbilled revenue reclass {contract} at {date}, reverse on {next day}**. Klient PSA does not create the reversing entry: reverse it in your accounting system (for example as an auto-reversing journal).

#### Columns by format

- **NetSuite**: External ID, Date, Subsidiary (blank), Currency, Account, Debit, Credit, Memo, Name (customer)
- **QuickBooks Online**: Journal No., Journal Date, Currency, Account Name, Debits, Credits, Description, Name. The GL mapping should hold the account name.
- **Xero**: *Narration (journal id), *Date, Description (memo), *AccountCode, *TaxRate (Tax Exempt), *Amount (debit positive, credit negative). No currency column: one file per currency.
- **Sage Intacct**: JOURNAL (journal symbol, default GJ), DATE, DESCRIPTION (journal id), LINE_NO, ACCT_NO, DEBIT, CREDIT, MEMO, CURRENCY. Commas are removed from text.
- **Generic**: Date, Journal, Account, Debit, Credit, Currency, Customer, Project, Contract Line, Entry Type, Memo, Klient Transaction
- **Custom**: Your own columns (see [5.2 Custom journal formats](#feature-5-2)).

Files are CSV (UTF-8) named **revenue-journal-{format}-{yyyy-mm-dd}[-{currency}].csv**. Text that starts with = + - or @ is prefixed with a quote so spreadsheets don't treat it as a formula.

#### Warnings and messages

- Re-export: **N lines were exported before. They keep their journal id, so your accounting system can reject the duplicate; if it does not, they are booked twice.**
- **N selected lines are already exported and left out. Set Exported to Include already exported to export them again.**
- **Everything selected is already exported. Set Exported to Include already exported to export it again.**
- **No posted transaction lines match the period and filters that are not exported yet.**
- **Nothing to export: select posted lines, or tick Also include earlier months.**
- **More than 3000 transaction lines. Narrow the period or the filters.**
- **Detailed takes up to 800 transaction lines in one export, and these options select N. Choose Summarized, or narrow the period or the filters.**
- **This journal would have N rows, more than the 4000 one export can hold. Narrow the period or the filters, or choose Summarized.**
- Missing GL account: **Set up the GL account for {names} first: an Account Code Mapping with Klient Object = Revenue Recognition, Klient Field API Name = REVENUE, DEFERRED_REVENUE or UNBILLED_REVENUE, and the GL account in Account Code.**
- **The file was built, but the lines could not be marked as exported: …**
- Without edit access to Exported On: **You can't mark lines as exported: ask your admin for edit access to Exported On.** The file can still be downloaded (**… Not marked as exported.**).

#### Tips

- Your GL accounts (Revenue, Deferred Revenue, Unbilled Revenue) must be set up once by an administrator in **Account Code Mappings** (see the Admin Guide). When invoices are booked in another system and you don't add the reclass, Unbilled Revenue is not needed.
- Re-export with the same **Lines** layout you used the first time. Switching Detailed ↔ Summarized changes the journal ids, so your accounting system can't spot the duplicate and the lines are booked twice.
- Exported posted lines still show in the grid, with their **Exported** date. Only the export dialog leaves them out by default.
- Export options are remembered in your browser.
- Lines of a background run not finished yet (Draft) are never exported.

### 5.2 Custom journal formats

Define your own journal layout with Account Code Mapping records.

#### What it does

Adds a format to the **Format** list of the Export journal dialog, with the columns, headers and order your accounting system expects.

#### Who it's for

Administrators and accountants whose accounting system is not one of the built-in formats.

#### Why use it

Import revenue into any accounting system without reworking the file.

#### How it works (summary)

- Each column is one **Account Code Mapping** record with **Klient Object** = Revenue Recognition. All columns of a format share the same **Description** (the format name).
- **Accounting System Field API Name** = the column header. The record name sets the column order, sorted as text (use 01, 02…).
- **Klient Field API Name** = what goes in the column: a value such as {DATE}, {JOURNAL}, {ACCOUNT}, {DEBIT}, {CREDIT}, {AMOUNT_SIGNED}, {CURRENCY}, {CUSTOMER}, {PROJECT}, {CONTRACT_LINE}, {ENTRY_TYPE}, {MEMO}, {TRANSACTION}, {RUN}, {LINE_NO} or {BLANK}; a field of the transaction line; or fixed text in double quotes.
- Invalid records are refused when saved, with a message explaining the allowed values.

#### How to Use It

1. Ask your administrator to create the format (step-by-step instructions are in the Admin Guide).
2. In the Export journal dialog, choose **{name} (custom)** in **Format**.
3. Check the **Preview**, then download.

### 5.3 Revenue Recognition dashboard in Klient Insights

A ready-made Klient Insights dashboard for recognized, deferred, unbilled and forecast revenue.

#### What it does

Shows recognized revenue this month and year, what is left to recognize, deferred and unbilled revenue, a monthly projection, a contract lines table and the deferred revenue roll-forward.

#### Who it's for

CFOs, controllers and finance leaders; executives reviewing revenue health.

#### Why use it

See what you will recognize and how deferred revenue moved, without a spreadsheet.

#### How to Use It

1. Click **Forecast** on the Revenue Recognition page, or open the **Klient Insights** tab, go to the templates gallery, section **Finance**, and open **Revenue Recognition**.
2. Use the filters **Practice**, **Accounts** and **Recognized in** (default This year).
3. To change the dashboard, click **Save as copy** (templates are read-only).

#### Widgets

- **Recognized this month**: Posted revenue dated this month, with the change versus the previous month.
- **Recognized this year**: Posted revenue dated this year.
- **Left to recognize**: Revenue basis minus recognized (sub-values **Revenue basis** and **Recognized**).
- **Deferred revenue**: Invoiced ahead, net per contract.
- **Unbilled revenue**: Earned ahead, net per contract.
- **Posted, not exported**: Posted in the period, not in a journal yet.
- **Revenue by month: posted, then projected**: Posted revenue for the last 3 months, then the projection from each line's method. % Complete after today is an estimate.
- **Recognized by project**: Top 15 projects in the period.
- **Left to recognize, by method**: Donut by Template Type.
- **Work scheduled ahead, at bill rate**: Scheduled assignments from this week to 6 months ahead.
- When some projects are too large to include, a widget shows **N projects left out of these figures: too much to calculate in one view. Filter by account or practice to see them.**
- **Contract lines**: Table: Contract, Line, Method, Sold, Revenue basis, Recognized, Left, Invoiced, Billed ahead (line), Earned ahead (line), with totals.
- **Deferred revenue roll-forward**: Table by month: Opening balance, + Billed, − Recognized, Closing balance, Deferred (billed ahead), Unbilled (earned ahead), netted per contract.

#### Tips

- For one contract, use the **Contract Revenue** dashboard (see [5.4](#feature-5-4)).
- The dashboard uses the same scope as the page: contract lines with a revenue template on projects with Include in Rev Rec, not archived and not templates. Runs are read team-wide, whoever posted them.
- The Klient Billing And Invoicing permission sets grant the Klient Insights tab and the dashboard, so finance users can open Forecast.
- Deferred and unbilled cards are netted per contract (a contract is never both). The per-line Billed ahead and Earned ahead columns are not totalled. Background runs not finished yet (Draft) are left out.

### 5.4 Contract Revenue dashboard

A Klient Insights dashboard for one service contract, shown at the top of the contract's record page, above its contract lines.

#### What it does

Shows the contract's value and how it is allocated, what was recognized and what is left, deferred and unbilled revenue, and each line month by month.

#### Who it's for

Account managers, project managers and finance teams who look after a contract.

#### Why use it

See where a contract stands from its own record, without a report.

![Service contract record page showing its contract lines and the Contract Revenue dashboard with contract value, recognized, left to recognize, deferred and unbilled revenue](https://klient.com/wp-content/uploads/2026/11/revenue-recognition-contract-revenue-dashboard.png)

#### How to Use It

1. Open a service contract: the dashboard shows at the top of the record page, then the **Contract Lines** related list (with Standalone Selling Price and Allocated Amount).
2. Or open **Klient Insights** > templates gallery > **Finance** > **Contract Revenue** and choose a contract in the **Contract** filter.

#### Widgets

- Cards **Contract value** (revenue basis, with **Sold** and **Standalone**), **Recognized** (posted to date), **Left to recognize** (remaining performance obligation), **Deferred revenue** and **Unbilled revenue** (net per contract).
- Posted revenue by month, then what the engine will recognize (% Complete after today is an estimate).
- **Contract value by method**, **Value, invoiced and recognized, by line**, the deferred revenue roll-forward and **Revenue by contract line, month by month** (15 months, then **Later**).
- **Contract lines** table: Line, Method, Sold, Standalone price, Revenue basis, Recognized, Left, Invoiced, Billed ahead and Earned ahead (line).

#### Tips

- Revenue basis = the Allocated Amount when the contract is allocated (see [4.5](#feature-4-5)), else the Contract Line Amount.
- The **Contract Revenue Page** is the default desktop record page for service contracts. If your organization uses its own contract page, an administrator assigns this one (or adds the dashboard) in the Lightning App Builder.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Period and Rev Rec Date | The Revenue Recognition page | Choose the date to recognize to and see the period state and lock |
| 1.2 | KPI chips and Needs review | The Revenue Recognition page | See the period totals and jump to lines that need a decision |
| 1.3 | Lines grid and columns | The Revenue Recognition page | Review each contract line with its amounts, by contract |
| 1.4 | Filters and All projects | The Revenue Recognition page | Close by account, region, practice or project |
| 1.5 | Exceptions panel | The Revenue Recognition page | Find and fix negative, capped, unassigned, undated or on-hold lines |
| 1.6 | Why this amount panel | The Revenue Recognition page | Explain any amount and its inputs |
| 1.7 | Monthly view and runs | The Revenue Recognition page | See 12 months of recognized revenue and the runs |
| 1.8 | Download this view (CSV) | The Revenue Recognition page | Keep a review workpaper |
| 1.9 | Forecast button | The Revenue Recognition page | Open the revenue forecast dashboard |
| 2.1 | Change an amount | Month close | Override an amount with a reason |
| 2.2 | Post lines | Month close | Post the period as a run |
| 2.3 | Reverse latest run | Month close | Undo the latest run with a reason |
| 2.4 | Period lock (Revenue Closed Through) | Month close | Prevent changes to closed periods |
| 2.5 | Late changes and catch-up | Month close | Handle late time, milestones and contract changes |
| 3.1 | Contract lines are the revenue lines | How revenue is calculated | Know which lines appear and where delivery goes |
| 3.2 | Revenue templates and Template Types | How revenue is calculated | Choose how a line earns revenue |
| 3.3 | Presets | How revenue is calculated | Set up a template in one choice |
| 3.4 | Cap, floor, hold and expiry | How revenue is calculated | Limit, hold or release revenue on a line |
| 3.5 | Revenue Source | How revenue is calculated | Recognize against the contract amount or invoices |
| 3.6 | In Use lock | How revenue is calculated | Protect templates used by posted revenue |
| 3.7 | Rounding and multi-currency | How revenue is calculated | Understand cents and currencies |
| 4.1 | Contract lines kept in sync | Contracts and billing | Get contract lines automatically from the billing setup |
| 4.2 | Proposal Create Contract | Contracts and billing | Build or refresh a contract from a proposal |
| 4.3 | Line billing types and not-to-exceed caps | Contracts and billing | Invoice blended and capped contracts |
| 4.4 | Totals on project and contract | Contracts and billing | See recognized, deferred and unbilled revenue on records |
| 4.5 | Standalone selling price allocation | Contracts and billing | Allocate a contract's price by standalone selling price |
| 5.1 | Export journal | Reporting and accounting | Send posted revenue to the accounting system |
| 5.2 | Custom journal formats | Reporting and accounting | Match any accounting system's import layout |
| 5.3 | Revenue Recognition dashboard | Reporting and accounting | Forecast and analyze revenue in Klient Insights |
| 5.4 | Contract Revenue dashboard | Reporting and accounting | See one contract's revenue on its record page |

**Total Features: 30**

## Related documentation

### Getting started

- [Revenue Recognition - Feature Spotlight](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PqPKAU)
- [Revenue Recognition - Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PjxKAE)
- [Revenue Recognition - eLearning](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QEbKAM)

### Administration

- [Revenue Recognition - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM) (Revenue Closed Through, Default Contract Grouping, GL accounts and custom journal formats, permissions)

### Reference

- [Contract Line - Object Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFoXKAW)
- [Service Contract - Object Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFmvKAG)
- [Account Code Mapping - Object Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXAnKAO)

### Related features

- [Klient Insights - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000caTt0AI)
- [Generate Invoice - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KkHKAU)
