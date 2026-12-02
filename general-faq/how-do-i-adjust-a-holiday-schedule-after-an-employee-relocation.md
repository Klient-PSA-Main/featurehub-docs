---
title: "How do I adjust a Holiday Schedule after an Employee Relocation?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL7fCAG"
keywords: "holiday schedule relocation, employee moved territory holidays, combine holiday schedules, custom holiday schedule resource, statutory holidays change, work schedule holidays, merge holiday dates, pivot date holiday, update holidays after move"
---

# How do I adjust a Holiday Schedule after an Employee Relocation?

> Each employee in your organization has a Project Resource record with a related **Work Schedule**. The Work Schedule indicates the number of hours worked each day, the Target Utilization % as well as the set Holiday Sche

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL7fCAG)*

---

## Question

When an employee moves to a new territory, how can I combine Statutory Holidays from both territories? Can I simply update the Holiday Schedule field from this Project Resource's Work Schedule?

## Answer

Each employee in your organization has a Project Resource record with a related **Work Schedule**. The Work Schedule indicates the number of hours worked each day, the Target Utilization % as well as the set Holiday Schedule for this employee.

When an employee moves to a different, this could affect the statutory Holidays to which they are entitled, and thus the Holiday Schedule on this Project Resource’s Works Schedule will need to be updated. However, directly changing the Holiday Schedule will not only affect future Holiday Dates for this Project Resource, but also past records. In order to preserve historical data, you must combine past Holidays Dates for this Project Resource with Holiday Dates from the new Holiday Schedule by creating a **custom Holiday Schedule** specifically for this Project Resource.

## High Level Steps:

1. Verify that the employee's new region uses a different Holiday Schedule.* If not, there are no further actions required!*
2. Confirm a** Pivot Date**, i.e. the date at which the schedule change will happen.
3. Using **Dataloader** or the **Onboarding Wizard** (for versions 43.7 and above), extract all Holiday Dates from the Holiday Schedule related to the Project Resource’s Work Schedule.
4. Extract all Holiday Dates for the employee’s new Holiday Schedule.
5. Combine all Holiday Dates in a CSV file using the Pivot Date as a transition point between both Holiday Schedules.
6. Create a new custom Holiday Schedule record for the employee.
7. Upload all Holiday dates from the CSV into the custom Holiday Schedule.
8. Change the Holiday Schedule in the Project Resource's Work Schedule.

Now, let's look at those steps in more details:

## Dataloader:

1. Before starting the extraction, go to the Project Resource’s Work Schedule and get the ID of the related **Holiday Schedule** record.
2. Go to [Dataloader.io](http://Dataloader.io) and login using your Production environment credentials.
3. Click, **New Task**, then select **Export**.
4. Select **Holiday Dates** Object.
5. Select the following fields:

  - Date
  - Holiday Name
  - Holiday Schedule
  - Hours Worked

6. Create a filter: Holiday Schedule = ID of the current Holiday Schedule of the Project Resource.
7. Add the filter, then click **Next**.
8. Click **Save** and **Run** the process.
9. Repeat those steps using the ID of the new Holiday Schedule.

This will create 2 CSV files with all Holiday Dates for both Holiday Schedules. Next, in the **new Holiday Schedule** CSV, select all the Holiday Dates that are after the Pivot Date, then copy-paste them into the **current Holiday Schedule** CSV, after the Pivot Date, preserving all Holiday Dates prior to the Pivot Date. Save this newly created Holiday Schedule under a new name at your convenience.

When the CSV containing all combined Holiday Dates is ready, you can upload it using the Onboarding Wizard (as explained below) or with Dataloader:

1. In Klient, create a new **Holiday Schedule** record and name it using the Project Resource's name. Make sure to get the ID of this new Holiday Schedule.
2. In your CSV, add a column named **Holiday Schedule** and paste the **new Holiday Schedule ID** on each row. You can also remove any other ID field from the CSV to avoid confusion.
3. Go to [Dataloader.io](http://Dataloader.io) and login using your Production environment credentials.
4. Click **New Task**, then select **Import**.

  - Choose the **INSERT** operation.

5. Select **Holiday Dates** Object.
6. Upload your CSV.
7. Make sure the column headers in your CSV match the fields in which you want to push the data (including Holiday Schedule)
8. Click **Next**, then validate the information.
9. Click **Save** and **Run** the process.

You can then go back in Salesforce and refresh the new Holiday Schedule record; the updated Holiday Dates will be visible.

## Onboarding Wizard

The Onboarding Wizard can help you mass upload data for Setup Objects. You can easily download a blank CSV template from the Onboarding Wizard in order to upload Holiday Dates.

1. Go to the **Klient Config App** and select **Onboarding Wizard**.
2. Select the **Holidays** tab.
3. From there, it is possible to:

  1. Click **New**, then click **Upload CSV** to download a blank CSV template;
  2. Click **New** to create a new Holiday Schedule record;
  3. Select an existing Holiday Schedule to edit it;
  4. Upload the CSV file with combined Holiday Dates (as created in the previous steps) to add to the new Holiday Schedule.
