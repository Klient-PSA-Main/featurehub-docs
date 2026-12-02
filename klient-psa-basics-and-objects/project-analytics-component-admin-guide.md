---
title: "Project Analytics Component - Admin Guide"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WU9KAM"
keywords: "project analytics setup, permissions for project analytics, required fields analytics, apex class access, hours completion calculation config, custom field mapping, color mapping status, troubleshoot analytics not showing, configure margin field, admin configuration analytics, analytics component not displaying"
---

# Project Analytics Component - Admin Guide

> Setup, configuration, and troubleshooting guide for Salesforce administrators

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WU9KAM)*

---

# Project Analytics - Admin Guide

Setup, configuration, and troubleshooting guide for Salesforce administrators.

## 1. Prerequisites

### User Permissions

Users need the following access to view Project Analytics:

- **Read access to Krow__Project__c** — Required to view the project record and analytics
- **Read access to Krow__Billing_Type__c** — Required for Billing Type display in Project Info

No special permission sets are required beyond standard Klient user access.

### Required Fields

The following fields must be accessible for metrics to display:

| Field API Name | Used For |
| --- | --- |
| `Krow__Project_Complete__c` | % Complete ring |
| `Krow__Project_Status__c` | Project Info status display |
| `Krow__Project_Type__c` | Project Info type display |
| `Krow__Estimated_Hours__c` | Hours calculations |
| `Krow__Total_Hours__c` | Logged hours display |
| `Krow__Invoiced_Amount__c` | Actual vs Budgeted bar |
| `Krow__Expected_Revenue__c` | Actual vs Budgeted bar |

### Apex Class Access

Users must have access to the following Apex class:

- **ProjectBoardRemoting** — Contains the `getProjectAnalyticsDetailsLWC` method

This class is typically included in standard Klient permission sets.

## 2. Configuration Options

### Hours Completion Calculation

Configure how the "% Logged to Estimated Hours" ring calculates its percentage.

1. Navigate to **Setup → Object Manager → Project**
2. Click **Fields & Relationships**
3. Locate **Hours Completion Percent** (`Krow__Hours_Completion_Percent__c`)
4. Review the picklist values

Set the appropriate value on each Project record:

| Value | Calculation Behavior |
| --- | --- |
| Task Estimated | Compares logged hours to sum of task estimated hours |
| Task Scheduled | Compares logged hours to sum of task scheduled hours |
| Project Estimated | Compares logged hours to project-level estimated hours |

### Custom Field Mapping

Override default financial fields with custom API names in Klient Configuration.

1. Navigate to **App Launcher → Klient Configuration**
2. Open your configuration record
3. Locate the custom field mapping fields

| Configuration Field | Purpose | Default Behavior |
| --- | --- | --- |
| `Krow__Margin_Percent_API_Name__c` | Custom field for margin % calculation | Uses (Margin × 100) ÷ Invoiced Amount |
| `Krow__Actual_API_Name__c` | Custom field for actual/invoiced amount | Uses Krow__Invoiced_Amount__c |

Enter the API name of your custom field (without the namespace prefix) to override the default.

### Status Color Configuration

Project status colors are managed through the Color Mapping feature.

1. Navigate to **App Launcher → Color Mapping**
2. Configure colors for each Project Status value
3. Click **Save**

Default colors are used if Color Mapping is not configured.

## 3. Page Layout Setup

### Adding to a Custom Record Page

If using a custom Project record page, add the projectAnalytics component manually:

1. Navigate to **Setup → Lightning App Builder**
2. Open or create your Project Record Page
3. In the Components panel, search for **projectAnalytics**
4. Drag the component to the **subheader** region (recommended)
5. Select the component and configure the **Variant** property:

  - **Large** — Full-width display (recommended for subheader)
  - **Medium** — Narrower regions
  - **Small** — Sidebar or compact layouts

6. Click **Save**
7. Click **Activation** and assign to appropriate profiles/apps

