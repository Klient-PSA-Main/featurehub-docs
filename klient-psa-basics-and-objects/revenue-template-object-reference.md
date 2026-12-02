---
title: "Revenue Template Object Reference"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eCiP0AU"
keywords: "revenue template, revenue recognition template, template type, preset, revenue source, contract line amount, invoiced amount, equal split, % complete, milestones, time and materials, billing event, hold, progress measure, convention daily monthly, cap, not-to-exceed, recognize unused at expiry, breakage, in use, clone template, ASC 606, IFRS 15"
---

# Revenue Template Object Reference

> Field reference for the Revenue Template object (Krow__Revenue_Template__c) in Klient PSA: template types, presets, revenue source, cap and the In Use lock.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eCiP0AU)*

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

# Revenue Template

The rule a contract line follows to recognize revenue: the method, the amount it is measured against, and the options that spread, measure or cap it. Every contract line that should be recognized points at one.

---

# Description

The **Revenue Template** object (`Krow__Revenue_Template__c`) is setup data: a reusable rule for recognizing revenue. A template is chosen on each **Contract Line** (`Krow__Contract_Line__c`) in its **Revenue Template** field, and that choice on the line is the only one the **Revenue Recognition** page reads. The **Revenue Template** field on a **Klient Project** (`Krow__Project__c`) is only a default, copied onto the new contract lines Klient PSA creates for the project.

