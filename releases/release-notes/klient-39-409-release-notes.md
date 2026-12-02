---
title: "Klient 39.409 - Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kA5NCAU"
keywords: ""
---

# Klient 39.409 - Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kA5NCAU)*

---

[Release Notes](#Release_Notes)
[Views Button in Gantt](#Views_Button_In_Gantt)
[Assignment UI](#Assignment_UI)
[Proposal Improvements](#Proposal_Improvements)
[Quickbooks Payment Integration](#Quickbooks_Payment_Integration)
[Vendor Invoice Improvements](#Vendor_Invoice_Improvements)
[Time Roll-ups Apex Batch Scheduling and Queuing](#TimeRollup)
[Bug Fixes](#Bug_Fixes)
[I](#Installation_URLs)[nstallation URL](#Installation_URLs)

# [Release Notes]

Klient version 39.409 expands Gantt capabilities with a new Assignment User Interface (UI), and further matures the Quickbooks Integration to sync Payment information into Klient. This release also introduces improvements to the Vendor Invoice process, Proposals, and Time Roll-ups, in addition to various bug fixes.

## [Views Button in Gantt]

- Gantt view options (Default, Grid, Chart, and Assignment) are consolidated into a single button called **Views**
- On clicking the Views Button, users are presented with list of options to choose how to view the Gantt

## ![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9j&feoid=00N1P00000A2Spm&refid=0EM4z000000ljYa)

## [Assignment UI]

- Users are now able to quickly manage project assignments in-line with the work breakdown structure window. Manage hours and scheduled revenue in the same view as other Task Details.
- For the Assignment UI to load, these fields at the Project level should be populated:

  - Project Start Date
  - Bottom-Up Planning
  - Sync Project/Task Schedules

## ![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9j&feoid=00N1P00000A2Spm&refid=0EM4z000000ljYk)

Various functions are available through the Assignment UI on right-click:

## ![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9j&feoid=00N1P00000A2Spm&refid=0EM4z000000ljYg)

- **Move Column Left/Right** - move a Project Assignment column to the left or right in a given order, respectively
- **Add Project Assignment** - add a new Project Assignment. Klient displays a Project Assignment modal to add field values. Fields in this modal are retrieved from the field set in the Project Assignment Object called `AssignmentUI_fields`

## ![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9j&feoid=00N1P00000A2Spm&refid=0EM4z000000ljYu)

- **Delete Project Assignment** - delete a Project Assignment that has no task assignment(s) associated
- **Subtotals **- the Assignment UI provides an additional line item showing the subtotals of the Hours and Scheduled Revenue of child tasks

### **Notes**

- Reminder that while a project resource may have multiple project assignments with different roles on the project, a resource can have only one task assignment and role per task. Users cannot add the same resource to the same task with a different role.
- If the user switches from Assignment UI to a different view, the Gantt page will reload
- For the best experience, we recommend limiting the Assignment UI header to 3-5 fields from the project assignment field set `AssignmentUI_fields`. These fields are added to the field set by default:

  - Project Resource
  - Role
  - Bill Rate

- Preset functionality is not supported in the Assignment UI yet. We are working to make this available in a future release.
- In the Assignment UI view, edit mode on the WBS is disabled. It will be available in subsequent releases.

### **Configuration Considerations**

Ensure access is given to the following:

**Visualforce Page:**

1. Gantt2

**Apex Class:**

1. Gantt2Ctrl.cls
2. Utils.cls
3. GanttDataProviderHandler.cls
4. FieldWrapper.cls
5. WithoutSharingContext.cls
6. Gantt2CtrlTest
7. GanttControllerTest
8. UtilsTest

**Custom Field:**

1. Krow__AssignmentUI_Order__c in the Project Assignment Object

## [Proposal Improvements]

Easily create and manage Proposals with the most up-to-date information sourced directly from the project without having to re-import and manually select the target Project or re-create Proposal Lines.

- A new custom field on the Proposal Line object called **From Project** flags Proposal Lines inserted from a Project (From Project = True). Proposal Lines can still be manually added to a Proposal (From Project = False).
- As a result, when Users leverage the **Import from Project** button on the Proposal object to insert new proposal lines from the Project, **From Project** is set to True.

- Now you can **Refresh from Project** to update Proposal Lines with the most current Project information without having to complete the full Import from Project process, or re-create other Proposal Lines.

  - Klient deletes proposal lines in the selected proposal where **From Project** = True and creates new proposal lines from the Project in its current state
  - Proposal lines where **From Project** = False are not updated on **Refresh from Project**

### **Configuration Considerations**

To enable the above capabilities, these configuration settings and field level permissions must be granted to users:

**Object: Proposal LineField:From Project** should be added to Proposal Line layout and Read Only access given to desired profiles

**Object: ProposalButton**: **Refresh from Project** should be added to Proposal object

There are special considerations for existing Proposals. Because **From Project **defaults to False, all Proposal Lines on existing, active Proposals would not be included and updated on **Refresh from Project**. Update relevant Proposal Lines to set** From Project** to True so the lines are deleted (and recreated using fresh Project data) on **Refresh from Project**. If no action is taken to change the **From Project** value to True on applicable Proposal Lines, **Refresh from Project** effectively duplicates Proposal Lines for each Project Assignment - new Proposal Lines are created according to current Project data, and existing Proposal Lines remain on the Proposal, unaffected by the process.

## [Quickbooks Payment Integration]

- Users can now pull payment information from Quickbooks over to Klient
- A new button called **Get QB Payments **is available on the Invoice Object to retrieve the latest Payment Information from Quickbooks
- A Salesforce Scheduled job can be run automatically at the desired frequency (even daily) to get new payments from Quickbooks to Klient Payments

### **Configuration Considerations**

To add this feature, these must be added to respective page layouts, and permissions must be granted to users:

**Object: **Krow__QB_Integration_Detail__c
**Field:** Enable_Get_Payment_from_QB__c, Last_QB_Sync_Date__c

**Object: **Krow__Payment__c
**Field:** QB_Payment_Id__c

**Object: **Krow__Invoice__c
**Button:** Get QB Payment should be added to layout

**Apex Class:**

1. QbIntegrationServices
2. QbpaymentSyncBatch
3. QBPaymentSyncController
4. PaymentServies
5. QbIntegrationServicesTest
6. QbpaymentSyncBatchTest
7. QBIntegrationSerMockCallout
8. QBPaymentSyncBatchMockCalloutClass

**Visualforce Page:**

1. QbPaymentSync
2. Qbintegration_new

**Trigger:**

1. PaymentTrigger

**Schedule the Sync Job:**
The scheduled job must be setup from the Salesforce UI.

1. From Setup, enter `Apex `in the Quick Find box, then select **Apex Classes**
2. Click **Schedule Apex**
3. Enter a job name
4. Click the lookup button next to Apex class and search for `QbpaymentSyncBatch` class
5. Select Daily, Weekly or Monthly for the frequency and set the frequency desired
6. Select the start and end dates, and a preferred start time
7. Click **Save**

## [Vendor Invoice Improvements]

### **Vendor Invoice PDF**

A new "Project" column, which displays the project name related to the Task, is included on the Vendor Invoice PDF within the Statement of Services detail table.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9j&feoid=00N1P00000A2Spm&refid=0EM4z000000ljZ4)

Similarly, a "Project" column in the Statement of Expense detail table now display the project name from the corresponding expense line.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9j&feoid=00N1P00000A2Spm&refid=0EM4z000000ljZ9)

### **Default Organization on Create Vendor Bill**

Create Vendor Bill now displays the default Organization in the Organization column for feature parity and improved user experience.

## [Time Roll-ups Apex Batch Scheduling and Queueing]

Newbatch jobs for Actuals time roll-up on Project and Task Assignments improve performance and provide better scaling for large projects/organizations with a high-volume of Time entries. This improvement affects the **Recalculate Hours**button on Klient Project, and custom settings **Enable Batch Actuals Update **and **Enable Batch Actuals Update With Sch Job. **New Klient Trigger Settings Custom Setting** Disable New Time Rollup Batch Process **allows you to control which process you to use for aggregation, New or “old.”

### **Configuration Considerations**

To enable this feature, these configuration settings must be granted:

**Apex Class:**

1. Krow.ActualTimeRollupOnProjectBatch
2. Krow.ActualTimeRollupOnTAOfProjectBatch

## [Bug Fixes]

- Clicking on the Resources drop down option from the gear icon in the Project view (View in Klient) now offers the list of project resources assigned to the project
- Project name now remains constant on the Timesheet when the Klient Timesheet Configuration **Split Project/Task Fields **custom setting is enabled
- The last sub-tasks on a project now display when the user clicks the Expand Task icon on the Parent Task in Klient view

# [Installation URL]

Production: [https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000NBvk](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000NBvk)
Sandbox: [https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000NBvk](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000NBvk)