### Verifying Default Page Assignment

The component is pre-configured on the Krow_Project_Record_Page flexipage:

1. Navigate to **Setup → Lightning App Builder**
2. Search for **Krow_Project_Record_Page**
3. Verify the **projectAnalytics** component is in the subheader region
4. Check **Activation** to see which profiles/apps use this page

## 4. Object Permissions

### Required Object Access

| Object | Read | Create | Edit | Delete |
| --- | --- | --- | --- | --- |
| `Krow__Project__c` | ✓ |  |  |  |
| `Krow__Billing_Type__c` | ✓ |  |  |  |

The component also reads the **Klient Configuration** custom setting (`Krow__Krow_Configuration__c`). Users need no permission on it: Klient PSA reads the setting in Apex, which does not check the user's access to custom settings.

### Field-Level Security

Ensure the following fields are visible to users who need Project Analytics:

- All fields listed in the Prerequisites section
- `Krow__Hours_Completion_Percent__c` if using configurable calculation
- `CurrencyIsoCode` if using multi-currency

## 5. Troubleshooting

### Common Issues

#### Issue: Component not visible on Project record

**Cause:** Custom record page doesn't include the component, or user's profile uses a different page

**Solution:**

1. Navigate to **Setup → Lightning App Builder**
2. Verify which page is assigned to the user's profile/app
3. Add the **projectAnalytics** component if missing
4. Activate the page for the appropriate profiles

#### Issue: All metrics show zero or blank

**Cause:** User lacks field-level security access to required fields

**Solution:**

1. Navigate to **Setup → Profiles** or **Permission Sets**
2. Check field-level security for `Krow__Project__c` fields
3. Grant Read access to required fields (see Prerequisites)

#### Issue: Error message when loading component

**Cause:** User lacks access to ProjectBoardRemoting Apex class

**Solution:**

1. Navigate to **Setup → Apex Classes**
2. Find **ProjectBoardRemoting** and click **Security**
3. Add the user's profile to the Enabled Profiles list

#### Issue: Hours ring shows unexpected percentage

**Cause:** Hours Completion Percent field not set or set to wrong method

**Solution:**

1. Open the Project record in edit mode
2. Set **Hours Completion Percent** to the appropriate value
3. Ensure the corresponding hours field (Estimated, Scheduled, or Project Estimated) is populated

#### Issue: Currency symbol incorrect or missing

**Cause:** Multi-currency not configured or CurrencyIsoCode not set on project

**Solution:**

1. Verify org has multi-currency enabled in **Setup → Company Information**
2. Ensure Project record has **CurrencyIsoCode** populated
3. If single-currency org, currency will use org default

#### Issue: Status color not displaying correctly

**Cause:** Color Mapping not configured for the status value

**Solution:**

1. Navigate to **App Launcher → Color Mapping**
2. Configure colors for each Project Status picklist value
3. Ensure status values match exactly (case-sensitive)

## 6. Deployment Checklist

### Pre-Deployment

- **Field access verified** — Users can read all required Project fields
- **Apex class access granted** — ProjectBoardRemoting enabled for user profiles
- **Page layout configured** — projectAnalytics component added to record page
- **Hours Completion Percent set** — Default value configured for new projects

### Testing

- **Test in sandbox** — Verify component displays on Project records
- **Test with different profiles** — Ensure all user types can view metrics
- **Test edge cases** — Verify behavior when fields are empty or exceed 100%
- **Test multi-currency** — If applicable, verify currency formatting

### Go-Live

- **Deploy page changes** — Use change sets or metadata API
- **Verify page activation** — Confirm correct page assigned to profiles
- **User communication** — Inform users about new dashboard component
- **Documentation shared** — Quick Start and Feature Reference available

### Next Steps

- **Quick Start Guide** — Share with end users for daily usage
- **Feature Reference** — Comprehensive documentation for all capabilities
- **Color Mapping** — Configure status colors for visual consistency
