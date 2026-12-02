---
title: "Sync Klient Data with Sage Intacct"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000TXt3CAG"
keywords: "sage intacct sync, sync data to intacct, intacct field mapping, expense sync intacct, intacct record mapping, schedule intacct sync, objects synced intacct, invoice to intacct, project resource intacct employee, run intacct sync, what syncs to intacct"
---

# Sync Klient Data with Sage Intacct

> Find out how to connect Klient to your Sage Intacct account and streamline your invoicing process.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000TXt3CAG)*

---

-

If you manage your organization’s finances with **Sage Intacct**, Klient offers powerful integration capabilities that can help you keep your data up to date on both platforms. By connecting Klient to your Sage Intacct account, you can sync key information, thus reducing the need for error-prone manual data entry.

​

Our Sage Intacct integration allows you to sync records from the following Klient objects:

- Accounts
- Organizations
- Invoices
- Vendor Invoices
- Expenses
- Klient Projects
- Project Assignments
- Klient Tasks
- Task Assignments
- Project Resources

​

This article describes the specific Klient objects and fields that can sync with your Sage Intacct account, and how you can launch or schedle the process in your environment.

# Record Mapping

When you sync Klient with Sage Intacct, records are created or updated in Sage Intacct based on the data in your Klient account and your defined sync settings (see [Integration Hub: Configure the Sage Intacct Integration](https://krowsoftware.my.site.com/customer/s/article/Configure-the-Sage-Intacct-Integration) for more details).

​

The sections below detail which objects and fields are updated in Sage Intacct, and where the information is taken in Klient.

## Expenses

**Expense** records are sent to Sage Intacct when the status is updated to **Approved **and the following conditions are met:

- The **Sync Expense** setting is enabled in the **Integration Hub**.
- The **Expense** record has at least one related **Expense Line**.
- The **Intacct Expense Id** field of the Expense record is blank.

​

Sage Intacct expense records contain information from Klient objects and fields as described in the following table:

| Sage Intacct | Klient |  |  |
| --- | --- | --- | --- |
| Object | Field Name | Object | Field Name or Value |
| Expense Report | Employee ID | Expense > Project Resource | Intacct Employee Id |
| Expense Report | Employee Name | Expense | Project Resource |
| Expense Report | Date filed | Expense | Expense Report Date |
| Expense Report | Reason for Expense | Expense | Expense Description |
| Expense Report | Base Currency | - | USD |
| Expense Report | Currency | Expense | Currency |
| Expense | Expense Type | Expense Line | Expense Type |
| Expense | Amount | Expense Line | Pre-Tax Amount |
| Expense | Date | Expense Line | Expense Date |
| Expense | Memo | Expense Line | Expense Line Name |
| Expense | Paid For | - | Expense |

**Good to Know:**

- Expenses that already have a corresponding record in Sage Intacct cannot be updated via syncing.
- The amount of each Expense Line is routed to the Sage Intacct Account defined for its **Expense Type**. If the Expense Type field is blank, then the **Default Expense Type** defined in the **Integration Hub** is used as **Expense Type**.
- **Files** attached to Expense Lines in Klient are not synced with Sage Intacct.

​

## Invoices

**Invoice** records are sent to Sage Intacct when the status is updated to **Posted **and the following conditions are met:

- The **Sync Invoices** setting is enabled in the **Integration Hub**.
- A **Default Item Id** is specified in the **Integration Hub**.
- The **Invoice** record has at least one related **Invoice Item** of any type (Line Item, Expense Item, Fixed-Fee Item or Additional Item).
- An **Intacct Customer Id** is specified for the related **Account**.
- The **Intacct Invoice Id** field of the Invoice record is blank.

​

When an Invoice is created in Sage Intacct, the **Intacct Invoice Id** field is populated on the corresponding **Klient Invoice** record.

​

Sage Intacct **Invoice** and **Invoice Line Item** records contain information from Klient objects and fields as described in the following table:

​

| Sage Intacct AR Invoices | Klient |  |  |
| --- | --- | --- | --- |
| Object | Field Name | Object | Field Name or Value |
| Invoice | Customer ID | Invoice > Account | Intacct Customer Id |
| Invoice | Customer Name | Invoice | Account |
| Invoice | Invoice Date | Invoice | Invoice Date |
| Invoice | Due Date | Invoice | Invoice Date + 7 days |
| Invoice | Description | Invoice | Notes |
| Invoice | Base Currency | - | USD |
| Invoice | Currency | Invoice | Currency |
| Invoice Line Item | Account Number | Invoice Line Item | Account Number |
| ​ | ​ | Invoice Expense Item | ​ |
| ​ | ​ | Invoice Fixed-Fee Item | ​ |
| ​ | ​ | Invoice Additional Item | ​ |
| Invoice Line Item | Project | Invoice > Project | Intacct Project Id |
| Invoice Line Item | Location | Invoice Line Item > Organization | Accounting Company Id |
| ​ | ​ | Invoice Expense Item > Organization | ​ |
| ​ | ​ | Invoice Fixed-Fee Item > Organization | ​ |
| ​ | ​ | Invoice Additional Item > Organization | ​ |
| Invoice Line Item | Amount | Invoice Line Item | Amount |
| ​ | ​ | Invoice Expense Item | ​ |
| ​ | ​ | Invoice Fixed-Fee Item | ​ |
| ​ | ​ | Invoice Additional Item | ​ |
| Invoice Line Item | Description | Invoice Line Item | Timesheet Note |
| ​ | ​ | Invoice Expense Item | Expense |
| ​ | ​ | Invoice Fixed-Fee Item | Note |
| ​ | ​ | Invoice Additional Item | Notes |

An additional **Invoice Line Item** is also created on the Sage Intacct Invoice record to include the tax information:

| Sage Intacct | Klient |  |  |
| --- | --- | --- | --- |
| Object | Field Name | Object | Field Name or Value |
| Invoice Line Item | Account Number | Invoice | Account Number |
| Invoice Line Item | Location | Invoice > Organization | Accounting Company Id |
| Invoice Line Item | Amount | Invoice | Total Tax Amount |
| Invoice Line Item | Description | - | Total Tax |

**Good to Know:**

- Invoices that already have a corresponding record in Sage Intacct cannot be updated via syncing.

​

## Projects

New and updated **Klient Project** and their related **Project Assignments** are sent to Sage Intacct if the following conditions are met at the time of syncing:

- The **Sync Projects **setting is enabled in the Integration Hub.

  - ***Note:** If the **Sync Project Assignments** setting is disabled, the Project Assignment fields below will not sync to Sage Intacct.*

- For new projects to be created in Sage Intacct:

  - The **Intacct Project Id** field is empty.
  - The **Send to Intacct** field is checked on the Klient Project record.

- For existing projects to be updated in Sage Intacct:

  - The **Intacct Project Id** field contains a valid Intacct Project Id.
  - The **Update Accounting System Data** field is checked on the **Klient Project** record. Note that you don’t need to check this field manually. Klient automatically checks the field **Update Accounting System Data** when the value of a synced field changes and unchecks **Update Accounting System Data** once the project data has been sent to Sage Intacct.

​

Sage Intacct **Project** and **Project Resource** records contain information from Klient objects and fields as described in the following table:

| Sage Intacct <br>​ | Klient <br>​ |  |  |
| --- | --- | --- | --- |
| Object | Field Name | Object | Field Name or Value |
| Project | Name | Klient Project | Project Name |
| Project | Customer | Klient Project > Account | Intacct Customer Id |
| Project | Description | Klient Project | Description |
| Project | Currency | Klient Project | Currency |
| Project | Category | - | Contract |
| Project | Billing Type | - | Time and material |
| Project | Project Status | Klient Project | Project Status *(see note below)* |
| Project | Status | Klient Project | Archived *(Checkbox)* |
| Project | Begin Date | Klient Project | Project Start Date |
| Project | End Date | Klient Project | Project End Date |
| Project | Customer ID | Klient Project > Account | Intacct Customer Id |
| Project | Actual Amount | Klient Project | Billable Amount |
| Project | Projected Billing Amount | Klient Project | Expected Revenue |
| Project | Estimated Duration | Klient Project | Estimated Hours |
| Project | Department | Klient Project | Department |
| Project | Class | Klient Project | Practice |
| Project | Location | Klient Project | Location |
| Project | Calculated Percent Completed | Klient Project | % Complete |
| Project | Billable Employee Expenses | Klient Project | Billable |
| Project | Billable AP and PO | Klient Project | Billable |
| Project | Project Manager | Klient Project > Owner | Intacct Employee Id |
| Project Resource | Start Date | Project Assignment | Start Date |
| Project Resource | Description | Project Assignment | [Project Assignment Name] + "as" + [Role] |
| Project Resource | Employee | Project Assignment > Project Resource | Intacct Employee Id |
| Project Resource | Billing Rate | Project Assignment | Bill Rate |
| Project Resource | Item | Project Assignment | Item Id |

**Good to Know:**

- If the Klient Project’s Status is **Not Started**, the Status will be set to **On Hold** in Sage Intacct. If the Status is **Complete** in Klient, it will be set to **Completed** in Sage Intacct. For any other value, the status will be synced as is and thus must match in both systems.
- If the Klient Project’s **Location** field is blank, the related Organization’s **Accounting Company Id** is used as **Location**. If this field is also blank, then the **Defaut Intacct Company Id** defined in the **Integration Hub** settings is used.

​

When a Project is created in Sage Intacct, the following fields are populated or updated on the corresponding Klient Project record:

- **Sync Result:** A message indicating the result of the sync and if any error occurred.
- **Intacct Project Id:** The Id of the corresponding Project record in Sage Intacct.

  - If this field is already populated, the system will edit the corresponding Project in Sage Intacct instead of creating a new one.

- **Parent Intacct Project Id:** The Id of the parent project record in Sage Intacct, if any.
- **Intacct Record Number:** The number of the corresponding Project record in Sage Intacct.

​

If **Project Assignments** are configured to sync, the **Intacct Resource Id** field of all related Project Assignments is also populated with the Id of the corresponding Sage Intacct Project Resource record.

​

If the new or updated project’s related **Account** does not already exist as a **Customer** in Sage Intacct, a new record will be created as well, using information from Klient objects and fields as described in the following table:

| Sage Intacct | Klient |  |  |
| --- | --- | --- | --- |
| Object | Field Name | Object | Field Name or Value |
| Customer | Customer Name | Account | Account Name |
| Customer | Print As | Account | Account Name |
| Customer | Contact Name | Account > Contact | Name |
| Customer | Statement and invoice delivery | - | Print |

The new Customer Id will also be inserted in the **Intacct Customer Id** field of the corresponding **Account** record in Klient.

​

### Customer Creation Error

You may encounter the following error while syncing an **Account** with Sage Intacct:

​

> `Another Customer with Entity 'XXXXXXX' already exists.`

​

This can happen if you reach the limit of the numeric sequence defined for Customer creation in Sage Intacct. In this case, the system no longer increments the sequence and attempts to create a new Customer record using the ID of a record that already exists.

​

Here is how you can fix this error:

- In your **Sage Intacct** account, navigate to **Applications > Company > Setup > Document sequences**.
- Locate **Customer** in the list and click **Edit**.
- Edit the **Numeric sequence length** and the **Primary sequence maximum**, as needed.
- Click **Save**.

Once this fix is applied, you can try to create sync the account again.

## Project Resources

New and updated **Project Resource** records will be sent to Sage Intacct as **Employees** if the following conditions are met at the time of syncing:

- The **Sync Resources** custom setting is enabled.
- The **Intacct Employee Id** field is empty OR the **Update Accounting System Data** field is checked on the **Project Resource** record.

​

Sage Intacct **Employee** records contain information from Klient objects and fields as described in the following table:

| Sage Intacct | Klient​ |  |  |
| --- | --- | --- | --- |
| Object | Field Name | Object | Field Name or Value |
| Employee | First Name | Project Resource > User | Name |
| Employee | Last Name | Project Resource > User | Name |
| Employee | Status | Project Resource | Active |
| Employee | Employee Type | - | Contractor |
| Employee | Title | Project Resource | Project Role |
| Employee | Contact Name | Project Resource > User | Name |
| Employee | Location | Project Resource > Organization | Accounting Company Id |

**Good to Know:**

- If the related Organization’s **Accounting Company Id** field is blank, then the **Defaut Intacct Company Id** defined in the Integration Hub settings is used as **Location**.
- If the Project Resource record is not related to a User, the first word of the **Name** field is used at **First Name** in Sage Intacct, and the last word is used as **Last Name**.

​

When an Employee is created in Sage Intacct, a **Contact** record is also created using information from the Klient User associated with the Project Resource.

​

The following fields are also populated on the corresponding **Project Resource** record:

- **Intacct Employee Id:** The Id of the corresponding Employee record in Sage Intacct.

  - If this field is already populated, the system will edit the corresponding Employee in Sage Intacct instead of creating a new one.

- **Intacct Contact Name:** The **Contact Name** of the corresponding Employee record in Sage Intacct.

​

## Tasks

New and updated **Klient Task** records and their related **Task Assignments** will be sent to Sage Intacct if the following conditions are met at the time of syncing:

- The **Sync Tasks** custom setting is enabled.

  - ***Note:** If the **Sync Task Assignments** setting is disabled, the Task Assignment fields below will not sync to Sage Intacct.*

- The **Intacct Task Id** field is empty OR the **Update Accounting System Data** field is checked on the **Klient Task** record.
- The **Send to Intacct** field is checked on the related Klient Project record.

​

Sage Intacct **Task** and **Task Resource** records contain information from Klient objects and fields as described in the following table:

| Sage Intacct <br>​ | Klient <br>​ |  |  |
| --- | --- | --- | --- |
| Object | Field Name | Object | Field Name or Value |
| Task | Name | Klient Task | Task Name |
| Task | Parent Task Name | Klient Task | Parent Task |
| Task | Parent Task ID | Klient Task > Parent Task | Intacct Task Id |
| Task | Project ID | Klient Task > Klient Project | Intacct Project Id |
| Task | Planned Begin Date | Klient Task | Start Date |
| Task | Planned End Date | Klient Task | Due Date |
| Task | Estimated Duration | Klient Task | Duration |
| Task | Estimated Hours | Klient Task | Scheduled Hours |
| Task | Calculated Percent Completed | Klient Task | % Complete |
| Task | Description | Klient Task | Description |
| Task | Milestone | Klient Task | Milestone |
| Task | Billable | Klient Task | Billable |
| Task | Priority | Klient Task | Priority:<br>Low = 3<br>Normal = 2<br>High = 1 |
| Task | Task Status | Klient Task | Status |
| Task | Item ID | Klient Task | Item Id |
| Task | Class | Klient Task | Class |
| Task | Utilized | Klient Task | Intacct Utilized? |
| Task Resource | Task ID | Task Assignment > Klient Task | Intacct Task Id |
| Task Resource | Employee | Task Assignment > Project Resource | Intacct Employee Id |
| Task Resource | Estimated Hours | Task Assignment | Total Schedule Hours |
| Task Resource | Billing Rate | Task Assignment | Bill Rate |

When a Task is created in Sage Intacct, the following fields are populated or updated on the corresponding Klient Task record:

- **Sync Result:** A message indicating the result of the sync and if any error occurred.
- **Intacct Task Id:** The Id of the corresponding Task record in Sage Intacct.
- **Item Id:** The Id of the related Item record in Sage Intacct.
- **Class:** The Id of the related Class record in Sage Intacct.

​

If **Task Assignments** are configured to sync, the **Intacct Resource Id** field of all related Task Assignments is also populated with the Id of the corresponding Sage Intacct **Task Resource** record.

​

# Related Articles

[Configure the Sage Intacct Integration](https://krowsoftware.my.site.com/customer/s/article/Configure-the-Sage-Intacct-Integration)
