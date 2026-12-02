---
title: "How do I import Time Entries from another system?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKJ6CAO"
keywords: "import time entries, migrate timesheets, load timesheet splits, data loader time, bulk import hours, import historical time, exclude from calculation import, disable timesheet rollup import, import time from another system, timesheet data migration, import timesheet details, timesheet detail import fields, map total billable hours, total cost amount import, total bill amount import, roll-up summary import"
---

# How do I import Time Entries from another system?

> You can import time entries from another system by importing either **Timesheet Splits** or **Timesheet Details**. While **Timesheet Splits** created within the Klient interface are linked to both a Timesheet Detail reco

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKJ6CAO)*

---

## Question

How can I import time entries in Klient?

## Answer

You can import time entries from another system by importing either **Timesheet Splits** or **Timesheet Details**.

While **Timesheet Splits** created within the Klient interface are linked to both a Timesheet Detail record and a Timesheet record, you do not need these parent records when importing time entries. When Timesheet Splits are imported, Klient automatically creates the related Timesheet records.

> **Note:** Users have reported that some import services, such as Dataloader.io may return an error mentioning that the parent Timesheet record is required for Timesheet Splits to be imported. You should be able to import Timesheet Splits while not specifying any parent Timesheet record when using **Salesforce Data Loader**.

Timesheet Detail records will not be created when importing Timesheet Splits. This means that imported Timesheet Splits will not be visible on My Timesheet tab. All the numbers will be there, but My Timesheet won't display any information. If you were to import Timesheet Details, though, Klient would automatically create both the individual Timesheet Splits and the parent Timesheet record, and the imported time entries would be visible on My Timesheets tab. Timesheet Details are week-long representations of time entries showing a number of hours for each of the 7 days of a given week (Monday hours, Tuesday hours, etc.). They are, therefore, usually more complex to assemble when preparing an import and most customers prefer to simply import Timesheet Splits.

To import Timesheet Splits:

1. Before the import, disable the **Timesheet Rollups** trigger.

  - This means import should ideally happen outside of business hours and/or when you don't expect users to be logging time
  - Setup > Custom Settings > Klient Trigger Settings > Manage > **Disable Timesheet Rollup** = TRUE

2. In your import file, make sure to have a column for field **Exclude from Calculation** and set its value to **TRUE** for all rows.
3. When you are done, don't forget to re-enable the Timesheet Rollups trigger.
4. Run Klient Utility** Recalculate hours On Projects and Tasks**.

The following fields are the minimum requirements to have in your import file when importing Timesheet Splits:

- Klient Project Id
- Project Resource Id
- Date
- Hours
- Exclude from calculation

Additional fields found on the Timesheet Split records can also be imported, such as **Role**, **Comments** or **Bill Rate**. If you are running Time & Expense projects and the imported time entries have already been invoiced, you may want to also set the **Invoiced** field to **TRUE** to ensure the time entries aren't added to new invoices generated in Klient.

**Additional notes:**

- Project Resources must be assigned to the projects for which you are importing Timesheet Splits.
- If the resource has more than one Project Assignment on the project, the Role ID must also be specified on the Timesheet Splits import file.
- If the Project Resource of only one row in the file cannot be resolved, the whole import may fail. The error for resources that aren't found isn't always the most explicit. In case of import errors, verify that all project resource IDs are accurate.
- Imported Timesheet Splits where **Exclude from Calculation** was initially set to **TRUE** will be included in rollups, as expected, if additional time is entered or modified.
- Timesheet Split records cannot be imported as **Approved** time entries, because the approval status of Timesheet Splits is driven by the related Timesheet record. You will need to export and update the auto-created parent Timesheet record's Approval Status in order to mark imported Timesheet Splits as approved, as needed.

**To import Timesheet Details:**

Each Timesheet Detail is one line of a weekly timesheet. Include these columns in your import file:

- **Project Resource**
- **Klient Project**
- **Klient Task**
- **Week Start Date** and **Week End Date**
- The hours for each day: **Sun**, **Mon**, **Tue**, **Wed**, **Thu**, **Fri**, **Sat**
- **Billable**
- **Project Role**, if the resource has more than one role on the project

Leave the **Timesheet** field empty. Klient creates the parent Timesheet for each resource and week, and one Timesheet Split for each day with hours. If the Week End Date is missing, the import fails with the error *Required Fields are missing: [Krow__Timesheet__c]*.

You don’t need to import **Total Billable Hours**, **Total Cost Amount** or **Total Bill Amount**. These are totals on the parent Timesheet that add up its Timesheet Splits, and they fill in automatically once the import is done. They cannot be imported.

> **Warning:** Klient sets the **Bill Rate** and **Cost Rate** on each imported line itself, from the Task Rate or the resource’s Project Assignment. Any rate in your import file is replaced. If your historical rates are different, set them up on the Project Assignment before importing. An Assignment Rate with an effective date lets older weeks keep the older rate.

As a best practice, remember to perform a full export of your Klient objects before mass importing or mass updating any record. Refer to the [Export Data Trailhead module](https://trailhead.salesforce.com/fr/content/learn/modules/lex_implementation_data_management/lex_implementation_data_export) for detailed instructions.
