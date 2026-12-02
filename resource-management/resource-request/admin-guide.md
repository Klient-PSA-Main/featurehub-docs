---
title: "Resource Request - Admin Guide"
type: "Admin Guide"
feature: "Resource Request"
category: "Resource Management"
published: "2026-03-11"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JmbKAE"
keywords: "resource request admin setup, resource request permissions, resource request troubleshooting, Klient PSA admin guide, resource planner configuration"
---

# Resource Request - Admin Guide

> Admin guide for Resource Request setup in Klient PSA. Permission sets, page layout configuration, and troubleshooting common issues.

*Admin Guide · [Resource Request](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009JmbKAE)*

---

Admin Guide

# Resource Request

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)
- [3. Deployment Checklist](#checklist)

---

## 1. Setup Steps

### Step 1: Assign Permission Sets

▼

**Why:** The Klient User and Klient Admin Permission Set Groups provide the necessary object and field access for Resource Request functionality. Without these assignments, users cannot create or manage Resource Requests.

1. Navigate to **Setup** > **Permission Set Groups**
2. Select **Klient User** (or **Klient Admin** for administrators)
3. Click **Manage Assignments**
4. Click **Add Assignments** and select the users who need Resource Request access
5. Click **Assign**

#### Object and Field Access Included

| Object | Fields (Read/Write) |
| --- | --- |
| `Krow__Resource_Request__c` | `Krow__End_Date__c`, `Krow__Hours__c`, `Krow__Krow_Project__c`, `Krow__Project_Assignment__c`, `Krow__Project_Role__c` |

![Screenshot of Salesforce Setup showing Klient User or Klient Admin Permission Set Group assignment](https://klient.com/wp-content/uploads/2026/07/klient-permission-set-group-resource-request.png)

### Step 2: Configure Resource Request Page Layout

▼

**Why:** The page layout controls which fields and buttons are visible on the Resource Request record. Ensuring the correct layout helps project managers and resource managers work efficiently.

*Note: This may already be configured in your org. Verify the layout includes the fields and buttons listed below.*

1. Navigate to **Setup** > **Object Manager** > **Resource Request** (`Krow__Resource_Request__c`) > **Page Layouts**
2. Open the active page layout
3. Verify the following fields are on the layout:

  - **Klient Project** (`Krow__Krow_Project__c`)
  - **Project Role** (`Krow__Project_Role__c`)
  - **Start Date**
  - **End Date** (`Krow__End_Date__c`)
  - **Hours** (`Krow__Hours__c`)
  - **Status**
  - **Resource Manager**
  - **Project Owner**

4. Verify the following buttons are on the layout:

  - **Search Resources**
  - **Compare Resources**

5. Click **Save** if any changes were made

### Step 3: Add Resource Request Related List to Project Layout

▼

**Why:** Adding the Resource Request related list to the Project page layout allows project managers to create and view Resource Requests directly from the Project record.

*Note: This may already be configured in your org. Check the Project page layout before making changes.*

1. Navigate to **Setup** > **Object Manager** > **Project** (`Krow__Project__c`) > **Page Layouts**
2. Open the active page layout
3. Scroll to the **Related Lists** section
4. If the **Resource Requests** related list is not present, drag it from the palette into the Related Lists section
5. Click **Save**

## 2. Troubleshooting

### Common Issues

#### Issue: Resource Request Planner hangs or shows infinite loading spinner

**Cause:** The planner requires both a Klient Project and a Project Assignment linked to the Resource Request. If either lookup is missing, the planner may fail to load.

**Solution:**

1. Open the Resource Request record
2. Verify the **Klient Project** (`Krow__Krow_Project__c`) field is populated
3. Verify the **Project Assignment** (`Krow__Project_Assignment__c`) field is populated
4. If either field is missing, edit the record and add the missing lookup
5. Click **Search Resources** again

In some cases, the action completes in the background despite the spinner remaining visible.

#### Issue: Project Assignment status does not update from "Requested" to "Booked"

**Cause:** This is a known issue. When a resource is booked via a Resource Request, the related Project Assignment status may remain "Requested" instead of updating to "Booked."

**Solution:**

1. Navigate to the related Project Assignment record
2. Manually update the **Status** field to the desired value

This issue is tracked internally.

#### Issue: "Requested" status not visible in Project Assignment picklist

**Cause:** The "Requested" status value is injected by the Resource Request feature but is not added to the Status picklist values by default. This means color mapping in the Resource Planner will not apply to the "Requested" status.

**Solution:**

1. Navigate to **Setup** > **Object Manager** > **Project Assignment** (`Krow__Project_Resources__c`) > **Fields & Relationships** > **Status**
2. Add **Requested** as a picklist value
3. Configure color mapping in Resource Planner settings if desired

## 3. Deployment Checklist

### Pre-Deployment

- **Permission Set Groups assigned** -- Verify all Resource Request users have the Klient User or Klient Admin Permission Set Group
- **Page layout configured** -- Confirm key fields and buttons are visible on the Resource Request layout
- **Related list added** -- Confirm the Resource Request related list appears on the Project page layout

### Testing

- **Create a Resource Request** -- Verify users can create a Resource Request from a Project record
- **Search Resources** -- Confirm the Search Resources button opens the Resource Request Planner
- **Verify permissions** -- Test with a non-admin user assigned the Klient User Permission Set Group

### Go-Live

- **Assign permissions to all users** -- Ensure all relevant users have the appropriate Permission Set Group
- **User training completed** -- Users understand how to create Resource Requests and use the planner
- **Documentation shared** -- Quick Start and Feature Reference available for end users
