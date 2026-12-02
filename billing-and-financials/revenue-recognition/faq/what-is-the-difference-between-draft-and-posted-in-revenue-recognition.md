---
title: "What is the difference between Draft and Posted in Revenue Recognition?"
type: "FAQ"
feature: "Revenue Recognition"
category: "Billing & Financials"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBb30AE"
keywords: "revenue recognition, draft, posted, post lines, Draft not posted, Posted N open, revenue recognition run, month-end close, recognized to date"
---

# What is the difference between Draft and Posted in Revenue Recognition?

> Draft amounts are only a calculation; nothing is saved until you post. Posting creates one dated run with a transaction per line.

*FAQ · [Revenue Recognition](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eBb30AE)*

---

## Question

What is the difference between Draft and Posted in Revenue Recognition?

## Answer

Nothing is saved until you post: **Draft, not posted** means the amounts on screen are only a calculation for the Rev Rec Date.

The page calculates the amounts every time you open it or change the date or filters, and you can change **This period** amounts freely. When you select lines and click **Post N lines**, Klient saves one revenue recognition run dated on the Rev Rec Date with one transaction per line, and **Recognized To Date** goes up on each contract line and project.

The state pill then shows **Posted**, or **Posted · N open** when some lines still have an amount to post. After a reversal it shows **Reversed**, and you can post again.

Posted transaction lines are locked: their amounts, dates and Calculation Inputs change only through posting, **Reverse latest run** or the journal export. A direct edit is refused with "Posted amounts are set by revenue recognition. Post an adjustment or reverse the run instead." Deleting a single posted transaction line is refused with "A posted transaction line can't be deleted on its own. Reverse the run, or delete the whole run." Deleting a whole run still works in an open period, but not on or before **Revenue Closed Through**.

Runs are team-wide: everyone with Revenue Recognition access sees every posted run, whoever posted it.

**Question:** What is the difference between Draft and Posted in Revenue Recognition?

**Answer:**

Nothing is saved until you post: **Draft, not posted** means the amounts on screen are only a calculation for the Rev Rec Date.

The page calculates the amounts every time you open it or change the date or filters, and you can change **This period** amounts freely. When you select lines and click **Post N lines**, Klient saves one revenue recognition run dated on the Rev Rec Date with one transaction per line, and **Recognized To Date** goes up on each contract line and project.

The state pill then shows **Posted**, or **Posted · N open** when some lines still have an amount to post. After a reversal it shows **Reversed**, and you can post again.

Posted transaction lines are locked: their amounts, dates and Calculation Inputs change only through posting, **Reverse latest run** or the journal export. A direct edit is refused with "Posted amounts are set by revenue recognition. Post an adjustment or reverse the run instead." Deleting a single posted transaction line is refused with "A transaction line can't be deleted on its own. Reverse its run instead (a Draft run can be deleted as a whole)." A posted run can't be deleted either: reverse it with **Reverse latest run**. Only a Draft run can be deleted.

Runs are team-wide: everyone with Revenue Recognition access sees every posted run, whoever posted it.
