---
title: "Prepayments - Feature Reference"
type: "Feature Reference"
feature: "Prepayments"
category: "Billing & Financials"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009L8TKAU"
keywords: "prepayment, advance payment, deposit, upfront payment, prepaid amount, retainer credit, collect payment before work, apply a prepayment to an invoice, prepayment balance credit debit, create prepayment quick action, deposit against a project, prepaid credit"
---

# Prepayments - Feature Reference

> Comprehensive reference for Prepayments in Klient PSA. Covers creation, balance tracking, invoice application, delete protection, Flow automation, and admin configuration.

*Feature Reference · [Prepayments](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009L8TKAU)*

---

Feature Reference

# Prepayments

Comprehensive documentation for all Prepayments capabilities organized by category. Covers creating prepayments from projects, tracking balances, applying credits to invoices, delete protection, Flow-invocable automation, and admin configuration.

Creating a Prepayment

[1.1 Create Prepayment Quick Action](#feature-1-1) [1.2 Expected Revenue](#feature-1-2) [1.3 Prepayment % Field](#feature-1-3) [1.4 Prepayment $ Field](#feature-1-4) [1.5 % Applied to Each Invoice](#feature-1-5) [1.6 Multi-Currency Support](#feature-1-6) [1.7 Auto-Generated Prepayment Name](#feature-1-7) [1.8 Project Billing & Billing Line Auto-Creation](#feature-1-8)

Prepayment Record & Tracking

[2.1 Prepayment Record Layout](#feature-2-1) [2.2 Credit / Debit / Balance Amounts](#feature-2-2) [2.3 Date Fields](#feature-2-3) [2.4 Related Lists](#feature-2-4) [2.5 Update Balance Quick Action](#feature-2-5)

Applying Prepayment to Invoice

[3.1 Apply Prepayment Quick Action](#feature-3-1) [3.2 Select Prepayment](#feature-3-2) [3.3 Prepayment Amount to Apply](#feature-3-3) [3.4 Remaining Invoice Amount](#feature-3-4) [3.5 Invoice Additional Item Creation](#feature-3-5) [3.6 Balance Auto-Update](#feature-3-6)

Delete Protection & Validation

[4.1 Delete Prevention for Invoiced Prepayments](#feature-4-1) [4.2 Error Message](#feature-4-2) [4.3 Permission Validation on Creation](#feature-4-3)

Automation & Integration

[5.1 createPrepaymentAPI](#feature-5-1) [5.2 Input Parameters](#feature-5-2) [5.3 Output](#feature-5-3)

Configuration (Admin)

[6.1 Permission Sets](#feature-6-1) [6.2 Apply Prepayment Button](#feature-6-2) [6.3 Prepayment Component on Project](#feature-6-3)

---

## 1. Creating a Prepayment

### 1.1 Create Prepayment Quick Action

Launch prepayment creation directly from a Project record using the **Create Prepayment** quick action button.

#### What it does

Opens the `createPrepaymentAction` LWC component as a quick action on the Krow__Project__c record page. The component pre-populates project details and lets the user define prepayment percentage or dollar amount.

#### Who it's for

Project Managers and Finance Teams who need to collect advance payments before project work begins.

#### Why use it

Eliminates manual record creation and ensures the prepayment is correctly linked to the project, account, and billing records from the start.

![The Create Prepayment quick action dialog on a Project record displaying expected revenue, percentage, dollar amount, and currency fields](https://klient.com/wp-content/uploads/2026/07/prepayments-r1-create-prepayment-fields-scaled.png)

#### How to Use It

1. Navigate to the **Krow__Project__c** record page for the desired project.
2. Click the **Create Prepayment** quick action button in the page header.
3. The dialog opens showing the project's **Expected Revenue** (read-only) and fields for percentage, dollar amount, invoice application percentage, and currency.
4. Fill in either the **Prepayment %** or **Prepayment $** field (the other auto-calculates).
5. Click **Save** to create the prepayment record along with its associated Project Billing and Billing Line records.

#### Tips

- The quick action is only available on the **Krow__Project__c** record page layout.
- The user must have the appropriate Klient PSA permission set assigned to access this action.

### 1.2 Expected Revenue

A read-only field sourced from the parent project that serves as the basis for prepayment calculations.

#### What it does

Displays the **Expected Revenue** value from the `Krow__Project__c` record. This value is used as the denominator when calculating prepayment percentage and as the reference for dollar-amount conversions.

#### Who it's for

Project Managers and Finance Teams reviewing prepayment amounts relative to total project value.

#### Why use it

Provides immediate context for how much of the total project value the prepayment represents, enabling informed financial decisions.

#### How to Use It

1. When the **Create Prepayment** dialog opens, the **Expected Revenue** field is displayed at the top as a read-only value.
2. This value is pulled directly from the project record and cannot be edited within the prepayment creation dialog.
3. If the expected revenue is incorrect, close the dialog and update it on the project record first.

#### Tips

- Ensure the project's expected revenue is set before creating a prepayment, as it drives percentage calculations.

### 1.3 Prepayment % Field

Enter a percentage of expected revenue to auto-calculate the dollar amount for the prepayment.

#### What it does

Maps to `Krow__Prepayment__c.Krow__Prepayment_Percent__c`. When entered, the system multiplies the percentage by the expected revenue to compute the dollar amount automatically.

#### Who it's for

Finance Teams and Project Managers who define prepayments as a percentage of project value.

#### Why use it

Speeds up data entry and reduces errors by automatically computing the dollar value from a percentage.

#### How to Use It

1. In the **Create Prepayment** dialog, enter a value in the **Prepayment %** field (e.g., `25` for 25%).
2. The **Prepayment $** field auto-populates with the calculated dollar amount.
3. You may adjust the dollar amount afterward; the percentage will recalculate accordingly.

#### Tips

- The percentage and dollar fields are linked bidirectionally: editing one recalculates the other.
- This field is stored on the `Krow__Prepayment__c` record for reference after creation.

### 1.4 Prepayment $ Field

Enter a specific dollar amount to auto-calculate the corresponding percentage of expected revenue.

#### What it does

Accepts a currency value for the prepayment. The system divides this amount by the expected revenue to compute the percentage. This value becomes the `Krow__Prepayment__c.Krow__Debit_Amount__c` (the initial debit to the prepayment balance).

#### Who it's for

Finance Teams who have a fixed dollar amount for the prepayment rather than a percentage.

#### Why use it

Allows direct entry of a known dollar amount while still recording the equivalent percentage for reporting purposes.

#### How to Use It

1. In the **Create Prepayment** dialog, enter the desired amount in the **Prepayment $** field.
2. The **Prepayment %** field auto-populates with the calculated percentage of expected revenue.

#### Tips

- The dollar amount sets the initial **Debit Amount** on the prepayment record.
- The **Balance Amount** starts equal to the Debit Amount since no credits have been applied yet.

### 1.5 % Applied to Each Invoice

Set a default percentage that will be suggested when applying this prepayment to future invoices.

#### What it does

Maps to `Krow__Prepayment__c.Krow__Applied_To_Each_Invoice__c`. This value serves as the default suggestion when the **Apply Prepayment** action is used on an invoice, pre-calculating how much of the invoice subtotal should be covered by the prepayment.

#### Who it's for

Finance Teams who apply prepayments incrementally across multiple invoices.

#### Why use it

Streamlines the invoice application workflow by pre-filling the suggested amount, reducing repetitive data entry across multiple invoices.

#### How to Use It

1. In the **Create Prepayment** dialog, enter a value in the **% Applied to Each Invoice** field (e.g., `10` for 10%).
2. This percentage is saved on the prepayment record and used as the default when applying the prepayment to invoices later.
3. The suggested amount can always be overridden during the application step.

#### Tips

- This field is optional. If left blank, the user must manually enter the amount each time they apply the prepayment to an invoice.

### 1.6 Multi-Currency Support

Select the currency for the prepayment from the supported currency picklist.

#### What it does

Maps to `Krow__Prepayment__c.Krow__Currency__c`, a picklist field supporting **CAD**, **USD**, **EUR**, and **GBP**. The selected currency applies to all monetary values on the prepayment record.

#### Who it's for

Organizations operating in multiple currencies who need prepayments denominated in a specific currency.

#### Why use it

Ensures prepayment amounts are tracked in the correct currency, maintaining consistency with project billing and invoicing.

#### How to Use It

1. In the **Create Prepayment** dialog, select the desired currency from the **Currency** picklist.
2. Available values are: **CAD**, **USD**, **EUR**, **GBP**.
3. The currency cannot be changed after the prepayment is created.

#### Tips

- The currency selection should match the project's billing currency to avoid discrepancies.
- The selected currency is included in the auto-generated prepayment name.

### 1.7 Auto-Generated Prepayment Name

The system automatically generates a descriptive name for the prepayment record.

#### What it does

Constructs the prepayment record name using the format: `[ProjectName] [Percent]% Prepayment [Currency] [Amount]`. For example: "Acme Website Redesign 25% Prepayment USD 50000". Note: the field label in the UI reads "Prepaymemnt Name" (this is the actual label in the system).

#### Who it's for

All users who view prepayment records in list views, reports, or related lists.

#### Why use it

Provides an immediately recognizable name that conveys the project, percentage, currency, and amount at a glance, without requiring users to open the record.

#### How to Use It

1. The name is generated automatically when you save the prepayment. No manual input is required.
2. The name updates to reflect the values entered for project name, percentage, currency, and dollar amount.

#### Tips

- The name format is: `[ProjectName] [Percent]% Prepayment [Currency] [Amount]`.
- The field label in the UI is "Prepaymemnt Name" (note the typo; this is the actual label in the source code).

### 1.8 Project Billing & Billing Line Auto-Creation

Creating a prepayment automatically generates the associated Project Billing and Billing Line records.

#### What it does

When a prepayment is saved, the system automatically creates a `Krow__Project_Billing__c` record and its child `Krow__Project_Billing_Line__c` record. The billing line is linked to the prepayment via `Krow__Project_Billing_Line__c.Krow__Applying_to_Prepayment__c` and flagged with `Krow__Is_Prepayment__c = true`.

#### Who it's for

Finance Teams and Admins who manage billing workflows and need prepayments integrated into the standard billing pipeline.

#### Why use it

Ensures prepayments are fully integrated into the billing process from creation, maintaining data consistency and enabling downstream invoicing.

#### How to Use It

1. Complete the **Create Prepayment** dialog and click **Save**.
2. The system creates the prepayment record, a **Project Billing** record, and a **Project Billing Line** record automatically.
3. The Project Billing Line appears in the prepayment's **Project Billing Lines** related list.

#### Tips

- The auto-created billing line has `Krow__Is_Prepayment__c` set to `true`, distinguishing it from standard billing lines.
- Do not delete the auto-created billing records manually, as they are required for prepayment tracking.

---

## 2. Prepayment Record & Tracking

### 2.1 Prepayment Record Layout

The prepayment record stores all details about the advance payment including linked account, project, dates, amounts, and notes.

#### What it does

The `Krow__Prepayment__c` record layout displays key fields: **Account** (`Krow__Account__c`), **Initial Project** (`Krow__Initial_Project__c`), date fields, monetary amounts (Debit, Credit, Balance), currency, percentage fields, and a **Note** field (`Krow__Note__c`).

#### Who it's for

Finance Teams, Project Managers, and Admins who need to review or audit prepayment details.

#### Why use it

Provides a single-record view of all prepayment information, enabling quick review of balances, dates, and related project context.

![Klient PSA Prepayment record page showing Balance, Credit and Debit Amounts, the Details panel, and related lists for invoice fixed-fee items, project billing lines, and invoice additional items](https://klient.com/wp-content/uploads/2026/07/prepayments-f1-create-prepayment-action-scaled.png)

#### Key Fields

| Field Label | API Name | Description |
| --- | --- | --- |
| Account | `Krow__Account__c` | Lookup to the Account receiving the prepayment |
| Initial Project | `Krow__Initial_Project__c` | Lookup to the originating Krow__Project__c record |
| Currency | `Krow__Currency__c` | Picklist: CAD, USD, EUR, GBP |
| Prepayment Percent | `Krow__Prepayment_Percent__c` | Percentage of expected revenue |
| % Applied to Each Invoice | `Krow__Applied_To_Each_Invoice__c` | Default percentage for invoice application |
| Note | `Krow__Note__c` | Free-text note field for additional context |

### 2.2 Credit Amount / Debit Amount / Balance Amount

Three monetary fields that track prepayment funds: what was received, what was applied, and what remains.

#### What it does

**Debit Amount** (`Krow__Debit_Amount__c`) records the total prepayment received. **Credit Amount** (`Krow__Credit_Amount__c`) tracks the total applied to invoices (stored as a negative value). **Balance Amount** (`Krow__Balance_Amount__c`) is a formula field: `Debit + Credit`, showing the remaining available balance.

#### Who it's for

Finance Teams tracking how much of each prepayment has been consumed and how much remains available.

#### Why use it

Provides real-time visibility into prepayment utilization without manual calculation, ensuring accurate financial tracking.

#### How to Use It

1. The **Debit Amount** is set during prepayment creation (equal to the Prepayment $ value).
2. The **Credit Amount** decreases (becomes more negative) each time the prepayment is applied to an invoice.
3. The **Balance Amount** automatically reflects the remaining funds: `Debit Amount + Credit Amount`.

#### Tips

- Balance Amount is a formula field and cannot be edited directly.
- A Balance Amount of `0` indicates the prepayment has been fully consumed.
- Credit Amount is stored as a negative number (e.g., -5000 means $5,000 has been applied to invoices).

### 2.3 Date Fields

Track key dates in the prepayment lifecycle: when received, when cleared, and when due.

#### What it does

Three date fields on `Krow__Prepayment__c`: **Date Received** (`Krow__Date_Received__c`), **Date Bank Cleared** (`Krow__Date_Bank_Cleared__c`), and **Due Date** (`Krow__Due_Date__c`). These fields support financial tracking and reporting workflows.

#### Who it's for

Finance Teams managing payment timelines and cash flow reporting.

#### Why use it

Enables accurate tracking of payment milestones for auditing, cash flow forecasting, and accounts receivable management.

#### How to Use It

1. Navigate to the **Krow__Prepayment__c** record.
2. Enter or update the **Date Received**, **Date Bank Cleared**, and **Due Date** fields as applicable.
3. These fields are optional and can be updated at any time during the prepayment lifecycle.

### 2.4 Related Lists

The prepayment record includes three related lists that show all associated billing and invoice transactions.

#### What it does

Displays three related lists on the prepayment record: **Invoice Fixed-Fee Items** (Debit side, linked via `Krow__Invoice_Fixed_Fee_Item__c.Krow__Applying_to_Prepayment__c`), **Project Billing Lines** (Input, linked via `Krow__Project_Billing_Line__c.Krow__Applying_to_Prepayment__c`), and **Invoice Additional Items** (Credit side, linked via `Krow__Invoice_Additional_Item__c.Krow__Applying_to_Prepayment__c`).

#### Who it's for

Finance Teams and Auditors who need to trace every transaction that debits or credits the prepayment.

#### Why use it

Provides a complete audit trail of all billing and invoice items linked to the prepayment, ensuring full traceability.

#### Related List Details

| Related List | Object | Lookup Field | Purpose |
| --- | --- | --- | --- |
| Invoice Fixed-Fee Items | `Krow__Invoice_Fixed_Fee_Item__c` | `Krow__Applying_to_Prepayment__c` | Debit: shows the invoiced prepayment line item |
| Project Billing Lines | `Krow__Project_Billing_Line__c` | `Krow__Applying_to_Prepayment__c` | Input: shows the billing line created with the prepayment |
| Invoice Additional Items | `Krow__Invoice_Additional_Item__c` | `Krow__Applying_to_Prepayment__c` | Credit: shows amounts applied to invoices |

#### Tips

- Invoice Fixed-Fee Items with `Krow__Is_Prepayment__c = true` represent the original prepayment invoice.
- Invoice Additional Items with `Krow__From_Prepayment__c = true` represent credits applied from the prepayment to other invoices.

### 2.5 Update Balance Quick Action

Manually recalculate and refresh the prepayment balance using the Update Balance quick action.

#### What it does

The `updatePrepaymentBalance` LWC component provides a quick action on the prepayment record page that recalculates the Credit Amount and Balance Amount based on all linked Invoice Additional Items.

#### Who it's for

Finance Teams and Admins who need to ensure prepayment balances are accurate after manual adjustments or data corrections.

#### Why use it

Provides a manual recalculation option in case balances become out of sync due to manual edits or data imports.

#### How to Use It

1. Navigate to the **Krow__Prepayment__c** record page.
2. Click the **Update Balance** quick action button.
3. The system recalculates the **Credit Amount** and **Balance Amount** based on all related Invoice Additional Items.
4. The record refreshes to display the updated values.

#### Tips

- Use this action if you suspect the balance is out of sync after manual data changes.
- Under normal usage, the balance updates automatically when prepayments are applied to invoices.

---

## 3. Applying Prepayment to Invoice

### 3.1 Apply Prepayment Quick Action

Apply a prepayment credit to an invoice directly from the Invoice record page.

#### What it does

The `applyPrepaymentOnInvoice` LWC component provides a quick action on the `Krow__Invoice__c` record page. It walks the user through selecting a prepayment and specifying the amount to apply as a credit to the invoice.

#### Who it's for

Finance Teams applying prepayment credits to invoices during billing cycles.

#### Why use it

Provides a guided two-step workflow that validates amounts against both the invoice subtotal and the prepayment balance, preventing over-application.

#### How to Use It

1. Navigate to the **Krow__Invoice__c** record page.
2. Click the **Apply Prepayment** button.
3. Follow the two-step wizard to select a prepayment and specify the amount (see sub-features 3.2 and 3.3).

### 3.2 Step 1: Select Prepayment

Choose which prepayment to apply from a dropdown of available prepayments for the account.

#### What it does

Displays a dropdown list of all `Krow__Prepayment__c` records associated with the invoice's Account that have a remaining balance greater than zero. Only prepayments with available funds are shown.

#### Who it's for

Finance Teams selecting which prepayment to draw from when an account has multiple active prepayments.

#### Why use it

Filters prepayments to show only those with available balance for the correct account, preventing selection errors.

#### How to Use It

1. In Step 1 of the **Apply Prepayment** wizard, a dropdown appears listing all prepayments with a positive balance for the invoice's account.
2. Select the desired prepayment from the dropdown.
3. Click **Next** to proceed to Step 2.

#### Tips

- If no prepayments appear, verify that the account has prepayments with remaining balances.
- Prepayments with a zero balance are excluded from the dropdown.

### 3.3 Step 2: Prepayment Amount to Apply

Specify how much of the prepayment to apply to the current invoice.

#### What it does

Displays an editable amount field pre-populated based on the prepayment's `Krow__Applied_To_Each_Invoice__c` percentage (if set). The amount is validated to ensure it does not exceed either the invoice subtotal or the prepayment's remaining balance.

#### Who it's for

Finance Teams controlling exactly how much prepayment credit to apply to each invoice.

#### Why use it

Provides a controlled, validated input with automatic defaults, reducing errors and ensuring the prepayment is not over-applied.

#### How to Use It

1. In Step 2, the **Prepayment Amount to Apply** field appears, pre-filled if the prepayment has a default invoice application percentage.
2. Adjust the amount as needed.
3. The system validates that the amount does not exceed the invoice subtotal or the prepayment balance.
4. Click **Apply** to complete the application.

#### Tips

- If validation fails, the system displays an error message indicating whether the amount exceeds the invoice subtotal or the prepayment balance.

### 3.4 Remaining Invoice Amount

A read-only display showing the invoice total after the prepayment credit is applied.

#### What it does

Automatically calculates and displays the remaining invoice amount after deducting the prepayment amount to apply. This value updates in real time as the user adjusts the application amount.

#### Who it's for

Finance Teams who need to see the net invoice amount before confirming the prepayment application.

#### Why use it

Provides immediate feedback on the impact of the prepayment credit, helping users make informed decisions before committing.

#### How to Use It

1. In Step 2 of the **Apply Prepayment** wizard, the **Remaining Invoice Amount** is displayed as a read-only calculated value.
2. As you change the **Prepayment Amount to Apply**, the remaining amount updates automatically.

### 3.5 Invoice Additional Item Creation

When a prepayment is applied, the system creates an Invoice Additional Item as a negative credit line.

#### What it does

Creates a `Krow__Invoice_Additional_Item__c` record linked to the invoice. The amount is stored as a negative value (credit), and the record is flagged with `Krow__From_Prepayment__c = true` and linked to the prepayment via `Krow__Applying_to_Prepayment__c`.

#### Who it's for

Finance Teams and Auditors who need to trace prepayment credits on invoices.

#### Why use it

Automatically creates the proper credit line item on the invoice, maintaining a clean audit trail and correct invoice totals.

#### How to Use It

1. After clicking **Apply** in the wizard, the system automatically creates the Invoice Additional Item.
2. The new item appears in the invoice's **Invoice Additional Items** related list as a negative (credit) line.
3. It also appears in the prepayment's **Invoice Additional Items** related list.

#### Tips

- The `Krow__From_Prepayment__c` flag distinguishes prepayment credits from other additional items.
- Do not manually delete these records, as it will cause the prepayment balance to become out of sync. Use the **Update Balance** action if corrections are needed.

### 3.6 Balance Auto-Update After Application

The prepayment balance updates automatically after each application to an invoice.

#### What it does

After a prepayment is applied to an invoice, the system updates the `Krow__Credit_Amount__c` field on the prepayment by adding the applied amount as a negative value. The `Krow__Balance_Amount__c` formula field recalculates accordingly.

#### Who it's for

Finance Teams monitoring prepayment consumption across invoices.

#### Why use it

Eliminates manual balance tracking by automatically updating the remaining balance each time a credit is applied.

#### How to Use It

1. After successfully applying a prepayment to an invoice, navigate back to the **Krow__Prepayment__c** record.
2. The **Credit Amount** and **Balance Amount** fields reflect the updated values.

#### Tips

- If the balance appears incorrect, use the **Update Balance** quick action (see 2.5) to force a recalculation.

---

## 4. Delete Protection & Validation

### 4.1 Delete Prevention for Invoiced Prepayments

Prepayments that have been invoiced or have depleted invoice credits cannot be deleted.

#### What it does

A Visualforce page override (controlled by `KlientPreventPrepaymentDeleteCtrl`) intercepts the delete action on `Krow__Prepayment__c`. It checks whether the prepayment has associated invoice records. If so, the delete is blocked and an error message is displayed.

#### Who it's for

All users with delete permissions on prepayment records, ensuring data integrity.

#### Why use it

Prevents accidental deletion of prepayments that have been invoiced or applied to invoices, protecting financial data integrity.

#### How to Use It

1. When a user attempts to delete a `Krow__Prepayment__c` record, the system checks for associated invoice records.
2. If the prepayment has been invoiced or has invoice credits applied, the delete is blocked.
3. The user is shown an error message explaining why the deletion cannot proceed.

#### Tips

- To remove an invoiced prepayment, the related invoice and credit records must be addressed first.
- This protection is implemented via a Visualforce page override, not a validation rule.

### 4.2 Error Message

The specific error message displayed when delete prevention is triggered.

#### What it does

Displays the message: **"You already Invoiced this prepayment and/or depleted invoices from this prepayment. You cannot delete this prepayment."** This informs the user exactly why the deletion was blocked.

#### Who it's for

Users who encounter the delete prevention and need to understand the reason.

#### Why use it

Provides a clear, actionable message so users understand the constraint and can take appropriate corrective action.

#### How to Use It

1. If you see this message, it means the prepayment has been invoiced or has credits applied to invoices.
2. Review the prepayment's related lists to identify the linked invoice records.
3. Address the invoice records before attempting to delete the prepayment.

### 4.3 Permission Validation on Creation

The system validates that the user has the required permissions before allowing prepayment creation.

#### What it does

During the prepayment creation process, the system checks that the current user has the necessary Klient PSA permission set (e.g., **Klient PS4 Admin** or **Klient PS4 User**) with create access on `Krow__Prepayment__c`. If permissions are insufficient, the action is blocked.

#### Who it's for

Admins configuring user access and users attempting to create prepayments.

#### Why use it

Ensures only authorized users can create prepayments, maintaining security and compliance.

#### How to Use It

1. If a user cannot see or access the **Create Prepayment** action, verify their assigned permission set.
2. Assign the **Klient PS4 Admin** or **Klient PS4 User** permission set as appropriate.

---

## 5. Automation & Integration

### 5.1 createPrepaymentAPI — Flow-Invocable Action

A Flow-invocable Apex action that enables automated prepayment creation from Salesforce Flows.

#### What it does

The `createPrepaymentAPI` class exposes an `@InvocableMethod` that can be called from Salesforce Flow Builder. It creates a `Krow__Prepayment__c` record along with its associated billing records, using the same logic as the UI-based creation process.

#### Who it's for

Salesforce Admins and Developers building automated workflows that include prepayment creation.

#### Why use it

Enables no-code/low-code automation of prepayment creation through Flow Builder, supporting bulk operations and event-driven triggers.

#### How to Use It

1. In **Flow Builder**, add an **Action** element.
2. Search for **createPrepaymentAPI** in the action list.
3. Configure the input parameters (see 5.2) and output variables (see 5.3).
4. The action creates the prepayment and returns the record ID or an error message.

### 5.2 Input Parameters

The required and optional parameters for the createPrepaymentAPI invocable action.

#### What it does

Accepts parameters to define the prepayment: project ID (required), expected revenue, prepayment percentage, prepayment dollar amount, and invoice application percentage.

#### Who it's for

Admins and Developers configuring the Flow action inputs.

#### Why use it

Provides flexible parameterization allowing Flows to create prepayments with either percentage-based or dollar-based amounts.

#### Parameter Reference

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | String (ID) | Yes | The Krow__Project__c record ID |
| `expectedRevenue` | Decimal | No | Expected revenue for percentage calculations |
| `prepaymentPercent` | Decimal | No | Prepayment percentage of expected revenue |
| `prepaymentAmount` | Decimal | No | Prepayment dollar amount |
| `invoicePercent` | Decimal | No | Default % applied to each invoice |

#### Tips

- The `projectId` parameter is required; all other parameters are optional.
- Provide either `prepaymentPercent` or `prepaymentAmount`; the system calculates the other.

### 5.3 Output

The return values from the createPrepaymentAPI invocable action.

#### What it does

Returns two output values: `prepaymentId` (the ID of the created Krow__Prepayment__c record) and `errorMessage` (a string containing any error details if creation failed).

#### Who it's for

Admins and Developers handling the action output in Flow logic.

#### Why use it

Enables Flows to branch on success or failure and use the created prepayment ID in subsequent steps.

#### Output Reference

| Output | Type | Description |
| --- | --- | --- |
| `prepaymentId` | String (ID) | The ID of the newly created Krow__Prepayment__c record (null on failure) |
| `errorMessage` | String | Error details if creation failed (null on success) |

#### Tips

- Always check `errorMessage` in your Flow before proceeding with downstream steps.
- A non-null `prepaymentId` with a null `errorMessage` indicates successful creation.

---

## 6. Configuration (Admin)

### 6.1 Permission Sets

Klient PSA provides three permission sets that control access to prepayment functionality.

#### What it does

Three permission sets govern access to `Krow__Prepayment__c` and related features: **Klient PS4 Admin** (full CRUD), **Klient PS4 User** (create, read, edit), and **Klient PS4 Read-Only** (read only).

#### Who it's for

Salesforce Admins managing user access to prepayment functionality.

#### Why use it

Provides role-appropriate access levels, ensuring users can perform their required tasks without unnecessary permissions.

#### Permission Set Details

| Permission Set | Create | Read | Edit | Delete |
| --- | --- | --- | --- | --- |
| Klient PS4 Admin | Yes | Yes | Yes | Yes |
| Klient PS4 User | Yes | Yes | Yes | No |
| Klient PS4 Read-Only | No | Yes | No | No |

#### How to Use It

1. Navigate to **Setup** > **Permission Sets**.
2. Find the appropriate Klient PS4 permission set.
3. Assign it to the user via **Manage Assignments**.

### 6.2 Add Apply Prepayment Button to Invoice Page Layout

For upgraded orgs, the Apply Prepayment button must be manually added to the Invoice page layout.

#### What it does

Adds the **Apply Prepayment** quick action button to the `Krow__Invoice__c` page layout. New installations include this automatically; upgrades require manual configuration.

#### Who it's for

Salesforce Admins performing post-upgrade configuration.

#### Why use it

Without this button on the layout, users cannot access the Apply Prepayment workflow from the Invoice record page.

#### How to Use It

1. Navigate to **Setup** > **Object Manager** > **Krow__Invoice__c** > **Page Layouts**.
2. Edit the relevant page layout.
3. In the **Salesforce Mobile and Lightning Experience Actions** section, add the **Apply Prepayment** quick action.
4. Save the layout.

#### Tips

- This step is only required for orgs upgrading from a version that did not include the Prepayments feature. New installations include the button by default.

### 6.3 Add Prepayment Component to Project Page Layout

For upgraded orgs, the Create Prepayment component must be manually added to the Project Lightning page.

#### What it does

Adds the **Create Prepayment** quick action (backed by the `createPrepaymentAction` LWC) to the `Krow__Project__c` page layout. New installations include this automatically; upgrades require manual configuration.

#### Who it's for

Salesforce Admins performing post-upgrade configuration.

#### Why use it

Without this action on the project layout, users cannot access the Create Prepayment workflow from the Project record page.

#### How to Use It

1. Navigate to **Setup** > **Object Manager** > **Krow__Project__c** > **Page Layouts**.
2. Edit the relevant page layout.
3. In the **Salesforce Mobile and Lightning Experience Actions** section, add the **Create Prepayment** quick action.
4. Save the layout.

#### Tips

- This step is only required for upgraded orgs. New installations include the component by default.

---

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Create Prepayment Quick Action | Creating a Prepayment | Launch prepayment creation from Project record |
| 1.2 | Expected Revenue | Creating a Prepayment | Read-only project revenue reference |
| 1.3 | Prepayment % Field | Creating a Prepayment | Enter percentage, auto-calculate dollar amount |
| 1.4 | Prepayment $ Field | Creating a Prepayment | Enter dollar amount, auto-calculate percentage |
| 1.5 | % Applied to Each Invoice | Creating a Prepayment | Set default application percentage for invoices |
| 1.6 | Multi-Currency Support | Creating a Prepayment | Select currency: CAD, USD, EUR, GBP |
| 1.7 | Auto-Generated Prepayment Name | Creating a Prepayment | Automatic descriptive record naming |
| 1.8 | Project Billing & Billing Line Auto-Creation | Creating a Prepayment | Auto-create billing records on save |
| 2.1 | Prepayment Record Layout | Prepayment Record & Tracking | View all prepayment fields and details |
| 2.2 | Credit / Debit / Balance Amounts | Prepayment Record & Tracking | Track funds received, applied, and remaining |
| 2.3 | Date Fields | Prepayment Record & Tracking | Track received, cleared, and due dates |
| 2.4 | Related Lists | Prepayment Record & Tracking | Audit trail of all linked billing/invoice items |
| 2.5 | Update Balance Quick Action | Prepayment Record & Tracking | Manual balance recalculation |
| 3.1 | Apply Prepayment Quick Action | Applying Prepayment to Invoice | Apply prepayment credit from Invoice record |
| 3.2 | Select Prepayment | Applying Prepayment to Invoice | Choose from available prepayments for account |
| 3.3 | Prepayment Amount to Apply | Applying Prepayment to Invoice | Specify and validate application amount |
| 3.4 | Remaining Invoice Amount | Applying Prepayment to Invoice | View net invoice total after credit |
| 3.5 | Invoice Additional Item Creation | Applying Prepayment to Invoice | Auto-create negative credit line item |
| 3.6 | Balance Auto-Update | Applying Prepayment to Invoice | Automatic balance recalculation after application |
| 4.1 | Delete Prevention for Invoiced Prepayments | Delete Protection & Validation | Block deletion of invoiced prepayments |
| 4.2 | Error Message | Delete Protection & Validation | Inform user why deletion is blocked |
| 4.3 | Permission Validation on Creation | Delete Protection & Validation | Enforce permission checks before creation |
| 5.1 | createPrepaymentAPI | Automation & Integration | Flow-invocable prepayment creation |
| 5.2 | Input Parameters | Automation & Integration | Configure Flow action inputs |
| 5.3 | Output | Automation & Integration | Handle action results in Flow |
| 6.1 | Permission Sets | Configuration (Admin) | Manage user access levels |
| 6.2 | Apply Prepayment Button | Configuration (Admin) | Add button to Invoice layout (upgrade only) |
| 6.3 | Prepayment Component on Project | Configuration (Admin) | Add action to Project layout (upgrade only) |

**Total Features: 25**
