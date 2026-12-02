---
title: "How do I bill a Fixed Fee project in monthly amounts?"
type: "FAQ"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d0g50AA"
keywords: "fixed fee monthly billing, bill fixed fee in installments, add monthly billings to fixed fee invoice, fixed fee payment schedule, split fixed fee into months, project billing line fixed fee, fixed fee billing line not on invoice, add billing line to fixed fee project, monthly fixed fee invoice, fixed price monthly invoice, fixed fee no billing lines, recurring period fixed fee, milestone and monthly billing"
---

# How do I bill a Fixed Fee project in monthly amounts?

> Add a Project Billing on the project and one Project Billing Line (Krow__Project_Billing_Line__c) per month under it, each with a Date in that month and the Amount: Generate Invoices bills each line when its Date falls w

*FAQ · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d0g50AA)*

---

## Question

How do I bill a Fixed Fee project in monthly amounts?

## Answer

Add a Project Billing on the project and one Project Billing Line (Krow__Project_Billing_Line__c) per month under it, each with a Date in that month and the Amount: Generate Invoices bills each line when its Date falls within the invoice Start Date and End Date.

A new Fixed Fee project gets no Project Billing or billing lines, so you add them yourself:

1. On the Klient Project, in the **Project Billings** related list, click **New** and save a Project Billing (Krow__Project_Billing__c). If you leave **Amount** blank it takes the project’s Expected Revenue.
2. On that Project Billing, in the **Project Billing Lines** related list, click **New** once per month. Enter a **Date** (Krow__Date__c) in that month and the **Amount** (Krow__Amount__c) to bill, or leave Amount blank and enter a **%** (Krow__Percentage__c) of the Project Billing Amount.
3. Each month, run **Generate Invoices** with **Search For** set to All or Fixed Fee and a Start Date and End Date that cover that month.

If the project was created with **Create Contract** (Krow__Create_Contract__c) ticked, or has a Contract Line with a Fixed Fee Billing Type, it already has a Project Billing with one line for the full amount. Change that line to the first month’s Date and Amount and add the other months under the same Project Billing, so the fee is not billed twice.

Generate Invoices adds every Project Billing Line that is not yet invoiced and whose Date falls within the Start Date and End Date as an Invoice Fixed-Fee Item, then ticks the line’s **Invoiced** (Krow__Invoiced__c) box so it is not billed again. The project must be Billable. A line dated outside the dates waits for a later invoice.

Completed milestone tasks with a **Milestone Payment** (Krow__Milestone_Payment__c) are billed on the same invoice, whatever their date, so you can mix monthly amounts and milestones.

For example, a 12,000 Fixed Fee project billed over three months gets three lines of 4,000 dated October 1, November 1 and December 1. Generating invoices for October 1 to 31 bills 4,000. Running October again bills nothing.

To add a month to an invoice you already generated, add an Invoice Fixed-Fee Item on that invoice, pick that month’s line in **Project Billing Line** (Krow__Project_Billing_Line__c), enter the Amount and tick **Include**: a line you add by hand starts unticked. While it is included, the billing line is marked Invoiced, so a later invoice does not bill it again.

Setting a Recurring Period on the Project Billing does not create lines on a Fixed Fee project. Klient PSA only generates lines from a Recurring Period when the project’s Billing Type uses the Recurring or Retainer Billing Method, and each generated line gets the full Project Billing Amount, so set the Amount to the monthly figure if you use one of those.

Question: How do I bill a Fixed Fee project in monthly amounts? Answer:

Add a Project Billing on the project and one Project Billing Line (Krow__Project_Billing_Line__c) per month under it, each with a Date in that month and the Amount: Generate Invoices bills each line when its Date falls within the invoice Start Date and End Date.

A new Fixed Fee project gets no Project Billing or billing lines, so you add them yourself:

1. On the Klient Project, in the **Project Billings** related list, click **New** and save a Project Billing (Krow__Project_Billing__c). If you leave **Amount** blank it takes the project’s Expected Revenue.
2. On that Project Billing, in the **Project Billing Lines** related list, click **New** once per month. Enter a **Date** (Krow__Date__c) in that month and the **Amount** (Krow__Amount__c) to bill, or leave Amount blank and enter a **%** (Krow__Percentage__c) of the Project Billing Amount.
3. Each month, run **Generate Invoices** with **Search For** set to All or Fixed Fee and a Start Date and End Date that cover that month.

If the project was created with **Create Contract** (Krow__Create_Contract__c) ticked, or has a Contract Line with a Fixed Fee Billing Type, it already has a Project Billing with one line for the full amount. Change that line to the first month’s Date and Amount and add the other months under the same Project Billing, so the fee is not billed twice.

Generate Invoices adds every Project Billing Line that is not yet invoiced and whose Date falls within the Start Date and End Date as an Invoice Fixed-Fee Item, then ticks the line’s **Invoiced** (Krow__Invoiced__c) box so it is not billed again. The project must be Billable. A line dated outside the dates waits for a later invoice.

Completed milestone tasks with a **Milestone Payment** (Krow__Milestone_Payment__c) are billed on the same invoice, whatever their date, so you can mix monthly amounts and milestones.

For example, a 12,000 Fixed Fee project billed over three months gets three lines of 4,000 dated October 1, November 1 and December 1. Generating invoices for October 1 to 31 bills 4,000. Running October again bills nothing.

To add a month to an invoice you already generated, add an Invoice Fixed-Fee Item on that invoice, pick that month’s line in **Project Billing Line** (Krow__Project_Billing_Line__c), enter the Amount and tick **Include**: a line you add by hand starts unticked. While it is included, the billing line is marked Invoiced, so a later invoice does not bill it again.

Setting a Recurring Period on the Project Billing does not create lines on a Fixed Fee project. Klient PSA only generates lines from a Recurring Period when the project’s Billing Type uses the Recurring or Retainer Billing Method, and each generated line gets the full Project Billing Amount, so set the Amount to the monthly figure if you use one of those.
