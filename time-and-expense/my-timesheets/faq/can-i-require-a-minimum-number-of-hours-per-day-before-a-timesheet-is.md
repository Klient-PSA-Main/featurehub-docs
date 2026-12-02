---
title: "Can I require a minimum number of hours per day before a timesheet is submitted?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cGuz0AE"
keywords: "minimum hours per day, timesheet validation, block timesheet submission, custom validation flow, require 8 hours timesheet, validate daily hours before submit, custom error on submit"
---

# Can I require a minimum number of hours per day before a timesheet is submitted?

> Yes: a custom validation flow can check each day's hours when a user clicks Submit in My Timesheets and block the submission with your own message.

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cGuz0AE)*

---

## Question

Can I require a minimum number of hours per day before a timesheet is submitted?

## Answer

Yes: a custom validation flow can check each day's hours when a user clicks **Submit** in My Timesheets and block the submission with your own message. Klient PSA has no built-in minimum per day: **Min Total Hours** in Klient Timesheet Configuration only checks the total for the whole week across all projects, so the flow holds your daily rule.

1. Create a flow that receives **StartWeekDate** (Date), **EndWeekDate** (Date) and **ProjectResourceId** (Text), and returns **validated** (Boolean) and **timesheetErrorMessage** (Text). For example, when a day has fewer than 8 hours, it returns validated as False with the message "Log at least 8 hours on Monday before submitting." The variables are described in **Timesheet Validation Flow**.
2. In Setup, open **Custom Settings**, click **Manage** next to **Klient Timesheet Configuration**, and enter the flow's API name in **Custom Validation Flow**.

Good to know:

- The flow runs once per submission for the whole week, after the hours are saved and after Klient's own hour checks, so it sees every project line of that week.
- Always set a message when validated is False. On desktop and in Comments Mode, an empty message lets the timesheet submit; on My Mobile Timesheet the submission is blocked without a message.
- My Timesheets submits week by week, so the flow receives that week's dates. A rule based on part of a month, such as the 1st to the 15th, has to work out which days of the week fall in that period.
- The flow does not run when time off requests submit timesheets automatically.

For the full variable reference, see [Timesheet Validation Flow](https://krowsoftware.my.site.com/featurehub/article?urlName=Timesheet-Validation-Flow).

Question: Can I require a minimum number of hours per day before a timesheet is submitted? Answer:

Yes: a custom validation flow can check each day's hours when a user clicks **Submit** in My Timesheets and block the submission with your own message. Klient PSA has no built-in minimum per day: **Min Total Hours** in Klient Timesheet Configuration only checks the total for the whole week across all projects, so the flow holds your daily rule.

1. Create a flow that receives **StartWeekDate** (Date), **EndWeekDate** (Date) and **ProjectResourceId** (Text), and returns **validated** (Boolean) and **timesheetErrorMessage** (Text). For example, when a day has fewer than 8 hours, it returns validated as False with the message "Log at least 8 hours on Monday before submitting." The variables are described in **Timesheet Validation Flow**.
2. In Setup, open **Custom Settings**, click **Manage** next to **Klient Timesheet Configuration**, and enter the flow's API name in **Custom Validation Flow**.

Good to know:

- The flow runs once per submission for the whole week, after the hours are saved and after Klient's own hour checks, so it sees every project line of that week.
- Always set a message when validated is False. On desktop and in Comments Mode, an empty message lets the timesheet submit; on My Mobile Timesheet the submission is blocked without a message.
- My Timesheets submits week by week, so the flow receives that week's dates. A rule based on part of a month, such as the 1st to the 15th, has to work out which days of the week fall in that period.
- The flow does not run when time off requests submit timesheets automatically.

For the full variable reference, see [Timesheet Validation Flow](https://krowsoftware.my.site.com/featurehub/article?urlName=Timesheet-Validation-Flow).
