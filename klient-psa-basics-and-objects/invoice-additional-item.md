---
title: "Invoice Additional Item"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-21"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXE1KAO"
keywords: "extra invoice line, ad-hoc charge, manual invoice line, add a charge to an invoice, discount line, markup line, product line on an invoice, credit line, prepayment credit, write-off line"
---

# Invoice Additional Item

> Reference for the Invoice Additional Item object (Krow__Invoice_Additional_Item__c): manual invoice lines for charges, products, prepayment credits, and write-offs.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXE1KAO)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Details](#comp-details)
    - [Related](#comp-related)
    - [On other records](#comp-other)

  - [Validation Rules](#validation-rules)

- [Related Articles](#related-articles)

---

# Invoice Additional Item Object - Klient PSA Basics

An Invoice Additional Item is an extra line on a Klient Invoice for charges or credits that do not come from logged time or expenses. You can add one manually, and Klient PSA also creates them automatically when you write off an invoice line or apply a Prepayment to an invoice.

---

# Description

The **Invoice Additional Item** object (`Krow__Invoice_Additional_Item__c`) represents an extra line item added to a Klient Invoice. It is used to bill amounts that do not originate from a project's tracked time or expenses, such as ad-hoc charges, product-based line items, discounts, markups, prepayment credits, and write-off adjustments.

Each Invoice Additional Item belongs to a single parent Invoice through a master-detail relationship. You enter the Amount; Klient PSA calculates the Total Amount by adding the parent Invoice's Tax % to it. The line can also store a Quantity, Sales Price (Unit Price), Discount %, Markup %, Product and Price Book. These do not change the Amount or Total Amount; some are passed to your accounting system during sync. Specialized fields support the prepayment (credit) workflow and the write-off process, where the item is generated automatically and linked back to the Invoice Line, Expense, or Fixed-Fee item it offsets.

​

## Good to know

- An Invoice Additional Item is a **child of the Krow__Invoice__c object** through a master-detail relationship. Its sharing is controlled by the parent Invoice, and it cannot exist without one.
- Records are identified by an **auto-number Name** using the display format `IAI-{0000}`.
- The **Include** checkbox controls whether the line counts toward the invoice. Only included lines are added to the Invoice's Additional Amount total and sent as lines to QuickBooks, Accounting Seed and Sage. Write-off and prepayment lines are created with Include already checked, and a write-off line cannot be un-included: remove the write-off from the Invoice workspace instead.
- The **Type** picklist distinguishes a manually entered line (*Custom*, the default) from one created by the *Write-Off* process. Lines created via Write-Off are populated automatically and should not be changed manually.
- When a line is created through the **Write-Off process**, the matching Written-Off Line, Written-Off Expense, or Written-Off Fixed-Fee lookup is set automatically to reference the source item being written off.
- The **From Prepayment?** checkbox and the **Applying to Prepayment** lookup support the prepayment credit workflow, marking the line as a credit applied against a Prepayment.
- A line can store a **Product**, **Price Book**, **Quantity**, **Sales Price (Unit Price)**, **Discount %** and **Markup %**. Klient PSA does not fill in the Sales Price from the Price Book, and none of these change the Amount or Total Amount; they are used only by the accounting syncs (mainly Sage and Sage Intacct).
- The **Tax Type** picklist maps to the tax types configured in your external financial platform; leave it blank to use the default, or set it to manually override the tax type for this line.
- **Total Amount** is calculated automatically: it equals the Amount plus the parent Invoice's Tax %. If the Invoice has no Tax %, Total Amount equals Amount. See [How Calculated Fields Work](#calc-total).
- A **write-off line** is created with a negative Amount equal to the written-off item, the Description *Write-Off* followed by the source item's name, and Include checked.
- When a **Prepayment is applied** to an invoice, Klient PSA creates a negative Invoice Additional Item on that invoice with Include and From Prepayment? checked and Applying to Prepayment set. Creating, deleting or changing the Amount of such a line recalculates the Prepayment's remaining balance.

​

## Data Model

The Invoice Additional Item is a child of the Klient Invoice object (master-detail). All its other relationships are lookups: if the related record is deleted, the field on the Invoice Additional Item is cleared. Below are its key relationships:

| **Related Object** | **API Name** | **Description** |
| --- | --- | --- |
| Invoice (Parent) | `Krow__Invoice__c` | The parent Invoice. Master-detail relationship; the additional item belongs to and is controlled by this Invoice. |
| Product | `Product2` | The standard Product associated with the line (lookup). Stored for reference and used by the Sage sync; it does not fill in the Sales Price. |
| Price Book | `Pricebook2` | The Price Book associated with the line (lookup). Stored for reference only; it does not fill in the Sales Price. |
| Invoice Line Item | `Krow__Invoice_Line_Item__c` | The Invoice Line Item being written off (Written-Off Line lookup). The link is two-way: the Invoice Line Item's Write-Off Line field points back to this Invoice Additional Item. |
| Invoice Expense Item | `Krow__Invoice_Expense_Item__c` | The Invoice Expense Item being written off (Written-Off Expense lookup). The link is two-way: the Invoice Expense Item's Write-Off Line field points back to this Invoice Additional Item. |
| Invoice Fixed-Fee Item | `Krow__Invoice_Fixed_Fee_Item__c` | The Invoice Fixed-Fee Item being written off (Written-Off Fixed-Fee lookup). The link is two-way: the Invoice Fixed-Fee Item's Write-Off Line field points back to this Invoice Additional Item. |
| Prepayment | `Krow__Prepayment__c` | The Prepayment this line applies to when the item represents a credit against a prepayment. |
| Account Code Mapping | `Krow__Account_Code_Mapping__c` | Two lookups: Account Code Mapping, the account code used to align the line with external financial systems during sync, and Entity Account Code Mapping, the account code for the mapped Entity (sent to QuickBooks as the line's Class). |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Invoice_Additional_Item__c | ***Invoice Additional Item*** | ***a3X*** | ***28*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Invoice Additional Item Name | Auto Number (IAI-{0000}) | System-generated reference number for the item (for example IAI-0042). Set automatically when the record is saved and cannot be edited. |
| `Krow__Invoice__c` | Invoice | Master-Detail(Invoice) | The Invoice this item belongs to. Required, and it cannot be changed after the item is saved. The item follows the Invoice’s sharing, is deleted with it, and uses its Tax % for Total Amount. |
| `Krow__Date__c` | Date | Date | Date of the charge or credit. Items are listed on the invoice PDF in Date order. In multi-currency orgs it picks the exchange rate for the QuickBooks and Xero syncs. Set to today when a prepayment is applied; blank on write-offs. |
| `Krow__Description__c` | Description | Long Text Area(300) | Line text printed on the invoice PDF and sent to QuickBooks and Xero. Filled automatically on items Klient PSA creates: "Write-Off <item name>" for write-offs and "Applying prepayment (Prepayment balance: ...)" for prepayments. |
| `Krow__Notes__c` | Notes | Text(255) | Free-text notes. Printed in the notes column of the invoice PDF only when Include Notes is ticked on the Invoice. Sent as the line’s entry description when invoices sync to Sage Intacct as AR invoices. |
| `Krow__Include__c` | Include | Checkbox | Tick to count the item on the invoice. Only ticked items are added to the Invoice’s Additional Amount (and so its Invoice Subtotal and tax totals) and the Project’s Invoiced Amount, and sent as lines to QuickBooks, Accounting Seed and Sage. Unticked by default on items you add; write-off and prepayment items are created ticked, and a write-off item cannot be unticked (remove it in the Invoice workspace instead).<br>⚙ **Setting: controls whether the item counts in the invoice totals and accounting syncs** — [How it works](#calc-include) |
| **Pricing & Amounts** |  |  |  |
| `Krow__Amount__c` | Amount | Currency(16, 2) | Pre-tax value of the charge (positive) or credit (negative). Enter the full line value: it is not calculated from Quantity or Sales Price (Unit Price). Counts in the Invoice’s Additional Amount when Include is ticked. |
| `Krow__Quantity__c` | Quantity | Number(16, 2) | Optional; does not change Amount. On the invoice PDF a blank quantity, or one below 1, prints as 1. Sent as the line quantity to Sage and Sage Intacct Order Entry; QuickBooks and Xero always receive 1. |
| `Krow__Sales_Price_Unit_Price__c` | Sales Price (Unit Price) | Currency(16, 2) | Optional unit price used only by the Sage and Sage Intacct Order Entry syncs. Not filled from the Product or Price Book and does not change Amount. Sage adds any Markup %; Sage Intacct uses Amount when this is blank. |
| `Krow__Discount__c` | Discount % | Percent(16, 2) | Optional line discount sent only to Sage (and to Sage Intacct if mapped). It does not reduce Amount or Total Amount; the discount Klient PSA applies to invoice totals is the Invoice’s Discount. |
| `Krow__Markup__c` | Markup % | Percent(16, 2) | Optional markup used only by the Sage sync: the unit price sent is Sales Price (Unit Price) plus this percentage (blank counts as 0). It does not change Amount or Total Amount. |
| `Krow__Total_Amount__c` | Total Amount | Currency(16, 2) | Amount plus tax at the Invoice’s Tax %; calculated, do not edit. Tax 2 % and discounts are not included, and the Invoice’s Additional Amount adds up Amount, not this field.<br>⚙ **Calculated: Amount + (Amount × Invoice Tax % ÷ 100)** — [How it works](#calc-total) |
| `Krow__Tax_Type__c` | Tax Type | Picklist | Tax type from your accounting system (for example NONE, INPUT, OUTPUT, ZERORATEDOUTPUT). Leave blank to use the default. When filled it is sent to Xero (and to Sage Intacct if mapped). It does not affect Total Amount. |
| **Product & Catalog** |  |  |  |
| `Krow__Product__c` | Product | Lookup(Product) | Optional Product. Used only by the Sage sync, which skips items that have no Product. Choosing a Product does not fill Sales Price (Unit Price) or any other field. |
| `Krow__Price_Book__c` | Price Book | Lookup(Price Book) | Optional Price Book, for your reference and reporting only. Klient PSA does not read a price from it or fill it in; enter Amount and Sales Price (Unit Price) on the item. |
| **Write-Off** |  |  |  |
| `Krow__Type__c` | Type | Picklist | Custom (the default, for items you add) or Write-Off. Klient PSA sets Write-Off when you write off a time, expense or fixed-fee line in the Invoice workspace. A Write-Off item cannot be un-included: to reverse it, remove the write-off in the Invoice workspace, which deletes the item. Do not change this value manually.<br>⚙ **Setting: controls whether the item can be un-included (Write-Off items cannot)** — [How it works](#calc-writeoff) |
| `Krow__Written_Off_Line__c` | Written-Off Line | Lookup(Invoice Line Item) | The time line (Invoice Line Item) this write-off cancels out; the line is linked back to this item. Blank on ordinary items. Do not change it manually.<br>⚙ **Set automatically when a time line is written off in the Invoice workspace** — [How it works](#calc-writeoff) |
| `Krow__Written_Off_Expense__c` | Written-Off Expense | Lookup(Invoice Expense Item) | The Invoice Expense Item this write-off cancels out; the expense line is linked back to this item. Blank on ordinary items. Do not change it manually.<br>⚙ **Set automatically when an expense line is written off in the Invoice workspace** — [How it works](#calc-writeoff) |
| `Krow__Written_Off_Fixed_Fee__c` | Written-Off Fixed-Fee | Lookup(Invoice Fixed-Fee Item) | The Invoice Fixed-Fee Item this write-off cancels out; the fixed-fee line is linked back to this item. Blank on ordinary items. Do not change it manually.<br>⚙ **Set automatically when a fixed-fee line is written off in the Invoice workspace** — [How it works](#calc-writeoff) |
| **Prepayment** |  |  |  |
| `Krow__From_Prepayment__c` | From Prepayment? | Checkbox | Ticked automatically when you use Apply Prepayment on an invoice; unticked by default. While ticked and Applying to Prepayment is filled in, the item’s Amount (a negative value) counts in that Prepayment’s Credit Amount and so reduces its Balance Amount. Unticked items are ignored by the prepayment balance.<br>⚙ **Setting: controls whether the Amount reduces the linked Prepayment’s balance** — [How it works](#calc-prepay) |
| `Krow__Applying_to_Prepayment__c` | Applying to Prepayment | Lookup(Prepayment) | The Prepayment this item draws down. With From Prepayment? ticked, its Amount reduces that Prepayment’s balance. A Prepayment with items linked here cannot be deleted.<br>⚙ **Set automatically when a prepayment is applied to the invoice** — [How it works](#calc-prepay) |
| **Integration** |  |  |  |
| `Krow__Account_Code_Mapping__c` | Account Code Mapping | Lookup(Account Code Mapping) | Account code the line posts to in your accounting system. Xero: the line’s account code (blank uses the default invoice account in the Xero settings). QuickBooks: the line’s product/service item, from the Account Code or else the mapping’s name. |
| `Krow__Entity_Account_Code_Mapping__c` | Entity Account Code Mapping | Lookup(Account Code Mapping) | Account Code Mapping for the entity (for example class, department or location) of this line. For QuickBooks, its Account Code is sent as the line’s Class. Entered manually; not filled in by Klient PSA. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique Salesforce ID of this record. Set by Salesforce and cannot be changed. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. Set by Salesforce. Items created automatically (write-offs from the Invoice workspace, Apply Prepayment) show the user who performed that action. |
| `CreatedDate` | Created Date | Date/Time | The date and time this record was created. Set by Salesforce. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed this record, including changes made by Klient PSA automation while that user was working. Set by Salesforce. |
| `LastModifiedDate` | Last Modified Date | Date/Time | The date and time this record was last changed, by a user or by Klient PSA automation. Set by Salesforce. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in or acted on by Klient PSA. Two rules apply throughout:

- **Amount is the figure that counts.** The Invoice’s Additional Amount adds up the Amount of ticked (Include) items. Quantity, Sales Price (Unit Price), Discount % and Markup % never change it.
- **Items Klient PSA creates are negative and ticked.** Write-offs and prepayment drawdowns are created with a negative Amount and Include ticked. Leave the fields Klient PSA sets on them as they are.

### 1. Include and the invoice totals

Include decides whether an item counts. Unticked items are left out of everything below and shown as un-included in the Invoice workspace.

| **Where a ticked item counts** | **How** |
| --- | --- |
| Invoice: Additional Amount | Sum of the Amount of every ticked item. It feeds Invoice Subtotal, Total Tax Amount and Total Tax 2 Amount. |
| Project: Invoiced Amount | The item’s Amount, after the Invoice’s Discount and currency conversion. |
| Invoice workspace | Shown as an included amount. |
| Accounting syncs | Sent as a line to QuickBooks, Accounting Seed and Sage, and to Sage Intacct when Sync Klient Invoice with Order Entry is on. |

- **Default:** unticked on items you add by hand, so tick it for the item to count.
- **Write-off items cannot be unticked.** Saving is blocked with "Write-off cannot be unincluded. Remove the write-off using the Invoice workspace if its no longer relevant."

**Example.** An invoice has two additional items: 200 (ticked) and 50 (unticked). The Invoice’s Additional Amount = **200**, and only the 200 line is sent to QuickBooks. Tick the 50 item and the Additional Amount becomes **250**.

### 2. Total Amount

Total Amount = Amount + Amount × (Invoice’s Tax % ÷ 100). If the Invoice has no Tax %, Total Amount = Amount.

| **When it is recalculated** | **Items affected** |
| --- | --- |
| An item is created with an Amount | That item |
| An item’s Amount is changed | That item |
| The Invoice’s Tax % is changed | Every item on that invoice that has an Amount |

- **Nothing else refreshes it.** A value typed into Total Amount stays until one of the events above overwrites it.
- **Not included:** Tax 2 %, the item’s Discount % and Markup %, and the Invoice’s Discount.
- **On the invoice PDF** the line’s tax is printed as Total Amount minus Amount.

**Example.** Amount 500, Invoice Tax % 8: Total Amount = 500 + 40 = **540**, and the PDF tax column shows **40**. With the Invoice’s Tax % blank, Total Amount = **500**. Changing the Invoice’s Tax % from 8 to 10 updates it to **550**.

### 3. Write-offs

When you write off a time, expense or fixed-fee line in the Invoice workspace, Klient PSA creates one additional item per written-off line on the same invoice:

| **Field** | **Set to** |
| --- | --- |
| Type | Write-Off |
| Amount | The negative of the line: Amount Total for a time line, Amount for an expense or fixed-fee line |
| Include | Ticked |
| Description | Write-Off followed by the line’s name |
| Written-Off Line / Written-Off Expense / Written-Off Fixed-Fee | The written-off Invoice Line Item, Invoice Expense Item or Invoice Fixed-Fee Item; that line is linked back to the new item |

- **To reverse a write-off**, remove it in the Invoice workspace: the write-off item is deleted. It cannot be un-included instead.
- **If the written-off line is deleted**, the matching Written-Off lookup is cleared.

**Example.** A time line of 1,200.00 is written off. An additional item is created with Type = Write-Off, Amount = **-1,200.00** and Include ticked, so the invoice’s Additional Amount drops by **1,200.00**. Removing the write-off deletes the item, and the Additional Amount goes back up by 1,200.00.

### 4. Prepayment drawdowns

Using **Apply Prepayment** on an invoice creates an additional item with From Prepayment? ticked, Applying to Prepayment set, Include ticked, Date = today and Amount = the applied amount as a negative number. Its Description shows the Prepayment’s new balance.

| **Prepayment field** | **Calculated as** |
| --- | --- |
| Credit Amount | Sum of the Amount of the additional items linked through Applying to Prepayment with From Prepayment? ticked |
| Debit Amount | Sum of the Amount of the Invoice Fixed-Fee Items linked to the Prepayment with Is Prepayment ticked |
| Balance Amount | Debit Amount + Credit Amount |

- **When it refreshes:** when a linked drawdown item is created, deleted or has its Amount changed.
- **Deleting the invoice does not refresh it:** when you delete a Draft invoice that has a prepayment applied, its drawdown items are deleted with the invoice, but the Prepayment’s Credit Amount and Balance Amount are not recalculated. After deleting the invoice, open the Prepayment and click **Update Balance** to bring the balance back in line.
- **Linked items protect the Prepayment:** a Prepayment cannot be deleted while additional items point to it.

**Example.** A prepayment is invoiced for 10,000.00 (Debit Amount 10,000.00). Applying 2,500.00 to an invoice creates an item of **-2,500.00**. Credit Amount = -2,500.00 and Balance Amount = 10,000.00 + (-2,500.00) = **7,500.00**. Deleting that item brings the balance back to 10,000.00.

​

## Buttons & Components

### Details

The record page has a single Details tab showing the Information section: Invoice Additional Item Name, Invoice, Date, Description, Notes, Written-Off Line, Written-Off Expense, Written-Off Fixed-Fee, Applying to Prepayment, From Prepayment?, Include, Type, Amount and Total Amount, plus a System Information section with Created By and Last Modified By. The pricing fields (Quantity, Sales Price (Unit Price), Discount %, Markup %, Product, Price Book), Tax Type and the account code mappings are not on the page layout. The highlights panel at the top shows Name, Invoice, Date, Total Amount and Include, with the standard Edit action.

​

### Related

There is no separate Related tab. Below the Details tab, the record page shows a related-lists area containing only the Invoice Additional Item History list; there is no Files component. History tracking is switched on for the object, but no fields are tracked by default, so the history list stays empty until an administrator selects fields to track.

​

### Invoice Additional Items on other records

Invoice Additional Items appear in the **Invoice Additional Items** related list on the Invoice, and in the **Invoice Additional Items (Credit Payments)** related list on the Prepayment. Write-off lines are created and removed from the Invoice workspace; prepayment lines are created with Apply Prepayment on the invoice.

​

## Validation Rules

No validation rules are defined on the Invoice Additional Item object. Klient PSA does block one change on save: unchecking Include on a Write-Off line is rejected with the message "Write-off cannot be unincluded. Remove the write-off using the Invoice workspace if its no longer relevant."

---

# Related Articles

[Invoice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-object-reference&tab=helparticle)
[Account Code Mapping](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-code-mapping-object-reference&tab=helparticle)
[Invoice Expense Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-expense-item-object-reference&tab=helparticle)
[Invoice Fixed-Fee Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-fixed-fee-item-object-reference&tab=helparticle)
[Invoice Line Item](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=invoice-line-item-object-reference&tab=helparticle)
