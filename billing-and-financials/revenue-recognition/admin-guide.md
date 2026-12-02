---
title: "Revenue Recognition - Admin Guide"
type: "Admin Guide"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-11-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM"
keywords: "revenue recognition, Salesforce revenue recognition, PSA revenue recognition, deferred revenue, unbilled revenue, month-end close, revenue journal export, contract lines, revenue templates"
---

# Revenue Recognition - Admin Guide

> Set up Revenue Recognition in Klient PSA: user access, revenue templates and presets, automatic contract lines, the Revenue Closed Through period lock, journal export GL accounts and custom formats, page layouts, and tro

*Admin Guide · [Revenue Recognition](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM)*

---

Admin Guide

# Revenue Recognition

Set up Revenue Recognition in Salesforce: user access, revenue templates, automatic contract lines, Create Contract on proposals, standalone selling price, the Contract Revenue page, building contract lines for existing projects, the period lock, journal export GL accounts and page layouts, plus troubleshooting.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)
- [3. Security and scope](#security)
- [4. Known limits](#limits)

---

## 1. Setup Steps

Upgrading from an earlier version of Revenue Recognition? Your revenue templates get a preset automatically and **Default Contract Grouping** starts at **Off**, so no contract lines are built on project save until you turn them on (Step 3) and build them for existing projects (Step 5). Do every step below, then finish with Step 14 and Step 15. Revenue recognition lines posted before 51.15 stay in the history but are never exported by the journal export and get no billing catch-up, so nothing is booked twice. Upgrades don't add picklist values: before Step 2, add Milestones, Time & Materials and Hold to the Template Type picklist of Revenue Template (Krow__Revenue_Template__c).

### Step 1 — Give users access to Revenue Recognition (Salesforce admin)

▼

**Why:** Only finance users see revenue recognition: the page, the transactions, the Contract Revenue dashboard and the Revenue Recognition dashboard in Klient Insights. Access comes from the Klient Billing And Invoicing permission sets (Admin, User or Read Only) or the legacy **Krow Admin** and **Krow Mini** permission sets. Consultants and project managers who have only the project, resource or time permission sets see nothing.

**Where:** Salesforce, signed in as a **System Administrator**.

Choose the permission set group for each user:

- **Klient Admin (Klient_Admin)** or **Klient User (Klient_User)**: include Klient Billing And Invoicing Admin or User. View the page, post lines, reverse the latest run, export journals and mark lines as exported.
- **Klient User Read Only (Klient_User_Read_Only)**: includes Klient Billing And Invoicing Read Only. View the page and the lines only. Cannot post, reverse or mark lines as exported.

1. Click the **gear icon** (top right) → **Setup**. In the **Quick Find** box (top left), type **Permission Set Groups** and open it.
2. Click **Klient User** (or **Klient Admin**, or **Klient User Read Only**).
3. Click **Manage Assignments**.
4. Click **Add Assignment**.
5. Select the users.
6. Click **Next**, then **Assign**.

Runs are team-wide: every user with this access sees, exports and reverses every run, whoever posted it. No sharing setup is needed.

If you build your own permission set groups, include **Klient Billing And Invoicing User (Klient_PS4_User)** or **Klient Billing And Invoicing Admin (Klient_PS4_Admin)**, or **Klient Billing And Invoicing Read Only (Klient_PS4_RO)**, plus **Klient Billing And Invoicing Default Tabs (Klient_PS4_Default_Tabs)** and **Klient All Apex Classes and VF pages (Klient_All_Apex_Classes_and_VF_pages)**. **Mark as exported** in the journal export needs edit access to **Exported On (Krow__Exported_On__c)** on **Revenue Recognition Detail**, which the Admin and User sets include. The Billing And Invoicing sets also grant the **Klient Insights** tab and the dashboard class, so **Forecast** and the dashboards work for finance users.

**After upgrading to 51.15:** users whose access comes only from permission sets made in your org: add the **RevRec*** Apex classes to them (the Klient Billing And Invoicing permission sets include them). Without them the page says "You have no access to Revenue Recognition yet. Ask your admin to add the Revenue Recognition classes to your permission set (Klient Billing And Invoicing sets include them)."

### Step 2 — Create revenue templates with a preset (Salesforce admin)

▼

**Why:** The revenue template on each contract line decides how and when that line's revenue is recognized.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **App Launcher** (grid icon, top left), type **Revenue Templates** and open it.
2. Click **New**.
3. **Revenue Template Name**: enter a name your finance team recognizes, for example the preset name.
4. **Preset**: pick the preset that matches how you sell the work (list below).
5. Review the fields the preset filled: **Template Type**, **Revenue Source**, **Progress Measure**, **Convention**, **Cap** and **Recognize Unused at Expiry**.
6. Click **Save**.
7. Repeat for each way your organization recognizes revenue.

Presets and what they set:

| Preset | Template Type and options |
| --- | --- |
| **Subscription / Support (daily)** | Equal Split, Convention Daily, Cap Basis |
| **Retainer / Managed services (monthly)** | Equal Split, Convention Monthly, Cap Basis |
| **Retainer with rollover** | Time & Materials, Cap Basis, Recognize Unused at Expiry on, unused hours roll over |
| **Time & Materials** | Time & Materials, Cap No cap |
| **Time & Materials (capped)** | Time & Materials, Cap Not-to-exceed amount |
| **Fixed fee (hours %)** | % Complete, Progress Measure Hours, Cap Basis |
| **Fixed fee (task %)** | % Complete, Progress Measure Tasks % complete, Cap Basis |
| **Fixed fee (approved %)** | % Complete, Progress Measure Approved %, Cap Basis |
| **Milestones** | Milestones, Cap Basis |
| **Point-in-time delivery** | Milestones, Cap Basis (the line's own task is the event) |
| **Billing event** | Billing Event, Revenue Source Invoiced Amount, Cap Basis |
| **Prepaid hours block** | Time & Materials, Cap Basis, Recognize Unused at Expiry on |

Rules to know when you edit a template:

- A **Billing Event** template needs **Revenue Source** = **Invoiced Amount**. Other templates use **Contract Line Amount** or **Invoiced Amount**.
- No preset exists for **Hold**: choose **Template Type** = **Hold** directly. Hold recognizes nothing until the contract line's **Release Date**.
- Once a posted run uses a template, **In Use (Krow__In_Use__c)** is checked and the method fields are locked. To change how it recognizes revenue, click **Clone**, adjust the copy and use the copy on the contract lines. The copy starts with **In Use** unchecked.
- A template that is **In Use**, or set on contract lines, can't be deleted.

![New Revenue Template form with the Preset list open above Progress Measure, Convention, Cap and In Use](https://klient.com/wp-content/uploads/2026/11/revenue-template-preset-list.png)

### Step 3 — Turn on automatic contract lines (Salesforce admin)

▼

**Why:** Klient builds and keeps each project's contract lines in sync, so finance doesn't create them by hand.

**Where:** Salesforce, signed in as a **System Administrator**.

On a new install, **Default Contract Grouping** is blank, which means automatic contract lines are already on: change it only to group hourly work by phase or role. When you upgrade to 51.15, the install sets it to **Off** (a value an admin already chose is kept), so contract lines are not built on project save until you clear it or enter **Line**, **Phase** or **Role**.

1. Click the **gear icon** (top right) → **Setup**. In **Quick Find**, type **Custom Settings** and open it.
2. Next to **Klient Configuration (Krow__Krow_Configuration__c)**, click **Manage**.
3. Next to the existing record (usually named **Default**), click **Edit**.
4. **Default Contract Grouping (Krow__Default_Contract_Grouping__c)**: clear the value for one contract line per project, or enter one of the values below.
5. Click **Save**.

One line for hourly work (same as leaving the field blank):

`Line`

One line per top-level task (phase):

`Phase`

One line per project role:

`Role`

No automatic contract lines on save:

`Off`

Lines are built only for billable projects that have **Include in Rev Rec** or **Create Contract** checked (Step 4). Fixed fee, milestone and expense work always get their own lines. The user who saves the project needs create and edit access to **Service Contract** and **Contract Line**.

Turning it on doesn't build lines for existing projects until they are saved. To build them all at once, run the backfill (Step 5).

If the upgrade could not set the field to **Off**, the admin who installed it gets the email "Klient PSA 51.15: automatic contract lines are still on". If you are not ready for automatic contract lines, enter **Off** in **Default Contract Grouping**.

With **Off**, Create Contract keeps its 51.14 behaviour: it works on any project with **Create Contract** checked, and errors are logged without blocking the save. On a proposal, a second click, or a click on another proposal when one proposal of the project already owns the contract, is refused with a message and changes nothing. Create Contract on a proposal keeps every Project Billing that is already invoiced and bills only the rest of the contract total; the message says how many invoiced billings were kept. This costs one or two extra queries when the project already has billing.

![Klient Configuration record in Setup showing the Default Contract Grouping value and the Revenue Closed Through date](https://klient.com/wp-content/uploads/2026/11/klient-configuration-revenue-closed-through-grouping.png)

### Step 4 — Include projects in revenue recognition (Salesforce admin or finance lead)

▼

**Why:** Only projects with Include in Rev Rec checked appear on the Revenue Recognition page and get automatic contract lines.

**Where:** Salesforce, signed in as a user who can edit projects (for example a **System Administrator**).

1. Click the **App Launcher** (grid icon), type **Projects** and open it.
2. Open the project.
3. Click **Edit**.
4. Check **Include in Rev Rec (Krow__Include_in_Rev_Rec__c)**.
5. Optional: **Revenue Template**: pick the template new contract lines of this project should start with.
6. Optional: **Contract Grouping (Krow__Contract_Grouping__c)**: pick **One line**, **By phase** or **By role** to override the org default for this project. You can set the same field on a proposal.
7. Click **Save**.
8. Open the project's **Service Contract** and check that each contract line has a **Revenue Template**.

The method always comes from the contract line's **Revenue Template**. The project's **Revenue Template** only fills contract lines that don't have one yet; it never replaces a template already on a line. Existing projects get their lines the next time they are saved, or when **Create Contract** is checked. To build lines for all existing projects at once, run the backfill (Step 5).

### Step 5 — Build contract lines for existing projects with the backfill (Salesforce admin)

▼

**Why:** Existing projects get contract lines only when they are saved. The backfill builds them for every revenue recognition project in one run, so nobody has to open and save each project.

**Where:** Salesforce, on the Klient Utilities tab, signed in as a **Klient admin** (the Klient Admin custom permission, or edit access to Klient Configuration) with create and edit access to **Service Contract** and **Contract Line**. Other users get "Only a Klient admin can run this."

Do Step 3 and Step 4 first. If **Default Contract Grouping** is still **Off**, the backfill builds the lines now, but later project saves don't keep them up to date, except on projects with **Create Contract** checked.

1. Click the **App Launcher** (grid icon), type **Klient Utilities** and open it.
2. Find **Build contract lines for revenue recognition projects (backfill)**.
3. **Project**: pick one project, or leave it blank to build every revenue recognition project.
4. Click **Preview**.
5. Read how many projects will be processed and the warnings below the count.
6. Click **Yes, build N project(s)**.

The backfill covers billable projects with **Include in Rev Rec** or **Create Contract** checked. It creates the service contract where one is missing and builds or updates the contract lines. Lines already invoiced or recognized are kept, and billing is never created or deleted. On a project that has the single contract line 51.14 created, the backfill (like Create Contract) replaces it with the detailed lines, unless it is invoiced or recognized. Your org's own validation rules or flows on contract lines may run and can stop a project.

When it finishes, you get the email "Klient PSA: contract lines backfill finished - N synced, M failed". It counts the contracts created and the lines inserted, updated, deleted and kept, and lists the first warnings for failed projects.

### Step 6 — Show Standalone Selling Price and Allocated Amount on contract lines (Salesforce admin)

▼

**Why:** When a contract bundles several fixed-price products, finance checks each line's standalone selling price and the amount Klient allocates to it for revenue.

**Where:** Salesforce, signed in as a **System Administrator**. Skip this step if you use the Klient **Contract Line Layout**: it already has both fields.

1. Click the **gear icon** (top right) → **Setup**. Click the **Object Manager** tab.
2. Open **Contract Line**.
3. Click **Page Layouts**.
4. Open the layout your users have.
5. Drag **Standalone Selling Price (Krow__Standalone_Selling_Price__c)** onto the layout.
6. Drag **Allocated Amount (Krow__Allocated_Amount__c)** onto the layout.
7. Click the wrench icon on **Allocated Amount** and check **Read-Only**.
8. Click **Save**.

Allocation happens automatically each time a contract line is saved: when two or more fixed-price lines of a contract have a **Standalone Selling Price** and a **Revenue Template**, Klient splits their total **Contract Line Amount** in proportion to the standalone selling prices into **Allocated Amount**, and recognizes revenue on that amount. Time & Materials and Billing Event lines, and lines without a template or a standalone selling price, keep their own amount. Invoices still follow the **Contract Line Amount**, so the difference shows as deferred or unbilled revenue. Finance can edit **Standalone Selling Price**; Klient keeps the edited value when it updates the contract.

### Step 7 — Show the Contract Revenue page on service contracts (Salesforce admin)

▼

**Why:** The **Contract Revenue Page** shows a contract's lines and the **Contract Revenue** dashboard (contract value, recognized, left to recognize, deferred and unbilled revenue) on the Service Contract record.

**Where:** Salesforce, signed in as a **System Administrator**. Klient PSA installs the page as the org default for Service Contract on desktop. Do this step only if a Service Contract record doesn't show the **Contract Revenue** dashboard, for example because your org assigned its own record page.

1. Click the **gear icon** (top right) → **Setup**. Click the **Object Manager** tab.
2. Open **Service Contract**.
3. Click **Lightning Record Pages**.
4. Click **Contract Revenue Page**.
5. Click **Edit** to open it in Lightning App Builder.
6. Click **Activation**.
7. Click **Assign as Org Default**, or **App, Record Type, and Profile** to assign it to some users only.
8. Choose **Desktop** and click **Next**.
9. Click **Save**.

Finance users can also open the same dashboard in Klient Insights: **Contract Revenue** in the **Finance** section, filtered on one contract.

### Step 8 — Lock closed periods with Revenue Closed Through (Salesforce admin)

▼

**Why:** Stops anyone from posting, reversing or editing revenue dated in a period you already closed.

**Where:** Salesforce, signed in as a **System Administrator**, after each month-end close.

1. Click the **gear icon** (top right) → **Setup**. In **Quick Find**, type **Custom Settings** and open it.
2. Next to **Klient Configuration**, click **Manage**.
3. Next to the existing record, click **Edit**.
4. **Revenue Closed Through (Krow__Revenue_Closed_Through__c)**: enter the last day of the closed period, for example the last day of last month.
5. Click **Save**.

Nothing can be posted, reversed, edited or deleted on or before this date. The Revenue Recognition page shows **Closed through {date}** and only lets users post on a later date. To reopen a period, clear the date or set an earlier one.

### Step 9 — Set up GL accounts for the journal export (Salesforce admin)

▼

**Why:** The journal export books each posted line to your revenue, deferred revenue and unbilled revenue GL accounts.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **App Launcher** (grid icon), type **Account Code Mappings** and open it.
2. Click **New**.
3. **Account Code Mapping Name**: enter a name, for example **Revenue**.
4. **Klient Object**: select **Revenue Recognition**.
5. **Klient Field API Name**: paste this:

`REVENUE`

6. **Account Code**: enter your revenue GL account (for QuickBooks Online, the account name).
7. **Accounting System Field API Name**: enter any label, for example **Revenue** (the field is required).
8. Click **Save & New**.
9. Create a second record the same way with **Klient Field API Name**:

`DEFERRED_REVENUE`

10. Create a third record the same way with **Klient Field API Name**:

`UNBILLED_REVENUE`

11. Optional, for Sage Intacct only: create a record with **Klient Field API Name** below and your journal symbol in **Account Code** (without it, `GJ` is used):

`JOURNAL_SYMBOL`

**Income account per task (optional):** a task's Account Code Mapping is the account its invoices credit, so the journal never credits it again. To credit revenue for such a task to another income account, create a record with **Account Code** = the income account and this **Klient Field API Name** (the task's invoice account after `INCOME:`):

`INCOME:4000`

When a task's account has no `INCOME:` row, Sage Intacct, Generic and custom exports are refused and name the missing rows; QuickBooks Online, Xero and NetSuite export with a warning. Don't put a Revenue Recognition mapping row on a task: the task save refuses it.

The export dialog checks the accounts before it builds the file. Its preview lists the accounts it uses, for example **GL accounts: Revenue 4000 · Deferred revenue 2400 · Unbilled revenue 1250**.

![Account Code Mappings list filtered on Klient Object Revenue Recognition with REVENUE, DEFERRED_REVENUE and UNBILLED_REVENUE rows](https://klient.com/wp-content/uploads/2026/11/account-code-mappings-revenue-recognition-gl.png)

### Step 10 — Set up GL accounts when invoices are booked in another system (Salesforce admin)

▼

**Why:** When your accounting system books the customer invoices, the journal export can book every recognition against **Deferred Revenue**, which then acts as the clearing account between invoices and revenue.

**Where:** Salesforce, signed in as a **System Administrator**, and your accounting system, signed in as an accountant.

1. Make sure the **REVENUE** and **DEFERRED_REVENUE** Account Code Mappings exist (Step 9).
2. In your accounting system, book customer invoices for Klient projects to the same deferred revenue GL account as **DEFERRED_REVENUE**.
3. If finance will add the unbilled revenue reclass, create the **UNBILLED_REVENUE** mapping (Step 9). Without the reclass, it is not needed.
4. If finance will add the reclass, set up its reversal on the next day in your accounting system, for example as an auto-reversing journal. Klient exports the reclass entry only, not its reversal.
5. Tell Klient that your invoices are booked elsewhere: create one more Account Code Mapping with **Klient Object** = **Revenue Recognition**, **Account Code** = **Yes**, any **Accounting System Field API Name**, and this **Klient Field API Name**:

`INVOICES_BOOKED_ELSEWHERE`

6. Tell finance they can tick **Add the unbilled revenue reclass on the Rev Rec Date (reverse it the next day)** in the **Export journal** dialog when they want the reclass.

This is a setting for the whole org, not a choice in the dialog: the **Export journal** dialog shows it read-only ("Invoices are booked in another system: all recognition is booked against Deferred Revenue."). Account Code = **No**, or no such row, means invoices are booked from Klient.

The reclass is one journal per currency on the Rev Rec Date, named **RECLASS_{yyyyMMdd}_{currency}**: Debit Unbilled Revenue, Credit Deferred Revenue, for what each contract earned beyond what it billed, netted per contract.

### Step 11 — Add a custom journal format, optional (Salesforce admin)

▼

**Why:** Lets the journal export produce the exact columns your accounting system imports, beyond the built-in formats.

**Where:** Salesforce, signed in as a **System Administrator**.

Built-in formats: **NetSuite**, **QuickBooks Online**, **Xero**, **Sage Intacct** and **Generic**. A custom format is one Account Code Mapping record per column. It appears in the export dialog as **{name} (custom)**.

1. Click the **App Launcher** (grid icon), type **Account Code Mappings** and open it.
2. Click **New**.
3. **Account Code Mapping Name**: the column position as two digits, for example `01` for the first column (columns are sorted by this name).
4. **Klient Object**: select **Revenue Recognition**.
5. **Description**: the format name, the same on every column of the format, for example **Our ERP**.
6. **Accounting System Field API Name**: the column header your accounting system expects, for example **PostingDate**.
7. **Klient Field API Name**: a token from the list below, a field of the transaction line such as `Project__r.Name`, or fixed text in double quotes.
8. Click **Save & New** and repeat for each column.

Tokens you can use:

`{DATE} {JOURNAL} {ACCOUNT} {DEBIT} {CREDIT} {AMOUNT_SIGNED} {CURRENCY} {CUSTOMER} {PROJECT} {CONTRACT_LINE} {ENTRY_TYPE} {MEMO} {TRANSACTION} {RUN} {LINE_NO} {BLANK}`

If a value is not valid, the record is refused on save with a message that names the value.

### Step 12 — Add revenue fields to custom page layouts (Salesforce admin)

▼

**Why:** Upgrades don't change your own page layouts, so users won't see the revenue fields until you add them.

**Where:** Salesforce, signed in as a **System Administrator**. On a new install, skip this step if you use the Klient page layouts. On an upgrade, do it for the Klient page layouts too: upgrades don't change a page layout already in your org.

1. Click the **gear icon** (top right) → **Setup**. Click the **Object Manager** tab.
2. Open the first object in the list below, for example **Revenue Template**.
3. Click **Page Layouts**.
4. Open the layout your users have.
5. Drag the fields listed for that object onto the layout.
6. Click **Save**.
7. Repeat for each object in the list.

- **Revenue Template (Krow__Revenue_Template__c)**: Preset, Progress Measure, Convention, Cap, Recognize Unused at Expiry, In Use.
- **Contract Line (Krow__Contract_Line__c)**: Not-to-Exceed Amount, Hold Revenue, Release Date, Expiry Date, Approved Progress %, Rollover Months, Rollover Cap %, Scope Key, Segment Start Date, Segment Opening Recognized, Standalone Selling Price, Allocated Amount (read-only).
- **Service Contract (Krow__Contract__c)**: Recognized To Date, Deferred Revenue, Unbilled Revenue.
- **Revenue Recognition Summary (Krow__Revenue_Recognition_Summary__c)**: Status, Posted On, Posted By.
- **Revenue Recognition Detail (Krow__Revenue_Recognition_Detail__c)**: Entry Type, Reason, Reverses, Billed To Date, Calculation Inputs, Exported On.
- **Project (Krow__Project__c)** and **Proposal (Krow__Proposal__c)**: Contract Grouping.

### Step 13 — Schedule the nightly progress refresh, optional (Salesforce admin)

▼

**Why:** Keeps project % Complete and task estimates current for % Complete templates that use Custom % Complete, hours or cost.

**Where:** Salesforce, signed in as a **System Administrator**.

1. Click the **App Launcher** (grid icon), type **Klient Utilities** and open it.
2. Click the **Scheduled Jobs** tab.
3. Find **Nightly Time Rollup Reconciliation** (runs nightly at 02:00).
4. Click **Schedule job**.

If the job is already scheduled, leave it on: it also refreshes estimates for every project in revenue recognition.

### Step 14 — Recalculate Invoiced Amount after upgrading to 51.15 (Salesforce admin)

▼

**Why:** On projects with **Include in Rev Rec** or **Create Contract**, a Time & Expense contract line's **Invoiced Amount** includes its invoiced expenses, and milestones billed on account invoices count on their project. Invoices created before the upgrade are recalculated only when you run this utility. The not-to-exceed cap on invoices reads **Invoiced Amount**, so older invoiced expenses must be counted before you invoice again.

**Where:** Salesforce, on the Klient Utilities tab, signed in as a **Klient admin** (the Klient Admin custom permission, or edit access to Klient Configuration).

1. Click the **App Launcher** (grid icon), type **Klient Utilities** and open it.
2. Find **Recalculate Invoiced Amount on contract lines (Revenue Recognition)**.
3. Pick a project, or leave the project blank to recalculate every revenue recognition project.
4. Click **Run now**.

**Run it once, right after upgrading to 51.15 and before the first invoice run.** You need edit access to **Invoiced Amount** on Contract Line. It won't start while an earlier run is still queued or running. When it finishes, you get an email with the summary (projects, invoice items applied and any errors).

### Step 15 — Review the first month after upgrading (finance lead)

▼

**Why:** Amounts can differ from the earlier page where today's rules differ, such as caps, the floor and contract changes.

**Where:** Salesforce, on the Revenue Recognition tab, signed in as a finance user with **Klient User** or **Klient Admin**.

1. Click the **App Launcher** (grid icon), type **Revenue Recognition** and open it.
2. Pick the first month you will close with the period arrows.
3. Click **Needs review** and work through each exception.
4. Click a line whose amount looks wrong to open **Why this amount**.
5. Fix the source (contract line, template, dates or estimates), or change **This period** with a reason.
6. Post the lines only when the totals match what finance expects.

A project with years of approved time and expenses is prepared in the background the first time it is retrieved: the page says its history is being prepared, and you retrieve again a few minutes later. Preparing it needs create access on **Logs**. When not every line fits one load, use **Preview in background** and **Post in background**.

## 2. Troubleshooting

| Symptom | Fix |
| --- | --- |
| "Revenue Recognition could not be loaded. Refresh the page; if it happens again, ask your administrator to check your Klient PSA permissions." | Assign the user Klient User, Klient Admin or Klient User Read Only. Users on **Klient User No Currency** have no access to revenue recognition transactions and can't use the page (Step 1). |
| A project is missing from the Revenue Recognition page. | Check **Include in Rev Rec**, make sure the project is not **Archived** and not a project template, and give at least one of its contract lines a **Revenue Template** (Step 4). Users can also turn on **All projects** to see lines with nothing left to recognize. |
| A line shows the exception **No template**. | Choose a **Revenue Template** on the contract line (Step 2, Step 4). |
| A line shows the exception **Missing dates**. | Add a start and an end date to the contract line, or to the project (Step 4). |
| A line shows the exception **No EAC**. | Progress by hours or cost needs **Estimated Hours** or **Scheduled Cost** on the tasks the line covers. Add the estimates, or switch the line to a template with another progress measure (Step 2). |
| Journal export refused: "Set up the GL account for {names} first …" | Create the missing Account Code Mapping records with **Klient Object** = **Revenue Recognition** and the GL account in **Account Code** (Step 9). **UNBILLED_REVENUE** is not needed when the org setting INVOICES_BOOKED_ELSEWHERE is Yes and finance doesn't add the reclass (Step 10). |
| Saving a template fails: "This template is used by posted revenue, so how it recognizes revenue can't change. Clone it and use the copy instead." | The template is **In Use**. Clone it, change the copy and put the copy on the contract lines (Step 2). |
| Deleting a revenue template fails: "This template is used by posted revenue, so it can't be deleted. Clone it to change how it recognizes revenue." or "This template is used by N contract line(s). Give them another template first, then delete it." | An **In Use** template can't be deleted: keep it, and clone it to change how it recognizes revenue (the copy starts with In Use unchecked). For a template used only by contract lines, give those lines another **Revenue Template** first, then delete it (Step 2). |
| Deleting a transaction line fails: "A transaction line can't be deleted on its own. Reverse its run instead (a Draft run can be deleted as a whole)." | Posted transaction lines change only through Post, Reverse or the journal export. Reverse the run on the Revenue Recognition page. Only a Draft run can be deleted. |
| Deleting a run fails: "A posted run stays as history and can't be deleted: reverse it instead (Reverse latest run on the Revenue Recognition page), then post its date again if needed. Only a Draft run can be deleted." | Posted runs are reverse-only. Use **Reverse latest run**, then post the date again. A run posted before 51.15 can't be deleted, changed or reversed in Klient: book its reversal in your ledger outside Klient, as the original was. |
| A background run posts as **Posted with skipped projects**. | Those projects had too much history to calculate; the run names them. Once their history is prepared, run the same Rev Rec Date again for their lines. |
| Posting refuses lines: their recognized total is not final. | A background reversal is running or stopped half way, or a recalculation failed. Follow the message: finish the reversal with **Reverse latest run** (lines already reversed are skipped), or wait a few minutes and try again. |
| Journal export refused, or a warning, about a missing `INCOME:` row. | Create the `INCOME:<account>` Account Code Mapping rows the message names (Step 9). Sage Intacct, Generic and custom formats are refused; QuickBooks Online, Xero and NetSuite export with a warning. |
| The journal preview warns that a reclass for this date was already exported. | Each export's reclass is its own journal, so a second one books it twice. Untick the reclass, or remove the first one from your ledger. |
| "You have no access to Revenue Recognition yet. Ask your admin to add the Revenue Recognition classes to your permission set …" | The user's access comes from a permission set made in your org: add the RevRec* Apex classes to it, or assign a Klient Billing And Invoicing permission set (Step 1). |
| Contract lines are not created when a project is saved. | Make sure **Default Contract Grouping** is not **Off** (Step 3), the project is billable with **Include in Rev Rec** or **Create Contract** checked (Step 4), and the saving user can create and edit Service Contract and Contract Line (Step 1). |
| Contract lines are not built on project save after upgrading to 51.15. | The upgrade set **Default Contract Grouping** to **Off**. Clear it, or enter Line, Phase or Role (Step 3), then run the backfill for existing projects (Step 5). |
| The email "Klient PSA 51.15: automatic contract lines are still on" after the upgrade. | The upgrade could not set **Default Contract Grouping** to **Off**, so contract lines are built on project save. If you are not ready for that, enter Off in Default Contract Grouping (Step 3). |
| The backfill summary email lists a failed project. | Your org's own validation rule or flow on contract lines stopped that project; the warnings in the email name the cause. Correct the record or the rule, then run the backfill again for that project (Step 5). |
| Contract lines built by the backfill don't follow later project changes. | **Default Contract Grouping** is still **Off**, so project saves keep lines up to date only on projects with Create Contract checked. Clear it, or enter Line, Phase or Role (Step 3). |
| "You need permission to create and edit contracts and contract lines to run this." when you click Preview on the backfill. | Give the admin create and edit access to Service Contract and Contract Line, for example with Klient Admin (Step 1). |
| "{Project} keeps its contract lines: line {X} is recognized or invoiced, and the new lines would count that revenue twice. Reverse it first, or change the lines by hand." | The grouping change would replace a line that already has revenue. Keep the current grouping, reverse the posted run first, or edit the contract lines by hand (Step 3, Step 4). |
| Users can't mark lines as exported: "You can't mark lines as exported: ask your admin for edit access to Exported On." | Give the user Klient User or Klient Admin instead of Klient User Read Only (Step 1). |
| **Invoiced Amount** on contract lines or projects looks too low for invoices created before the upgrade. | Run **Recalculate Invoiced Amount on contract lines (Revenue Recognition)** in Klient Utilities (Step 14). |
| The recalculation utility won't start: "You need permission to edit Invoiced Amount on contract lines to run this." | Give the admin who runs it edit access to the **Invoiced Amount** field on Contract Line, then click **Run now** again (Step 14). |
| The recalculation utility won't start: "Recalculate Invoiced Amount is already running. Wait for its summary email, then run it again if needed." | An earlier run is still queued or running. Wait for its summary email, then run it again only if needed (Step 14). |
| An invoice note says "Expense of {date} partly billed: X of Y. Z left off, over the not-to-exceed amount of N on contract line L." | Expected on a Time & Expense line with a **Not-to-Exceed Amount**: the part that fits is billed and the expense stays open, so the rest is billed on a later invoice once there is room. The note is posted on the invoice's Chatter feed (or saved as a Log when feeds are off), never in the invoice Notes the customer PDF prints. Review partly billed expenses before writing them down (see Known limits). |
| An invoice has nothing on it, with the note "This invoice has nothing to bill: the not-to-exceed amount was already reached. It was kept so no invoice number is skipped; cancel it instead of deleting it." | Expected when the cap is reached: the invoice is kept so your invoice numbers have no gap. Cancel it; don't delete it. |
| Sync Result: "Not sent to Xero: this invoice totals below zero; record it as a credit note in Xero." (or QuickBooks) | A negative milestone left a revenue recognition invoice below zero. The Xero and QuickBooks sync doesn't send credit notes: record the credit note in your accounting system by hand. |
| "Only a Klient admin can run this." on the Klient Utilities tab. | The revenue recognition utilities (backfill, Recalculate Invoiced Amount) are for Klient admins: the Klient Admin custom permission, or edit access to Klient Configuration (Step 5, Step 14). |
| Create Contract on a proposal is refused because another proposal of the project has the contract. | With Default Contract Grouping = Off, a project's contract comes from one proposal. Click Create Contract on that proposal, or turn on automatic contract lines (Step 3). |
| Create Contract warns: "Contract lines total {amount}; the project's Expected Revenue is {amount} ({difference} less/more). Expected Revenue was not changed." | A warning only: the contract was built. Create Contract never changes a filled-in **Expected Revenue**. Check the contract lines, or update the project's Expected Revenue if the lines are right. |
| "Revenue is closed through {date} …" when posting or reversing. | The period is locked. Post on a later date, or change **Revenue Closed Through** if the period must reopen (Step 8). |
| "You don't have access to create, edit and delete contracts and contract lines." | Give the user Klient User or Klient Admin, or the same access to Service Contract and Contract Line (Step 1). |
| "You don't have access to edit these contract fields, which Create Contract fills in: {fields}. Ask your administrator for edit access to them." | Give the user edit access to the fields listed in the message (Step 1). |
| A contract line's **Allocated Amount** differs from its **Contract Line Amount**. | Expected when two or more fixed-price lines of the contract have a **Standalone Selling Price**. Check the standalone selling prices (Step 6). |
| A Service Contract record doesn't show the **Contract Revenue** dashboard. | Activate the **Contract Revenue Page** for Service Contract (Step 7). |
| The page shows "Showing 2,000 of {N} lines. Filter by account, practice or project to see the rest." | Use **Filters** to narrow the lines by **Account**, **Region**, **Practice** or **Project**. If you need every line in one pass, contact Klient Support. |
| The page shows "Loading N of M projects…" for a while. | Normal in a large org: the page loads projects in steps. Filter by **Account**, **Practice** or **Project** to load fewer. |
| The page shows "N projects could not be loaded: too much history to read in one call alongside the others. Filter by project to load each one on its own." | Use **Filters** to pick one of those projects at a time. If a project still can't be calculated, its history is prepared in the background: retrieve again in a few minutes. |
| Lines show the **Too much history** exception and no amount. | The project has too much approved time and expenses to calculate in one go. Klient prepares its history in the background (one job for all such projects); retrieve again in a few minutes. If the page says preparing needs create access on Logs, give the user that access. If the lines still show Too much history the next day, contact Klient Support. |
| A Klient Insights widget says "N projects left out of these figures". | Filter the dashboard by **Accounts** or **Practice** to see them. |
| Journal export refused: "Detailed takes up to 800 transaction lines in one export …", "This journal would have N rows, more than the 4000 one export can hold …" or "More than 3000 transaction lines …" | Export a shorter period or fewer lines, or choose Summarized (see Known limits). |
| The reverse dialog says the run is reversed in the background. | Normal for a run with more than 2,000 lines: the reversal (or the delete of a large Draft run) finishes in the background, and the page shows the result when it is done. |

## 3. Security and scope

- **Who sees revenue recognition.** Users with Klient Billing And Invoicing Admin, User or Read Only (included in Klient Admin, Klient User and Klient User Read Only), or the legacy Krow Admin or Krow Mini permission sets. Nobody else.
- **Who can post.** Users with Klient Billing And Invoicing User or Admin post, reverse and mark lines as exported; Read Only only views.
- **Klient Utilities.** The revenue recognition utilities run for Klient admins only.
- **Who can unlock a period.** Anyone who can edit custom settings can change **Revenue Closed Through**; there is no separate permission.
- **Runs are team-wide.** Everyone with Revenue Recognition access sees, exports and reverses every run, whoever posted it. No sharing setup is needed.
- **Posted revenue is protected.** Amounts, dates and Calculation Inputs of posted transaction lines change only through Post, Reverse or the journal export, and **Exported On**, **Entry Type** and **Reverses** are set only by posting and the journal export. A posted transaction line or a posted run can't be deleted: posted runs can only be reversed, and only a Draft run can be deleted. Runs posted before 51.15 can't be deleted, changed or reversed in Klient. **In Use** can't be cleared, and a template that is In Use or set on contract lines can't be deleted. Corrections are made with an adjustment or a reversal.
- **Backfill.** Only Klient admins with create and edit access to Service Contract and Contract Line can run it, and it never creates or deletes billing.
- **Built-in limits.** The page shows up to 2,000 lines at a time; a larger scope runs in the background. One Detailed journal export takes up to 800 transaction lines and 4,000 rows, one Summarized export up to 3,000 transaction lines. Use the page filters for larger volumes.
- **Language.** The Revenue Recognition page is in English only.

## 4. Known limits

- **Runs posted before 51.15.** They are treated as already booked: they can't be deleted, changed or reversed in Klient and are never exported by the journal export. Book their history, and any reversal, in your ledger outside Klient, as the original was.
- **Billed To Date.** Measured as of the revenue date. A line last posted before 51.15 has no billing baseline, as in 51.14: it gets no billing catch-up, so revenue posted before the upgrade and invoiced after it stays in Unbilled Revenue. Clear it with one manual journal (Debit Deferred Revenue, Credit Unbilled Revenue) for the amount invoiced; the journal export and the page name those lines. The unbilled revenue reclass leaves them out.
- **Negative milestones.** A milestone with a negative Milestone Payment creates a credit on the invoice only when it is created or completed after the 51.15 upgrade.
- **Billing catch-up.** When a line is invoiced after its revenue was posted, posting writes a 0.00 "billing catch-up" transaction so the journal moves the amount from Unbilled to Deferred Revenue. These lines are expected.
- **Switching Detailed and Summarized on a re-export.** The journal ids differ between the two layouts, so your accounting system can't reject the duplicate and the lines are booked twice. Re-export with the layout you used the first time.
- **Write-down on a partly billed capped expense.** If you write down an expense that the not-to-exceed cap billed only in part, the rest can still be billed later. Review partly billed expenses before writing them down.
- **Rest of a capped time entry.** The hours of a time entry that did not fit under the cap are not billed later automatically. Bill them by hand if the customer agrees.
- **Exchange rates.** Amounts in another currency are re-converted only when their source changes, with a safety net when the rate drifts by more than 5 %.
- **Performance.** In orgs that may use revenue recognition, some invoice-item saves run one more query: expense item insert, update or delete, account-invoice time and fixed-fee item edits, and batch and API invoice search (two more in the rare case of 200 or more contract lines none of which is in revenue recognition). Three rare saves run one more query when Default Contract Grouping is on. With Default Contract Grouping = Off, Create Contract on a proposal runs one or two more queries when the project already has billing.
- **Private sharing.** With private Contract or Project sharing, Klient Insights shows revenue recognition projects by name to finance users.
- **Account Code Mapping lookups.** The revenue recognition rows (Klient Object = Revenue Recognition) are not filtered out of the standard Account Code Mapping lookups. A task can't be saved with one; invoice and vendor item lookups are not checked. Klient's own task and invoice item pickers leave them out.
