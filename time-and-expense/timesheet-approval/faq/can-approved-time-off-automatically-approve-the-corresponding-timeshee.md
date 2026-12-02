---
title: "Can approved Time-Off automatically approve the corresponding timesheet entries?"
type: "FAQ"
feature: "Timesheet Approval"
category: "Time & Expense"
published: "2026-02-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093oHKAQ"
keywords: "auto approve PTO timesheet, holiday timesheet approval, time off timesheet integration, is from PTO"
---

# Can approved Time-Off automatically approve the corresponding timesheet entries?

> Approved Time-Off records create Timesheet Splits automatically, but those splits do not inherit the 'Approved' status by default. To achieve auto-approval for PTO and Holiday timesheets, configure your Salesforce Approv

*FAQ · [Timesheet Approval](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093oHKAQ)*

---

## Question

Can approved Time-Off automatically approve the corresponding timesheet entries?

## Answer

Approved Time-Off records create Timesheet Splits automatically, but those splits do not inherit the 'Approved' status by default. To achieve auto-approval for PTO and Holiday timesheets, configure your Salesforce Approval Process with entry criteria that auto-approve records where the time originates from PTO or Holiday sources. Use the 'Is From PTO' and 'Is From Holiday' roll-up summary fields on the Timesheet object to identify these entries in the entry criteria. This approach allows PTO-related timesheets to bypass the manual approval step while keeping regular timesheets in the standard approval workflow.

Approved Time-Off records create Timesheet Splits automatically, but those splits do not inherit the 'Approved' status by default. To achieve auto-approval for PTO and Holiday timesheets, configure your Salesforce Approval Process with entry criteria that auto-approve records where the time originates from PTO or Holiday sources. Use the 'Is From PTO' and 'Is From Holiday' roll-up summary fields on the Timesheet object to identify these entries in the entry criteria. This approach allows PTO-related timesheets to bypass the manual approval step while keeping regular timesheets in the standard approval workflow.
