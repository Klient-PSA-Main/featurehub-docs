---
title: "Klient 49.2 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002R8zKAE"
keywords: ""
---

# Klient 49.2 Release Notes

> Our latest release introduces a major revamp of our Sage Intacct integration, new fields that extend the localization capabilities for Klient Surveys, improvements to the Invoice generation process, and many other bug fi

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002R8zKAE)*

---

Released on: 4 April 2024

# Sage Intacct Integration Batch Jobs

You can now have better control of the data you sync through our integration with the **Sage Intacct** accounting platform!

Following the introduction of a new billing model by Sage Intacct, we optimized the cost efficiency of our integration solution. By replacing our real-time syncing capabilities with **customizable batch jobs**, we now let you determine the specific objects that are sent to your Sage Intacct account and the frequency at which they are synced.

When you run the **Sync Data With Intacct** utility, Klient now looks at the newly added **Update Accounting System Data** checkbox field to determine which specific records are synced. Based on the elements selected in your **Integration Hub** settings, this field is automatically checked on relevant records when you update them in Klient, and then unchecks once the sync job has been processed.

The **Update Accounting System Data** field is available on the following objects:

- Klient Project
- Klient Task
- Organization
- Project Assignment
- Project Resources
- Task Assignment

We also added the **Type** picklist field to the **Log** object to help you find log entries related to Sage Intacct updates more easily.

# Customizable Survey Labels

Take your customers' experience to the next level thanks to our **enhanced multilingual support** for Klient Surveys!

**Important Upgrade Considerations:**

