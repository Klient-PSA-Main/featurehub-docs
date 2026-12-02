---
title: "Klient 39.412.7 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000fzrrCAA"
keywords: ""
---

# Klient 39.412.7 Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000fzrrCAA)*

---

# Klient 39.412.7 Release Notes

# **Table of Contents**

### [Release Notes](#Release_Notes)
[Improvements](#Improvements)
[Bug Fixes](#Bug_Fixes)
[Installation URL](#Installation_URL)

---

# [Release Notes]

We’re pleased to introduce highly anticipated improvements in 39.412.7.

You have Project and Task access from the Resource Planner, plus better management of your contracts with negative Contract Lines. You’ll find a few other thoughtful enhancements and, of course, bug fixes. Here we go!

# [Improvements]

## **Access Project/Tasks from the Resource Planner**

- Much anticipated – New icons on the Resource Planner allow you to **access Project/Task details** directly from a Resource’s work assignment.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9o&feoid=00N1P00000A2Spm&refid=0EM4z000002PjEj)

## **Resource Comparison**

- In the Project > Resources tab you can do a Resource skill comparison, and now skills now **display alphabetically and side-by-side**.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9o&feoid=00N1P00000A2Spm&refid=0EM4z000002PgsJ)

- In addition, hovering over a skill displays theProficiency Rating and Proficiency Name to easily identify a **Resource’s skill rating**.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9o&feoid=00N1P00000A2Spm&refid=0EM4z000002PjEt)

## **LWC Board**

- When in a Project, creating Tasks is easier than ever with the **Quick Task creation box** on the LWC Board component. Just type the name of the Task and press ‘Enter’.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9o&feoid=00N1P00000A2Spm&refid=0EM4z000002PjJU)

- LWC Board users can expect updates to the **look and feel**:

  - LWC Board has become more responsive.
  - New background color, card borders, and blue highlight for focus on Task status.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9o&feoid=00N1P00000A2Spm&refid=0EM4z000002PjOy)

##
**Quickbooks**

Organizations with an integration between Klient and Quickbooks will enjoy changes related to base currency, exchange rate, and the associated sync:

- [00004548](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VsATeAAN/view): This change affects an Invoice when it’s posted from Klient to Quickbooks. If the base currency of Quickbooks doesn’t match the Invoice currency, the exchange rate gets applied to the Invoice. Back in Quickbooks, the **Invoice currency** is shown as translated to the Quickbooks Base currency.

  - Note: The translation of Exchange Rate is done via the Quickbooks Exchange Rate at the time of posting.

- An error message update makes it easier to identify invoicing issues relating to currency. In general, invoices will not sync to Quickbooks if the Invoice Currencydoes not match the Invoice Account Currency in Klient. An error message in the logs and **Sync Message **is now provided, as seen below.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9o&feoid=00N1P00000A2Spm&refid=0EM4z000002PjH4)​​​​​​

## **Candidate Job Portal**

