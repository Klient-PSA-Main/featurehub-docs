---
title: "Is recognized revenue capped at the contract line amount?"
type: "FAQ"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-03-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QJRKA2"
keywords: "revenue recognition, cap, contract line amount, not-to-exceed amount, no cap, capped revenue, over-recognition, Time & Materials (capped)"
---

# Is recognized revenue capped at the contract line amount?

> By default, yes: a Revenue Template with Cap = Basis never recognizes more than the line's basis (its Contract Line Amount, or its Invoiced Amount when that is the Revenue Source).

*FAQ · [Revenue Recognition](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QJRKA2)*

---

## Question

Is recognized revenue capped at the contract line amount?

## Answer

By default, yes: a Revenue Template with **Cap** = **Basis** never recognizes more than the line's basis (its **Contract Line Amount**, or its **Invoiced Amount** when that is the Revenue Source).

The **Cap** field on the Revenue Template has three choices:

- **Basis**: never above the basis. Most presets use it.
- **Not-to-exceed amount**: never above the contract line's **Not-to-Exceed Amount** (the basis if that field is blank). Available on Time & Materials, Billing Event and % Complete templates; the **Time & Materials (capped)** preset uses it.
- **No cap**: recognition can go above the basis, as with the **Time & Materials** preset.

When a line reaches its cap, it shows the **Capped** exception and nothing above the cap is recognized.

On invoices, a Time & Expense line's **Not-to-Exceed Amount** also caps billing on projects with **Include in Rev Rec** or **Create Contract**. When the cap cuts an expense, the part that fits is billed and the expense stays open, so the rest is billed on a later invoice once there is room. It is never billed twice. The cap notes go to staff on the invoice's Chatter feed (or a Log), never to the customer PDF. An invoice the cap leaves with nothing to bill is kept and flagged, so no invoice number is skipped: cancel it instead of deleting it.

**Question:** Is recognized revenue capped at the contract line amount?

**Answer:**

By default, yes: a Revenue Template with **Cap** = **Basis** never recognizes more than the line's basis (its **Contract Line Amount**, or its **Invoiced Amount** when that is the Revenue Source).

The **Cap** field on the Revenue Template has three choices:

- **Basis**: never above the basis. Most presets use it.
- **Not-to-exceed amount**: never above the contract line's **Not-to-Exceed Amount** (the basis if that field is blank). Available on Time & Materials, Billing Event and % Complete templates; the **Time & Materials (capped)** preset uses it.
- **No cap**: recognition can go above the basis, as with the **Time & Materials** preset.

When a line reaches its cap, it shows the **Capped** exception and nothing above the cap is recognized.

On invoices, a Time & Expense line's **Not-to-Exceed Amount** also caps billing on projects with **Include in Rev Rec** or **Create Contract**. When the cap cuts an expense, the part that fits is billed and the expense stays open, so the rest is billed on a later invoice once there is room. It is never billed twice. The cap notes go to staff on the invoice's Chatter feed (or a Log), never to the customer PDF. An invoice the cap leaves with nothing to bill is kept and flagged, so no invoice number is skipped: cancel it instead of deleting it.