- If you are upgrading from an earlier Klient version, you need to give your **Survey Site Guest User** profile access to the newly added fields. Read [Configure Klient Surveys](https://klient.force.com/customer/s/article/Configure-Klient-Surveys) for full details.
- Any existing **Email Template** containing the **Begin Survey** button must be updated for your customized text to display in the email. Read [How do I create a Survey Email Template](https://klient.force.com/customer/s/article/How-do-I-create-a-Survey-Email-Template) for full details.

Survey buttons and labels, which were previously hard-coded, are now customizable, allowing you to fully localize the survey interface and align the content with your brand messaging.

For each Klient Survey, you can now personalize the following elements:

- **Begin Survey Text:** The text of the button that launches the survey from the email template.
- **Submit Response Text:** The text of the button clicked by the respondent to submit their response.
- **Exit Note Body Title:** The title above the Exit Note Body Text.
- **Exit Note Body Text:** The text displayed to the respondent after they submit their survey response.
- **Already Submitted Text:** The text displayed when a user launches a survey link for which a response has already been submitted.

To learn more, read [Create a Klient Survey](https://klient.force.com/customer/s/article/Create-a-Klient-Survey).

# Invoice Generation Improvements

We made enhancements to **Invoices** and related records so that they are created more efficiently and consistently across the platform. Read below to learn more about specific improvements.

## Invoice Default Language Field on Account Object

We added the **Invoice Default Language** picklist field to the **Account** Object. It defines the language for the PDF version of newly created Invoices related to the account.

***Note: The Invoice Default Language field is null by default. If no value is specified, the Invoice will be created in the related Organization's Default Language. If this field is also blank, English will be used.*

## Terms Field Deprecated on Account Object

The **Account** object field **Terms**, which served the same purpose as the **Payment Schedule** field, has been deprecated.

***Note: If you are upgrading from an earlier Klient version, we recommend you to remove the deprecated field from your Account page layouts and, if required, replace it with the Payment Schedule field.*

## Realigned Invoice Default Values

We optimized the Invoice creation process so that default values are always populated in the same way, whether the record is created from the **Generate Invoices** feature or with an **API**.

We also revised the logic behind the definition of an Invoice's default values to prioritize the related Account's values over the related Organization's. For full details, read [Generate Customer Invoices](https://krowsoftware.my.site.com/customer/s/article/Generate-Customer-Invoices).

# Operation Fix It - v49.2

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Processing Timesheet Rows after UI Error - C00010432

We fixed a bug on **My Timesheets** that was causing timesheet rows to maintain a status of **Processing** after a UI error occured. Errors are now caught and processed as expected.

## Bill Rate and Cost Rate Fields Now Read-Only on Task Assignments - C00010643

To help you prevent misalignment issues, the **Bill Rate** and **Cost Rate** fields are now Read-Only on the **Task Assignment** record page. It is recommended to edit those values from the **Project Assignment** record, which will then propagate to all related Task Assignments.

It is worth noting that system administrators will still be able to edit the fields on the **Task Assignment** record page.

***Note: If you are upgrading from an earlier Klient version, a system administrator will need to manually mark those fields as Read Only on the Task Assignment page layout. *[*Click here*](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout#EditingFieldProperties)* for detailed instructions.*

## Include All Tasks in Workspace Export to PDF - C00010787

When a user **exports the Project Workspace to PDF**, all visible Klient Tasks are now included in the PDF file, as expected. Additionally, if the export is performed in **Gantt or Timeline view**, all **Timeline** elements now are present in the PDF.

## Added "+" Sign in Kanban Columns - C00010812

When a Kanban column contains a larger number of Task Cards than what is currently loaded, a **+ sign** now appears next to the number in the column header.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000008Wnp8&d=%2Fa%2FN30000008PxJ%2FHYkai.KUsI4Z0Y.vOkp4vWAlXAKmo7lc8GeQ2MZBpgE&asPdf=false)

## Task Template with Fixed Effort Scheduling Mode - C00010837

We implemented a fix to ensure that, when creating a Klient Task from a Project or Task Template using the **Fixed Effort** scheduling mode, the values specified in the template for the **Task Assignment** fields **Hours** and **% of Work Schedule** are copied over to the newly created Klient Task.

## Fixed CPU Error When Creating Holiday Dates - C00010879

We fixed a bug that was causing an "Apex CPU time limit exceeded" error in some cases when a user attempted to add a **Holiday Date** to a Holiday Schedule from the **Onboarding Wizard**.

## Archived Projects Hidden from "By Project" Filter in Global Kanban - C00010910

In the **Global Kanban**, when selecting **By Project** as a filter option, projects marked as **Archived** are no longer selectable. This is consistent with the filter's behavior in the **Global Workspace**.

## Newly Created Klient Task Remains Selected in Project Workspace - C00010944

When a user creates a new Klient Task directly from the **Project Workspace**, the task now remains selected (highlighted in yellow) after having been renamed. You can then instantly use buttons from the Workspace toolbar to edit the task.

## Disabled Workspace Buttons When No Task Is Selected - C00010944

In the **Project Workspace**, to avoid confusion, the following buttons are now greyed out and disabled when no task row is selected:

- Indent
- Outdent
- Delete
- Change Resource
- Change Status

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000008i86y&d=%2Fa%2FN30000008eZl%2FYgjE61i6S4_UFBmeB0OBmjSMOpQDvdBvozto.SDDZ74&asPdf=false)

Simply select one or several Klient Tasks to use these features. Selected tasks are highlighted in yellow.

## Remove Task Sharing After Assignment Deletion - C00010950

Deleting a **Project Assignment** record now also deletes the corresponding **Task Sharing** records. As a result, when an assignment is deleted, the Project Resource's access to the Project's **Klient Tasks** is also revoked as expected.

## Fixed Time Entry Creation Issue in Time Tab of Task Side Panel - C00010978

We found an issue that occurred when a user viewed the details of a specific time entry in the **Time** tab of the **Task Side Panel** before clicking **Add New Time**. Instead of creating a new time entry, the previously viewed entry was edited with the information entered by the user. This issue has been fixed and new time entries are now created as expected.

## Scheduled Hours on Zero-Hour Work Schedule Days - C00010998

When assigning a Project Resource to a Klient Project from the **Resource Planner**, when both **Schedule Resource** and **Distribute Evenly** boxes are checked, the system no longer schedules hours on days for which the related **Work Schedule** specifies **0 hours** as opposed to a null value.

## Deprecated My Work Utilities - C00011004

We removed the following **Klient Utilities**, which were associated with the deprecated **My Work** interface:

- Reset Status Type on Users Card Sections Related to My Work
- Reset My Work Sections Based On Task Status for Users

## Moving Large Number of Klient Tasks in the Project Workspace - C00011015

To prevent timeout issues, an error message now displays in the **Project Workspace** when a user tries to perform the following actions on **more than 15 Klient Tasks** simultaneously:

- Move the tasks through drag and drop
- Indent or outdent the tasks
- Update the tasks' Status

## Deprecated View External Site Field on Klient Project - C00011061

The Klient Project field **View External Site**, which previously contained a link to the record's Project Status Report, has been deprecated. This link is now accessible in the **Project Status Report** field.

***Note: If you are upgrading from an earlier Klient version, you may need to remove the deprecated field from the Klient Project object page layout. *[*Click here*](https://krowsoftware.my.site.com/customer/s/)* for detailed instructions.*

## Maintain WBS Order for Same-Level Klient Tasks - C00011015

In the **Project Workspace**, the **Work Breakdown Structure** order is now correctly maintained when multiple Klient Tasks are moved either within the same level through **drag and drop** or by using the **Indent/Outdent** feature.

## Generate Invoice Filter for Custom Billing Types - C00011077

The **Search For** filter of the **Generate Invoices** tool now considers the **Billing Method** instead of the Billing Type. This means that projects with a **custom Billing Type** now appear in the search results if the type's Billing Method matches the selected filter option.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000008iHrr&d=%2Fa%2FN30000008f1B%2Fmddhoi5WM0C0L.4iVVwEAGiA6A0TmMFBmYAFn3hrYyg&asPdf=false)

## Lag Days Maintained with Timeline Drag and Drop - C00011144

When a Klient Task with a predecessor is moved forward through drag and drop on the **Project Workspace Timeline**, the resulting **Lag Days** value is now saved in the **Klient Task Link** record that connects both the task to its predecessor. As a result, the task remains in its new location as expected when the **Reschedule** feature is used in the Workspace.

## Display Assigned Tasks Only in Project Workspace - C00011199

When the **Klient User Configuration** custom setting **Display Assigned Tasks Only** is enabled, users now only see Klient Tasks of which they are **an owner or an assignee** in the **Project Workspace**.

## Projects in Alphabetical Order in Resource Planner - C00011234

When viewing the **Resource Planner** in **Resource** mode, Klient Projects are now listed alphabetically under each Project Resource.

## Auto-Populate Sender Email Address for Project Status Report - C00011277

When a user clicks the **Email** button on the **Project Status Report** preview page, the **From** field is now automatically populated with the email address defined as the** Organization-Wide Address**. Read [Organization-Wide Email Addresses](https://help.salesforce.com/s/articleView?id=sf.orgwide_email.htm&type=5) on the Salesforce support site for more information.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
