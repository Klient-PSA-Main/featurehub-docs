---
title: "Revenue Recognition Detail Object Reference"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eCk10AE"
keywords: "revenue recognition detail, revenue transaction, transaction line, recognized this period, total recognized, billed to date, entry type, adjustment, reversal, reverses, expiry breakage, calculation inputs, exported on, journal export, deferred revenue, unbilled revenue, recognized to date, revenue closed through, period lock, open the transaction"
---

# Revenue Recognition Detail Object Reference

> Field reference for the Revenue Recognition Detail object (Krow__Revenue_Recognition_Detail__c): posted revenue transactions, entry types, reversals and journal export.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eCk10AE)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)
  - [Validation Rules](#validation-rules)

- [Related Articles](#related-articles)

---

# Revenue Recognition Detail

One posted revenue transaction for one contract line. Together these records are the revenue recognition ledger: what was recognized, when, why, and whether it reached the accounting system.

---

# Description

The **Revenue Recognition Detail** object (`Krow__Revenue_Recognition_Detail__c`) holds the transaction lines of revenue recognition. When lines are posted on the **Revenue Recognition** page, Klient PSA writes one run, a **Revenue Recognition Summary** (`Krow__Revenue_Recognition_Summary__c`), and under it one Revenue Recognition Detail for each posted **Contract Line** (`Krow__Contract_Line__c`), with the amount recognized for the period, the line's balance after it, what had been billed on the line, and the calculation inputs frozen at that moment.

Transactions are history, not working data. A wrong figure is corrected with a new transaction, never by editing an old one: an **Adjustment** posted from the page with a reason, or a **Reversal** created by **Reverse latest run**, which points back at the transaction it undoes through **Reverses**. The contract line's and the project's **Recognized To Date** are the sum of their transactions, and the journal export reads these records to book revenue, deferred revenue and unbilled revenue in your accounting system, stamping **Exported On** so nothing is booked twice.

​

## Good to know

- **One transaction per contract line per run.** The only exception: when part of a line's amount comes from the unused prepaid balance at its Expiry Date, the run writes two, a Recognition for what was delivered and an Expiry breakage for the rest.
- **Correct with a new transaction, not an edit.** Change This period on the Revenue Recognition page and give a reason to post an Adjustment, or use Reverse latest run. **Exported On**, **Entry Type**, **Reverses** and **Calculation Inputs** can't be changed by anyone once saved: *Exported On, Entry Type, Reverses and Calculation Inputs are set by revenue recognition and the journal export only. Post an adjustment or reverse the run instead.*
- **Posted transactions are locked, in open periods too.** Amounts, dates, links and Calculation Inputs change only through Post, Reverse or the journal export, not by an edit or an import: *Posted amounts are set by revenue recognition. Post an adjustment or reverse the run instead.* A posted transaction can't be deleted on its own: *A transaction line can't be deleted on its own. Reverse its run instead (a Draft run can be deleted as a whole).* A posted run can't be deleted either: reverse it. Only a Draft run can be deleted. Reason stays editable.
- **Reversed transactions are kept.** A transaction that was reversed, and the reversal itself, can't be deleted: *This transaction line is part of a reversal and can't be deleted. Post an adjustment instead.* Only the latest run of a line can be reversed; an older period is corrected with an adjustment in the next open period.
- **Closed periods are locked on the record itself.** When **Revenue Closed Through** is set in Klient Configuration, a transaction dated on or before that date can't be deleted, and its dates, amounts, links and entry type can't change, whether through the page, an edit or an import: *Revenue is closed through {date}: revenue recognition dated on or before it can't be changed. Post an adjustment in the next open period.* Reason stays editable, and the journal export can still stamp Exported On.
- **Runs are team-wide.** Anyone with access to Revenue Recognition sees, exports and reverses every run and its transactions on the Revenue Recognition page, not only their own. No sharing setup is needed.
- **Account, Region and Practice are a snapshot.** They are copied from the project when the transaction is posted and are not updated if the project changes later. The Revenue Recognition page, the Monthly view, Reverse and the journal export filter on the project's current values instead.
- **Transactions of a background run count straight away.** A large run processed in the background stays Draft until every part has succeeded. Its transactions already count in Recognized To Date, but they are not shown as posted, not offered for reversal and never exported until the run is Posted.

​

## Data Model

A Revenue Recognition Detail sits between the run that posted it and the contract line it recognizes:

| **Object** | **API Name** | **How it connects** |
| --- | --- | --- |
| Revenue Recognition Summary | `Krow__Revenue_Recognition_Summary__c` | **Master-detail parent**, not reparentable: the run (one per Rev Rec Date and currency). Deleting the run deletes its transactions, unless one is part of a reversal or in a closed period; a posted transaction can't be deleted on its own. |
| Contract Line | `Krow__Contract_Line__c` | Lookup. The line the revenue is recognized for; its **Recognized To Date** is the sum of its transactions. Transactions appear in the line's *Revenue Recognition Detail* related list. Deleting the line keeps the transactions but clears the link. |
| Klient Project | `Krow__Project__c` | Lookup, copied from the contract line at posting. The project's **Recognized To Date** is the sum of the transactions that point at it. |
| Revenue Recognition Detail | `Krow__Revenue_Recognition_Detail__c` | Self-lookup through **Reverses**: a Reversal points at the transaction it undoes. Deleting the original clears the link, but a reversed transaction can't be deleted. |
| Account / Region / Practice | `Account`, `Krow__Region__c`, `Krow__Practice__c` | Lookups copied from the project at posting, for reports. Deleting the record clears the link. |

​

---

# Object Details

## Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Revenue_Recognition_Detail__c | ***Revenue Recognition Detail*** | ***a1X*** | ***22*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Transaction** |  |  |  |
| `Name` | Revenue Recognition Detail Name | Auto Number (RD{00000000}) | The transaction number, assigned automatically (for example RD00000042). A Detailed journal export uses it as the journal entry id, so your accounting system can reject a line exported twice. |
| `Krow__Revenue_Recognition_Summary__c` | Revenue Recognition Summary | Master-Detail(Revenue Recognition Summary) | The run this transaction belongs to. Required, and it can’t be changed. Deleting a Draft run deletes its transactions; a posted run can't be deleted.<br>⚙ **Set by posting** — [How it works](#calc-posting) |
| `Krow__Recognized_Date__c` | Recognized Date | Date | The run’s Rev Rec Date: revenue is recognized up to and including it. A reversal keeps the date of the transaction it undoes. Required; also the journal date. Locked once posted.<br>⚙ **The Rev Rec Date of the run** — [How it works](#calc-posting) |
| `Krow__Entry_Type__c` | Entry Type | Picklist | Recognition, Adjustment (amount changed on the page), Reversal (undoes the transaction in Reverses) or Expiry breakage. Set by Klient PSA; can’t be changed. Blank on older transactions, read as Recognition.<br>⚙ **Set by posting or by Reverse latest run** — [How it works](#calc-entry) |
| `Krow__Recognized_This_Period__c` | Recognized This Period | Currency | The amount this transaction recognizes: positive for revenue earned, negative for a reversal or a negative adjustment. Adding up a line’s transactions gives its Recognized To Date. Locked once posted.<br>⚙ **The amount posted for the period** — [How it works](#calc-posting) |
| `Krow__Total_Recognized__c` | Total Recognized | Currency | The contract line’s recognized balance after this transaction. Written once at posting and locked; later transactions don’t change it.<br>⚙ **Recognized To Date before posting + this amount** — [How it works](#calc-posting) |
| `Krow__Reason__c` | Reason | Text(255) | Why the calculated amount was changed (required for an Adjustment) or why the run was reversed (default "Reversal of" the run name). Shown in the why panel and in the journal memo. Stays editable, even in a closed period. |
| **Contract & Project** |  |  |  |
| `Krow__Contract_Line__c` | Contract Line | Lookup(Contract Line) | The contract line this transaction recognizes revenue for. Its Recognized To Date adds up the transactions that point at it. Deleting the line keeps the transaction and clears this link.<br>⚙ **Set by posting** — [How it works](#calc-rtd) |
| `Krow__Project__c` | Project | Lookup(Klient Project) | The contract line’s project at posting. The project’s Recognized To Date adds up the transactions that point at it.<br>⚙ **Copied from the contract line at posting** — [How it works](#calc-rtd) |
| `Krow__Account__c` | Account | Lookup(Account) | The project’s account at posting, kept for reports. Not updated if the project’s account changes later.<br>⚙ **Copied from the project at posting** — [How it works](#calc-posting) |
| `Krow__Region__c` | Region | Lookup(Region) | The project’s region at posting, kept for reports. Not updated if the project’s region changes later.<br>⚙ **Copied from the project at posting** — [How it works](#calc-posting) |
| `Krow__Practice__c` | Practice | Lookup(Practice) | The project’s practice at posting, kept for reports. Not updated if the project’s practice changes later.<br>⚙ **Copied from the project at posting** — [How it works](#calc-posting) |
| **Posting & Export** |  |  |  |
| `Krow__Billed_To_Date__c` | Billed To Date | Currency | The line’s Invoiced Amount when the transaction was posted, locked afterwards. Against Total Recognized it shows whether the line was billed ahead (deferred) or behind (unbilled).<br>⚙ **The line’s Invoiced Amount at posting** — [How it works](#calc-journal) |
| `Krow__Inputs__c` | Calculation Inputs | Long Text Area(32768) | The inputs the amount was calculated from (method, basis, progress, dates), frozen at posting and shown in the why panel. Klient PSA reads it to calculate later periods, so only revenue recognition and the journal export can change it.<br>⚙ **Frozen at posting** — [How it works](#calc-posting) |
| `Krow__Reverses__c` | Reverses | Lookup(Revenue Recognition Detail) | On a Reversal, the transaction it undoes. A reversed transaction and its reversal can’t be deleted. Set by Klient PSA only.<br>⚙ **Set by Reverse latest run** — [How it works](#calc-entry) |
| `Krow__Exported_On__c` | Exported On | Date/Time | When the transaction was exported with Export journal and Mark as exported. Blank = not exported yet; the export skips exported lines unless you include them. Set by the export only.<br>⚙ **Stamped by Export journal** — [How it works](#calc-journal) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The Salesforce-generated unique identifier of the transaction. The Open the transaction link in the why panel opens it. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The transaction currency (multi-currency orgs only): the contract line’s currency. Amounts are never converted, and each run holds one currency. |
| `CreatedById` | Created By ID | Lookup(User) | The user who posted the run, or who reversed it for a Reversal. |
| `CreatedDate` | Created Date | Date/Time | When the transaction was written. Not the period it belongs to: that is Recognized Date. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the transaction. Stamping Exported On during a journal export counts as a change. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When the transaction was last changed, including the Exported On stamp. |

## How Calculated Fields Work

Every field with a **⚙** line is written by Klient PSA when lines are posted, reversed or exported. Two rules apply throughout:

- **Written once.** A transaction records the facts at the moment it was posted. Later changes to the contract line, the project or earlier transactions do not update it.
- **Corrections are new transactions.** An Adjustment or a Reversal is added; the original stays as it was.

### 1. What posting writes

Clicking **Post lines** on the Revenue Recognition page writes one run (a Revenue Recognition Summary per currency) and one transaction for each posted contract line:

| **Field** | **Value** |
| --- | --- |
| Revenue Recognition Summary | The run |
| Recognized Date | The Rev Rec Date chosen on the page |
| Contract Line, Project | The posted line and its project |
| Account, Region, Practice | The project's values at that moment |
| Recognized This Period | The This period amount posted (calculated, or changed with a reason) |
| Total Recognized | The line's Recognized To Date before posting + Recognized This Period |
| Billed To Date | The line's Invoiced Amount at that moment |
| Entry Type, Reason | See topic 2 |
| Calculation Inputs | Method, basis, progress, dates and the explanation shown in the why panel, frozen. Very long inputs are shortened, keeping the amounts. |

**Example.** A contract line of 120,000 on an Equal Split template (monthly) runs from 1 January to 31 December. January to March are posted (Recognized To Date 30,000) and 40,000 has been invoiced. A run dated 30 April earns 4 of 12 months = 40,000, so the transaction gets Recognized This Period **10,000**, Total Recognized **40,000**, Billed To Date **40,000** and Entry Type **Recognition**.

### 2. Entry types and reversals

| **Entry Type** | **Written when** |
| --- | --- |
| Recognition | A line is posted at its calculated amount. |
| Adjustment | This period was changed on the page before posting. The Reason is required; the whole amount posted is the adjustment. |
| Expiry breakage | Part of a line's calculated amount is the unused prepaid balance recognized at its Expiry Date (Recognize Unused at Expiry on the template). That part gets its own transaction next to the Recognition. |
| Reversal | Reverse latest run is confirmed with a reason. Each transaction of the run gets a reversal with the opposite amount, the same Recognized Date, Reverses pointing at it, and the reason (default "Reversal of" the run name). |

**Example (adjustment).** In the line above, finance changes April's 10,000 to 9,000 with the reason "Service credit agreed". The transaction is an **Adjustment** of **9,000** with Total Recognized **39,000**. In May the page earns 50,000 and proposes 11,000, so the line catches up.

**Example (reversal).** The April run is reversed with the reason "Posted with the wrong date". A Reversal is added to the same run: Recognized This Period **−10,000**, Total Recognized **30,000**, Recognized Date 30 April, Reverses = the April transaction. The run becomes Reversed and April can be posted again.

### 3. Billed To Date, Exported On and the journal

**Export journal** turns each transaction into a journal entry. For an amount A above 0, the part billed ahead is released from Deferred Revenue and the rest is Unbilled Revenue:

| **Account** | **Amount** |
| --- | --- |
| Debit Deferred Revenue | The smaller of A and (Billed To Date − recognized before), never below 0. Recognized before = Total Recognized − A. |
| Debit Unbilled Revenue | A minus the deferred part |
| Credit Revenue | A |

A negative amount uses the same accounts on the opposite sides; a Reversal mirrors the entry of the transaction it undoes. When the org setting **INVOICES_BOOKED_ELSEWHERE** (an Account Code Mapping) is Yes, every recognition debits Deferred Revenue instead. A reversed transaction and its reversal are left out (they net to zero), unless the reversed one was already exported: then the reversal is exported to take it back out. Transactions of a Draft run are never exported, and neither are transactions posted before release 51.15 (no run status), so history already in your ledger is not booked twice.

**Billing catch-up.** Invoices credit Deferred Revenue, so when billing on a line grew since its previous transaction, the part of the revenue earned before that is now billed moves **Debit Deferred Revenue / Credit Unbilled Revenue** (the reverse when an invoice is credited). When a line has nothing left to recognize but was invoiced later, posting writes a transaction with Recognized This Period = **0.00** marked as a billing catch-up, so the journal can move that amount. Lines posted before 51.15 get no catch-up.

**Export size.** Detailed takes up to 800 transactions and 4,000 rows per export; Summarized up to 3,000 transactions. Re-export with the same layout: switching Detailed ↔ Summarized changes the journal ids, so the lines would be booked twice.

With **Mark as exported** ticked (it needs edit access to Exported On), each exported transaction gets Exported On = the time of the export. By default the export skips transactions with an Exported On; re-exporting them on purpose keeps their first Exported On and journal id.

**Example.** The April transaction (A = 10,000, Total Recognized 40,000, Billed To Date 40,000): recognized before = 30,000, billed ahead = 10,000, so **Debit Deferred Revenue 10,000 / Credit Revenue 10,000**. Had Billed To Date been 35,000: Debit Deferred Revenue **5,000**, Debit Unbilled Revenue **5,000**, Credit Revenue **10,000**.

### 4. Recognized To Date on the line and the project

The **Recognized To Date** of a contract line is the sum of Recognized This Period of every transaction that points at it, and the same for a project. Reversals and adjustments are included, and so are transactions of a Draft background run. It is updated whenever a transaction is created, changed, deleted or restored, so it is never typed in.

**Example.** January to March 30,000, April 10,000, then the April reversal −10,000: the line's Recognized To Date is **30,000**. If the line's project has a second line with 5,000 recognized, the project's Recognized To Date is **35,000**.

​

## Buttons & Components

The Revenue Recognition Detail has no custom buttons. Its standard record page shows the fields in two sections, *Information* and *Posting* (Entry Type, Reason, Reverses, Billed To Date, Calculation Inputs and Exported On, all read-only on the page), with an activity panel. Transactions are listed in the *Revenue Recognition Detail* related list of their run and of their contract line.

Users mostly meet them on the **Revenue Recognition** page:

- **Why panel** — on a posted line, the *Posted* section shows the amount, the entry type and reason, and the frozen inputs, with an **Open the transaction** link that opens this record.
- **Exported column** — shows Exported On for posted lines, or *Not exported*.
- **Export journal** — in the *Posted for {period}* section, select posted lines and click **Export journal** to download them as a journal for NetSuite, QuickBooks Online, Xero, Sage Intacct, a generic file or a custom format. **Mark as exported** stamps Exported On on each line exported.
- **Monthly view** — recognized per month, built from these transactions; reversals net out.

The **Revenue Recognition** dashboard in Klient Insights also reads them, for example its *Posted, not exported* figure, which adds up posted transactions with a blank Exported On.

​

## Validation Rules

There are no validation rules on the Revenue Recognition Detail object. Klient PSA protects the ledger on every save instead:

- Changing Exported On, Entry Type, Reverses or Calculation Inputs on an existing transaction (outside posting and the journal export): *Exported On, Entry Type, Reverses and Calculation Inputs are set by revenue recognition and the journal export only. Post an adjustment or reverse the run instead.*
- Changing Recognized Date, Recognized This Period, Total Recognized, Billed To Date, Contract Line, Project or Revenue Recognition Summary on a posted transaction in an open period: *Posted amounts are set by revenue recognition. Post an adjustment or reverse the run instead.*
- Deleting a transaction on its own: *A transaction line can't be deleted on its own. Reverse its run instead (a Draft run can be deleted as a whole).*
- Deleting a transaction that was reversed, or a reversal: *This transaction line is part of a reversal and can't be deleted. Post an adjustment instead.*
- Changing Recognized Date, Recognized This Period, Total Recognized, Billed To Date, Contract Line, Project, Revenue Recognition Summary, Entry Type or Reverses on a transaction dated on or before Revenue Closed Through: *Revenue is closed through {date}: revenue recognition dated on or before it can't be changed. Post an adjustment in the next open period.*
- Deleting a transaction dated on or before Revenue Closed Through: *Revenue is closed through {date}: revenue recognition dated on or before it can't be deleted.*

---

# Related Articles

[Revenue Recognition - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)
[Revenue Recognition - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM)
[Revenue Recognition Summary](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=revenue-recognition-summary-object-reference&tab=helparticle)
[Revenue Template](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=revenue-template-object-reference&tab=helparticle)
[Contract Line](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFoXKAW)
[Service Contract](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFmvKAG)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