A template combines a **Template Type** (the method: % Complete, Equal Split, Billing Event, Milestones, Time & Materials or Hold), a **Revenue Source** (the amount the method is measured against: the line's Contract Line Amount or its Invoiced Amount) and options that apply to some methods only: **Progress Measure**, **Convention**, **Cap** and **Recognize Unused at Expiry**. The quickest way to set all of them is the **Preset** picklist, which offers 12 ready-made combinations such as *Subscription / Support (daily)*, *Time & Materials (capped)* or *Fixed fee (hours %)*.

As soon as revenue calculated with a template is posted, the template is marked **In Use** and its method settings are locked, so posted revenue can always be explained by the rule that produced it. To change how future revenue is recognized, clone the template and point the contract lines at the copy.

​

## Good to know

- **Pick a Preset rather than setting the options one by one.** On a new template the Preset sets the Template Type, fills the options you left blank and, for *Billing event*, sets Revenue Source to Invoiced Amount. Choosing a different Preset on an existing template overwrites every option. The options stay editable afterwards.
- **Changing Template Type by hand resets the options.** The Preset switches to that type's default, and options the new type cannot use are cleared: Convention outside Equal Split, Progress Measure outside % Complete, Recognize Unused at Expiry outside Time & Materials, and a Not-to-exceed cap on Equal Split, Milestones or Hold (it goes back to Basis). Hold has no preset. Clearing Preset puts the type's default preset back.
- **The contract line decides, not the project.** Changing the project's Revenue Template later does not change contract lines that already have a template. A line without a template shows *No template* on the Revenue Recognition page and nothing is calculated for it.
- **Default templates are found by Preset.** When Klient PSA creates contract lines for a project that has no Revenue Template, it gives each new line the oldest template in your org with the preset that fits: *Time & Materials* for Time & Expense billing, *Fixed fee (hours %)* for Fixed Fee, Installment and Immediate, *Fixed fee (task %)* for % Complete billing or a product measured by its task, *Retainer / Managed services (monthly)* for Retainer and Recurring, *Milestones* for milestone lines, and *Subscription / Support (daily)* for subscription products. It never creates a template: keep one template for each preset you rely on.
- **In Use can't be unticked**, not even by an administrator. The name and the owner stay editable; to change the method, clone the template.
- **A template in use can't be deleted.** One that is In Use is refused: *This template is used by posted revenue, so it can't be deleted. Clone it to change how it recognizes revenue.* One that contract lines point at is refused too: *This template is used by {n} contract line(s). Give them another template first, then delete it.* Deleting a template only projects point at clears their default.
- **A clone starts unlocked.** Cloning an In Use template gives a copy with In Use unticked, so its method can be changed before the contract lines are moved to it.
- **The line-level options live on the Contract Line.** Not-to-Exceed Amount, Expiry Date, Release Date, Hold Revenue, Rollover Months, Rollover Cap % and Approved Progress % are entered on each line; the template only decides whether they are used.
- **Progress is measured with today's values.** % Complete templates use the task, project or approved % and the estimates as they are now, not as they were on the Rev Rec Date. Only time, expenses and milestone completion are dated. Before the line's start date a % Complete line earns nothing.
- **Project Expected Revenue is no longer a Revenue Source.** The value is inactive and refused on save. A template saved with it earlier is measured against the Contract Line Amount.

​

## Data Model

A Revenue Template is referenced by the records that should be recognized; it has no parent of its own.

| **Object** | **API Name** | **How it connects** |
| --- | --- | --- |
| Contract Line | `Krow__Contract_Line__c` | Points at the template in its **Revenue Template** lookup. This is the template the Revenue Recognition page uses for the line. The lines appear in the *Contract Lines* related list on the template. A template that lines point at can't be deleted. |
| Klient Project | `Krow__Project__c` | The project's **Revenue Template** lookup is a default copied onto new contract lines Klient PSA creates for the project, and onto lines that have none. It is never used to calculate revenue directly. Deleting a template no line uses clears this default. |
| Revenue Recognition Detail | `Krow__Revenue_Recognition_Detail__c` | Not linked by a field. Each posted transaction freezes the template type, preset and inputs it was calculated with in its **Calculation Inputs**, and posting marks the template **In Use**. |

​

---

# Object Details

## Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Revenue_Template__c | ***Revenue Template*** | ***a1Z*** | ***16*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Revenue Template Name | Text(80) | The name users pick in the Revenue Template field of contract lines and projects; it also appears in the why panel of the Revenue Recognition page. Name it after its rule, for example "Fixed fee - hours %". Stays editable when the template is In Use. |
| `Krow__Template_Type__c` | Template Type | Picklist | The method: % Complete (basis × progress), Equal Split (spread evenly over the service dates), Milestones (milestones achieved), Time & Materials (approved billable time and expenses delivered), Billing Event (what was invoiced) or Hold (nothing until the line’s Release Date, then the full basis). Set by Preset; changing it by hand clears options it can’t use and stamps its default preset. Blank: the line shows No template. Locked when In Use.<br>⚙ **Setting: Decides how earned revenue is calculated** — [How it works](#calc-methods) |
| `Krow__Revenue_Source__c` | Revenue Source | Picklist | The amount the method is measured against (the basis). Contract Line Amount: the line’s Contract Line Amount, or its Allocated Amount when the contract is allocated by standalone selling price. Invoiced Amount: the line’s Invoiced Amount. Blank counts as Contract Line Amount, and presets fill it. Billing Event templates need Invoiced Amount. Project Expected Revenue is inactive and refused. Locked when In Use.<br>⚙ **Setting: Decides the basis each contract line is measured against** — [How it works](#calc-methods) |
| `Krow__Preset__c` | Preset | Picklist | A ready-made rule, 12 values. On a new template it sets Template Type and fills the options left blank; choosing another preset on an existing template overwrites every option. A template saved with only a Template Type gets that type’s default preset, and clearing the preset puts it back (Hold has none). Klient PSA also uses Preset to pick default templates for the contract lines it creates. Locked when In Use.<br>⚙ **Setting: Sets Template Type and the options in one choice** — [How it works](#calc-presets) |
| **Method Options** |  |  |  |
| `Krow__Progress_Measure__c` | Progress Measure | Picklist | % Complete templates only: what measures progress. Tasks % complete (also used when blank): the line’s task % Complete, or the project’s when the line has no task. Hours or Cost (actual ÷ estimate at completion): approved actuals against the Estimated Hours or Scheduled Cost of the tasks the line covers; no estimate shows No EAC and earns 0. Approved % (entered in the run): the line’s Approved Progress %. Locked when In Use.<br>⚙ **Setting: Decides what % Complete progress is measured from** — [How it works](#calc-methods) |
| `Krow__Convention__c` | Convention | Picklist | Equal Split templates only: how the basis is spread. Monthly (also used when blank): one equal share per month, a month counting once the date passes the start-day anniversary, so the line reaches 100% in its last month. Daily: basis × days elapsed ÷ days in the service period, both dates included. Locked when In Use.<br>⚙ **Setting: Decides whether Equal Split spreads by month or by day** — [How it works](#calc-methods) |
| `Krow__Cap_Mode__c` | Cap | Picklist | The most a line can recognize. Basis (also used when blank): never more than the line’s basis. Not-to-exceed amount: the line’s Not-to-Exceed Amount, or the basis when that is blank; only on Time & Materials, Billing Event and % Complete. No cap: no limit. Not applied to Hold. A line that reaches its cap shows the Capped exception on the Revenue Recognition page. Locked when In Use.<br>⚙ **Setting: Limits what a contract line can recognize** — [How it works](#calc-cap) |
| `Krow__Expiry_Breakage__c` | Recognize Unused at Expiry | Checkbox | Time & Materials templates only. When ticked, on and after the line’s Expiry Date the prepaid balance not yet delivered (up to the cap, or the basis) is recognized, posted with Entry Type "Expiry breakage". Ticked by the Retainer with rollover and Prepaid hours block presets. Default: unticked. Does nothing on a line without an Expiry Date. Locked when In Use.<br>⚙ **Setting: Recognizes the unused prepaid balance at the line’s Expiry Date** — [How it works](#calc-cap) |
| **Status** |  |  |  |
| `Krow__In_Use__c` | In Use | Checkbox | Ticked by Klient PSA when revenue calculated with this template is posted. From then on the method settings are locked, the box can’t be unticked and the template can’t be deleted. A clone starts with it unticked. Read-only.<br>⚙ **Set when a posted run uses the template** — [How it works](#calc-inuse) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The Salesforce-generated unique identifier of the template. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns the template; defaults to its creator. Templates are readable by all users by default. Stays editable when In Use. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The record currency (multi-currency orgs only). A template holds no amounts, so it has no effect. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created the template. |
| `CreatedDate` | Created Date | Date/Time | When the template was created. Among templates with the same Preset, the oldest is the one Klient PSA picks as a default for new contract lines. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the template. Ticking In Use at posting also counts as a change. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When the template was last changed, including when posting ticked In Use. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary decide how the Revenue Recognition page calculates each contract line that uses the template, or are set by Klient PSA. One rule applies throughout:

- **The calculation is cumulative.** For each line the page works out what has been **earned to date** by the Rev Rec Date, then proposes **This period = earned to date − Recognized To Date** on the line. Late facts (time approved late, a milestone completed late) therefore land in the next open period on their own. Earned is never taken below what is already recognized: a lower calculation proposes 0 and is flagged *Negative* for a person to decide.

### 1. Presets and what they set

On a new template, the Preset sets Template Type and fills the options you left blank. On an existing template, choosing a different Preset overwrites every option. Revenue Source is filled with Contract Line Amount when blank, except for *Billing event*, which always sets Invoiced Amount.

| **Preset** | **Template Type** | **Options it sets** |
| --- | --- | --- |
| Subscription / Support (daily) | Equal Split | Convention Daily, Cap Basis |
| Retainer / Managed services (monthly) | Equal Split | Convention Monthly, Cap Basis (default for Equal Split) |
| Retainer with rollover | Time & Materials | Cap Basis, Recognize Unused at Expiry; unused monthly hours roll over |
| Time & Materials | Time & Materials | Cap No cap (default for Time & Materials) |
| Time & Materials (capped) | Time & Materials | Cap Not-to-exceed amount |
| Fixed fee (hours %) | % Complete | Progress Measure Hours, Cap Basis |
| Fixed fee (task %) | % Complete | Progress Measure Tasks % complete, Cap Basis (default for % Complete) |
| Fixed fee (approved %) | % Complete | Progress Measure Approved %, Cap Basis |
| Milestones | Milestones | Cap Basis (default for Milestones) |
| Point-in-time delivery | Milestones | Cap Basis; the line's own task is the single event |
| Billing event | Billing Event | Cap Basis, Revenue Source Invoiced Amount (default for Billing Event) |
| Prepaid hours block | Time & Materials | Cap Basis, Recognize Unused at Expiry |

**Example.** A new template is saved with Preset *Time & Materials (capped)* and nothing else. It is saved with Template Type **Time & Materials**, Cap **Not-to-exceed amount** and Revenue Source **Contract Line Amount**.

**Example.** An Equal Split template (Convention Monthly) has its Template Type changed by hand to **% Complete**. On save, Convention is cleared, Preset becomes **Fixed fee (task %)** and Progress Measure becomes **Tasks % complete**; Cap stays Basis.

### 2. How each Template Type calculates

The basis comes from Revenue Source: the line's Contract Line Amount (its Allocated Amount when the contract is allocated by standalone selling price), or its Invoiced Amount. The service dates are the line's start and end dates when both are filled, otherwise the project's.

| **Template Type** | **Earned to date** |
| --- | --- |
| Equal Split | Basis × elapsed share of the service dates. Convention Monthly: months elapsed ÷ months in the period. Daily: days elapsed ÷ days in the period, both dates included. Not listed before the start date. |
| % Complete | Basis × progress %, from Progress Measure: Tasks % complete, Hours or Cost (actual ÷ estimate at completion), or the line's Approved Progress %. Kept between 0 and 100%. |
| Milestones | The milestone tasks completed on or before the Rev Rec Date: each worth its Milestone Payment, or its Milestone % Payment share of the basis (shares add up, at most 100%). With no milestone under the line, the line's own task counts as one 100% event. |
| Time & Materials | Approved billable time and approved billable expenses dated on or before the Rev Rec Date that belong to the line. |
| Billing Event | What has been invoiced on the line; the invoiced amount is also the basis shown. |
| Hold | 0 until the line's Release Date, then the full basis. |

**Example (Equal Split).** Basis 12,000, line from 1 January to 31 December 2026. Monthly, Rev Rec Date 31 March: 3 of 12 months = **3,000**. Daily, same date: 12,000 × 90 ÷ 365 = **2,958.90**. If 2,000 was already recognized, This period proposes 1,000 (Monthly).

**Example (% Complete, Hours).** Basis 50,000; the tasks the line covers have 62 approved hours against 100 Estimated Hours: 62% × 50,000 = **31,000**. With no Estimated Hours the line shows *No EAC* and earns 0.

**Example (Milestones).** Basis 100,000, five milestones at 20, 25, 25, 20 and 10% Milestone % Payment. When the first two are complete, earned = 45% = **45,000**, in whatever order they were completed.

**Example (Billing Event).** 8,000 invoiced on the line by the Rev Rec Date: earned = **8,000**, whatever the Contract Line Amount.

### 3. Cap and Recognize Unused at Expiry

After the method has calculated earned to date, the cap is applied (not on Hold): Basis limits it to the basis, Not-to-exceed amount to the line's Not-to-Exceed Amount (the basis when that is blank), No cap leaves it as is. Then, when Recognize Unused at Expiry is ticked and the Rev Rec Date is on or after the line's Expiry Date, the rest up to the cap (or the basis) is added. That part is posted as a separate transaction with Entry Type *Expiry breakage*.

**Example (cap).** Time & Materials (capped), Not-to-Exceed Amount 10,000, approved billable time of 11,500: earned = **10,000** and the line shows *Capped*.

**Example (expiry).** Prepaid hours block, basis 15,000, Expiry Date 30 June; 12,000 delivered by then. A run dated 30 June earns 15,000: if nothing was recognized before, it posts **12,000** as Recognition and **3,000** as Expiry breakage.

### 4. In Use

Posting lines from the Revenue Recognition page ticks **In Use** on every template those lines use, whoever posts. From then on Template Type, Revenue Source, Preset, Convention, Progress Measure, Cap and Recognize Unused at Expiry can't change, In Use can't be unticked and the template can't be deleted. Revenue Template Name and Owner stay editable. A clone of the template starts with In Use unticked.

**Example.** October is posted with lines using the template "Fixed fee - task %". In November finance wants those projects measured by hours. Changing Preset to *Fixed fee (hours %)* is refused. Clone the template, set the copy's Preset to Fixed fee (hours %) and choose the copy on the contract lines: November then earns by hours, and October's posted figures stay as they were.

​

## Buttons & Components

The Revenue Template has no custom buttons or components. It is created and edited on its standard record page, which shows the fields in two sections, *Information* (Revenue Template Name, Template Type, Revenue Source, Owner) and *Revenue Recognition* (Preset, Progress Measure, Convention, Cap, Recognize Unused at Expiry and the read-only In Use), and a *Contract Lines* related list with every line that uses the template. Use the standard **Clone** action to make an editable copy of a template that is In Use: the copy starts with In Use unticked.

Templates are also seen from the **Revenue Recognition** page: the *Method* column shows each line's Template Type (for example *% Complete 25%*), and the why panel that opens on a line shows the template's method and Preset with a link to open the template.

​

## Validation Rules

**Revenue Source Matches Template Type** (`Revenue_Source_Matches_Template_Type`), active. Refuses a **Billing Event** template whose Revenue Source is **Contract Line Amount**, and any template whose Revenue Source is **Project Expected Revenue**. It is checked when the template is created or when Template Type or Revenue Source changes, so an older Billing Event template saved with Contract Line Amount keeps working until one of those two fields is edited. Message: *Choose Invoiced Amount for a Billing Event template, and Contract Line Amount or Invoiced Amount as the Revenue Source.*

Klient PSA also checks these combinations on every save, with the message shown on the field concerned:

- Progress Measure on a template that is not % Complete: *Progress Measure applies only to % Complete templates.*
- Convention on a template that is not Equal Split: *Convention applies only to Equal Split templates.*
- Cap = Not-to-exceed amount on Equal Split, Milestones or Hold: *A not-to-exceed cap needs a Time & Materials, Billing Event or % Complete template.*
- Recognize Unused at Expiry on a template that is not Time & Materials: *Recognizing the unused balance at expiry applies only to Time & Materials templates.*
- Changing Template Type, Revenue Source, Preset, Convention, Progress Measure, Cap or Recognize Unused at Expiry on a template that is In Use: *This template is used by posted revenue, so how it recognizes revenue can't change. Clone it and use the copy instead.*
- Unticking In Use: *This template is used by posted revenue, so it stays In Use. Clone it to change how it recognizes revenue.*
- Deleting a template that is In Use: *This template is used by posted revenue, so it can't be deleted. Clone it to change how it recognizes revenue.*
- Deleting a template that contract lines use: *This template is used by {n} contract line(s). Give them another template first, then delete it.*

---

# Related Articles

[Revenue Recognition - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QGDKA2)
[Revenue Recognition - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QCzKAM)
[Contract Line](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFoXKAW)
[Service Contract](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFmvKAG)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Revenue Recognition Summary](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=revenue-recognition-summary-object-reference&tab=helparticle)
[Revenue Recognition Detail](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=revenue-recognition-detail-object-reference&tab=helparticle)
