---
title: "Project Analytics Component - Admin Guide"
type: "Admin Guide"
feature: "Project Analytics Component"
category: "Reports & Analytics"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LrdKAE"
keywords: "project analytics admin, setup, configuration, permissions, troubleshooting, Lightning App Builder, hours calculation, color mapping, margin rate, field mapping, Klient Configuration"
---

# Project Analytics Component - Admin Guide

> Setup, configuration, and troubleshooting guide for the Project Analytics Component. Covers page placement, hours calculation, field mapping, color coding, and permissions.

*Admin Guide · [Project Analytics Component](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LrdKAE)*

---

Admin Guide

# Project Analytics Component

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Permission Configuration](#permissions)
- [3. Troubleshooting](#troubleshooting)
- [4. Deployment Checklist](#checklist)

---

## 1. Setup Steps

Step 1: Add Component to Project Record Page ▼

**Why:** The Project Analytics component must be placed on the Project record page before users can see project metrics, hours, financials, and task summary data.

1. Navigate to **Setup > Lightning App Builder**.
2. Open the Project record page you want to edit. The default Klient PSA page is **Krow_Project_Record_Page**.
3. In the component search panel on the left, search for **projectAnalytics**.
4. Drag the **Project Analytics** component onto the page layout. Place it in a prominent position such as the top of the page or in a dedicated subheader region.
5. In the component properties panel on the right, set the **Variant** property to **Large** for the best layout on full-width pages. Available options are:

  - **Small** — Compact layout for narrow columns
  - **Medium** — Balanced layout for split views
  - **Large** — Full-width layout showing all metrics in a single row (recommended)

6. Click **Save**, then **Activate** the page if it is not already active.
7. Assign the page to the appropriate org default, app, or record type as needed.

Step 2: Configure Hours Completion Calculation ▼

**Why:** The "% Logged To Estimated Hour(s)" ring chart needs to know which hours field to use as the denominator. Different organizations track estimated hours at different levels, so this setting ensures the percentage reflects your planning methodology.

1. Navigate to the **Klient Configuration** record (custom setting `Krow__Krow_Configuration__c`).
2. Locate the **Hours Completion Percent** picklist field (`Krow__Hours_Completion_Percent__c`) on the Krow__Project__c object. This is set per project.
3. Select one of the following calculation methods:

| Option | Source Field | Description |
| --- | --- | --- |
| **Task Estimated** | `Krow__Estimated_Hours__c` (Project) | Uses the sum of estimated hours from all tasks. This is the default behavior if no option is selected. |
| **Task Scheduled** | `Krow__Task_Scheduled_Hours__c` | Uses the sum of scheduled hours from all tasks. Choose this when your team relies on resource scheduling rather than task estimates. |
| **Project Estimated** | `Krow__Estimated_Project_Hours__c` | Uses the project-level estimated hours field. Choose this for top-down estimation where hours are set at the project level rather than rolled up from tasks. |

4. Click **Save**.

**Note:** When "Project Estimated" is selected, the Estimated hours displayed in the Project Hours section also switches to show the project-level estimated hours instead of the task roll-up value.

Step 3: Configure Custom Field Mapping ▼

**Why:** The Margin Rate and Actual vs. Budgeted bar can pull data from custom fields on the Project object. If your organization uses custom financial fields instead of the Klient PSA defaults, configure these mappings so the component displays the correct values.

1. Navigate to the **Klient Configuration** record (`Krow__Krow_Configuration__c`).
2. Configure the following field mappings:

| Configuration Field | API Name | Purpose |
| --- | --- | --- |
| **Margin % API Name** | `Krow__Margin_Percent_API_Name__c` | API name of the custom field on `Krow__Project__c` that stores the margin percentage. The component queries this field and displays it in the Margin Rate section. |
| **Actual API Name** | `Krow__Actual_API_Name__c` | API name of the custom field on `Krow__Project__c` that stores the actual revenue or cost value. Used in the Actual vs. Budgeted progress bar calculation. |

3. Enter the API name of the target field as shown in Object Manager. A field your organization created has no namespace prefix (for example, `Custom_Margin__c`). For a Klient PSA field you can enter it with or without the `Krow__` prefix: the system strips `Krow__` when it builds the query.
4. Click **Save**.

**Note:** If these fields are left blank, the component falls back to the default Klient PSA financial fields on the Project object. Only configure these if you have custom financial fields that should override the defaults.

Step 4: Configure Status Color Coding ▼

**Why:** The Project Analytics component uses color coding to visually indicate project status. Configuring these colors ensures the status display in the Project Info section matches your organization's conventions and is immediately recognizable to users.

1. Navigate to the **Klient Configuration** record (`Krow__Krow_Configuration__c`).
2. Locate the **Project Status Color Codes** field (`Krow__Project_Status_Color_Codes__c`).
3. Enter color mappings as a comma-separated list of `Status:HexColor` pairs. For example:

```
Active:#2E844A,On Hold:#FF9A3C,Completed:#0176D3,Cancelled:#EA001E
```

4. Use the exact picklist values from the `Krow__Project_Status__c` field on `Krow__Project__c`. The status value must match exactly (case-sensitive).
5. Click **Save**.

**Note:** If a project's status does not have a matching color mapping, the component defaults to `#0070d2` (Salesforce blue). The same configuration pattern applies to Task Status Color Codes (`Krow__Task_Status_Color_Codes__c`) used elsewhere in Klient PSA.

## 2. Permission Configuration

The Project Analytics component respects Salesforce security at multiple levels. Configure the following to ensure users can access the component and its data.

| Permission Type | Requirement | Details |
| --- | --- | --- |
| **Object Access** | Read access to `Krow__Project__c` | Required to load the component. The Apex method checks field-level security via `ESAPI.accessController().isAuthorizedToView()` before querying project data. Without read access, the component returns empty data. |
| **Object Access** | Read access to `Krow__Billing_Type__c` | Required to display the Billing Type in the Project Info section. The component queries `Krow__Billing_Type__r.Name` via the relationship field. |
| **Object Access** | Read access to `Krow__Task__c` | Required for the Task Summary section (total, open, completed counts) and the task drill-down modal. Queries use `WITH SECURITY_ENFORCED`. |
| **Apex Class Access** | `ProjectBoardRemoting` | Grant access to this Apex class via the user's profile or permission set. The component calls `getProjectAnalyticsDetailsLWC` and `getTasksForProjectAnalyticsPaginated` methods. |
| **Apex Class Access** | `ProjectBoardComponentController` | Required for the coachmark/new badge preference feature. The component calls `getCoachmarkPreference` and `saveCoachmarkPreference`. |
| **Field-Level Security** | Financial fields on `Krow__Project__c` | Controls visibility of financial metrics (Invoiced Amount, Expected Revenue, Margin Rate). Remove field-level access to hide sensitive financial data from specific profiles while still showing hours and task data. |

**Note:** No special permission sets are required beyond standard Klient PSA user access. The component uses the existing Klient PSA security model. Field-level security on financial fields is the primary mechanism for controlling what metrics each user profile can see.

## 3. Troubleshooting

### Issue 1: Component Not Visible on Project Page

**Cause:** The component has not been added to the Lightning record page, or the page activation/assignment is incomplete.

**Solution:**

1. Open **Setup > Lightning App Builder > Klient Project Record Page** and confirm the **Project Analytics** component is on the page layout.
2. Check that the page is **Activated** and assigned to the correct org default, app, or record type.
3. Confirm the user's profile has access to the `ProjectBoardRemoting` Apex class. Navigate to **Setup > Profiles > [Profile] > Apex Class Access** and verify it is listed.

### Issue 2: All Metrics Showing 0% or $0

**Cause:** The user's profile lacks field-level security (FLS) on the required Project fields, or the project record has no data populated.

**Solution:**

1. Check field-level security on the user's profile for key fields: `Krow__Estimated_Hours__c`, `Krow__Total_Hours_Logged__c`, `Krow__Invoiced_Amount__c`, `Krow__Project_Complete__c`, and `Krow__Billable_Hours__c`.
2. Verify the project record has data: open the project and confirm hours, financial values, and status fields are populated.
3. If only specific sections show zero, check FLS on the fields relevant to that section (e.g., financial fields for Actual vs. Budgeted, hours fields for the Hours ring).

### Issue 3: Error on Component Load

**Cause:** Missing Apex class access or a field referenced in Klient Configuration that does not exist on the Project object.

**Solution:**

1. Check the browser console (F12 > Console) for the specific error message.
2. Grant access to both `ProjectBoardRemoting` and `ProjectBoardComponentController` Apex classes on the user's profile.
3. If the error references a field name, verify the `Krow__Margin_Percent_API_Name__c` and `Krow__Actual_API_Name__c` values in Klient Configuration point to valid fields on `Krow__Project__c`.
4. Confirm the API names entered do not include the `Krow__` namespace prefix (the system strips it automatically).

### Issue 4: Unexpected Hours Percentage

**Cause:** The Hours Completion Calculation is set to a different source than expected, or the source field has no data.

**Solution:**

1. Open the Project record and check the `Krow__Hours_Completion_Percent__c` field value. It should be one of: **Task Estimated**, **Task Scheduled**, or **Project Estimated**.
2. Verify the corresponding source field has data:

  - **Task Estimated**: Check `Krow__Estimated_Hours__c` (rolled up from tasks)
  - **Task Scheduled**: Check `Krow__Task_Scheduled_Hours__c`
  - **Project Estimated**: Check `Krow__Estimated_Project_Hours__c`

3. If the field is blank or the picklist has no value selected, the component defaults to Task Estimated.
4. Confirm `Krow__Total_Hours_Logged__c` is populated, as this is always the numerator in the calculation.

### Issue 5: Wrong Currency Displayed

**Cause:** Multi-currency is enabled but the project's `CurrencyIsoCode` does not match expectations, or multi-currency is not enabled and the component falls back to the `Krow__Currency__c` field.

**Solution:**

1. If your org uses Salesforce multi-currency, verify the project record's `CurrencyIsoCode` field is set correctly.
2. If multi-currency is not enabled, the component reads the `Krow__Currency__c` field on the project. Update this field to the correct currency code.
3. After correcting the currency, click the **Refresh** button on the component to reload the data.

### Issue 6: Wrong Status Color

**Cause:** The status value on the project does not match a color mapping entry in Klient Configuration, or the color mapping format is incorrect.

**Solution:**

1. Open the **Klient Configuration** record and check `Krow__Project_Status_Color_Codes__c`.
2. Verify the format is `StatusValue:#HexCode` pairs separated by commas (e.g., `Active:#2E844A,On Hold:#FF9A3C`).
3. Ensure the status value in the mapping matches the `Krow__Project_Status__c` picklist value exactly, including spaces and capitalization.
4. If no mapping exists for a status, the component defaults to `#0070d2` (Salesforce blue).

## 4. Deployment Checklist

### Pre-Deployment

-  Klient Configuration record exists with desired settings for Hours Completion, Field Mapping, and Status Color Codes
-  Custom field API names in `Krow__Margin_Percent_API_Name__c` and `Krow__Actual_API_Name__c` are valid (if configured)
-  Project Status Color Codes formatted correctly with matching picklist values
-  Apex class access granted for `ProjectBoardRemoting` and `ProjectBoardComponentController` on all target profiles
-  Field-level security reviewed for financial fields on `Krow__Project__c` per profile

### Testing

-  Component loads on a Project record with data and displays all sections: % Complete, Project Info, Task Summary, % Logged ring, Project Hours, Actual vs. Budgeted bar, and Margin Rate
-  Hours percentage matches the configured calculation method
-  Status color reflects the configured color mapping
-  Financial data hidden for profiles without FLS on financial fields
-  Task Summary counts display correctly and clickable links open the task drill-down modal
-  Refresh button reloads data without page reload
-  Component renders correctly with Small, Medium, and Large variant settings

### Go-Live

-  Lightning page activated and assigned to the appropriate org default, app, or record type
-  Communicate to project managers which hours calculation method is configured and how it affects the % Logged metric
-  Document any custom field mappings in your org's admin runbook for future reference
