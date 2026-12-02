---
title: "How are contract lines created automatically for revenue recognition?"
type: "FAQ"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBhV0AU"
keywords: "contract lines, automatic contract lines, Default Contract Grouping, Include in Rev Rec, Create Contract, Contract Grouping, service contract, revenue recognition setup"
---

# How are contract lines created automatically for revenue recognition?

> Klient builds and syncs contract lines from the approved proposal or the project when Default Contract Grouping is not Off and Include in Rev Rec or Create Contract is checked.

*FAQ · [Revenue Recognition](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBhV0AU)*

---

## Question

How are contract lines created automatically for revenue recognition?

## Answer

Klient creates and updates a billable project's contract lines when you save it, as long as Klient Configuration **Default Contract Grouping** is not **Off** and the project has **Include in Rev Rec** or **Create Contract** checked.

- The lines come from the project's approved proposal (**Approved** or **Client Accepted**), otherwise from the project's billing type and **Expected Revenue**. Milestone tasks with a **Milestone Payment** get their own line.
- Hourly work is grouped by **Contract Grouping**: one line, by phase or by role.
- New lines take the project's **Revenue Template**; a line that already has a template keeps it.
- Lines that are invoiced or recognized are never removed.

Klient never changes an **Expected Revenue** you entered. When the contract lines' total differs from it, **Create Contract** warns you, for example: "Contract lines total USD 90,000.00; the project's Expected Revenue is USD 100,000.00 (USD 10,000.00 less). Expected Revenue was not changed." The one exception is a fixed-fee project billed by milestone payments that has no Expected Revenue: it gets the sum of its milestone payments.

On a new install, **Default Contract Grouping** is blank, which means automatic contract lines are on. Orgs upgrading to release 51.15 start with it set to **Off** (a value an admin already chose is kept); an admin clears it (or sets Line, Phase or Role) to turn this on. If the upgrade can't set it, the admin who installed gets an email. Existing projects then get their lines when they are saved, or when **Create Contract** is checked.

To build lines for all existing projects at once, an admin opens the **Klient Utilities** tab, finds **Build contract lines for revenue recognition projects (backfill)**, picks a project or leaves it blank for all, clicks **Preview** (it shows how many projects and a warning), then clicks **Yes, build N project(s)**. A summary email arrives when it finishes.

- It runs only on billable projects with **Include in Rev Rec** or **Create Contract** checked.
- Lines already invoiced or recognized are kept, and billing is never created or deleted.
- Your own validation rules or flows on contract lines may run; a project they stop is listed as failed in the email.
- If **Default Contract Grouping** is still **Off**, the lines are built now, but later project saves don't keep them up to date, except on **Create Contract** projects.
- Only a Klient admin can run it (the Klient Admin custom permission, or edit access to Klient Configuration), with create and edit access to contracts and contract lines.

You can also build or refresh the contract from a proposal: **Create Contract** on the proposal is always visible, and clicking it again updates the same contract. On a project that has the single contract line 51.14 created, Create Contract (or the backfill) replaces it with the detailed lines, unless it is invoiced or recognized. When two or more fixed-price lines have a **Standalone Selling Price**, revenue is recognized on their **Allocated Amount**.

**Question:** How are contract lines created automatically for revenue recognition?

**Answer:**

Klient creates and updates a billable project's contract lines when you save it, as long as Klient Configuration **Default Contract Grouping** is not **Off** and the project has **Include in Rev Rec** or **Create Contract** checked.

- The lines come from the project's approved proposal (**Approved** or **Client Accepted**), otherwise from the project's billing type and **Expected Revenue**. Milestone tasks with a **Milestone Payment** get their own line.
- Hourly work is grouped by **Contract Grouping**: one line, by phase or by role.
- New lines take the project's **Revenue Template**; a line that already has a template keeps it.
- Lines that are invoiced or recognized are never removed.

Klient never changes an **Expected Revenue** you entered. When the contract lines' total differs from it, **Create Contract** warns you, for example: "Contract lines total USD 90,000.00; the project's Expected Revenue is USD 100,000.00 (USD 10,000.00 less). Expected Revenue was not changed." The one exception is a fixed-fee project billed by milestone payments that has no Expected Revenue: it gets the sum of its milestone payments.

On a new install, **Default Contract Grouping** is blank, which means automatic contract lines are on. Orgs upgrading to release 51.15 start with it set to **Off** (a value an admin already chose is kept); an admin clears it (or sets Line, Phase or Role) to turn this on. If the upgrade can't set it, the admin who installed gets an email. Existing projects then get their lines when they are saved, or when **Create Contract** is checked.

To build lines for all existing projects at once, an admin opens the **Klient Utilities** tab, finds **Build contract lines for revenue recognition projects (backfill)**, picks a project or leaves it blank for all, clicks **Preview** (it shows how many projects and a warning), then clicks **Yes, build N project(s)**. A summary email arrives when it finishes.

- It runs only on billable projects with **Include in Rev Rec** or **Create Contract** checked.
- Lines already invoiced or recognized are kept, and billing is never created or deleted.
- Your own validation rules or flows on contract lines may run; a project they stop is listed as failed in the email.
- If **Default Contract Grouping** is still **Off**, the lines are built now, but later project saves don't keep them up to date, except on **Create Contract** projects.
- Only a Klient admin can run it (the Klient Admin custom permission, or edit access to Klient Configuration), with create and edit access to contracts and contract lines.

You can also build or refresh the contract from a proposal: **Create Contract** on the proposal is always visible, and clicking it again updates the same contract. On a project that has the single contract line 51.14 created, Create Contract (or the backfill) replaces it with the detailed lines, unless it is invoiced or recognized. When two or more fixed-price lines have a **Standalone Selling Price**, revenue is recognized on their **Allocated Amount**.
