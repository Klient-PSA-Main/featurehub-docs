---
title: "New Project Page - Admin Guide"
type: "Admin Guide"
feature: "New Project Page"
category: "Project Management"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095TVKAY"
keywords: "new project page admin, field set configuration, project permissions, template visibility, Klient PSA setup"
---

# New Project Page - Admin Guide

> Admin Guide for the New Project Page in Klient PSA. Covers field set configuration, permission control via Muting Permission Sets, template visibility, and troubleshooting.

*Admin Guide · [New Project Page](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000095TVKAY)*

---

Admin Guide

# New Project Page

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Controlling Access](#access)
- [3. Template Visibility](#templates)
- [4. Troubleshooting](#troubleshooting)
- [5. Deployment Checklist](#checklist)

---

## 1. Setup Steps

All setup steps below are optional. The New Project Page works out of the box with default settings. Only complete a step if your organization requires customization beyond the default behavior.

### Step 1: Customize the New Project Form Fields (Optional)

▼

**Why:** The `Project_Details` field set on `Krow__Project__c` controls which fields appear on the New Project form. Edit this field set to add or remove fields from the form.

1. Navigate to **Setup → Object Manager → Klient Project (`Krow__Project__c`)**
2. Click **Field Sets** in the left sidebar
3. Click **Project_Details** to open the field set editor
4. Drag fields from the available fields panel into the field set to add them to the New Project form
5. Remove fields by dragging them out of the field set
6. Click **SaveNote:** Only fields added to this field set will appear on the New Project form. The default field set includes common project fields. If you have custom fields on `Krow__Project__c` that users need to populate when creating a project, add them here.

**Multi-select picklist fields:** any multi-select picklist field added to this field set renders on the New Project form as a searchable checkbox group, not a native multi-select list. The layout is automatic - 1 column up to 4 values, 2 columns up to 12, 3 columns above 12, with a **Search values...** box once the field has more than 12 values. No extra configuration is required. Marking the field **Required** in the field set enforces it at save: the form blocks with *"<Field Label> is required."*

![Salesforce Field Set editor for Project_Details on Krow__Project__c showing fields that appear on the New Project Page form](https://klient.com/wp-content/uploads/2026/07/new-project-page-a1-project-details-field-set-scaled.png)

### Step 2: Configure Template Field Inheritance (Optional)

▼

**Why:** The `Project_Clone` field set on `Krow__Project__c` controls which field values copy from a Project Template to the newly created project. Edit this field set if you use Project Templates with custom fields that should carry over to new projects.

1. Navigate to **Setup → Object Manager → Klient Project (`Krow__Project__c`)**
2. Click **Field Sets** in the left sidebar
3. Click **Project_Clone** to open the field set editor
4. Add any custom fields whose values should be inherited from the template when a user creates a new project from that template
5. Click **SaveNote:** This step is only relevant if your organization uses Project Templates and has custom fields on `Krow__Project__c` that should carry over. Standard Klient fields are already handled by the default configuration.

### Step 3: Enable Record Type Mode (Optional)

▼

**Why:** Enabling Record Type Mode allows different form layouts per record type on the New Project Page. This is an advanced configuration that most organizations do not need. It adds complexity to maintenance and user training with minimal benefit unless you have truly distinct project types that require completely different field sets.

1. Navigate to **Setup → Custom Settings**
2. Click **Manage** next to **Klient Configuration**
3. Click **Edit** on the organization-level default record (or create one if it does not exist)
4. Set `Krow__Enable_Record_Types__c` to **checked (true)**
5. Click **SaveNote:** Only enable this if you have multiple record types on `Krow__Project__c` and need a different set of form fields for each type. When enabled, the New Project Page will display the record type selector and load the corresponding field set configuration for the selected type.

**Required multi-select picklists on this path:** in Record Type mode the required flag is read from the **page layout** assigned to the record type, not from the `Project_Details` field set. Mark the multi-select field Required on that page layout and the New Project form enforces it at save. Other field types on this path show a required asterisk from the layout but are not enforced beyond Project Name and Record Type.

## 2. Controlling Access

By default, all users assigned a Klient managed Permission Set Group can create new projects. To restrict specific users from creating projects while preserving their other Klient permissions, use a custom Permission Set Group with a Muting Permission Set.

### Create a Custom Permission Set Group

1. Navigate to **Setup → Permission Set Groups**
2. Click **New Permission Set Group**
3. Enter a label (for example, **Klient User - No Project Create**) and click **Save**
4. Under **Permission Sets in Group**, click **Add Permission Set**
5. Add the same Klient out-of-the-box permission sets that are included in the standard Klient managed Permission Set Group
6. Click **Save**

### Create a Muting Permission Set

1. In the Permission Set Group you just created, scroll to **Muting Permission Set** and click **New**
2. In the Muting Permission Set, navigate to **Object Settings → Klient Projects (`Krow__Project__c`)**
3. Click **Edit**
4. Check the **Create** permission to mute it
5. Click **Save**

### Assign the Custom Permission Set Group

1. Assign this custom Permission Set Group to users who should not be able to create new projects
2. Remove the standard Klient managed Permission Set Group from those users (users should have one or the other, not both)

**Important:** Only mute the `Create` permission on `Krow__Project__c` as described above. Muting other object or field permissions can break Klient functionality. If you need to restrict access to additional objects, contact Klient Support before proceeding.

## 3. Template Visibility

When users create a new project from a template, the templates available to them are controlled by the **Organization** field on the `Krow__Project_Resources__c` record associated with the template.

### How Template Visibility Works

- **Blank Organization field** — The template is visible to all users across the organization
- **Organization field populated** — The template is only visible to users who belong to the specified Organization

### Configuring Template Visibility

1. Open the Project Template record
2. Navigate to the related `Krow__Project_Resources__c` record
3. Edit the **Organization** field:

  - Leave blank to make the template available to all users
  - Set to a specific Organization to restrict visibility to users in that Organization

4. Click **Save**

## 4. Troubleshooting

### Common Issues

#### Issue: Template fields not copying to new project

**Cause:** Custom fields on `Krow__Project__c` are not included in the `Project_Clone` field set, so their values are not inherited from the template.

**Solution:**

1. Navigate to **Setup → Object Manager → Klient Project (`Krow__Project__c`) → Field Sets → Project_Clone**
2. Verify that the expected fields are included in the field set
3. Add any missing fields and click **Save**
4. Test by creating a new project from the template and confirming the field values carry over

#### Issue: Templates not visible to users

**Cause:** The Organization field on the `Krow__Project_Resources__c` record associated with the template is set to an Organization that the user does not belong to.

**Solution:**

1. Open the Project Template record and navigate to the related `Krow__Project_Resources__c` record
2. Check the **Organization** field value
3. Either clear the field to make the template visible to all users, or update it to match the user's Organization
4. Click **Save**

#### Issue: A required multi-select picklist is not blocking the save

**Cause:** The Required flag is set in the wrong place for the mode the form is running in. Field Set mode reads it from the `Project_Details` field set; Record Type mode reads it from the record type's page layout.

**Solution:**

1. Check whether `Krow__Enable_Record_Types__c` is enabled (**Setup → Custom Settings → Klient Configuration**).
2. If it is **unchecked** (Field Set mode), go to **Setup → Object Manager → Klient Project (`Krow__Project__c`) → Field Sets → Project_Details** and mark the field Required in the field set.
3. If it is **checked** (Record Type mode), open the page layout assigned to the record type and mark the field Required there.
4. Test by leaving the field empty and clicking **Save**. The form should block with *"<Field Label> is required."*

#### Issue: A multi-select field shows "No values available for the current selection"

**Cause:** Every value of the field is excluded by the controlling field of a picklist dependency, or the picklist has no active values.

**Solution:**

1. Navigate to **Setup → Object Manager → Klient Project (`Krow__Project__c`) → Fields & Relationships → Field Dependencies**.
2. Check the dependency on the multi-select field and confirm that values are mapped to the currently selected controlling value.
3. Open the field itself and confirm it has active picklist values.

#### Issue: Some multi-select fields show a search box and others do not

**Cause:** This is by design, not a configuration problem. The search box is rendered only on fields with more than 12 values, and the column count steps from 1 to 2 to 3 at 4 and 12 values.

**Solution:** No action needed. If you want a search box on a specific field, it appears once the field has more than 12 active values.

#### Issue: New Project button not visible

**Cause:** The user does not have the `Create` permission on `Krow__Project__c`. This may be due to a Muting Permission Set or a missing permission set assignment.

**Solution:**

1. Navigate to **Setup → Users** and locate the affected user
2. Check their **Permission Set Assignments** and **Permission Set Group Assignments**
3. Verify that the assigned Permission Set Group includes `Create` permission on `Krow__Project__c` and that no Muting Permission Set is removing it
4. If the user should be able to create projects, reassign them to the standard Klient managed Permission Set Group or remove the muting configuration

## 5. Deployment Checklist

### Pre-Deployment

- **Field sets reviewed** — `Project_Details` and `Project_Clone` field sets on `Krow__Project__c` include all required fields
- **Permission Set Groups configured** — Custom Permission Set Groups and Muting Permission Sets are set up for users who should not create projects
- **Template visibility set** — Organization field on `Krow__Project_Resources__c` is configured for each template

### Testing

- **Test in sandbox** — Complete end-to-end testing of project creation with and without templates
- **Verify field set changes** — Confirm added fields appear on the New Project form and template fields copy correctly
- **Verify access control** — Test with users who have the standard Permission Set Group and with users who have the muted Permission Set Group
- **Verify required multi-selects** — Confirm that a required multi-select picklist left empty blocks the save, on whichever path your org uses (field set Required, or page layout Required in Record Type mode)
- **Verify template visibility** — Confirm templates appear for the correct users based on Organization configuration

### Go-Live

- **Deploy field set changes** — Migrate `Project_Details` and `Project_Clone` field set updates from sandbox to production
- **Deploy Permission Set Groups** — Migrate custom Permission Set Groups and Muting Permission Sets to production
- **Assign Permission Set Groups** — Update user assignments in production
- **Documentation shared** — Quick Start and Feature Reference available to end users
