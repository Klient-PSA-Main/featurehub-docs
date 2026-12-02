---
title: "How do I create a retainer?"
type: "FAQ"
feature: ""
category: ""
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIvcCAG"
keywords: "set up retainer billing, recurring billing project, prepaid hours, monthly retainer invoice, bill on overage, retainer payment, project billing recurring period, excess rate retainer, fixed fee recurring, how to bill a retainer"
---

# How do I create a retainer?

> Follow the steps below to create a retainer for your Klient Project: 1. Set the Project's **Billing Type** to Retainer (or any custom Billing Type that uses the Retainer Billing Method). - Refer to the [Billing Types - O

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIvcCAG)*

---

## Question

How do I create a retainer?

## Answer

Follow the steps below to create a retainer for your Klient Project:

1. Set the Project's **Billing Type** to Retainer (or any custom Billing Type that uses the Retainer Billing Method).

  - Refer to the [Billing Types - Object](/articles/Knowledge/Billing-Type-Object) article to setup a Billing Type based on the Retainer Billing Method.

2. Navigate to the** Project Billing **related list and click the **New **button.
3. On the Project Billing record, set the following values:

  - **Amount**: the recurring amount that will be charged to the customer.
  - **Start Date**: the retainer start date.
  - **End Date**: the retainer end date.
  - **Pre-Paid Hours Limit** (optional): You can specify the number of hours that are included per period. Any additional hours worked during that period will incur extra fees. If you leave this field blank, the customer will only be charged the entered Amount.
  - **Bill on overage** (optional): If this box is checked, any hours beyond the pre-paid hours limit will be added to the following invoice you generate for this customer.
  - **Excess Rate** (optional): When **Bill on overage** is checked, you can specify a blended rate to be used for any hour logged by resources above the **Pre Paid Hours Limit**. If you you leave this field blank, the **Bill Rate** of the assigned resource applies.

4. **Save** the Project Billing record.
5. Click the **Edit **button of the Project Billing record and set a **Recurring Period** (in 51.3 and later you can also set it when you create the Project Billing: the Project Billing Lines are created as soon as it is saved with a Recurring Period). For example, if your customer will be invoiced 5 000$ every month, set the Amount to **5 000$** and the Recurring Period to **Monthly**.
6. **Save** the Project Billing record.

![Image_2022-10-07_13-58-10.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000L44EI?asPdf=false&operationContext=CHATTER)

1. You should now see multiple Project Billing Line records related to the Project Billing, according to the start and end date as well as the recurrence specified on the Project Billing. Each Project Billing Line will be added to an invoice when you generate invoices for a date range covering the Project Billing Line Date. Those Project Billing Lines will appear on the invoice as **Invoice Fixed Fee Items** with a Description of **Retainer Payment**.

![Image_2022-10-07_14-01-23.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000L44F6?asPdf=false&operationContext=CHATTER)

If you've set the Project Billing to **Bill on overage** and resources have logged time on billable tasks beyond the pre-paid hours limit, these additional hours will be added to the next invoice you generate for that project as Invoice Fixed-Fee Items. It is recommended to include the whole duration of the retainer period when you generate invoices to ensure that all time entries that fall in the retainer period are taken into consideration.

![Image_2022-10-07_14-21-43.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000L44Jh?asPdf=false&operationContext=CHATTER)

**Notes:**

- An **Invoice Line Item** is created for each billable Timesheet Split in an invoice date range. The source Timesheet Splits, however, won't be marked as invoiced when using a Retainer Billing Type.
- The **Bill Rate** on the Timesheet Split will match the Bill Rate from the Resource's **Project Assignment**, which might be different from the effective Excess Rate specified on the Retainer Project Billing record and which is used to calculate the amount in excess of retainer.