- Reactivation of the **Candidate Job Portal** – Documentation is now available to launch a [Klient Candidate Job Portal](https://klient.force.com/customer/s/article/Klient-candidate-job-portal) website, so Candidates can apply to your Job Openings. Learn to post job listings and create an applicant tracking system.

## **Other Improvements**

- [00003606](https://krowsoftware.lightning.force.com/lightning/r/5001P000019eRYlQAM/view): This change improves your ability to edit scope on a Project. Now **Contract Lines **accept negative values, for instances where a scope decrease is at play. When a negative value is entered in theContract Line Amount on the Contract Line Item, Klient re-calculates the Expected Revenue on the Project, decrementing to show the reduced amount, just as it increments the Expected Revenue for a positive amount.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9o&feoid=00N1P00000A2Spm&refid=0EM4z000002PjIW)

- [00004349](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VrUJhAAN/view): In the **Survey Scheduler** on the ‘Set Criteria’ step, the picklist values forFields are now sorted alphabetically to make finding and selecting fields easier.

![Survey Scheduler Fields](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9o&feoid=00N1P00000A2Spm&refid=0EM4z000002Phks)

- In the **Project > Gantt **tab, the edit Task pop-up window now shows the Save and Save & Close buttons. Also, the ‘X’ symbol is now clearly visible in top right corner, allowing you to close the window without saving any changes.

![New Buttons on Task Edit](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9o&feoid=00N1P00000A2Spm&refid=0EM4z000002PhmF)

# [Bug Fixes]

- [00004386](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VrcDiAAJ/view): This fix corrects a setting called** Disable Utilization Display on Timesheet**. Previously, Billable and Non-Billable Utilization values never displayed on the banner in My Timesheets. Now, Klient Timesheet Configuration custom setting Disable Utilization Display On Timesheet works as expected.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9o&feoid=00N1P00000A2Spm&refid=0EM4z000002PjJF)

- [00003847](https://krowsoftware.lightning.force.com/lightning/r/5001P00001Bc7jSQAR/view): The **Scheduling Mode** in theTask Panel, Details Tab – accessed through Klient View and My Work – displays the accurate value. Previously, the Task Scheduling Mode displayed as “Normal” irrespective of the actual Scheduling Mode enabled.
- [00003947](https://krowsoftware.lightning.force.com/lightning/r/5001P00001C2VxNQAV/view): The** Email Invoice **button now works in the Console App.
- [00003993](https://krowsoftware.lightning.force.com/lightning/r/5001P00001C4CgFQAV/view): When multiple **Skills **are applied in the Resource Planner filter, Klient displays one line per Resource. Users previously noted duplication of Resource lines when more than one skill matched for the same Resource.
- [00004018](https://krowsoftware.lightning.force.com/lightning/r/5001P00001Ccg57QAB/view): This fix addresses two issues in the Resource Planner when looking at Weeks.

  - PTO hours now display on the Resource Planner **Availability View** when the period is set to Week;
  - When Klient User Configuration custom setting Include PTO in Utilization is enabled, PTO hours display on the **Utilization View, **Week period.

- [00004295](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VrHrEAAV/view)/[00004286](https://krowsoftware.lightning.force.com/lightning/r/Case/5004z00001VrGvEAAV/view): In the** Project Forecast **records, the field for Actual Hours will now populate based on a Resource’s Timesheet Splits. Previously, Actual Hours did not display on the Project Forecast if no Project Billing Line existed on the Project.
- [00004317](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VrMkmAAF/view): The variance in elapsed time when using the **Quick Time Entry Timer **feature is corrected.
- [00004608](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VsLfRAAV/view): An issue causing text values to truncate when adding multi-line Comments to **My Timesheet** with Punch Time enabled (Klient Timesheet Configuration custom settings Punch Time and Allow Punch Time Edit*) *is resolved so that all Comments display as entered by the User after save.
- [00004691](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VM6sbAAD/view): This fix resolves LWC Expense not working if no Expense Rate was selected for an Expense. The component error on the **Expense Creation Lightning Web Component** was addressed.
- [00004701](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VM8PgAAL/view): When you Reset **Resource Planner Filters**, the filter view can be saved.
- [00004777](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VMOcEAAX/view): Corrections to the **Task Lightning Web Component** ensure duplicate Tasks do not display.
- [00004810](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VN3NNAA1/view): An issue with Presets in the **Gantt **when updating Lag required several clicks to close the window. Users can expect to double-click on a dependency to modify Lag in the Gantt, and save and close the window even when Presets are active.
- [00004814](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VN4I6AAL/view): An issue preventing three buttons (**New**, **Copy from Previous Week** and **Copy from Schedule**) from displaying on My Timesheets when the Timesheet contained only PTO/Holiday hours is fixed. These buttons display to the User when Klient Timesheet Configuration custom setting 'Allow New Time Entry After Submit' is unchecked, plus only PTO and/or Holiday hours exist for the week in My Timesheets.
- [00004838](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z1kK8AAJ/view): This fix resolves interruptions in a Survey Schedule after an edit. Now the **Survey Scheduler** executes in accordance with the schedule and Next Survey Due, even after being edited.
- [00004858](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z1prhAAB/view): On an existing Proposal with Markup % greater than 0 (with a Project associated), **Proposal Lines** are updated by the Markup % on 'Refresh from Project'. Previously the Proposal Lines were not automatically updated with Markup %.
- [00004860](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z1qW1AAJ/view): Improved exception handling and the response message while using the **Mass Timesheet Approval **feature. Previously Invoiced Timesheet split status would cause issues if status failed to change.

![invoice approved.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9o&feoid=00N1P00000A2Spm&refid=0EM4z000002PgsT)

# [Installation URL]

Production: [https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaJw](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaJw)
Sandbox: [https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaJw](https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaJw)
