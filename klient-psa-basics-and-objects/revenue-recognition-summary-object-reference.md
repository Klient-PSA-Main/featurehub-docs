---
title: "Revenue Recognition Summary Object Reference"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eCld0AE"
keywords: "revenue recognition summary, revenue recognition run, run, posted run, reverse latest run, reversed, draft, status, posted on, posted by, recognized date, rev rec date, total recognized this period, multi-currency, period close, revenue closed through, monthly view, journal export run"
---

# Revenue Recognition Summary Object Reference

> Field reference for the Revenue Recognition Summary object (Krow__Revenue_Recognition_Summary__c): revenue recognition runs, status, posting and reversal.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eCld0AE)*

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

# Revenue Recognition Summary

One revenue recognition run: the lines posted together for one Rev Rec Date, in one currency, by one user. Its transactions are the Revenue Recognition Detail records under it.

---

# Description

The **Revenue Recognition Summary** object (`Krow__Revenue_Recognition_Summary__c`) records a **run**. Each time lines are posted on the **Revenue Recognition** page, Klient PSA creates a summary with the Rev Rec Date, the total posted, who posted and when, and puts one **Revenue Recognition Detail** (`Krow__Revenue_Recognition_Detail__c`) under it for each posted contract line. In an org with several currencies the same post creates one summary per currency, so a total never adds different currencies together.

The run is the unit you reverse. **Reverse latest run** on the page adds a reversal transaction for every line of the run and sets its **Status** to Reversed; the run stays in the history, and the period can then be posted again. Runs appear in the page's Monthly view, in the Reverse dialog and in the journal export, and Klient PSA creates them only by posting: they are not entered by hand.

​

## Good to know

- **One run per post and currency.** In a multi-currency org, posting lines in USD and EUR together creates two summaries with the same Recognized Date and Posted On. They count as one run: the Reverse dialog shows them together and reverses them together.
- **Reversing keeps the run.** Its Status becomes Reversed and its Total Recognized This Period stays at the amount posted; the reversal transactions under it bring the net to zero. A reversal can't be undone: post the period again instead. Only the latest run of each line can be reversed, and not on or before Revenue Closed Through.
- **Only a Draft run can be deleted.** Deleting it deletes its transactions and lowers Recognized To Date on the lines and projects. A posted run stays as history: deleting it is refused (*A posted run stays as history and can't be deleted: reverse it instead (Reverse latest run on the Revenue Recognition page), then post its date again if needed. Only a Draft run can be deleted.*), and so is deleting one of its transactions on its own (*A transaction line can't be deleted on its own. Reverse its run instead (a Draft run can be deleted as a whole).*). A run with an exported transaction can't be deleted (*This run is in the general ledger: reverse it instead.*). Reversing or deleting a run of more than 2,000 lines finishes in the background; the page shows the result when it is done.
- **Closed periods.** When **Revenue Closed Through** is set in Klient Configuration, a run dated on or before it can't be deleted and its Recognized Date and Total Recognized This Period can't change: *Revenue is closed through {date}: revenue recognition dated on or before it can't be changed. Post an adjustment in the next open period.* Status, Posted On and Posted By stay writable.
- **Runs are team-wide.** Anyone with access to Revenue Recognition sees, exports and reverses every run on the Revenue Recognition page, not only the runs they posted. No sharing setup is needed.
- **Draft only means a background run in progress.** Large runs can be processed in the background in parts; the summary stays Draft until every part has succeeded, then becomes Posted. A Draft run is not shown as posted on the page, not offered for reversal and not exported, but its transactions already count in Recognized To Date. If it stopped halfway, run the same date again to finish it, or delete the Draft run.

​

## Data Model

A run is the parent of its transactions:

| **Object** | **API Name** | **How it connects** |
| --- | --- | --- |
| Revenue Recognition Detail | `Krow__Revenue_Recognition_Detail__c` | **Master-detail child**: one transaction per posted contract line (two when part of the amount is expiry breakage), plus the reversals added by Reverse latest run. Listed in the *Revenue Recognition Detail* related list of the run. Their amounts and dates are locked once posted. |
| User | `User` | The **Posted By** lookup and the run's owner: the user who posted. |

​

---

# Object Details

## Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Revenue_Recognition_Summary__c | ***Revenue Recognition Summary*** | ***a1Y*** | ***13*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Run** |  |  |  |
| `Name` | Revenue Recognition Summary Name | Auto Number (RS{00000000}) | The run number, assigned automatically (for example RS00000012). It names the run in the Reverse dialog, the Monthly view and the journal export’s Run filter, and is the journal id of a Summarized journal export. |
| `Krow__Recognized_Date__c` | Recognized Date | Date | The Rev Rec Date the run was posted for, usually a month end: revenue is recognized up to and including it. Every transaction in the run carries the same date.<br>⚙ **The Rev Rec Date chosen on the page** — [How it works](#calc-run) |
| `Krow__Total_Recognized_This_Period__c` | Total Recognized This Period | Currency | Total recognized in this run. A run posts one summary per currency, so the total is always in a single currency. Not changed by a reversal.<br>⚙ **Sum of the amounts posted in the run** — [How it works](#calc-run) |
| **Posting** |  |  |  |
| `Krow__Status__c` | Status | Picklist | Posted when the run is posted, Reversed once undone with Reverse latest run, Draft while a large run is still processed in the background. Only Posted runs count as posted on the page.<br>⚙ **Set by posting and by Reverse latest run** — [How it works](#calc-status) |
| `Krow__Posted_On__c` | Posted On | Date/Time | When the run was posted; for a background run, when its last part succeeded. The summaries of one post (one per currency) share the same Posted On.<br>⚙ **Set when the run is posted** — [How it works](#calc-status) |
| `Krow__Posted_By__c` | Posted By | Lookup(User) | The user who posted the run.<br>⚙ **Set when the run is posted** — [How it works](#calc-status) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The Salesforce-generated unique identifier of the run. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user who posted the run, by default. Ownership doesn’t limit Revenue Recognition: everyone with access to it sees, exports and reverses every run. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The run’s currency (multi-currency orgs only). A post creates one run per currency, so every transaction under a run has this currency. |
| `CreatedById` | Created By ID | Lookup(User) | The user who posted the run (or started the background run). |
| `CreatedDate` | Created Date | Date/Time | When the run was created. Not the period it covers: that is Recognized Date. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the run, for example by reversing it. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When the run was last changed, including a reversal. |

## How Calculated Fields Work

Every field with a **⚙** line is set by Klient PSA when lines are posted or a run is reversed. None of them is meant to be typed in.

### 1. One run per post and currency

**Post lines** creates one summary per currency of the selected lines (one summary in a single-currency org). Each gets Recognized Date = the Rev Rec Date, and Total Recognized This Period = the sum of the amounts posted for its currency, adjustments included. When a large selection is posted in several steps of the same click, the later steps add to the same run.

**Example.** In a multi-currency org, three USD lines (10,000, 5,000 and 2,500) and one EUR line (2,000) are posted for 31 October. Two summaries are created, both dated 31 October with the same Posted On: USD **17,500** and EUR **2,000**.

### 2. Status, Posted On and Posted By

| **Status** | **When** | **Posted On / Posted By** |
| --- | --- | --- |
| Posted | Lines are posted from the page | The time of posting and the user who posted |
| Draft | A large run is being processed in the background; it becomes Posted when every part has succeeded | Blank until it becomes Posted |
| Reversed | Reverse latest run is confirmed | Unchanged: still the original posting |

**Example.** The run above is reversed on 4 November with the reason "Posted before the October timesheets were approved". Four reversal transactions are added under the two summaries (−10,000, −5,000, −2,500 and −2,000), both summaries become **Reversed**, and their totals stay **17,500** and **2,000**. Posted On and Posted By still show the October posting. October can now be posted again, which creates a new run.

​

## Buttons & Components

The Revenue Recognition Summary has no custom buttons. Its standard record page shows the fields in two sections, *Information* (Revenue Recognition Summary Name, Recognized Date, Total Recognized This Period, Owner) and *Posting* (Status, Posted On, Posted By, read-only), and the *Revenue Recognition Detail* related list with the run's transactions.

Runs are created and used from the **Revenue Recognition** page:

- **Post lines** — the confirmation reads *One revenue recognition run dated {date}, one transaction per selected line.* and creates the run.
- **State** — the period shows *Posted* or *Reversed* from the runs of the selected Rev Rec Date.
- **Reverse latest run** — the dialog names the run, its number of lines, who posted it and when, and its total, and asks for a reason.
- **Monthly view** — *Runs in these 12 months* lists each run with its date, status, name, lines, who posted it and its total.
- **Export journal** — the *Run* filter picks one run (latest 200 shown), and a *Summarized* export writes one journal per run and currency, named after the run.

​

## Validation Rules

There are no validation rules on the Revenue Recognition Summary object. Klient PSA applies these checks on save:

- Changing Recognized Date or Total Recognized This Period on a run dated on or before Revenue Closed Through: *Revenue is closed through {date}: revenue recognition dated on or before it can't be changed. Post an adjustment in the next open period.*
- Deleting a run dated on or before Revenue Closed Through: *Revenue is closed through {date}: revenue recognition dated on or before it can't be deleted.*
- Deleting a run that holds a reversed transaction or a reversal is refused by its transactions: *This transaction line is part of a reversal and can't be deleted. Post an adjustment instead.*

---

# Related Articles

[Revenue Recognition - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)
[Revenue Recognition - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM)
[Revenue Recognition Detail](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=revenue-recognition-detail-object-reference&tab=helparticle)
[Revenue Template](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=revenue-template-object-reference&tab=helparticle)
[Contract Line](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFoXKAW)
[Service Contract](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFmvKAG)
