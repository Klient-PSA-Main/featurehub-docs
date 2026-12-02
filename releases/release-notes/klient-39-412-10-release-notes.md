---
title: "Klient 39.412.10 - Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000fzz7CAA"
keywords: ""
---

# Klient 39.412.10 - Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000fzz7CAA)*

---

# Klient 39.412.10 Release Notes

# Table of Contents

### [**Release Notes**](#Release_Notes)
[**Improvements**](#Improvements)
[**Bug Fixes**](#Bug_Fixes)
[**Installation URL**](#Installation_URL)

---

# [Release Notes]

Klient version 39.412.10 is another minor release with major impact! We’re pleased to deliver highly-requested enhancements that focus on making your PSA life easier, like opening Tasks from the Gantt, along with fixes for a few pesky bugs.

# [Improvements]

## Open Tasks directly from Gantt

Access to Tasks directly from the Gantt - you better believe it! We’ve added links to the Gantt WBS so you can click-through to open the corresponding standard Task record Detail page in a new browser tab.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9p&feoid=00N1P00000A2Spm&refid=0EM4z000002Q921)

## **Assignment UI - Cosmetic Improvements**

The font on Assignment UI column headings is darker for easy viewing.
![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9p&feoid=00N1P00000A2Spm&refid=0EM4z000002Q922)

## Generate Vendor Invoice in Async Mode

Klient Configuration custom setting "**Enable Generate Invoice In Async Mode" **now supports the **Create Vendor Bill** process, which means you can generate a greater volume of Vendor Invoice Line Items without hitting APEX CPU limits.

# [Bug Fixes]

- We’ve corrected an issue whereby new column options would not appear in the Gantt **‘show columns’ **option unless **Presets **were deleted. This is corrected now so Presets and ‘show columns’ play nicely!
- [00004919](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2ByLAAV/view): Klient Utility **Update Rate Card on Project** was not overriding Invoiced Timesheet Splits when **Include Invoiced** was checked/enabled if Klient Timesheet Configuration custom setting **Override Invoiced** was disabled. You’ll notice now that only Users with a set-up enabled to **Override Invoiced** will see the option to **Include Invoiced** when running the **Update Rate Card on Project **Utility. This way, you can have confidence the right permissions are in place to complete the job.
- [00004974](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2WTcAAN/view): Users with a Platform License reported **Project Billing Line** names were being duplicated. Now when new **Project Billing Lines **are created, the **Project Billing Line Name** adopts the ascending serial number irrespective of License Type.
- [00004890](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z213eAAB/view): This fix eliminates “shadow Tasks“ in the Klient View UI, which were duplicate Tasks that appeared but had no function and could not be deleted directly.
- [00004931](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2JoDAAV/view): The Klient Project **Default Scheduling Mode** is now picked-up from the **Project Template **instead of assuming the ‘Normal’ Default Scheduling Mode. You’ll need to add the **Default Scheduling Mode** field to Field Set **Project Clone** (`Krow__Project_Clone`) on the **Klient Project** Object to facilitate.
- [00004987](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2aDiAAJ/view): **Copy from Schedule **on **My Timesheets** now also copies **Account **along with Project and Task.
- [00004977](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2WusAAF/view): **Bill Rate** now populates on **Task Assignments **created from the Lightning Web Component (LWC).
- [00005050](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2j5RAAR/view): Changes to the **Bill Rate **on **Project Assignment** now update the **Bill Rate** on corresponding **Task Assignment**(s).
- [00005096](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2vaRAAR/view): Project names were disappearing from My Timesheets on save when Milestones and/or Tasks were disabled. Now Project names maintain display when custom settings **Disable Milestones** and **Disable Tasks** are true.
- [00005049](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2irKAAR/view): Duplicate Tasks appeared in **My Timesheets **when **Klient Timesheet Configuration** custom setting **Display Assigned Tasks Only **was enabled. Duplicate Tasks no longer display.
- [00005061](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2mAyAAJ/view): Empty **Applications **are no longer created when someone visits the** Job Posting** on the** Candidate Job Portal**.
- [00005112](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z30L2AAJ/view): The **Predecessor** Tab now loads properly when accessing the tab from the **Project Gantt Assignment UI**.
- [00005102](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2wdwAAB/view): **Expense Lines** created with **Expense Type** settings ‘Not Billable’ and ‘Reimbursable’ defaulted to opposing values. Now new New Expense Lines created conform to default settings established in the corresponding Expense Type.
- [00005045](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z2hXnAAJ/view): The company logo now appears in the **Candidate Job Portal**.

# [Installation URL]

Production: [*https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaUL*](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaUL)
Sandbox: [*https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaUL*](https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000kaUL)
