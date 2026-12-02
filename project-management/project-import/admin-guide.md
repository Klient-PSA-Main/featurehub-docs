---
title: "Project Import - Admin Guide"
type: "Admin Guide"
feature: "Project Import"
category: "Project Management"
published: "2026-10-31"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092x3KAA"
keywords: "project import admin, clone field set, task clone, permission sets, import wizard setup, Klient PSA admin"
---

# Project Import - Admin Guide

> Admin guide for configuring the Project Import Wizard in Klient PSA. Covers clone field sets, permission sets, custom settings, and troubleshooting.

*Admin Guide · [Project Import](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092x3KAA)*

---

Admin Guide

# Project Import

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)
- [3. Deployment Checklist](#checklist)

---

## 1. Setup Steps

### Step 1: Configure Project Clone Field Set

▼

**Why:** The Project Clone field set controls which project-level fields are copied when importing from a template. Apart from a fixed list of fields Klient PSA copies automatically, any field not included in this field set, standard Klient fields such as Practice included, is silently left blank on the new project. See section 2.3 of the Project Import Feature Reference for the full list.

1. Navigate to **Setup → Object Manager → Project (Krow__Project__c) → Field Sets**
2. Open the **Project Clone (Krow__Project_Clone)** field set
3. Review the fields currently included. Out of the box, only Project Type is present.
4. Drag any standard or custom fields you want copied during import from the **Available Fields** panel into the **In the Field Set** area
5. Common fields to add include custom budget fields, project category fields, or any organization-specific fields you need preserved
6. Click **Save**

![Screenshot of the Project Clone field set on Klient Project object showing available and selected fields for import cloning](https://klient.com/wp-content/uploads/2026/07/project-import-project-clone-field-set-v2-scaled.png)

**Tip:** If users report that custom field values are missing after importing a template, check this field set first. Only fields listed here are copied.

**Warning:** If one of your validation rules requires a field that is not copied (for example, Practice on billable projects), the new project cannot be saved. Through the CloneTemplateProjectAPI Apex action this happens silently: no error is shown and no project is created.

### Step 2: Configure Task Clone Field Set

▼

**Why:** The Task Clone field set controls which task-level fields are copied during import. Just like the project field set, any custom task fields not included here will not carry over from the template.

1. Navigate to **Setup → Object Manager → Task (Krow__Task__c) → Field Sets**
2. Open the **Task Clone (Krow__Task_Clone)** field set
3. Review the fields currently included
4. Drag any custom task fields you want preserved during import from the **Available Fields** panel into the **In the Field Set** area
5. Common fields to add include custom priority fields, cost fields, or task categorization fields specific to your organization
6. Click **Save**

![Screenshot of the Task Clone field set on Klient Task object showing available and selected fields for task import cloning](https://klient.com/wp-content/uploads/2026/07/project-import-task-clone-field-set-v2-scaled.png)

### Step 3: Set Up Permission Sets

▼

**Why:** Users need an appropriate Klient permission set to access the Project Import Wizard. Without it, the Project Import Wizard button will not be available.

1. Navigate to **Setup → Permission Set Groups**
2. Assign one of the following Klient permission set groups to each user who needs access to the Project Import Wizard:

  - **Klient User (Klient_User)** — for standard project team members
  - **Klient User No Currency (Klient_User_No_Currency)** — for project team members who must not see currency fields
  - **Klient Admin (Klient_Admin)** — for project administrators

3. Click **Manage Assignments** on the selected permission set group
4. Click **Add Assignment** and select the users who need access
5. Click **Assign**

![Screenshot of permission set assignment screen showing Klient User or Klient Admin being assigned to a user](https://klient.com/wp-content/uploads/2026/07/project-import-permission-set-assignment-v2-scaled.png)

**Tip:** If you use your own permission set group instead, include **Klient All Apex Classes and VF pages (Klient_All_Apex_Classes_and_VF_pages)**, which gives access to the wizard pages, and a permission set that can create Project (Krow__Project__c) and Task (Krow__Task__c) records, such as **Klient Project Management User (Klient_PS2_User)**. The Billing And Invoicing permission sets, such as **Klient Billing And Invoicing User (Klient_PS4_User)** and **Klient Billing And Invoicing Admin (Klient_PS4_Admin)**, cannot create projects or tasks, so they do not give access to the wizard on their own.

### Step 4: Configure Disable Default Task Owner Assignment

▼

**Why:** This setting decides whether Klient fills in an owner on imported tasks. Klient PSA installs with this box checked, so nothing is added unless you uncheck it. When it is unchecked:

- **Creating a new project from its first template:** a blank Assigned By is set to the user running the import, and a task with no owner gets the project owner as its owner.
- **Importing into an existing project, or adding more templates to a new project:** a task with no task assignment gets the project owner's Project Resource as its owner (or yours, if the project owner has none).

Separately, whether the box is checked or not: when a task has copied assignments but none is the owner, the first copied assignment becomes the owner.

1. Navigate to **Setup → Custom Settings**
2. Find **Klient Trigger Settings (Krow__Trigger_Settings__c)** and click **Manage**
3. Click **Edit** next to the **Default** record. Klient PSA creates this record at install with the checkbox below already checked. If no record exists, click **New** and name it **Default**.
4. Locate the **Disable Default Task Owner Assignment (Krow__Disable_Default_Task_Owner_Assignment__c)** checkbox
5. Leave the box **checked** (the install default) if imported tasks should keep only the assignments from the template. **Uncheck** it if imported tasks without an owner should get the project owner as owner.
6. Click **SaveImportant:** This setting does not replace placeholder assignments. Placeholder resources are copied from the template as they are, unless **Disable New Project Role Match** (`Krow__Disable_New_Project_Role_Match__c`) is unchecked in the **Project Settings** custom setting (it is checked by default). Replace placeholders with real resources after import.

## 2. Troubleshooting

### Common Issues

#### Issue: Templates Not Appearing in Import Wizard

**Cause:** The project record is not flagged as a template, the template is archived, or the user lacks the required permission set.

**Solution:**

1. Open the source project record and verify the **Project Template (Krow__Project_Template__c)** checkbox is enabled. For task-only templates, verify the **Task Template (Krow__Task_Template__c)** checkbox is enabled instead.
2. Confirm the template project is not archived. Archived projects are excluded from the wizard by default.
3. Verify the user is assigned the **Klient User (Klient_User)**, **Klient User No Currency (Klient_User_No_Currency)** or **Klient Admin (Klient_Admin)** permission set group (see Step 3).
4. If the template should be available to all users (not just the owner), enable the **Public Project Template (Krow__Public_Project_Template__c)** flag on the template record.

#### Issue: Custom Field Values Not Copying During Import

**Cause:** The custom fields are not included in the relevant Clone field set.

**Solution:**

1. Navigate to **Setup → Object Manager → Project (Krow__Project__c) → Field Sets → Project Clone (Krow__Project_Clone)**
2. Verify the missing fields are included in the field set. If not, add them and click **Save**.
3. For task-level fields, repeat the same process on **Task (Krow__Task__c) → Field Sets → Task Clone (Krow__Task_Clone)**
4. Test the import again to confirm the field values now carry over.

#### Issue: Project Owner Added to Imported Tasks

**Cause:** Disable Default Task Owner Assignment is unchecked, so Klient makes the project owner the owner of imported tasks that had no owner (see Step 4 for how this differs between a new project's first template and later imports).

**Solution:**

1. Navigate to **Setup → Custom Settings → Klient Trigger Settings (Krow__Trigger_Settings__c)**, click **Manage**, then **Edit** next to the **Default** record
2. Check **Disable Default Task Owner Assignment (Krow__Disable_Default_Task_Owner_Assignment__c)** so imported tasks keep only the assignments from the template
3. Remove the extra owner assignments from tasks already imported

#### Issue: Task Order / WBS Not Preserved After Import

**Cause:** WBS numbering may be resequenced during the cloning process, which can change task order compared to the original template.

**Solution:**

1. After import, open the project in the **Gantt** view
2. Review the task order and use drag-and-drop to reorder tasks if needed
3. Run the **Reschedule Tasks** action on Workspace to recalculate dates based on the corrected task order and dependencies

#### Issue: Checklist Items Missing or in Wrong Order

**Cause:** Checklist items may be cloned in a different order than the original template due to processing sequence during import.

**Solution:**

1. Open the imported tasks and review the checklist items
2. Manually reorder any checklist items that appear out of sequence
3. If checklist items are missing entirely, verify the source template has the checklist items properly configured on the Task Checklist (Krow__Task_Checklist__c) records

## 3. Deployment Checklist

### Pre-Deployment

- **Clone field sets configured** — Add all required custom fields to the Project Clone (Krow__Project_Clone) and Task Clone (Krow__Task_Clone) field sets
- **Permission set groups assigned** — Verify all users who need import access have the Klient User (Klient_User), Klient User No Currency (Klient_User_No_Currency) or Klient Admin (Klient_Admin) permission set group assigned
- **Custom settings reviewed** — Configure the Disable Default Task Owner Assignment setting based on your organization's needs
- **Templates prepared** — Enable the Project Template or Task Template checkbox on all project records intended as templates

### Testing

- **Test in sandbox** — Import a template and verify all expected fields are copied correctly
- **Verify task assignments** — Confirm imported tasks have the owner assignments you expect for your Disable Default Task Owner Assignment setting, and that placeholder assignments came across unchanged
- **Test with different users** — Verify import access works for users with each permission set level
- **Verify Reschedule Tasks** — After import, run Reschedule Tasks and confirm dates are calculated correctly

### Go-Live

- **Deploy field set changes** — Migrate Clone field set updates from sandbox to production
- **Assign permission sets in production** — Ensure all users have the appropriate access
- **User training completed** — Share the [Quick Start Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project Import&tab=quickstart) with project managers
- **Documentation shared** — Make the [Feature Reference](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project Import&tab=reference) available for detailed usage instructions
