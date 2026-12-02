---
title: "Public Project Workspace - Admin Guide"
type: "Admin Guide"
feature: "Public Project Workspace"
category: "Customer Collaboration"
published: "2026-10-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008v4LKAQ"
keywords: "public project workspace, admin guide, setup, configuration, Salesforce Site, guest user, permission set, field sets, Klient Presets, troubleshooting"
---

# Public Project Workspace - Admin Guide

> Setup, configuration, and troubleshooting guide for Public Project Workspace. Covers Salesforce Site creation, guest user licensing, permissions, field sets, and Klient Presets configuration.

*Admin Guide · [Public Project Workspace](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008v4LKAQ)*

---

Admin Guide

# Public Project Workspace

Setup, configuration, and troubleshooting guide for Salesforce administrators. Public Project Workspace allows external stakeholders to view real-time project data through a secure, read-only workspace interface without requiring Salesforce licenses.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

Step 1: Create or Reuse Klient PSA Site▼

**Why:** Required for external guest user access to project workspaces via public URL.

We recommend creating ONE shared "Klient PSA" site reusable across all features requiring guest access.

1. Navigate to **Setup → Sites**
2. Check for existing "Klient PSA" site (if yes, reuse it)
3. If you do not already have a Klient PSA site, click **New** to create one. If you do, skip this step and reuse the existing site.
4. Configure: **Site Label** "Klient PSA", **Active Site Home Page** = PublicWorkspace (or Survey if the site also serves Klient Surveys), check **Active**
5. Click **Save** and note the Site URL for Step 3

**Note:** If you are reusing a site that already serves Klient Surveys, keep its **Active Site Home Page** set to Survey. Survey links open the site's home page. Public Project Workspace links open the PublicWorkspace page directly, so the workspace works with either home page as long as the guest user has the Klient Guest User permission set (Step 2).

![Screenshot of Setup Sites page displaying site creation form with Site Label, Site Name, Default Web Address, and Active Site Home Page fields for configuring public workspace access](https://klient.com/wp-content/uploads/2026/07/public-project-workspace-a1-salesforce-sites-configuration.png)

Step 2: Assign Klient PSA License and Permission Set to Site Guest User▼

**Why:** The site guest user requires a Klient PSA license and the Klient Guest User permission set to read project and task data. Authorization errors occur without them.

1. Navigate to **Setup → Sites** → click site name → **Public Access Settings**
2. Click **View Users** → click the guest user name
3. In **Managed Packages**, select **Klient PSA** → **Save**
4. In **Permission Set Assignments**, add the **Klient Guest User (Krow_Guest_User)** permission set → **Save**

![Screenshot of Site Public Access Settings showing Klient PSA license assignment to Site Guest User profile with Managed Packages section highlighting Klient PSA selection](https://klient.com/wp-content/uploads/2026/07/public-project-workspace-a2-guest-user-license-assignment.png)

Step 3: Configure Site URL in Custom Settings▼

**Why:** The formula field needs the site domain to generate valid shareable URLs.

1. Navigate to **Setup → Custom Settings** → **Manage** next to **Project Settings (Krow__Project_Settings__c)**
2. Click **Edit**, paste the site URL into **Site URL (Krow__Site_Url__c)**
3. **CRITICAL:** URL must start with https://
4. Click **Save**

Step 4: Add Fields to Project Page (Only If Upgrading)▼

**Why:** Fields must be visible for preset selection and URL sharing. New installs include them automatically.

1. **Setup → Object Manager → Project → Lightning Record Pages → Edit**
2. Add **Public Project Preset** and **Public Project Workspace** fields
3. **Save** and **Activate**

Step 5: Configure Klient Presets▼

**Why:** Presets define which data guests see per project. The columns shown in the public workspace are defined by the preset selected in the Project field **Public Project Preset (Krow__Public_Project_Preset__c)**.

1. Open a **Project** record and navigate to the **Project Workspace**
2. Create and configure presets directly within the workspace — add, remove, or reorder the columns each audience should see
3. Click **Save**, then select the preset in the Project's **Public Project Preset** field
4. Review the workspace to confirm external stakeholders see only the data you intend

**Tip:** Create different presets for different audiences (clients, partners, vendors).

![Screenshot of Project record detail page showing Public Project Preset lookup field with dropdown selection and Public Project Workspace hyperlink field displaying generated URL](https://klient.com/wp-content/uploads/2026/07/public-project-workspace-a4-project-record-preset-selection.png)

Step 6: Add Custom Logo to Public Site (Optional)▼

**Why:** Customize the public workspace page branding by adding your organization's logo.

1. Navigate to **Setup → Static Resources → New**
2. Upload your logo file (skip this step if a logo file already exists as a Static Resource in your org)
3. Navigate to the **Site** used for the Public Project Workspace
4. Click **Site Template**. We recommend cloning the default template and editing the copy, then setting the site's Site Template to the copy, rather than editing the out-of-the-box template.
5. Edit the Site Template Visualforce page markup:

  - Add the following line after `<apex:stylesheet />` (replace `$Resource.KlientLogo` with the name of your Static Resource logo file):
`<apex:image url="{!URLFOR($Resource.KlientLogo)}" style="display: block; margin-top: 10px; height: 100px; width: auto;" />`
  - Delete the line `<c:SiteHeader />`
  - Delete the line `<c:SiteFooter />`

6. Click **SaveTip:** Set the logo size with the `height` and `width: auto` CSS properties as shown above. Using the `width` and `height` attributes on `<apex:image>` does not constrain the rendered logo.

---

## 2. Troubleshooting

### Common Issues

#### Issue 1: "Authorization Required" Error

**Cause:** Guest user missing Klient PSA license or permission set.

**Solution:** Verify license (Public Access Settings → View Users → Managed Packages) and permission set (Klient Guest User) assignment. Check Site URL in Custom Settings. Also make sure the site's Default Web Address is not already used by another site in the org.

#### Issue 2: Fields Not Visible on Project Page

**Cause:** Fields need to be added to Lightning Page (not Page Layout).

**Solution:** Setup → Object Manager → Project → Lightning Record Pages → Edit → Add both fields → Save and Activate.

#### Issue 3: Expected Columns Not Appearing in the Workspace

**Cause:** The preset selected in **Public Project Preset** does not include those columns, or the guest user does not have read access to the underlying field.

**Solution:** Open the Project Workspace, add the columns to the preset, and save. If a column is in the preset but still does not appear, confirm the Klient Guest User permission set grants read access to that field.

#### Issue 4: Too Many Columns in Workspace

**Cause:** The preset selected in **Public Project Preset** includes more columns than the audience needs.

**Solution:** Open the Project Workspace, edit the preset to remove non-essential columns, and save. Create audience-specific presets (clients, partners, vendors) rather than one broad preset.
