---
title: "Timesheet Validation Flow"
type: "Help Article"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PyEiCAK"
keywords: "validate timesheet on submit, custom timesheet rules, block timesheet submission, timesheet submission checks, autolaunched validation flow, prevent invalid timesheet, timesheet validation setup, enforce timesheet rules, custom flow timesheet submit, timesheet approval validation, stop timesheet submit"
---

# Timesheet Validation Flow

> Learn more about the technical requirements of the Custom Validation Flow for timesheet submission, which can be set to launch automatically when a user clicks the Submit button on My Timesheets or My Mobile Timesheet.

*Help Article · [My Timesheets](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000PyEiCAK)*

---

##### Table Of Contents

- [User Permissions](#fHOACAWU6d0)
- [Custom Settings](#fHOACATzT6k)
- [Description](#fHOACA3jNUT)
- [Input Parameters](#fHOACAcSFx9)
- [Return Parameters](#fHOACAvi4Z2)
- [Good to Know](#fHOACAWsnXz)

- [Related Articles](#fHOACAGf5RZ)

---

# Timesheet Validation Flow

## User Permissions

To create a custom validation flow, users need a **System Administrator** profile.

​

## Custom Settings

The following **Klient Timesheet Configuration** (`Krow__Krow_Timesheet_Configuration__c`) custom setting will help you enable a timesheet validation flow:

- **Custom Validation Flow** (`Krow__Custom_Validation_Flow__c`): This is the setting where you must specify the validation flow that triggers whenever a user attempts to submit a timesheet.

​

## Description

When users log their work hours through My Timesheets, Klient performs a few validations to make sure there are no technical issues in the data. You also have the option to add your own **custom validation flow** that automatically triggers when a user attempts to submit a timesheet, and that verifies internal requirements specific to your organization.

- Your timesheet validation flow must be an **Autolaunched Flow (No Trigger)**.
- Specify the **API Name** of the flow you want to use in the **Klient Timesheet Configuration** custom setting **Custom Validation Flow** to have it trigger automatically.
- Once the flow is enabled, it launches whenever a user clicks the **Submit** button on **My Timesheets** or **My Mobile Timesheet**.

​

While you can use this flow to validate any set of requirements, you must include specific variables as described in the [Input Parameters](#InputParameters) and [Return Parameters](#ReturnParameters) sections below. Klient uses these variables to process and return the proper data.

​

## []Input Parameters

Klient will pass values related to the submitted timesheet into the following variables:

| **API Name ** | **Data Type ** | **Description ** | **Availability outside the flow ** |
| --- | --- | --- | --- |
| EndWeekDate | Date | The last date of the week being submitted. | Input |
| ProjectResourceId | Text | The ID of the Project Resource related to the submitted timesheet. | Input |
| StartWeekDate | Date | The first date of the week being submitted. | Input |

> **Note:** The **API Name** you enter for each variable must match the names specified here exactly, including capitalization.

​

## []Return Parameters

Once the flow is complete, return values from the following variables will be sent back to Klient:

| **API Name ** | **Data Type ** | **Description ** | **Availability outside the flow ** |
| --- | --- | --- | --- |
| validated | Boolean | Returns `True` if the timesheet passes your validation. This will launch the timesheet approval submission process. <br><br>Returns `False` if the timesheet fails your validation, thus preventing it from entering the submission and approval process. The error message specified in `timesheetErrorMessage` will display to the user. | Output |
| timesheetErrorMessage | Text | A message displayed to the user who triggered the flow, indicating the reason why the submitted Timesheets have not been validated. | Output |

> **Note:** The **API Name** you enter for each variable must match the names specified here exactly, including capitalization.

​

## Good to Know

- When a flow is specified in the **Custom Validation Flow** custom setting, it runs once each time a user submits a week, after the hours are saved and after Klient's own hour checks (such as **Max Total Hours**, **Min Total Hours** and **Validate Against Project Hours**) pass. It runs from My Timesheets, Comments Mode and My Mobile Timesheet, but not when time off requests submit timesheets automatically.
- To block a submission, return **validated** as `False` and always include a **timesheetErrorMessage**. On desktop and in Comments Mode, an empty **timesheetErrorMessage** lets the timesheet submit; on My Mobile Timesheet the submission is blocked without a message. If **validated** is not set, the submission goes through.
- If the **validated** parameter returns `False`, the hours stay saved and the user is able to make changes to their timesheet and submit it again.
- If the **validated** parameter returns `True`, the content of **timesheetErrorMessage** will not display to the user.
- Because the flow receives the Project Resource and the week's dates, it can check the resource's hours across all projects for that week, for example to require a minimum number of hours per day.
- Klient reads **Custom Validation Flow** for the user linked to the timesheet's Project Resource: from that user's Klient Timesheet Configuration record first, then from their profile's, then from the organization default. If a user or profile record exists with **Custom Validation Flow** blank, the flow does not run for those timesheets.
- Submitting timesheets from the **Mass Timesheet Approval** page does not run the flow.

# Related Articles

[Configure a Timesheet Approval Process](https://krowsoftware.my.site.com/customer/s/article/Configure-a-Timesheet-Approval-Process)

[Trailhead: Build Flows with Flow Builder](https://trailhead.salesforce.com/content/learn/trails/build-flows-with-flow-builder)
