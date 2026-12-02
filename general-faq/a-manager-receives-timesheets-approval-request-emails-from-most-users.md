---
title: "A manager receives Timesheets Approval Request emails from most users but one, why?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095JpKAI"
keywords: "manager not getting approval email one user, missing timesheet approval notification, approval request email not sent, user email not verified, verify user email approval, timesheet submitted no email to approver, approver missing one person emails"
---

# A manager receives Timesheets Approval Request emails from most users but one, why?

> A manager does not receive the approval request for a specific user's timesheet because the user's email address is not verified. When a record is submitted for approval, Salesforce automatically creates the approval req

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095JpKAI)*

---

## Question

A manager received Timesheets Approval Request emails from most users but one, why?

## Answer

A manager does not receive the approval request for a specific user's timesheet because the user's email address is not verified.

When a record is submitted for approval, Salesforce automatically creates the approval request and sends an email notification to the assigned approver. By default, this email is sent from the email address of the user who submitted the record.

If the submitting user’s email address is not verified, Salesforce may prevent the approval notification from being sent. To resolve this issue:

- Access the user's record.
- Click the **[Verify]** link next to their email address.
- Ensure the user receives the verification email sent by Salesforce.
- Instruct the user to click the confirmation link.

After verification, you should see **[Verified]** next to their email address. Once verified, the manager will start receiving approval requests from the user.
