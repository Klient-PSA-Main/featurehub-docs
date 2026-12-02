---
title: "Generate Invoice - Skip Time Entry Invoice Lines - Release Notes - 51.11"
type: "Release Notes"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AvmbKAC"
keywords: "hide time entries on a fixed fee invoice, stop information only time lines, do not show hours on the invoice, billing type checkbox to skip time, fixed fee invoice without time detail, remove time entry lines from invoice, dont list the underlying hours, information only lines toggle, non time and expense projects"
---

# Generate Invoice - Skip Time Entry Invoice Lines - Release Notes - 51.11

> A new Billing Type option lets you stop invoice generation from adding the information-only time entry lines to invoices on Fixed Fee and other non-Time & Expense projects.

*Release Notes · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AvmbKAC)*

---

Release 51.11 — Update

# Generate Invoice: Skip Information-Only Time Entry Invoice Lines

**What changed:** A Billing Type can now opt out of the information-only time entry lines that invoice generation adds to invoices on Fixed Fee and other non-Time & Expense projects. Customers who bill a set amount and do not want the underlying time listed on the invoice can now leave those lines off entirely.

- A **Do Not Create Time Entry Invoice Lines** checkbox on the Billing Type controls whether invoice generation adds the information-only (not included) time entry lines for projects using that Billing Type.
- The setting lives on the Billing Type, so you can keep one Fixed Fee Billing Type that shows time entries and add a second one that does not.
- Fixed fee items, expense items, and billable Time & Expense lines are unaffected — only the information-only time entry lines are skipped.

#### Upgrade Considerations

- The checkbox is unchecked by default, so existing Billing Types keep creating the information-only time entry lines exactly as before. No action is required after upgrading.
- To use it, check **Do Not Create Time Entry Invoice Lines** on the Billing Type record. It applies to invoices generated after the change; invoices already created are not modified.
- If only some of your Fixed Fee projects should drop the time entry lines, create a separate Billing Type for them rather than changing the Billing Type they all share.

**Learn more:** [Generate Invoice Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009KkHKAU)

*Release 51.11*
