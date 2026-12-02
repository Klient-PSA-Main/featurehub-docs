---
title: "If we don’t use Project Type and Billing Type on Klient Project, what issues will we run into?"
type: "FAQ"
feature: "Generate Invoice"
category: "Billing & Financials"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRFJ0A2"
keywords: "project type, billing type, blank billing type, time and expense default, billing method, project type filter, project status configuration, sage intacct project type"
---

# If we don’t use Project Type and Billing Type on Klient Project, what issues will we run into?

> Without a Billing Type (Krow__Billing_Type__c), Klient PSA bills the project as Time & Expense; without a Project Type (Krow__Project_Type__c), billing is unaffected but the project can’t be picked out by type.

*FAQ · [Generate Invoice](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRFJ0A2)*

---

## Question

If we don’t use Project Type and Billing Type on Klient Project, what issues will we run into?

## Answer

Without a **Billing Type** (Krow__Billing_Type__c), Klient PSA bills the project as Time & Expense; without a **Project Type** (Krow__Project_Type__c), billing is unaffected but the project can’t be picked out by type.

**Billing Type left blank:**

- Invoicing picks up the project’s billable, uninvoiced time, as long as **Billable** is checked on the project.
- No Project Billing is created with the project. Klient PSA creates one only for Installment, Recurring, Immediate and Retainer Billing Types.
- % Complete invoicing needs a Billing Type with the % Complete method.

**Project Type left blank:**

- The project drops out when you filter the Resource Planner or project boards by Project Type.
- The Project Status Report uses the default settings instead of a Project Status Configuration for that type.
- No project type is sent to Sage Intacct.

For example, a fixed-price project with no Billing Type is invoiced for every billable hour logged, not for its agreed fee.

For both fields, see the [Klient Project](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-project-object-reference) object reference.

Question: If we don’t use Project Type and Billing Type on Klient Project, what issues will we run into? Answer: Without a Billing Type (Krow__Billing_Type__c), Klient PSA bills the project as Time & Expense; without a Project Type (Krow__Project_Type__c), billing is unaffected but the project can’t be picked out by type. Billing Type left blank: - Invoicing picks up the project’s billable, uninvoiced time, as long as Billable is checked on the project. - No Project Billing is created with the project. Klient PSA creates one only for Installment, Recurring, Immediate and Retainer Billing Types. - % Complete invoicing needs a Billing Type with the % Complete method. Project Type left blank: - The project drops out when you filter the Resource Planner or project boards by Project Type. - The Project Status Report uses the default settings instead of a Project Status Configuration for that type. - No project type is sent to Sage Intacct. For example, a fixed-price project with no Billing Type is invoiced for every billable hour logged, not for its agreed fee. For both fields, see the Klient Project (https://krowsoftware.my.site.com/featurehub/article?urlName=klient-project-object-reference) object reference.
