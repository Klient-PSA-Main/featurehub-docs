---
title: "How should I start configuring Project Resources' Utilization Start and End Dates?"
type: "FAQ"
feature: ""
category: ""
published: "2026-11-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKiuCAG"
keywords: "utilization start date end date, employment date range resource, stop creating utilization records outside dates, project resource hire date, clean up utilization records, recalculate project assignment utilization, limit utilization by date, terminated resource utilization, hire date, hiring date, onboarding, new resource, holiday timesheets since 2020, old holiday timesheets, remove holiday timesheet entries, holiday schedule"
---

# How should I start configuring Project Resources' Utilization Start and End Dates?

> As of Klient version 46.0.1, you can indicate your Project Resources' first and last day of employment in the **Utilization Start Date** and **Utilization End Date** fields. This prevents the unnecessary creation of Reso

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKiuCAG)*

---

## Question

My organization has been using Resource Utilization and/or Project Assignment Utilization for some time and want to start using the new Project Resource Utilization Start Dates and End Dates. How can I update existing Resource Utilization and Project Assignment Utilization records to match the dates set for each Project Resources?

## Answer

As of Klient version 46.0.1, you can indicate your Project Resources' first and last day of employment in the **Utilization Start Date** and **Utilization End Date** fields. This prevents the unnecessary creation of Resource Utilization and Project Assignment Utilization records as well as Holiday Timesheets outside the employment date range of a Project Resource.

However, those records that fall outside of the date range will not be automatically deleted if they were created before a Utilization Start Date and/or End Date were added to a Project Resource. This means that, if you are adding Utilization Start Dates or End Dates to your Project Resources, you will need to clean up existing Resource Utilization and Project Assignment Utilization records using our **Recalculate Utilization for all resources** and **Recalculate Project Assignment Utilization for all projects** Utilities. These utilities do not remove holiday timesheet entries; see the last section for those.

Here is how to run the **Recalculate Utilization for all resources** Utility:

1. In the App Launcher, search for **Klient Utilities**.
2. In the **Batch Process** tab, locate **Recalculate Utilization for all resources**.
3. Select a **Project Resource**, or leave the field blank if you want to run the process on all resources.

> **Note:** Inactive Project Resources are not considered when the process runs for all resources. To remove Resource Utilization records for a Project Resource who is now inactive, you will need to run the process separately for that specific resource.
4. Enter the **Start Date** and **End Date** of the period for which you want to recalculate Utilization. These dates can be left blank if you are running the process for a specific Project Resource that has both a Utilization Start Date and a Utilization End Date. In this case, Klient will delete all existing records and will only create new records within the Project Resource's employment date range.
5. Check the box if you have specified a Start Date and an End Date and wish to delete all Resource Utilization records outside of this date range.
6. Click **Run now** to launch the process.

The process will run asynchronously and can take many minutes to complete based on the number of records and date range to process. A System Administrator can monitor the progress of the process by looking at **Apex Jobs** in **Setup**. Once the recalculation process is completed, the new Resource Utilization records will take into account the Utilization Start and End Dates of the Project Resources.

Next, follow these steps to run the **Recalculate Project Assignment Utilization for all projects** Utility:

1. In the App Launcher, search for **Klient Utilities**.
2. In the **Batch Process** tab, locate **Recalculate Project Assignment Utilization for all projects**.
3. Select a **Klient Project**, or leave the field blank if you want to run the process on all active projects.
4. Check the box next to the Klient Project field if you want to set the date range based on Project Assignment dates. Otherwise, enter a **Start Date** and an **End Date** for the recalculation.
5. Check the box next to the date fields if you wish to delete all Project Assignment Utilization records outside of the specified date range.
6. Click **Run now** to launch the process.

Just like the previous process, this Apex job runs asynchronously. Once completed, the Project Assignment Utilization records within the specified parameters will be recreated, taking into account the new Resource Utilization data that was recalculated at the previous step.

**Removing holiday timesheet entries outside the employment dates**

Holiday entries are added to a resource's timesheets as soon as their **Work Schedule** receives a **Holiday Schedule**. When a Project Resource is created, Klient gives it a Work Schedule with the Organization's default Holiday Schedule straight away, so the holidays are created at that moment, based on the **Utilization Start Date** the resource has then. If the field is empty, every holiday on the schedule is added, including years before the person joined.

> **Warning:** Fill in the **Utilization Start Date** when you create the Project Resource. Adding it afterwards does not remove holiday entries that were already created.To remove holiday entries that fall before the Utilization Start Date (or after the Utilization End Date):

1. Check that the Project Resource's **Utilization Start Date** and **Utilization End Date** are correct.
2. Open the resource's **Work Schedule**, clear the **Holiday Schedule** field and save. The resource's holiday entries are removed, except those on past timesheets that are already submitted or approved.
3. Select the same **Holiday Schedule** again and save. Klient creates holiday entries only for the holidays that fall within the resource's Utilization Start and End Dates.
