---
title: "How Do I Create and Use Baselines?"
type: "FAQ"
feature: ""
category: ""
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKJLCA4"
keywords: "project baseline button, create a snapshot, planned vs actual comparison, set as baseline, baseline task dates, toggle baseline chart, compare project over time, planned start and due dates, project baseline records, save project state, schedule baseline, measure performance against plan, workspace baseline"
---

# How Do I Create and Use Baselines?

> Baselines in Klient are meant to serve the same purpose as when you "baseline" a schedule or plan with your customer.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKJLCA4)*

---

## Question

How do I create and use baselines in the Klient Project Workspace?

## Answer

Baselines in Klient are meant to serve the same purpose as when you "baseline" a schedule or plan with your customer. It is the standard against which you can measure the performance of actuals against planned.

You can create a baseline in two places: in the project Workspace, open the **Actions** menu and click **Create Baseline**, or click the **Baseline** button on the Project record (if your admin has added it to your Project page layout). In the Workspace, **Create Baseline** is available when a single project is open, not in the Global Workspace. It is unavailable when **Enable Read Only Mode Gantt** (Krow__Enable_Read_Only_Mode_Gantt__c) is checked in Klient User Configuration (Krow__Krow_User_Configuration__c) or when you can’t edit tasks. To save a baseline, you also need permission to create Project Baseline (Krow__Project_Baseline__c) records.

When creating a baseline, enter a **Description** (required in the Workspace) and choose whether to check **Set as Baseline**. If you check it, this becomes the project’s main baseline: Klient checks Set As Baseline (Krow__Set_As_Baseline__c) on this baseline, unchecks it on every earlier baseline of the project, and overwrites each task’s Planned Start Date (Krow__Planned_Start_Date__c) and Planned Due Date (Krow__Planned_Due_Date__c). If you leave it unchecked, the baseline is saved for comparison and nothing else changes.

You can create as many baselines as desired to compare how the Project and Tasks looked like at any point throughout the Project lifecycle.

The **Planned Start Date** and **Planned Due Date** fields of Klient Tasks are stamped with the Start and Due Dates of the tasks at the time the baseline marked with **Set as Baseline** was created. To see them, open **Toggle Options** in the Workspace toolbar and turn on **Baseline** (available when the timeline is shown). Each task’s Planned Start Date and Planned Due Date then show as a bar beneath the task. Tasks without both dates, such as tasks added after that baseline, have no baseline bar.

![Image_2022-12-30_15-08-40.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000Cyd7&feoid=00N1P00000A2Sfm&refid=0EMN30000082Y7R)

The Workspace timeline does not show tasks that were part of the baseline but deleted afterwards. It only shows the baseline for tasks that currently exist in the project. However, when you create a baseline, Klient saves the values of key project fields into a new **Project Baseline** record associated with your project. A background job also copies each task into a **Baseline Task** (Krow__Baseline_Task__c) record linked to the Project Baseline record, so the Baseline Task records can take a moment to appear. Baseline records can be accessed or used in reports to drill down into the state of a project and its tasks when each baseline was created, and to compare current values with baseline values.

Question: How do I create and use baselines in the Klient Project Workspace? Answer:

Baselines in Klient are meant to serve the same purpose as when you "baseline" a schedule or plan with your customer. It is the standard against which you can measure the performance of actuals against planned.

You can create a baseline in two places: in the project Workspace, open the **Actions** menu and click **Create Baseline**, or click the **Baseline** button on the Project record (if your admin has added it to your Project page layout). In the Workspace, **Create Baseline** is available when a single project is open, not in the Global Workspace. It is unavailable when **Enable Read Only Mode Gantt** (Krow__Enable_Read_Only_Mode_Gantt__c) is checked in Klient User Configuration (Krow__Krow_User_Configuration__c) or when you can’t edit tasks. To save a baseline, you also need permission to create Project Baseline (Krow__Project_Baseline__c) records.

When creating a baseline, enter a **Description** (required in the Workspace) and choose whether to check **Set as Baseline**. If you check it, this becomes the project’s main baseline: Klient checks Set As Baseline (Krow__Set_As_Baseline__c) on this baseline, unchecks it on every earlier baseline of the project, and overwrites each task’s Planned Start Date (Krow__Planned_Start_Date__c) and Planned Due Date (Krow__Planned_Due_Date__c). If you leave it unchecked, the baseline is saved for comparison and nothing else changes.

You can create as many baselines as desired to compare how the Project and Tasks looked like at any point throughout the Project lifecycle.

The **Planned Start Date** and **Planned Due Date** fields of Klient Tasks are stamped with the Start and Due Dates of the tasks at the time the baseline marked with **Set as Baseline** was created. To see them, open **Toggle Options** in the Workspace toolbar and turn on **Baseline** (available when the timeline is shown). Each task’s Planned Start Date and Planned Due Date then show as a bar beneath the task. Tasks without both dates, such as tasks added after that baseline, have no baseline bar.

![Image_2022-12-30_15-08-40.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000Cyd7&feoid=00N1P00000A2Spm&refid=0EMN30000082Y7R)

The Workspace timeline does not show tasks that were part of the baseline but deleted afterwards. It only shows the baseline for tasks that currently exist in the project. However, when you create a baseline, Klient saves the values of key project fields into a new **Project Baseline** record associated with your project. A background job also copies each task into a **Baseline Task** (Krow__Baseline_Task__c) record linked to the Project Baseline record, so the Baseline Task records can take a moment to appear. Baseline records can be accessed or used in reports to drill down into the state of a project and its tasks when each baseline was created, and to compare current values with baseline values.
