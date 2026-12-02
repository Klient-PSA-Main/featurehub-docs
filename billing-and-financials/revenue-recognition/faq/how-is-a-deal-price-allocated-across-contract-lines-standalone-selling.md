---
title: "How is a deal price allocated across contract lines (standalone selling price)?"
type: "FAQ"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBpZ0AU"
keywords: "standalone selling price, SSP allocation, Allocated Amount, ASC 606, IFRS 15, contract lines, deferred revenue, unbilled revenue, revenue recognition"
---

# How is a deal price allocated across contract lines (standalone selling price)?

> When 2+ fixed-price lines of a contract have a Standalone Selling Price, their total is split by those prices into Allocated Amount, which revenue is recognized on.

*FAQ · [Revenue Recognition](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBpZ0AU)*

---

## Question

How is a deal price allocated across contract lines (standalone selling price)?

## Answer

A line's **Standalone Selling Price** is what it would sell for on its own. When two or more fixed-price lines of a contract have one, Klient splits their total price (their combined **Contract Line Amount**) by these values, as ASC 606 and IFRS 15 describe. Each line's share is stored in **Allocated Amount** (read-only, set by Klient), and revenue is recognized on Allocated Amount. When Allocated Amount is blank, the **Contract Line Amount** is the revenue basis.

- Any rounding difference goes to the line with the largest standalone selling price.
- Time & Materials and Billing Event lines, lines without a revenue template and lines without a standalone selling price keep their own amount.
- Invoices still follow the Contract Line Amount, so the difference shows as deferred or unbilled revenue on the line.
- Finance enters the Standalone Selling Price on the contract line; the value you enter is kept when the contract syncs.

Example: a deal sells an implementation at 60,000 (standalone selling price 80,000) and support at 40,000 (standalone selling price 20,000). The 100,000 is allocated 80,000 to the implementation and 20,000 to support. The implementation recognizes 80,000 while it invoices 60,000, so it shows unbilled revenue; support shows deferred revenue.

**Question:** How is a deal price allocated across contract lines (standalone selling price)?

**Answer:**

A line's **Standalone Selling Price** is what it would sell for on its own. When two or more fixed-price lines of a contract have one, Klient splits their total price (their combined **Contract Line Amount**) by these values, as ASC 606 and IFRS 15 describe. Each line's share is stored in **Allocated Amount** (read-only, set by Klient), and revenue is recognized on Allocated Amount. When Allocated Amount is blank, the **Contract Line Amount** is the revenue basis.

- Any rounding difference goes to the line with the largest standalone selling price.
- Time & Materials and Billing Event lines, lines without a revenue template and lines without a standalone selling price keep their own amount.
- Invoices still follow the Contract Line Amount, so the difference shows as deferred or unbilled revenue on the line.
- Finance enters the Standalone Selling Price on the contract line; the value you enter is kept when the contract syncs.

Example: a deal sells an implementation at 60,000 (standalone selling price 80,000) and support at 40,000 (standalone selling price 20,000). The 100,000 is allocated 80,000 to the implementation and 20,000 to support. The implementation recognizes 80,000 while it invoices 60,000, so it shows unbilled revenue; support shows deferred revenue.
