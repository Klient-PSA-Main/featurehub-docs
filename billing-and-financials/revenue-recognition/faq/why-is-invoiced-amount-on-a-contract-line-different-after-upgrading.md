---
title: "Why is Invoiced Amount on a contract line different after upgrading?"
type: "FAQ"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eCqT0AU"
keywords: "Invoiced Amount, contract lines, revenue recognition, Klient Utilities, recalculate Invoiced Amount, upgrade, expenses, milestones"
---

# Why is Invoiced Amount on a contract line different after upgrading?

> On revenue recognition projects, Invoiced Amount includes invoiced expenses and account-invoice milestones. An admin recalculates older invoices from Klient Utilities.

*FAQ · [Revenue Recognition](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eCqT0AU)*

---

## Question

Why is Invoiced Amount on a contract line different after upgrading?

## Answer

On projects with **Include in Rev Rec** or **Create Contract** checked, Invoiced Amount on a contract line counts more of what was billed:

- A Time & Expense contract line's **Invoiced Amount** includes its invoiced expenses.
- Milestones billed on account invoices count on their project.
- When a not-to-exceed cap bills only part of an expense, the project's and the contract line's Invoiced Amount show the part billed; the rest is billed on a later invoice once there is room.

Invoices created before the upgrade are not recalculated on their own. After upgrading, a Klient admin (the Klient Admin custom permission, or edit access to Klient Configuration) opens the **Klient Utilities** tab, chooses **Recalculate Invoiced Amount on contract lines (Revenue Recognition)**, picks a project or leaves it blank for all revenue recognition projects, and clicks **Run now**. Run it once, right after upgrading and before the first invoice run: the not-to-exceed cap on invoices reads Invoiced Amount. The admin needs edit access to Invoiced Amount on Contract Line, the utility won't start while an earlier run is queued or running, and it emails the admin a summary when it finishes.

Contract lines whose Revenue Template uses **Invoiced Amount** as the Revenue Source follow the recalculated amount from the next run.

**Question:** Why is Invoiced Amount on a contract line different after upgrading?

**Answer:**

On projects with **Include in Rev Rec** or **Create Contract** checked, Invoiced Amount on a contract line counts more of what was billed:

- A Time & Expense contract line's **Invoiced Amount** includes its invoiced expenses.
- Milestones billed on account invoices count on their project.
- When a not-to-exceed cap bills only part of an expense, the project's and the contract line's Invoiced Amount show the part billed; the rest is billed on a later invoice once there is room.

Invoices created before the upgrade are not recalculated on their own. After upgrading, a Klient admin (the Klient Admin custom permission, or edit access to Klient Configuration) opens the **Klient Utilities** tab, chooses **Recalculate Invoiced Amount on contract lines (Revenue Recognition)**, picks a project or leaves it blank for all revenue recognition projects, and clicks **Run now**. Run it once, right after upgrading and before the first invoice run: the not-to-exceed cap on invoices reads Invoiced Amount. The admin needs edit access to Invoiced Amount on Contract Line, the utility won't start while an earlier run is queued or running, and it emails the admin a summary when it finishes.

Contract lines whose Revenue Template uses **Invoiced Amount** as the Revenue Source follow the recalculated amount from the next run.
