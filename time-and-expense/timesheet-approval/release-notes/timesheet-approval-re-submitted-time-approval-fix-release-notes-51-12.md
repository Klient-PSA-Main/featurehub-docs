---
title: "Timesheet Approval - Re-submitted Time Approval Fix - Release Notes - 51.12"
type: "Release Notes"
feature: "Timesheet Approval"
category: "Time & Expense"
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BPHdKAO"
keywords: "timesheet approval, re-submitted, resubmit rejected time, mass timesheet approval, operation not allowed, approval by splits, my approvals, approval process, timesheet split, rejected time off, Klient PSA"
---

# Timesheet Approval - Re-submitted Time Approval Fix - Release Notes - 51.12

> With approval by splits turned on, re-submitted rejected time now goes back to the approver as Submitted, instead of getting stuck with nobody asked to approve it.

*Release Notes · [Timesheet Approval](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BPHdKAO)*

---

Release 51.12 — Fix

# Timesheet Approval: Re-submitted Time Approval Fix

With approval by splits turned on, re-submitted rejected time now goes back to the approver as Submitted, instead of getting stuck with nobody asked to approve it.

- **Re-Submit Rejected Time:** before, a fully rejected timesheet sent no approval request; now, it reaches the approver's My Approvals with the usual notification.
- **Mass Timesheet Approval:** before, approving or rejecting that time failed with "Operation not allowed."; now, it works normally.
- **Approval that can't start:** before, the screen reported success anyway; now, it says how many timesheets did not enter approval.
- **Rejected time off and holidays:** before, they couldn't be re-submitted when Project or Task is mandatory; now, they can, and they count on the button.

**Users will notice:** "Re-submitted" no longer appears in the Mass Timesheet Approval dropdowns, so search for Submitted, which also returns older Re-submitted records.

*Release 51.12*
