---
title: "Quickbooks Accounting Integration - Feature Reference"
type: "Feature Reference"
feature: "Quickbooks Accounting Integration"
category: "Accounting Connectors"
published: "2026-10-26"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JRdKAM"
keywords: "QuickBooks integration reference, QBO sync features, invoice posting QuickBooks, expense sync QB, payment import, receipt sync, multi-company QB, account code mapping, Klient PSA, credit memo, QBO credit memo, credit note QuickBooks, refund QuickBooks"
---

# Quickbooks Accounting Integration - Feature Reference

> Complete reference for Klient PSA's QuickBooks Online integration covering invoice posting, expense sync, payment import, receipt management, and multi-company support.

*Feature Reference · [Quickbooks Accounting Integration](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JRdKAM)*

---

Feature Reference

# Quickbooks Accounting Integration

Comprehensive documentation for all QuickBooks Online integration capabilities organized by category.

Integration Hub — Setup & Authentication

[1.1 Integration Hub Page](#feature-1-1) [1.2 Company Connection](#feature-1-2) [1.3 OAuth 2.0 Authentication](#feature-1-3) [1.4 Multi-Company Support](#feature-1-4) [1.5 Feature Toggles](#feature-1-5)

Invoice Sync — Posting Invoices to QuickBooks

[2.1 Invoice Posting](#feature-2-1) [2.2 Customer Auto-Creation](#feature-2-2) [2.3 Account Code Mapping](#feature-2-3) [2.4 Project Association](#feature-2-4) [2.5 ClassRef Support](#feature-2-5) [2.6 Accounting Line Items Grouping](#feature-2-6) [2.7 Accounting Expense Items Grouping](#feature-2-7)

Payment Sync — Importing Payments

[3.1 Payment Import Toggle](#feature-3-1) [3.2 Scheduled Payment Sync](#feature-3-2) [3.3 Manual Payment Import](#feature-3-3) [3.4 Bounced Payment Handling](#feature-3-4) [3.5 Payment Tracking](#feature-3-5) [3.6 Credit Memos](#feature-3-6)

Expense Push — Klient to QuickBooks

[4.1 Expense Push Flow](#feature-4-1) [4.2 Reimbursable Filter](#feature-4-2) [4.3 Vendor Auto-Creation](#feature-4-3) [4.4 Sync Tracking](#feature-4-4) [4.5 Receipt Push](#feature-4-5)

Expense Pull — QuickBooks to Klient

[5.1 Purchase Import](#feature-5-1) [5.2 Bill Import](#feature-5-2) [5.3 Expense Type Mapping](#feature-5-3) [5.4 Vendor Mapping](#feature-5-4) [5.5 Default Expense Account](#feature-5-5) [5.6 Receipt Pull](#feature-5-6)

Multi-Currency & Advanced

[6.1 Multi-Currency Support](#feature-6-1) [6.2 Integration Logging](#feature-6-2) [6.3 Customer Matching Limit](#feature-6-3)

---

## 1. Integration Hub — Setup & Authentication

### 1.1 Integration Hub Page

The central SLDS-based settings page for managing all QuickBooks Online connections and sync configurations.

#### What it does

Provides a full-page interface (QBIntegration_new.page) where administrators configure QuickBooks connections, enable or disable sync features, and manage authentication for one or more QuickBooks companies. All integration settings are consolidated in one location.

#### Who it's for

System Administrators and Finance Managers responsible for configuring the accounting integration between Klient PSA and QuickBooks Online.

#### Why use it

Centralizes all QuickBooks integration settings in a single page, eliminating the need to navigate multiple configuration screens. Provides clear visibility into connection status and active sync features.

![Screenshot of complete Integration Hub page showing company connections, Named Credential selector, and all feature toggle checkboxes](https://klient.com/wp-content/uploads/2026/07/integration-hub-quickbooks-company-connections-feature-toggles-1-scaled.png)

#### How to Use It

1. Navigate to the **Integration Hub** page in Klient PSA [XXX — exact navigation path].
2. The page displays all configured QuickBooks company connections as rows in a table.
3. Each row shows the company name, connection status indicator, and action buttons.
4. Use the action buttons on each row to manage connections (Re-authenticate, Delete).

#### Tips

- The Integration Hub uses Salesforce Lightning Design System (SLDS) styling for a modern, consistent interface.
- Bookmark this page for quick access to all QuickBooks integration settings.

### 1.2 Company Connection

Connect a new QuickBooks Online company to Klient PSA using a guided setup flow.

#### What it does

Allows administrators to establish a new connection to a QuickBooks Online company. The flow includes selecting a Named Credential, entering the QB Company Id, and authenticating via OAuth 2.0. Each connection creates a new Krow__QB_Integration_Detail__c record.

#### Who it's for

System Administrators setting up the initial QuickBooks connection or adding additional QuickBooks companies.

#### Why use it

Provides a streamlined process for connecting QuickBooks companies without manual configuration of API endpoints or credentials.

![Screenshot of Connect With New Company form showing Named Credential dropdown, QB Company ID field, and Save and Authenticate button](https://klient.com/wp-content/uploads/2026/07/new-integration-details-form-named-credential-company-id-1-scaled.png)

#### How to Use It

1. On the Integration Hub page, open QuickBooks and click **Connect With New Company** button.
2. Select the appropriate **Named Credential** from the dropdown.
3. Enter the **QB Company Id** for the QuickBooks Online company you want to connect.
4. Click **Save & Authenticate** to initiate the OAuth 2.0 authorization flow.
5. Complete the authentication in the QuickBooks login window that appears.

#### Tips

- You can find the QB Company Id in your QuickBooks Online account settings or from the URL when logged into QuickBooks.
- Named Credentials must be configured in Salesforce Setup before they appear in the dropdown.

### 1.3 OAuth 2.0 Authentication

Secure token-based authentication between Klient PSA and QuickBooks Online using Salesforce Named Credentials.

#### What it does

Manages the OAuth 2.0 authentication lifecycle including initial authorization, automatic token refresh, and re-authentication when tokens expire. Uses Salesforce Named Credentials to securely store and manage access tokens.

#### Who it's for

System Administrators who need to maintain a secure, uninterrupted connection between Klient PSA and QuickBooks Online.

#### Why use it

Ensures secure API communication without storing credentials in custom settings. Named Credentials handle token refresh automatically, reducing manual maintenance.

![Screenshot of a single Integration Details table row showing company name, Default Company checkbox, Re-authenticate and Delete action buttons](https://klient.com/wp-content/uploads/2026/07/integration-details-row-re-authenticate-delete-buttons-1-scaled.png)

#### How to Use It

1. If a connection loses authentication, use the Re-authenticate button on the Integration Hub to restore it.
2. Click the **Re-authenticate** button on the affected company row.
3. Complete the QuickBooks Online login and authorization in the popup window.
4. The connection status updates automatically upon successful re-authentication.

#### Tips

- Named Credentials are configured in **Salesforce Setup > Named Credentials**.
- If re-authentication fails repeatedly, verify that the Named Credential configuration is correct and that the QuickBooks API app has not been revoked.

### 1.4 Multi-Company Support

Connect and manage multiple QuickBooks Online companies with independent sync configurations.

#### What it does

Supports connecting multiple QuickBooks Online companies to a single Klient PSA org. Each company connection has its own authentication, feature toggles, and sync settings. One company can be designated as the default using the "Default Company" checkbox.

#### Who it's for

Organizations that operate multiple legal entities or subsidiaries, each with their own QuickBooks Online account.

#### Why use it

Eliminates the need for separate Salesforce orgs when your organization uses multiple QuickBooks companies. Each company can have different sync features enabled based on business needs.

![Screenshot of Integration Hub showing multiple QuickBooks company rows with independent feature toggles](https://klient.com/wp-content/uploads/2026/07/multi-company-configuration-multiple-qb-company-rows-1-scaled.png)

#### How to Use It

1. Click **Connect With New Company** on the Integration Hub to add each QuickBooks company.
2. Complete the authentication flow for each company individually.
3. Configure feature toggles independently for each company row.
4. Check the **Default Company** checkbox on the row that should serve as the primary QuickBooks company.

#### Tips

- The Default Company is used when operations do not explicitly specify a QuickBooks company.
- Each company connection maintains its own authentication — re-authenticating one company does not affect others.

### 1.5 Feature Toggles

Seven toggles that control which sync features are active for each QuickBooks company connection.

#### What it does

Provides granular control over integration features through seven independent toggles on each company row: **Sync Expense** (push expenses to QB), **Get Expense from Purchase** (pull purchases), **Get Expense from Bill** (pull bills), **Enable Get Payment from QB** (import payments), **Sync Receipt Files to QB** (push receipts), **Sync Receipt Files From QB** (pull receipts), and **Default Expense Account** (editable account code field).

#### Who it's for

System Administrators and Finance Managers who need to enable or disable specific sync directions based on business processes.

#### Why use it

Allows precise control over data flow between Klient PSA and QuickBooks. Organizations can enable only the sync features they need, reducing unnecessary API calls and avoiding unwanted data transfer.

#### How to Use It

1. On the Integration Hub, open QuickBooks and locate the company row you want to configure.
2. Toggle each feature on or off based on your requirements:

  - **Sync Expense** — Pushes approved Klient expenses to QuickBooks as Bills.
  - **Get Expense from Purchase** — Imports Purchase transactions from QuickBooks into Klient as expenses.
  - **Get Expense from Bill** — Imports Bill transactions from QuickBooks into Klient as expenses.
  - **Enable Get Payment from QB** — Enables importing payments from QuickBooks into Klient.
  - **Sync Receipt Files to QB** — Uploads receipt attachments from Klient expenses to the corresponding QuickBooks Bills.
  - **Sync Receipt Files From QB** — Downloads attachments from QuickBooks transactions into Klient expense records.
  - **Default Expense Account** — Sets the default QuickBooks expense account code (double-click to edit).

3. Changes take effect immediately for subsequent sync operations.

#### Tips

- Start with a minimal set of toggles and enable additional features as your team becomes comfortable with the integration.
- The Default Expense Account is used when an expense line does not have a mapped account code.

---

## 2. Invoice Sync — Posting Invoices to QuickBooks

### 2.1 Invoice Posting

Post Klient PSA invoices to QuickBooks Online, creating corresponding QB invoices automatically.

#### What it does

Sends finalized Klient PSA invoices to QuickBooks Online via the API. On successful posting, the `Krow__QB_Invoice_Id__c` field on the Klient invoice record is populated with the QuickBooks Invoice ID, establishing a permanent link between the two systems.

#### Who it's for

Finance Teams and Billing Administrators who manage invoicing in Klient PSA and need those invoices reflected in QuickBooks for accounting purposes.

#### Why use it

Eliminates manual re-entry of invoice data in QuickBooks. Ensures invoices are consistent across both systems and provides a traceable link via the QB Invoice ID.

#### How to Use It

1. Create and finalize an invoice in Klient PSA.
2. Post the invoice to QuickBooks using the available posting action [By changing status to Posted].
3. On success, the `Krow__QB_Invoice_Id__c` field is automatically populated on the invoice record.
4. The invoice now appears in QuickBooks Online with matching line items.

#### Tips

- Verify that the customer exists in QuickBooks (or will be auto-created — see 2.2) before posting.
- Check the `Krow__QB_Invoice_Id__c` field to confirm successful posting.

### 2.2 Customer Auto-Creation

Automatically creates missing customers in QuickBooks when posting invoices from Klient PSA.

#### What it does

When an invoice is posted to QuickBooks, the system queries QuickBooks for the specific customer names associated with the invoice's account. If no match is found, a new customer is automatically created in QuickBooks. The Account record can also be pre-linked to an existing QB customer using the `Krow__QB_Customer_Id__c` field.

#### Who it's for

Finance Teams who post invoices and need seamless customer matching between Klient PSA Accounts and QuickBooks customers.

#### Why use it

Removes the manual step of creating customers in QuickBooks before posting invoices. Pre-linking via `Krow__QB_Customer_Id__c` gives you explicit control over which QB customer maps to each Salesforce Account.

![Screenshot of Invoice record being posted to QuickBooks showing automatic customer lookup, QB Invoice ID, and posting confirmation](https://klient.com/wp-content/uploads/2026/07/invoice-record-post-to-quickbooks-action-button-1-scaled.png) ![Screenshot of Salesforce Account record showing QB Customer ID field with value from QuickBooks customer matching](https://klient.com/wp-content/uploads/2026/07/account-record-qb-customer-id-field-populated.png)

#### How to Use It

1. **Automatic matching:** When posting an invoice, the system automatically searches QuickBooks customers by name to find a match.
2. **Pre-linking (optional):** To bypass name matching, populate the `Krow__QB_Customer_Id__c` field on the Account record with the QuickBooks Customer ID before posting.
3. **Auto-creation:** If no match is found and no pre-link exists, a new customer is created in QuickBooks using the Account name and details.

#### Tips

- Customer name matching queries QuickBooks for the specific customer names associated with the invoice's account. Pre-linking Accounts using `Krow__QB_Customer_Id__c` is recommended for best results.
- Pre-linking is recommended for organizations with complex customer hierarchies or name variations between systems.

### 2.3 Account Code Mapping

Map Klient PSA line item types to QuickBooks account codes for accurate financial categorization.

#### What it does

Defines how different invoice line item types (Invoice Line Item, Expense Item, Fixed-Fee Item, Additional Item) map to QuickBooks income and expense account codes. This ensures each line item posts to the correct account in the QuickBooks chart of accounts.

#### Who it's for

Finance Managers and Accountants who need invoice line items categorized correctly in QuickBooks for reporting and compliance.

#### Why use it

Ensures accurate financial reporting by mapping each Klient line item type to the appropriate QuickBooks account. Prevents misclassification of revenue and expenses.

#### How to Use It

1. Create Account Code Mapping records in Salesforce (App Launcher > Account Code Mapping).
2. Set the appropriate QuickBooks account code for:

  - **Invoice Line Item** — Standard time-based billing lines.
  - **Expense Item** — Reimbursable expense lines on invoices.
  - **Fixed-Fee Item** — Fixed-fee or milestone billing lines.
  - **Additional Item** — Other miscellaneous line items.

3. When invoices are posted and synced, each line item is matched to a QuickBooks account code via the Entity Account Code Mapping.

#### Tips

- Coordinate with your accounting team to determine the correct chart of accounts mappings.
- Review mappings periodically when your QuickBooks chart of accounts changes.

### 2.4 Project Association

Optionally link Klient PSA Projects to QuickBooks projects via a dedicated ID field.

#### What it does

The `Krow__QB_Project_Id__c` field on the Project record (unique, external ID, 80 characters) stores the associated QuickBooks Project ID. When populated, invoices posted from that project include a ProjectRef in the QuickBooks invoice XML, linking the invoice to the correct QB project. Note: the integration does not sync projects between systems — only the reference link is used.

#### Who it's for

Finance Teams and Project Managers who use QuickBooks Projects for profitability tracking and want invoices associated with the correct QB project.

#### Why use it

Enables project-level financial tracking in QuickBooks without manually associating invoices to projects after posting.

![Screenshot of Klient Project record showing QB Project ID field used to associate posted invoices with QuickBooks projects](https://klient.com/wp-content/uploads/2026/07/project-record-qb-project-id-field-invoice-association.png)

#### How to Use It

1. Navigate to the Klient PSA **Project** record you want to link.
2. Enter the QuickBooks Project ID in the `Krow__QB_Project_Id__c` field.
3. When invoices from this project are posted to QuickBooks, they automatically include the ProjectRef association.

#### Tips

- The field is an external ID — values must be unique across all Project records.
- Project sync is one-directional (reference only). Projects are not created or updated in QuickBooks by the integration.

### 2.5 ClassRef Support

Include QuickBooks Class references on posted invoices for departmental or segment tracking.

#### What it does

Adds a ClassRef attribute to invoice data sent to QuickBooks, enabling invoices to be categorized by QuickBooks Classes (used for departments, locations, or business segments).

#### Who it's for

Finance Teams that use QuickBooks Classes for multi-segment reporting and need invoices automatically classified.

#### Why use it

Automates invoice classification in QuickBooks, ensuring accurate reporting by department, location, or other business segment without manual reclassification.

#### How to Use It

1. Ensure QuickBooks Classes are enabled and configured in your QuickBooks Online company.
2. On each invoice line item record, assign an Entity Account Code Mapping to map the line to a QuickBooks account code.
3. When invoices are posted, the ClassRef is included automatically in the invoice data.

#### Tips

- QuickBooks Classes must be enabled in your QuickBooks Online settings before ClassRef values will be accepted.
- Verify your class structure in QuickBooks to ensure the mapping is correct.

### 2.6 Accounting Line Items Grouping

Control how invoice line items are grouped when posted to QuickBooks.

#### What it does

Choose how invoice lines are summarized when posted to QuickBooks: **Do not group**, **Project**, **Resource**, **Task and Bill Rate**, **Resource > Role**, or **Task > Resource > Role**. This determines how detailed the invoice appears in QuickBooks.

#### Who it's for

Finance Managers and Billing Administrators who need to control the level of detail shown on QuickBooks invoices.

#### Why use it

Allows organizations to match their QuickBooks invoice presentation to their billing and reporting preferences, whether summarized by resource or detailed by task.

#### How to Use It

1. Set the Accounting Line Items Grouping field on the Invoice record to control how line items are grouped when posted to QuickBooks.
2. Select the grouping mode:

  - **Do not group** — Each invoice line item posts individually (default).
  - **Resource** — One line per resource, showing hours and bill rate.
  - **Task and Bill Rate** — Line items are grouped by task and billing rate combination.
  - **Project** — Line items are grouped by project.
  - **Resource > Role** — One line per resource and role, using the Project Role on the timesheet split the line was billed from.
  - **Task > Resource > Role** — The same as Resource > Role, grouped under each task.

3. All subsequent invoice postings use the selected grouping.

#### Tips

- Choose Resource to show each team member with their hours and bill rate.
- Choose Resource > Role when the client needs to see who worked in which role.
- A group billed at more than one rate shows a blended rate.
- Choose "Task and Bill Rate" for detailed invoices showing each task and rate separately.
- Choose "Project" to group invoice line items by project — useful when an invoice spans multiple projects.

### 2.7 Accounting Expense Items Grouping

Control how invoice expense items are summarized when posted to QuickBooks.

#### What it does

The **Accounting Expense Items Grouping** field on the Invoice summarizes Invoice Expense Items instead of sending one line per item. QuickBooks Online supports two values: **Project** (a single summary line named for the project) and **Type** (one line per Expense Type, ordered A–Z). Grouping changes only how many lines the invoice carries — a grouped line posts a quantity of 1 with the group total as the unit price, so the invoice total is unchanged.

#### Who it's for

Finance Managers and Billing Administrators who bill projects carrying many small expenses and need a shorter customer-facing invoice in QuickBooks.

#### Why use it

Expense items were previously sent one line per Invoice Expense Item however the invoice was configured, so a project with many small expenses produced a long invoice. Grouping condenses those lines without altering the amount billed.

#### How to Use It

1. Set the **Accounting Expense Items Grouping** field on the Invoice record before posting.
2. Select the grouping mode:

  - **Do not group** — each Invoice Expense Item is posted as its own line (default).
  - **Project** — posts a single summary expense line named for the project, instead of one line per expense item.
  - **Type** — posts one line per Expense Type, ordered A–Z. Expense items with no Expense Type are collapsed onto a single line named "Expense", sent last.

3. Post the invoice. The selected grouping applies to that posting.

#### Tips

- **Project** and **Type** are QuickBooks-only. Selecting either on a Sage Intacct invoice posts expense items individually; Intacct grouping is unchanged and continues to use **Task > Type**.
- A grouped line takes its Account Code Mapping and Class from the first expense item in the group. Use **Do not group** if each mapping must post to its own QuickBooks account.
- Consider deactivating the values your accounting system does not support, so users cannot pick a grouping that will be ignored (*Setup → Object Manager → Invoice → Fields & Relationships → Accounting Expense Items Grouping → Values*).

---

## 3. Payment Sync — Importing Payments

### 3.1 Payment Import Toggle

Enable automatic and manual payment import from QuickBooks Online into Klient PSA.

#### What it does

The **Enable Get Payment from QB** toggle on the Integration Hub activates the payment import feature. Sync payments between Klient PSA and QuickBooks Online, with support for both scheduled batch processing and manual triggers.

#### Who it's for

Finance Teams who record payments in QuickBooks and need those payments reflected in Klient PSA for project financial tracking.

#### Why use it

Keeps payment status synchronized between QuickBooks and Klient PSA without manual data entry, ensuring accurate receivables tracking in both systems.

![Screenshot showing Enable Get Payment from QB checkbox on Integration Hub and payment records imported from QuickBooks](https://klient.com/wp-content/uploads/2026/07/payment-sync-toggle-qbpaymentsyncbatch-configuration-1-scaled.png)

#### How to Use It

1. On the Integration Hub, enable the **Enable Get Payment from QB** toggle for the desired company.
2. Once enabled, payments can be imported via the scheduled batch job (see 3.2) or manually per invoice (see 3.3).

#### Tips

- This toggle must be enabled before either scheduled or manual payment import will function.
- Enable this toggle only after invoices have been posted to QuickBooks so that payments can be matched.

### 3.2 Scheduled Payment Sync

Automatically import payments from QuickBooks on a recurring schedule using a batch job.

#### What it does

The QBPaymentSyncBatch is a Schedulable Apex batch job (batch size 1) that queries Payment records. New payments are created as payment records in Klient PSA and linked to the corresponding invoices.

#### Who it's for

System Administrators who want payment import to run automatically without manual intervention.

#### Why use it

Automates the payment sync process so that QuickBooks payments appear in Klient PSA on a regular schedule, keeping both systems up to date without daily manual imports.

#### How to Use It

1. Ensure the **Enable Get Payment from QB** toggle is on (see 3.1).
2. Schedule the QBPaymentSyncBatch job in Salesforce [XXX — Setup > Apex Jobs or Scheduled Jobs path].
3. The batch queries payments since the last sync date and imports them into Klient PSA.
4. The `Krow__Last_QB_Sync_Date__c` field is updated after each successful run.

#### Tips

- Schedule the batch to run daily or at your preferred frequency.
- Monitor the scheduled job to ensure it runs successfully and check for any error logs.

### 3.3 Manual Payment Import

Import payments for a specific invoice on demand using a button on the Invoice record.

#### What it does

The **Get QB Payments** button on the Invoice record triggers an immediate query to QuickBooks for payments associated with that specific invoice. Any payments found are imported and linked to the invoice in Klient PSA.

#### Who it's for

Finance Teams who need to check payment status for a specific invoice immediately rather than waiting for the scheduled batch.

#### Why use it

Provides on-demand payment status updates for individual invoices, useful for customer inquiries or payment follow-ups.

#### How to Use It

1. Navigate to the Invoice record that has been posted to QuickBooks (has a `Krow__QB_Invoice_Id__c` value).
2. Click the **Get QB Payments** button.
3. The system queries QuickBooks for payments associated with this invoice and imports any found.

#### Tips

- The invoice must have been posted to QuickBooks (i.e., `Krow__QB_Invoice_Id__c` must be populated) for this button to work.
- Use this for quick payment verification rather than running the full batch job.

### 3.4 Bounced Payment Handling

Automatically handles bounced or voided payments from QuickBooks by removing the linked payment records.

#### What it does

When a payment in QuickBooks is bounced or voided, Payment deletions during sync (for voided or bounced transactions in QuickBooks), keeping payment records accurate and in sync.

#### Who it's for

Finance Teams who need accurate payment records and automatic cleanup when payments are reversed in QuickBooks.

#### Why use it

Prevents stale or incorrect payment records from persisting in Klient PSA when the original QuickBooks payment is no longer valid.

#### How to Use It

1. Bounced payment handling is automatic — no manual action is required.
2. When the payment sync batch detects a bounced payment, it removes the corresponding record in Klient PSA.
3. Check the invoice payment history if you notice a payment has been removed.

#### Tips

- Review the integration log (see 6.2) if you need details on when and why a payment was removed.
- Bounced payment cleanup runs as part of the standard payment sync process.

### 3.5 Payment Tracking

Track the link between Klient PSA payment records and QuickBooks payments via a dedicated ID field.

#### What it does

The `Krow__QB_Payment_Id__c` field on the Payment record stores the QuickBooks Payment ID, establishing a traceable link between each imported payment and its QuickBooks source.

#### Who it's for

Finance Teams and Auditors who need to trace payments between Klient PSA and QuickBooks for reconciliation or audit purposes.

#### Why use it

Provides a clear audit trail linking each payment in Klient PSA back to the original QuickBooks payment record.

#### How to Use It

1. When a payment is imported from QuickBooks, the `Krow__QB_Payment_Id__c` field is automatically populated.
2. Use this field to cross-reference payments between Klient PSA and QuickBooks Online.

#### Tips

- Include `Krow__QB_Payment_Id__c` in your payment list views for quick cross-reference.
- Use this field in reports for payment reconciliation between systems.

### 3.6 Credit Memos

Credit memos are not synchronized between Klient PSA and QuickBooks Online in either direction. A credit memo issued in QuickBooks does not create or change any record in Klient PSA, and Klient PSA does not create credit memos in QuickBooks.

#### What it does

When a credit memo is applied to an invoice in QuickBooks (Receive Payment), QuickBooks records the application as a payment transaction. If **Enable Get Payment from QB** is on, the payment sync imports that transaction as a Payment on the matching Klient invoice for the credited amount. The invoice **Balance** decreases; the **Invoice Total** and the revenue reported in Klient PSA do not change. A credit memo that is refunded rather than applied to an invoice is never imported.

#### Who it's for

Finance Teams who issue credit memos in QuickBooks and need to know what, if anything, to adjust in Klient PSA.

#### Why use it

Knowing that credit memos do not sync avoids waiting for an adjustment that never arrives, and avoids reducing an invoice twice when a credit is both imported as a payment and entered as a negative line.

#### How to Use It

1. To reduce the invoiced amount itself, add an **Invoice Additional Item** with a negative amount on the Klient invoice and reference the QuickBooks credit memo number in its description.
2. Use either the imported payment or the negative Additional Item for a given credit, not both, or the invoice is reduced twice in Klient PSA.

#### Tips

- A custom checkbox such as "Credit Memo" on Invoice Additional Item makes credited lines easy to report on.
- Additional Items marked **Include** are posted to QuickBooks with the invoice, so add a credit line to an invoice that has already been posted only when you do not intend to post it again.

---

## 4. Expense Push — Klient to QuickBooks

### 4.1 Expense Push Flow

Automatically push approved Klient PSA expenses to QuickBooks Online as Bills.

#### What it does

When an expense report is set to Approved status, the system triggers an automatic push to QuickBooks, creating a corresponding Bill. The process handles vendor lookup or creation and maps expense line items to the appropriate QuickBooks accounts.

#### Who it's for

Finance Teams and Expense Administrators who want approved expenses automatically reflected in QuickBooks for payment processing.

#### Why use it

Eliminates manual Bill creation in QuickBooks after expense approval. Approved expenses flow directly into the accounts payable workflow in QuickBooks.

![Screenshot of Integration Hub row highlighting Sync Expense, Get Expense from Purchase, and Get Expense from Bill checkboxes](https://klient.com/wp-content/uploads/2026/07/expense-sync-toggles-push-pull-options-1-scaled.png)

#### How to Use It

1. Ensure the **Sync Expense** toggle is enabled on the Integration Hub.
2. Submit and approve an expense report in Klient PSA.
3. Upon approval, the expense is automatically pushed to QuickBooks as a Bill.
4. Check the expense record for sync status (see 4.4).

#### Tips

- Only reimbursable expense lines are synced (see 4.2).
- The vendor is automatically matched or created in QuickBooks (see 4.3).

### 4.2 Reimbursable Filter

Only reimbursable expense lines are pushed to QuickBooks.

#### What it does

When pushing expenses to QuickBooks, the system filters expense lines by the `Krow__Reimbursable__c` field. Only lines where `Krow__Reimbursable__c = true` are included in the QuickBooks Bill. Non-reimbursable lines (e.g., company credit card charges) are excluded from the sync.

#### Who it's for

Finance Teams who need to distinguish between reimbursable employee expenses and non-reimbursable charges in their QuickBooks payables.

#### Why use it

Prevents non-reimbursable expenses from being duplicated as Bills in QuickBooks, ensuring only amounts owed to employees are processed through accounts payable.

#### How to Use It

1. When creating expense lines, set the `Krow__Reimbursable__c` checkbox appropriately.
2. Only lines marked as reimbursable are included when the expense is pushed to QuickBooks.
3. Non-reimbursable lines remain in Klient PSA but are not sent to QuickBooks.

#### Tips

- Review the reimbursable flag on expense lines before approval to ensure the correct lines will sync.
- If an expense Bill in QuickBooks seems incomplete, check whether some lines were non-reimbursable.

### 4.3 Vendor Auto-Creation

Automatically create missing vendors in QuickBooks when pushing expenses.

#### What it does

When an expense is pushed to QuickBooks, the system checks for an existing vendor match. If no match is found, a new vendor is created in QuickBooks automatically. The `Krow__QB_Vendor_Id__c` field on the Project Resource record stores the QuickBooks Vendor ID for subsequent syncs.

#### Who it's for

Finance Teams and Administrators who need expenses posted as Bills in QuickBooks with the correct vendor association.

#### Why use it

Eliminates the manual step of creating vendors in QuickBooks before syncing expenses. Once created, the vendor ID is stored for automatic matching on future syncs.

#### How to Use It

1. When an expense is pushed, the system automatically searches for a matching vendor in QuickBooks.
2. If no match is found, a new vendor is created in QuickBooks.
3. The `Krow__QB_Vendor_Id__c` field on the Project Resource is populated with the QuickBooks Vendor ID.
4. Future expenses for the same resource use the stored Vendor ID for direct matching.

#### Tips

- Pre-populate `Krow__QB_Vendor_Id__c` on Project Resource records to skip the auto-creation step and link directly to existing QB vendors.
- Review newly created vendors in QuickBooks to ensure the details are correct.

### 4.4 Sync Tracking

Track expense sync status and results via dedicated fields on the expense record.

#### What it does

Two fields on the expense record provide visibility into the sync status: `Krow__QB_Expense_Id__c` stores the QuickBooks Bill ID on successful sync, and `Krow__Sync_Result__c` stores a status message indicating success or describing any errors that occurred during the push.

#### Who it's for

Finance Teams and Administrators who need to verify that expenses were successfully posted to QuickBooks or troubleshoot sync failures.

#### Why use it

Provides immediate, record-level visibility into sync status without needing to check QuickBooks or review logs.

![Screenshot of approved Klient Expense record showing Sync Result success message and QB Expense ID populated](https://klient.com/wp-content/uploads/2026/07/bidirectional-expense-sync-klient-psa-quickbooks-online-1-scaled.png)

#### How to Use It

1. After an expense is approved and the sync triggers, check the expense record.
2. The `Krow__QB_Expense_Id__c` field shows the QuickBooks Bill ID if the sync was successful.
3. The `Krow__Sync_Result__c` field provides a status message (success or error details).

#### Tips

- Add `Krow__QB_Expense_Id__c` and `Krow__Sync_Result__c` to your expense page layout for quick visibility.
- Create a list view or report filtering on `Krow__Sync_Result__c` to identify expenses that failed to sync.

### 4.5 Receipt Push

Upload receipt files from Klient PSA expenses to the corresponding QuickBooks Bills.

#### What it does

When the **Sync Receipt Files to QB** toggle is enabled, receipt attachments on Klient PSA expense records (PDF, PNG, JPG, CSV, TXT formats) are automatically uploaded to the corresponding Bill in QuickBooks Online.

#### Who it's for

Finance Teams and Auditors who need receipt documentation attached to Bills in QuickBooks for compliance and audit purposes.

#### Why use it

Eliminates the need to manually attach receipts in QuickBooks after expense sync. Keeps supporting documentation centralized with the Bill record.

![Screenshot of Integration Hub showing Sync Receipt Files to QB and Sync Receipt Files From QB checkboxes](https://klient.com/wp-content/uploads/2026/07/receipt-sync-toggles-bidirectional-file-attachment-1-scaled.png)

#### How to Use It

1. Enable the **Sync Receipt Files to QB** toggle on the Integration Hub.
2. Attach receipt files to expense records in Klient PSA (supported formats: PDF, PNG, JPG, CSV, TXT).
3. When the expense is approved and pushed to QuickBooks, the receipt files are uploaded to the Bill.

#### Tips

- Ensure receipt files are in one of the supported formats: PDF, PNG, JPG, CSV, or TXT.
- Large files may take longer to upload. Check the sync result for any attachment-related errors.

---

## 5. Expense Pull — QuickBooks to Klient

### 5.1 Purchase Import

Import Purchase transactions from QuickBooks Online into Klient PSA as expense records.

#### What it does

When the **Get Expense from Purchase** toggle is enabled, QuickBooks Purchase transactions are imported into Klient PSA as expense records. The import is processed asynchronously for reliable handling of large volumes. Additionally, a **Get QB Purchase Record** button is available on the Expense list view for on-demand import of specific purchases.

#### Who it's for

Finance Teams that record purchases in QuickBooks and need those expenses tracked in Klient PSA for project costing.

#### Why use it

Brings QuickBooks purchase data into Klient PSA for project-level expense tracking and profitability analysis without manual re-entry.

![Screenshot of the Klient PSA Expense list view showing the Get QB Purchase Record button in the list view action bar](https://klient.com/wp-content/uploads/2026/07/get-qb-purchase-record-button-expense-list-view-1-scaled.png)

#### How to Use It

1. Enable the **Get Expense from Purchase** toggle on the Integration Hub.
2. Purchase transactions from QuickBooks are imported asynchronously into Klient PSA.
3. Imported expenses are linked to the appropriate project and resource based on the mapping configuration.

#### Tips

- Ensure Expense Type mappings are configured (see 5.3) so imported purchases are categorized correctly.
- The asynchronous processing ensures large batches of purchases do not exceed Salesforce governor limits.
- A "Get Purchase Records from QuickBooks" section is also available on the Klient Utilities page for bulk operations.

### 5.2 Bill Import

Import Bill transactions from QuickBooks Online into Klient PSA as expense records.

#### What it does

When the **Get Expense from Bill** toggle is enabled, QuickBooks Bill transactions can be imported into Klient PSA. The import is processed asynchronously for reliable handling. Additionally, a **Get QB Bill Record** button is available on the Expense list view for on-demand import of specific bills.

#### Who it's for

Finance Teams that manage vendor bills in QuickBooks and need those costs reflected in Klient PSA projects.

#### Why use it

Synchronizes vendor bill data from QuickBooks into Klient PSA for accurate project cost tracking, with both automatic and on-demand import options.

![Screenshot of Klient Expense list view with Get QB Bill Record button visible in the list view action bar](https://klient.com/wp-content/uploads/2026/07/get-qb-bill-record-button-expense-list-view-scaled.png)

#### How to Use It

1. Enable the **Get Expense from Bill** toggle on the Integration Hub.
2. Bills are imported automatically from QuickBooks, or:
3. Navigate to the Expense list view and click the **Get QB Bill Record** button to import specific bills on demand.

#### Tips

- Use the **Get QB Bill Record** list view button when you need to import specific bills immediately.
- Configure Expense Type mappings (see 5.3) and Vendor mappings (see 5.4) before enabling bill import.
- A "Get Bill Records from QuickBooks" section is also available on the Klient Utilities page for bulk operations.

### 5.3 Expense Type Mapping

Map QuickBooks account codes to Klient PSA Expense Types for accurate categorization of imported expenses.

#### What it does

The `Krow__Accounting_System_Expense_Type_Id__c` field on the Expense Type record stores the corresponding QuickBooks account code. When expenses are imported from QuickBooks, this mapping determines which Klient PSA Expense Type is assigned to each line item based on the QuickBooks account used.

#### Who it's for

Finance Administrators who need imported QuickBooks expenses automatically categorized using the correct Klient PSA Expense Types.

#### Why use it

Ensures imported expenses are properly categorized without manual reclassification, maintaining consistency between QuickBooks account codes and Klient PSA Expense Types.

![Screenshot of Expense Type record showing Accounting System Expense Type ID field for QuickBooks account code mapping](https://klient.com/wp-content/uploads/2026/07/expense-type-record-qb-account-code-mapping-field-1-scaled.png)

#### How to Use It

1. Navigate to an **Expense Type** record in Klient PSA.
2. Enter the corresponding QuickBooks account code in the `Krow__Accounting_System_Expense_Type_Id__c` field.
3. Repeat for all Expense Types that should map to QuickBooks accounts.
4. When expenses are imported from QuickBooks, the system automatically assigns the correct Expense Type based on this mapping.

#### Tips

- Export your QuickBooks chart of accounts to reference when configuring mappings.
- If a QuickBooks account code has no matching Expense Type, the imported expense may use the Default Expense Account (see 5.5).

### 5.4 Vendor Mapping

Link Klient PSA Project Resources to QuickBooks vendors for accurate expense attribution.

#### What it does

The `Krow__QB_Vendor_Id__c` field on the Project Resource record stores the QuickBooks Vendor ID. This mapping links a Klient PSA resource to a QuickBooks vendor, enabling proper attribution of imported expenses and vendor matching during expense push operations.

#### Who it's for

Finance Administrators who need to ensure expenses are attributed to the correct vendor/resource across both systems.

#### Why use it

Establishes a direct link between Klient PSA resources and QuickBooks vendors, eliminating name-based matching ambiguity and ensuring consistent vendor attribution.

![Screenshot of Project Resource record showing QB Vendor ID field for linking Klient team members to QuickBooks vendors](https://klient.com/wp-content/uploads/2026/07/project-resource-record-qb-vendor-id-mapping.png)

#### How to Use It

1. Navigate to a **Project Resource** record in Klient PSA.
2. Enter the QuickBooks Vendor ID in the `Krow__QB_Vendor_Id__c` field.
3. This links the resource to the corresponding QuickBooks vendor for both expense push and pull operations.

#### Tips

- You can find Vendor IDs in QuickBooks via the vendor detail page URL or API.
- Pre-populating this field prevents duplicate vendor creation during expense push (see 4.3).

### 5.5 Default Expense Account

Set a fallback QuickBooks expense account for imported expenses that do not match a configured Expense Type.

#### What it does

The Default Expense Account field on each Integration Hub company row provides a fallback QuickBooks account code. When an imported expense does not match any configured Expense Type mapping (see 5.3), this default account is used. The field is editable by double-clicking on the Integration Hub row.

#### Who it's for

Finance Administrators who want a safety net for unmapped expense categories during import.

#### Why use it

Prevents import failures when a QuickBooks account code does not have a corresponding Expense Type in Klient PSA. Ensures all expenses are imported even if mappings are incomplete.

#### How to Use It

1. On the Integration Hub, locate the company row you want to configure.
2. Double-click the **Default Expense Account** field to edit it.
3. Enter the QuickBooks account code to use as the default.
4. This account is used for any imported expenses that do not match a configured Expense Type mapping.

#### Tips

- Set this to a general expense account (e.g., "Miscellaneous Expenses") to catch unmapped items.
- Periodically review expenses that used the default account and update Expense Type mappings as needed.

### 5.6 Receipt Pull

Download receipt attachments from QuickBooks transactions into Klient PSA expense records.

#### What it does

When the **Sync Receipt Files From QB** toggle is enabled, attachments on QuickBooks transactions (Purchases and Bills) are downloaded and attached to the corresponding expense records in Klient PSA.

#### Who it's for

Finance Teams and Auditors who need receipt documentation available in Klient PSA for imported QuickBooks expenses.

#### Why use it

Centralizes receipt documentation in Klient PSA alongside the expense record, even when receipts were originally uploaded in QuickBooks.

#### How to Use It

1. Enable the **Sync Receipt Files From QB** toggle on the Integration Hub.
2. When expenses are imported from QuickBooks, any attachments on the QuickBooks transaction are also downloaded.
3. Receipts appear as attachments on the Klient PSA expense record.

#### Tips

- This feature works in conjunction with the expense pull features (5.1 and 5.2). Note: receipt matching is currently only implemented for Purchase transactions, not for Bill transactions.
- Check the log (see 6.2) if receipts are not downloading as expected.

---

## 6. Multi-Currency & Advanced

### 6.1 Multi-Currency Support

Handle expenses and transactions in multiple currencies with automatic exchange rate retrieval.

#### What it does

Supports multi-currency transactions by reading the CurrencyIsoCode on expense records and retrieving exchange rates from the QuickBooks API (QBExchangeRate). This ensures expenses posted to QuickBooks use the correct currency and conversion rate.

#### Who it's for

Organizations operating in multiple currencies that need expenses and invoices synced with accurate exchange rates.

#### Why use it

Automates currency conversion during sync, ensuring financial accuracy across multi-currency operations without manual exchange rate entry.

#### How to Use It

1. Ensure multi-currency is enabled in both Salesforce and QuickBooks Online.
2. Set the appropriate CurrencyIsoCode on expense and invoice records in Klient PSA.
3. When syncing to QuickBooks, the system automatically retrieves the current exchange rate from the QuickBooks API.

#### Tips

- QuickBooks Online must have multi-currency enabled in its settings for this feature to work.
- Exchange rates are retrieved from QuickBooks at the time of sync — verify rates in QuickBooks if amounts seem incorrect.

### 6.2 Integration Logging

Track all integration operations with detailed log records for troubleshooting and audit.

#### What it does

The `Krow__Log__c` object stores sync operation history for all QuickBooks integration operations including invoice posts, expense syncs, payment imports, and receipt transfers. Each log entry captures the operation type, status, timestamp, and any error details.

#### Who it's for

System Administrators who need to monitor integration health, troubleshoot sync failures, and maintain an audit trail of all QB operations.

#### Why use it

Provides centralized visibility into all integration activity, making it easy to identify and resolve issues without checking multiple records or systems.

#### How to Use It

1. Navigate to the **Log** tab to view all log records.
2. Filter logs by operation type, date, or status to find specific entries.
3. Review error details on failed operations to identify and resolve issues.

#### Tips

- Create a list view for failed operations to quickly identify sync issues.
- Consider setting up reports or dashboards on `Krow__Log__c` for ongoing monitoring.

### 6.3 Customer Matching Limit

Understand the customer matching pagination limit when posting invoices to QuickBooks.

#### What it does

When posting invoices, the customer auto-creation feature searches QuickBooks for the specific customer names associated with the invoice's account.

#### Who it's for

Organizations with large customer databases in QuickBooks who need to ensure reliable customer matching during invoice posting.

#### Why use it

Since customer matching is based on exact name lookup (FullyQualifiedName), pre-linking Accounts via `Krow__QB_Customer_Id__c` is recommended for reliable matching.

#### How to Use It

1. Name-based matching works automatically regardless of the number of QuickBooks customers.
2. For best results, pre-link Accounts by populating `Krow__QB_Customer_Id__c` on each Account record.

#### Tips

- Pre-linking is always more reliable than name-based matching, regardless of customer count.
- Use a data loader to bulk-populate `Krow__QB_Customer_Id__c` on Account records if you have many customers.

---

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Integration Hub Page | Setup & Authentication | Central configuration page for all QB connections |
| 1.2 | Company Connection | Setup & Authentication | Connect a new QuickBooks company |
| 1.3 | OAuth 2.0 Authentication | Setup & Authentication | Secure token management via Named Credentials |
| 1.4 | Multi-Company Support | Setup & Authentication | Manage multiple QB companies independently |
| 1.5 | Feature Toggles | Setup & Authentication | Enable/disable individual sync features |
| 2.1 | Invoice Posting | Invoice Sync | Post invoices from Klient to QuickBooks |
| 2.2 | Customer Auto-Creation | Invoice Sync | Auto-match or create QB customers during posting |
| 2.3 | Account Code Mapping | Invoice Sync | Map line item types to QB account codes |
| 2.4 | Project Association | Invoice Sync | Link projects to QB Project IDs |
| 2.5 | ClassRef Support | Invoice Sync | Add QB Class references to invoices |
| 2.6 | Accounting Line Items Grouping | Invoice Sync | Group lines by Project, Resource, Role, or Task |
| 2.7 | Accounting Expense Items Grouping | Invoice Sync | Group invoice expense lines by Project or Expense Type |
| 3.1 | Payment Import Toggle | Payment Sync | Enable payment import from QuickBooks |
| 3.2 | Scheduled Payment Sync | Payment Sync | Automated batch import of QB payments |
| 3.3 | Manual Payment Import | Payment Sync | On-demand payment import per invoice |
| 3.4 | Bounced Payment Handling | Payment Sync | Automatic cleanup of voided/bounced payments |
| 3.5 | Payment Tracking | Payment Sync | QB Payment ID for audit trail |
| 3.6 | Credit Memos | Payment Sync | Credit memos do not sync; applied credits import as payments |
| 4.1 | Expense Push Flow | Expense Push | Push approved expenses to QB as Bills |
| 4.2 | Reimbursable Filter | Expense Push | Only sync reimbursable expense lines |
| 4.3 | Vendor Auto-Creation | Expense Push | Auto-create missing vendors in QuickBooks |
| 4.4 | Sync Tracking | Expense Push | Track sync status via QB Expense ID and Sync Result |
| 4.5 | Receipt Push | Expense Push | Upload receipts to QB Bills |
| 5.1 | Purchase Import | Expense Pull | Import QB Purchases as Klient expenses |
| 5.2 | Bill Import | Expense Pull | Import QB Bills as Klient expenses |
| 5.3 | Expense Type Mapping | Expense Pull | Map QB account codes to Klient Expense Types |
| 5.4 | Vendor Mapping | Expense Pull | Link Project Resources to QB Vendors |
| 5.5 | Default Expense Account | Expense Pull | Fallback account for unmapped expenses |
| 5.6 | Receipt Pull | Expense Pull | Download QB attachments to Klient expenses |
| 6.1 | Multi-Currency Support | Advanced | Multi-currency with auto exchange rates |
| 6.2 | Integration Logging | Advanced | Track all sync operations and errors |
| 6.3 | Customer Matching Limit | Advanced | Searches QuickBooks for matching customers by their exact fully qualified name |

**Total Features: 26**
