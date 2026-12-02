---
title: "Klient 39.412.6 - Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000fzpCCAQ"
keywords: ""
---

# Klient 39.412.6 - Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000fzpCCAQ)*

---

# Table of Contents

### [**Release Notes**](#Release_Notes)
[**Improvements**](#Improvements)
[**Bug Fixes**](#Bug_Fixes)
[**Installation URL**](#Installation_URL)

---

# [Release Notes]

Klient 39.412.6 packs a powerful bug-squashing punch! And, while we focused on fixes, we're so pleased to introduce new Summary and Formatting options for organizations leveraging Klient for invoicing as well!

# [Improvements]

## Invoice PDF - Summarize & Group by Role

**Summarize by Role**
The **Summarize **field controls the summary portion of the PDF invoice. New picklist value **Summarize By Role** is available to summarize Invoice information by Role.

![Invoice_Summarize by Role](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9n&feoid=00N1P00000A2Spm&refid=0EM4z000002PZQD)

With **Summarize by Role, **Timesheet Split hours and Rate get summarized by **Project Role**, as shown below. Because Project Resources can have different Rates within the same Role, the Rate on the Invoice PDF is calculated as the average of **Amount / Hours.**

![Invoice_Summarize_by_Role_Example](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9n&feoid=00N1P00000A2Spm&refid=0EM4z000002PZQI)

**Group By Role**
Complementing how your data is summarized, the **Formatting **field on the Klient Invoice organizes the Statement of Services, which appears after the summary page. New picklist value **Group By Role, then Task** is now available and groups Invoice information by Role, and associated Task(s).

![Invoice_Formatting_Group_by_Role_Task](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9n&feoid=00N1P00000A2Spm&refid=0EM4z000002PZQN)

With **Group by Role, then Task** selected, the Statement of Services table of the Invoice PDF is organized so that all Tasks are grouped based on the Role in the same way data is grouped in the Summary (assuming **Summarize by Role** is the enabled option).

![Group_by_Role_Task_Invoice_Example](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9n&feoid=00N1P00000A2Spm&refid=0EM4z000002PZQS)

### **Configuration ConsiderationsSummarize **and **Formatting **options can be set as a default on all Klient Invoices at the the Organization level; and, each option can be specified on the Klient Invoice directly when necessary.

- Add the new Picklist Value** Summarize By Role **to the **Summarize **field on the **Invoice **object to make the option visible in the Summarize field directly on the Klient Invoice.
- Add the new Picklist Value** Group By Role, then Task **to the **Formatting **field on the **Invoice **object to make the option visible in the Formatting field directly on the Klient Invoice.
- Optionally, add the new Picklist Value** Summarize By Role **to the **Summarize **field on the **Company **(**Krow__Organization__c**) object to make the option visible in the **Summarize **picklist on Organization record(s) if you wish to apply it as the default setting at the Org level.
- Optionally, add the new Picklist Value** Group By Role, then Task **to the **Formatting **field on the **Company **(**Krow__Organization__c**) object to make the option visible in the **Formatting** picklist on Organization record(s) to apply a new org-level default.

# [Bug Fixes]

- [00004502](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Vs0d9AAB/view): The **Task Planner** function on the Resource Planner no longer shows Task Assignments of all Projects, but rather filters for only Task Assignments on the selected Project.
- [00004734](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VMEWJAA5/view): An issue preventing Users from opening and viewing details of a Task when **View in Klient** is accessed from other areas of the application, such as Calendar and Home, is resolved. Users can click the **View in Klient** Button and open Task details as expected.
- [00004600](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VsKO0AAN/view): The **Resource **column in the Statement of Services section of the Invoice PDF now displays the Project Resource instead of the User who created the Timesheet Split.
- [00004564](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VsCTbAAN/view): The **Case **lookup field on Quick Time Entry was not saving data and now and behaves as a lookup type field.
- [00004584](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VsFjIAAV/view): Users can now submit Timesheets in the same week period for a different Project when the **Klient Timesheet Configuration** custom setting **Validate Against Project Hours** is enabled.
- [00004672](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Vsf8KAAR/view): An issue preventing Users from re-ordering Tasks inserted from a Template in Klient View is fixed. Tasks can be re-ordered now as expected in Klient View, irrespective of Task origin.
- [00004706](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VM8yWAAT/view):The Task Assignment **% Work Schedule **field now respects actual values up to two decimal places, instead of rounding automatically.
- [00004674](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Vsf9cAAB/view)/[00004266](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VrEWMAA3/view): Previously, when scheduling on the Resource Planner in Day view, Task Schedules would disappear from the Resource Planner UI when a Resource was scheduled for a specific day outside the original Task Due Date. You're all set now to schedule as needed on the Day view!
- [00004656](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Vsa7RAAR/view): The **Expand Full Screen** button on the Project Gantt opens the view in full screen.
- [00004628](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VsRguAAF/view)*: *Previously, when booking a Resource from a Resource Request through the Resource Planner, the Resource Request Status updated to “Booked“ without creating the Project Assignment and actually booking the Resource. Now, the Resource Request Status will not advance to ”Booked“ if an error is triggered in the booking process.
- [00004762](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VMKSyAAP/view): The View in Klient **My Tasks **filter now displays sub-tasks based on the assigned User. In earlier versions, Klient was unable to display sub-tasks without the parent, which prevented the filter from working as expected.
- [00003561](https://krowsoftware.lightning.force.com/lightning/r/5001P000019FZ3iQAG/view): Projects will display on My Timesheet when **Close Time Entry** = **TRUE **and **Klient Timesheet Configuration** custom setting **Split Project/Task** = **TRUE**. Previously, when both settings were TRUE, the Project field on my Timesheet was null/blank on Timesheet Records.
- [00004588](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VsH6NAAV/view): **Total Absence (Days) **field on the Time Off object now only sums the Time-Off Split records where **Hours** value is not equal to 0.
- [00003676](https://krowsoftware.lightning.force.com/lightning/r/5001P00001AsEVeQAN/view): Now when Users modify the dates of an existing (saved, but not yet Submitted) Time-Off request, Klient updates the associated Time-off Splits, deleting those that fall outside the range and creating new as appropriate. Previously, Users had to delete the entire request and create new for alignment.
- [00004617](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VsOtgAAF/view): **Cost Rate **now properly populates on the Task Assignment when using the Swap Resources function on the Resource Planner. Further, logic was updated so that the **Cost Rate** is always populated from the **Project Resource** record of the new Project Resource assignee.
- [00004152](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Vqp1GAAR/view)/[00004618](https://krowsoftware.lightning.force.com/lightning/r/5004z00001VsPupAAF/view): Intermittent issues with drag-and-drop actions on the Project Gannt are resolved.
- [00004826](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z1iFaAAJ/view): The Project Gantt now loads as expected if no Project Assignments exist on the Project.

# [Installation URL]

Production: [https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaIA](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaIA)
Sandbox: [https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaIA](https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaIA)
