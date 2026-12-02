---
title: "Can I create prepayments automatically using Salesforce Flows in Klient PSA?"
type: "FAQ"
feature: "Prepayments"
category: "Billing & Financials"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LEvKAM"
keywords: "automate prepayment creation flow, createprepaymentapi invocable action, auto create prepayment new project, scheduled prepayment flow, prepayment automation parameters, event driven prepayment, flow to create prepayment"
---

# Can I create prepayments automatically using Salesforce Flows in Klient PSA?

> How to use the createPrepaymentAPI invocable action for Flow automation.

*FAQ · [Prepayments](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LEvKAM)*

---

## Question

Can I create prepayments automatically using Salesforce Flows in Klient PSA?

## Answer

Yes. Use the createPrepaymentAPI invocable action in your Flow. It accepts these input parameters: projectId (required), expectedRevenue, prepaymentPercent, prepaymentAmount, and invoicePercent.

The action returns the created prepayment ID or an error message. This enables scheduled or event-driven prepayment creation workflows.

For example, you could build a Flow that automatically creates a 10% prepayment whenever a new project is created with an expected revenue above $50,000.

# Can I create prepayments automatically using Salesforce Flows in Klient PSA?

Yes. Use the createPrepaymentAPI invocable action in your Flow. It accepts these input parameters: projectId (required), expectedRevenue, prepaymentPercent, prepaymentAmount, and invoicePercent.

The action returns the created prepayment ID or an error message. This enables scheduled or event-driven prepayment creation workflows.

For example, you could build a Flow that automatically creates a 10% prepayment whenever a new project is created with an expected revenue above $50,000.
