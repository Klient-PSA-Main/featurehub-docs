---
title: "Klient 43.5.1 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIiqCAG"
keywords: ""
---

# Klient 43.5.1 Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIiqCAG)*

---

##### Table Of Contents

- [Release Notes](#EEFACARAFe9)
- [New Features](#EEFACAcmNER)

  - [Assignment UI - Default Values](#EEFACAlWuaG)

    - [Configuration Considerations](#EEFACAZKxTm)

  - [Other Improvements & Updates](#EEFACAirYO1)
  - [Bug Fixes](#bugFixes)
  - [Installation URL](#EEFACALuDti)

---

# Klient 43.5.1 Release Notes

---

# Release Notes

This release introduces new enhancements to the Assignment UI, Workspace, minor product updates and fixes several issues/bugs.

# New Features

## Assignment UI - Default Values

  - Adding a new resource using the Assignment UI view will now auto-populate Role, Bill Rate & Cost Rate fields with default values from the selected resource.
  - ![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA1&feoid=00N1P00000A2Spm&refid=0EM4z0000047Q2I)
  - Changing the Project Resource via the Assignment UI edit modal on an existing Project Assignment locks the Role, Bill Rate & Cost Rate fields. Upon Save, the Cost Rate will be updated based on the Cost Rate of the new Project Resource and will propagate to the Project Assignment and associated Task Assignment records.
  - Changing the Role via the Assignment UI edit modal on existing an Project Assignment updates the Bill Rate and Cost Rate field values with the matching Bill Rate (from the Project Rate Card, if any) and Cost Rate (from the Resource Role Rate, if any) of the new role. Upon Save, the Project Assignmnent record and associated Task Assignment records will be updated to reflect the new Role and rates.
  - Updating the Bill Rate via the Assignment UI edit modal updates the Bill Rate of the Project Assignment and will propagate the new Bill Rate to associated Task Assignment records.
  - Updating the Cost Rate via the Assignment UI edit modal will update the Cost Rate of the Project Assignment and will propagate the new Cost Rate to associated Task Assignment records.

​Read more about the [Workspace Assignment View](https://klient.force.com/customer/s/article/Workspace-Assignment-View).

###
Configuration Considerations

If you are already using the Assignment UI, then just give access to the Bill Rate and Cost Rate fields on the Project Resource object.

​

If you are configuring the Assignment UI feature for the first time, ensure access is given as follows:

​

**Object**: READ access to Klient Project (Krow__Project__c)

**Fields**: READ access to Name, Rate Card (Krow__Rate_Card__c)

​

**Object**: READ access to Project Role (Krow_Role__c)

**Fields**: READ access to Name

​

**Object**: READ access to Project Resources (Project_Resources__c)

**Fields**: READ access to Name, Project Role (Project_Role__c), Bill Rate (Krow__Bill_Rate__c), Cost Rate (Cost_Rate__c)

​

**Object**: READ access to Project Rate Card (Krow_Rate_Card__c)

**Fields**: READ access to Active (Krow__Active__c)

​

**Object**: READ access to Project Rate Card Roles(Krow_Rate_Card_Role__c)

**Fields**: READ access to Bill Rate (Krow__Bill_Rate__c)

​

**Object**: READ and WRITE access to Project Assignments (Project_Assignment__c):

**Fields**: READ access to AssignmentUI Order (AssignmentUI_Order__c), Project Hours (Krow__Project_Hours__c), Scheduled Revenue (Krow__Scheduled_Revenue__c), Klient Project (Krow_Project__c). READ and WRITE access to Role (Krow__Role__c), Project Resource (Project_Resource__c), , Bill Rate (Krow__Bill_Rate__c), Cost Rate (Krow__Cost_Rate__c)

​

**Object**: READ access to Resource Role Rates (Resource_Role_Rate__c)

**Fields**: READ access to Cost Rate (Krow__Cost_Rate__c), Role (Krow__Role__c), Project Resource (Krow__Project_Resource__c)

---

​

# Other Improvements & Updates

  - **New Fields on Project object**

    - Budget Status (picklist) - An indication of the Budget Status for Project

      - Red
      - Amber
      - Green

    - Budget Status Indicator - A visual indication of the Budget Status for Project. Can be modified by changing the Budget Status picklist
    - Schedule Status (picklist)- An indication of the Schedule Status for this Project

      - Red
      - Amber
      - Green

    - Schedule Status Indicator - A visual indication of the Schedule Status for Project. Can be modified by changing the Schedule Status picklist.
    - Scope Status (picklist) - An indication of the Scope Status for Project

      - Red
      - Amber
      - Green

    - Scope Status Indicator - A visual indication of the Scope Status for Project. Can be modified by changing the Scope Status picklist
    - Project Health Indicator - A visual indication of the Project Health for this Project. Can be modified by changing the Project Health picklist.

  - **New Field on Task object**

    - Proposed Solution - Description of proposed solution (rich text field)

  - **Project Workspace:** Users now have the ability to use the menu bar options while being in full screen.

    - ![image (1).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA1&feoid=00N1P00000A2Spm&refid=0EM4z0000047Q2N)

  - Case [00006110](https://krowsoftware.lightning.force.com/lightning/r/5004z00001eRXFUAA4/view):  Project owner is now able to delete tasks inherited from a project/task template on his own project.
  - Case [00005181](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z3JgxAAF/view): Error message is updated to “You do not have permission to delete the project” if a user other than the project owner tries to delete a Project.
  - Case [00006125](https://krowsoftware.lightning.force.com/lightning/r/5004z00001eWKK8AAO/view): Updating Cost Rate via the Assignment UI edit modal will update the Cost Rate of the Project Assignment and related Task Assignments to reflect the new rate.
  - An error message is shown if Task Assignment Schedule cannot be added due to the project resource not having a work schedule set up. This error will also be shown in case user tries to assign a resource who has no work schedule on a task that has Estimated Hours populated.
  - Case [00006132](https://krowsoftware.lightning.force.com/lightning/r/5004z00001eWQhpAAG/view): Import from Expensify button from the Expense Report object tab is no longer available.
  - Case [00006271](https://krowsoftware.lightning.force.com/lightning/r/5004z00001eYOeeAAG/view): Xero integration API has been updated. *If tax type = 'VAT' , send OUTPUT2; if tax type = null or 'none' or 'Exempt' , send EXEMPTOUTPUT; if tax type = “Zero-Rated” , send ZERORATEDOUTPUT else send OUTPUT.*
  - Case [00005768](https://krowsoftware.lightning.force.com/lightning/r/5004z00001cFLioAAG/view): Xero Integration now only syncs Non-Vendor expenses.

​

## [Bug Fixes]

  - Case [00005288](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z3vQTAAZ/view): Retainer Projects that have Bill On Overage = FALSE now display the correct Actual Hours.
  - Case [00005994](https://krowsoftware.lightning.force.com/lightning/r/5004z00001diUb7AAE/view): When custom setting Timesheet Configuration > Split Project/Task Fields = TRUE, users with the proper permissions are now able to edit the project and task on the Time Entry UI section of a Timesheet record.
  - Case [00006162](https://krowsoftware.lightning.force.com/lightning/r/5004z00001eWhj6AAC/view): Users can now modify existing Survey Question records.
  - Case [00005608](https://krowsoftware.lightning.force.com/lightning/r/5004z00001Z5rZAAAZ/view): Issue with not being able to load Klient roadmap project Gantt on Klient Community is now fixed
  - Correct Project name is now showing on the edit task panel when switching between tasks on Kanban Board.
  - If there is a resource assigned to a task with 2 different roles and one of the task assignments is deleted using the Schedule tab, it's now no longer deleting both project assignments for that resource.
  - In Workspace Grid, the rare condition of creating a new task and then instantly dragging & dropping it which caused the grid to break is now fixed.

​

# Installation URL

Contact Klient Support if you would like to upgrade to this version.

​
