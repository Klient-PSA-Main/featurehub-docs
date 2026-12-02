---
title: "What prerequisites are needed before using Revenue Recognition?"
type: "FAQ"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-03-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QRVKA2"
keywords: "revenue recognition, prerequisites, setup, include in rev rec, revenue templates, contract lines, default contract grouping, permissions"
---

# What prerequisites are needed before using Revenue Recognition?

> A project appears on the Revenue Recognition page when Include in Rev Rec is checked, it is not Archived or a template, and one of its contract lines has a Revenue Template.

*FAQ · [Revenue Recognition](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009QRVKA2)*

---

## Question

What prerequisites are needed before using Revenue Recognition?

## Answer

A project appears on the Revenue Recognition page when **Include in Rev Rec** is checked, it is not **Archived** or a template, and one of its contract lines has a **Revenue Template**.

1. **Revenue Templates**: create them with a **Preset** (for example **Fixed fee (task %)** or **Time & Materials**).
2. **Project**: check **Include in Rev Rec**. The project's **Revenue Template** is the default for its new contract lines.
3. **Contract lines**: Klient creates them automatically when Klient Configuration **Default Contract Grouping** is not **Off**; otherwise check **Create Contract** on the project or click **Create Contract** on the proposal. Each line needs a **Revenue Template**; the method comes from the line's template.
4. **Dates and estimates**: start and end dates on the contract line or project for Equal Split and Milestones; estimates on the tasks for progress by hours or cost.
5. **Access**: users need the **Klient Billing And Invoicing User** or **Klient Billing And Invoicing Admin** permission set (part of the **Klient User** and **Klient Admin** groups) to post, or **Klient Billing And Invoicing Read Only** to view. The legacy **Krow Admin** and **Krow Mini** permission sets also give access; users without one of these don't see revenue recognition. Everyone with this access sees, exports and reverses every run, whoever posted it; no sharing setup is needed.
6. **Optional**: Account Code Mapping rows for the journal export, and **Revenue Closed Through** to lock closed periods.

**Question:** What prerequisites are needed before using Revenue Recognition?

**Answer:**

A project appears on the Revenue Recognition page when **Include in Rev Rec** is checked, it is not **Archived** or a template, and one of its contract lines has a **Revenue Template**.

1. **Revenue Templates**: create them with a **Preset** (for example **Fixed fee (task %)** or **Time & Materials**).
2. **Project**: check **Include in Rev Rec**. The project's **Revenue Template** is the default for its new contract lines.
3. **Contract lines**: Klient creates them automatically when Klient Configuration **Default Contract Grouping** is not **Off**; otherwise check **Create Contract** on the project or click **Create Contract** on the proposal. Each line needs a **Revenue Template**; the method comes from the line's template.
4. **Dates and estimates**: start and end dates on the contract line or project for Equal Split and Milestones; estimates on the tasks for progress by hours or cost.
5. **Access**: users need the **Klient Billing And Invoicing User** or **Klient Billing And Invoicing Admin** permission set (part of the **Klient User** and **Klient Admin** groups) to post, or **Klient Billing And Invoicing Read Only** to view. The legacy **Krow Admin** and **Krow Mini** permission sets also give access; users without one of these don't see revenue recognition. Everyone with this access sees, exports and reverses every run, whoever posted it; no sharing setup is needed.
6. **Optional**: Account Code Mapping rows for the journal export, and **Revenue Closed Through** to lock closed periods.
