---
title: "Why is the numbering of my Invoice PDFs misaligned?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000000FofKAE"
keywords: "invoice numbers skipping, invoice numbering gap, invoice sequence wrong, duplicate invoice numbers, change next invoice number, invoice prefix setup, invoice number out of order, reset invoice numbering, fix invoice number, invoice numbering after upgrade, control invoice numbers, invoice number custom setting"
---

# Why is the numbering of my Invoice PDFs misaligned?

> The number printed at the top of an Invoice PDF comes from the **Invoice Number** field on the Invoice record. Klient builds it when the invoice is *created*, by joining two values held in a custom setting: > **Invoice P

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000000FofKAE)*

---

## Question

Why do my Invoice PDFs not follow sequential numbering?

## Answer

The number printed at the top of an Invoice PDF comes from the **Invoice Number** field on the Invoice record. Klient builds it when the invoice is *created*, by joining two values held in a custom setting:

>

**Invoice Prefix** + **Invoice Number** counter → for example **IN** + **1043** = **IN1043**

You do not need to add a number field to the **Invoice Fieldset** for it to appear — the PDF renders it directly.

## Where the numbering is configured

1. Go to **Setup > Custom Settings > Klient Invoice > Manage > Edit**.
2. **Invoice Number** — the counter. The next invoice generated in your environment uses this value + 1, and the counter increments on every invoice created.
3. **Invoice Prefix** — optional text placed in front of every number. It is used exactly as typed, including a trailing dash (so **INV-** produces **INV-1043**). New environments start with **IN**.
4. Click **Save**.

## Why gaps or duplicates appear

The counter is stored in the custom setting rather than derived from the invoices already in your org, and it is only applied at the moment an invoice is created. The sequence therefore drifts whenever the two fall out of step, most commonly after:

- the counter being edited manually to a value at or below one already in use;
- invoices being deleted, which leaves the counter ahead of the highest invoice on file;
- a sandbox refresh or a data load bringing in invoices the counter never issued.

To realign it, set **Invoice Number** to the highest number currently in use. The next invoice continues cleanly from there.

## Correcting invoices that are already generated

Changing the custom setting only affects invoices generated *after* the change — existing Invoice records keep the number they were issued. For those:

- If an incorrectly numbered invoice has not yet been sent to a customer or posted to your accounting system, you can delete it and generate a new one.
- Otherwise, a user with the **Klient Admin** permission set group can edit the **Invoice Number** field directly on the Invoice record. A System Administrator may need to add that field to your Invoice page layout first if it is not already visible.

Why do my Invoice PDFs not follow sequential numbering?

The number printed at the top of an Invoice PDF comes from the **Invoice Number** field on the Invoice record. Klient builds it when the invoice is *created*, by joining two values held in a custom setting:

>

**Invoice Prefix** + **Invoice Number** counter → for example **IN** + **1043** = **IN1043**

You do not need to add a number field to the **Invoice Fieldset** for it to appear — the PDF renders it directly.

## Where the numbering is configured

1. Go to **Setup > Custom Settings > Klient Invoice > Manage > Edit**.
2. **Invoice Number** — the counter. The next invoice generated in your environment uses this value + 1, and the counter increments on every invoice created.
3. **Invoice Prefix** — optional text placed in front of every number. It is used exactly as typed, including a trailing dash (so **INV-** produces **INV-1043**). New environments start with **IN**.
4. Click **Save**.

## Why gaps or duplicates appear

The counter is stored in the custom setting rather than derived from the invoices already in your org, and it is only applied at the moment an invoice is created. The sequence therefore drifts whenever the two fall out of step, most commonly after:

- the counter being edited manually to a value at or below one already in use;
- invoices being deleted, which leaves the counter ahead of the highest invoice on file;
- a sandbox refresh or a data load bringing in invoices the counter never issued.

To realign it, set **Invoice Number** to the highest number currently in use. The next invoice continues cleanly from there.

## Correcting invoices that are already generated

Changing the custom setting only affects invoices generated *after* the change — existing Invoice records keep the number they were issued. For those:

- If an incorrectly numbered invoice has not yet been sent to a customer or posted to your accounting system, you can delete it and generate a new one.
- Otherwise, a user with the **Klient Admin** permission set group can edit the **Invoice Number** field directly on the Invoice record. A System Administrator may need to add that field to your Invoice page layout first if it is not already visible.
