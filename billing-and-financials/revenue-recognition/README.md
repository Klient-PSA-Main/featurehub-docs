# Revenue Recognition

**Category:** Billing & Financials · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Revenue%20Recognition)

> Close the month by contract line in Klient PSA: each line follows its own revenue template, every amount is explained, runs post and reverse with a reason, closed months lock, and posted lines export as a balanced journa

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [eLearning](#elearning) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 3 |
| [FAQ](#faq) | 22 |

## Feature Spotlight

- [Revenue Recognition - Feature Spotlight](feature-spotlight.md) — Close the month by contract line in Klient PSA: each line follows its own revenue template, every amount is explained, runs post and reverse with a reason, clos

## Quick Start Guide

- [Revenue Recognition - Quick Start Guide](quick-start.md) — Close the month's revenue in Klient PSA: open Revenue Recognition, pick the period, review the lines and what needs review, check and change an amount with a re

## eLearning

- [Revenue Recognition - eLearning](elearning.md) — Interactive course on Revenue Recognition in Klient PSA for controllers and finance leads: how contract lines, revenue templates and the monthly close fit toget

## Feature Reference

- [Revenue Recognition - Feature Reference](feature-reference.md) — Complete reference for Revenue Recognition in Klient PSA: the month-close page, posting and reversing runs, how each contract line earns revenue, automatic cont

## Admin Guide

- [Revenue Recognition - Admin Guide](admin-guide.md) — Set up Revenue Recognition in Klient PSA: user access, revenue templates and presets, automatic contract lines, the Revenue Closed Through period lock, journal 

## Release Notes

- [Revenue Recognition - Revenue Recognition v2 - Release Notes - 51.15](release-notes/revenue-recognition-revenue-recognition-v2-release-notes-51-15.md) — Close the month by contract line: every amount is explained, posted with a trail and exported as a balanced journal.
- [Revenue Recognition - Currency Display - Release Notes - 51.9](release-notes/revenue-recognition-currency-display-release-notes-51-9.md)
- [Revenue Recognition - Release Notes](release-notes/revenue-recognition-release-notes.md)

## FAQ

- [Are non-billable tasks included in revenue recognition calculations?](faq/are-non-billable-tasks-included-in-revenue-recognition-calculations.md) — Non-billable time is left out of Time & Materials lines: they recognize only approved billable time and billable expenses dated on or before the Rev Rec Date.
- [Can completed projects be removed from the Revenue Recognition page?](faq/can-completed-projects-be-removed-from-the-revenue-recognition-page.md) — Yes, and finished work drops off on its own: a contract line that is fully recognized, with nothing left to post, is hidden by default.
- [Can I create a contract from an opportunity?](faq/can-i-create-a-contract-from-an-opportunity.md) — Not in release 51.15: contracts are built from projects and proposals. Contracts from opportunity products can be custom work.
- [Can I manually adjust the amount recognized in a period?](faq/can-i-manually-adjust-the-amount-recognized-in-a-period.md) — Yes. The Recognized This Period field on the Revenue Recognition page is editable. You can override the calculated Current to Recognize amount before clicking C
- [How are contract lines created automatically for revenue recognition?](faq/how-are-contract-lines-created-automatically-for-revenue-recognition.md) — Klient builds and syncs contract lines from the approved proposal or the project when Default Contract Grouping is not Off and Include in Rev Rec or Create Cont
- [How can I prevent completed projects from appearing on the Revenue Recognition page?](faq/how-can-i-prevent-completed-projects-from-appearing-on-the-revenue-rec.md) — You usually don't need to: contract lines that are fully recognized, with nothing left to post, are hidden by default.
- [How do I export journals when invoices are booked in another system (deferred clearing and unbilled reclass)?](faq/how-do-i-export-journals-when-invoices-are-booked-in-another-system-de.md) — In Export journal, tick "Invoices are booked in another system" to book all recognition against Deferred revenue, and optionally add the unbilled revenue reclas
- [How do I export revenue recognition as a journal to NetSuite, QuickBooks Online, Xero or Sage Intacct?](faq/how-do-i-export-revenue-recognition-as-a-journal-to-netsuite-quickbook.md) — Select posted lines, click Export journal, pick the format, check the Balanced preview and download with Mark as exported so nothing is exported twice.
- [How do I lock a closed revenue recognition period?](faq/how-do-i-lock-a-closed-revenue-recognition-period.md) — An admin sets Revenue Closed Through in the Klient Configuration custom setting; nothing can be posted, reversed or changed on or before that date.
- [How do I reverse a posted revenue recognition run?](faq/how-do-i-reverse-a-posted-revenue-recognition-run.md) — Use Reverse latest run with a reason. Only the latest run of a line can be reversed, the whole run is reversed, and it can't be undone.
- [How is a deal price allocated across contract lines (standalone selling price)?](faq/how-is-a-deal-price-allocated-across-contract-lines-standalone-selling.md) — When 2+ fixed-price lines of a contract have a Standalone Selling Price, their total is split by those prices into Allocated Amount, which revenue is recognized
- [Is recognized revenue capped at the contract line amount?](faq/is-recognized-revenue-capped-at-the-contract-line-amount.md) — By default, yes: a Revenue Template with Cap = Basis never recognizes more than the line's basis (its Contract Line Amount, or its Invoiced Amount when that is 
- [What are the six Revenue Template types and their presets?](faq/what-are-the-six-revenue-template-types-and-their-presets.md) — The Template Type sets how a contract line earns revenue, and a Preset fills the Template Type and its options for a common case in one click.
- [What is the difference between Contract Line Amount and Invoiced Amount as revenue sources?](faq/what-is-the-difference-between-contract-line-amount-and-invoiced-amoun.md) — Contract Line Amount uses the contract line's amount as the revenue basis, whatever has been invoiced; Invoiced Amount uses the amount invoiced on the line so f
- [What is the difference between Draft and Posted in Revenue Recognition?](faq/what-is-the-difference-between-draft-and-posted-in-revenue-recognition.md) — Draft amounts are only a calculation; nothing is saved until you post. Posting creates one dated run with a transaction per line.
- [What prerequisites are needed before using Revenue Recognition?](faq/what-prerequisites-are-needed-before-using-revenue-recognition.md) — A project appears on the Revenue Recognition page when Include in Rev Rec is checked, it is not Archived or a template, and one of its contract lines has a Reve
- [Which revenue recognition method should I choose?](faq/which-revenue-recognition-method-should-i-choose.md) — Pick the Revenue Template preset that matches how the work is sold: fixed fee, hourly, retainer or subscription, milestones, or billing events.
- [Why can't I change a Revenue Template?](faq/why-can-t-i-change-a-revenue-template.md) — A template used by a posted run is In Use: its method settings are locked and it can't be deleted. Clone it (the copy starts unlocked) and use the copy.
- [Why does a revenue recognition line show Negative or Unassigned delivery?](faq/why-does-a-revenue-recognition-line-show-negative-or-unassigned-delive.md) — Negative means the calculation is below what is already recognized; Unassigned delivery means time or expenses match no contract line.
- [Why does a revenue recognition line show Too much history?](faq/why-does-a-revenue-recognition-line-show-too-much-history.md) — A project with too much approved time and expenses to calculate in one go gets the Too much history exception: no amount, not posted. Contact Klient Support.
- [Why does the Revenue Recognition page say "Showing 2,000 of N lines"?](faq/why-does-the-revenue-recognition-page-say-showing-2-000-of-n-lines.md) — The page loads up to 2,000 lines at a time. Filter by Account, Region, Practice or Project to see the rest.
- [Why is Invoiced Amount on a contract line different after upgrading?](faq/why-is-invoiced-amount-on-a-contract-line-different-after-upgrading.md) — On revenue recognition projects, Invoiced Amount includes invoiced expenses and account-invoice milestones. An admin recalculates older invoices from Klient Uti
