---
title: "Which field on the Project holds the planned dollar amount the overall project should bill out?"
type: "FAQ"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRDh0AM"
keywords: "expected revenue, planned revenue field, project budget amount, amount the project should bill, project billing amount, over budget, percent complete billing, bottom-up planning"
---

# Which field on the Project holds the planned dollar amount the overall project should bill out?

> The Expected Revenue (Krow__Expected_Revenue__c) field on the Klient Project holds the planned revenue the project should bill.

*FAQ · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRDh0AM)*

---

## Question

Which field on the Project holds the planned dollar amount the overall project should bill out?

## Answer

The **Expected Revenue** (Krow__Expected_Revenue__c) field on the Klient Project holds the planned revenue the project should bill. You enter it yourself, unless **Bottom-Up Planning** or **Rollup Task Budgets** is checked on the project: Klient PSA then calculates it from the tasks and replaces the value you typed.

Klient PSA tracks and bills against it:

- **Over Budget** is checked once the **Billable Amount** of approved time is higher than Expected Revenue.
- With a % Complete Billing Type, each invoice bills Expected Revenue × **% Complete**, minus what has already been billed that way.
- With an Installment, Recurring, Immediate or Retainer Billing Type, the Project Billing created with a new project takes Expected Revenue as its amount, unless **Create Contract** is checked.

For example, a % Complete project with an Expected Revenue of 50,000 is invoiced 20,000 at 40% complete, then 15,000 more at 70% complete.

For every field involved, see the [Klient Project](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-project-object-reference) object reference.

Question: Which field on the Project holds the planned dollar amount the overall project should bill out? Answer: The Expected Revenue (Krow__Expected_Revenue__c) field on the Klient Project holds the planned revenue the project should bill. You enter it yourself, unless Bottom-Up Planning or Rollup Task Budgets is checked on the project: Klient PSA then calculates it from the tasks and replaces the value you typed. Klient PSA tracks and bills against it: - Over Budget is checked once the Billable Amount of approved time is higher than Expected Revenue. - With a % Complete Billing Type, each invoice bills Expected Revenue × % Complete, minus what has already been billed that way. - With an Installment, Recurring, Immediate or Retainer Billing Type, the Project Billing created with a new project takes Expected Revenue as its amount, unless Create Contract is checked. For example, a % Complete project with an Expected Revenue of 50,000 is invoiced 20,000 at 40% complete, then 15,000 more at 70% complete. For every field involved, see the Klient Project (https://krowsoftware.my.site.com/featurehub/article?urlName=klient-project-object-reference) object reference.
