---
title: "Klient 43.7 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIjjCAG"
keywords: ""
---

# Klient 43.7 Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIjjCAG)*

---

##### Table Of Contents

-

  - [Major Considerations](#MajorConsiderations)
  - [New Klient Permission Set Groups](#PfdACA9afAU)

    - [Configuration Considerations](#PfdACAX1tVC)

[New Features](#PfdACAZz0lB)

- [Onboarding Wizard](#PfdACAIXw8V)

  - [Configuration Considerations](#PfdACAw0jSc)

- [Global Workspace on New Technology](#PfdACA4itVr)

  - [Configuration Considerations](#PfdACAN4nyi)

- [Global Workspace - New Views & Right Click Fieldset ](#PfdACAWL1of)

  - [Configuration Considerations](#PfdACATulOy)

- [Other Improvements & Updates](#PfdACA3Xx8A)

  - [Configuration Considerations](#PfdACA9GAby)

- [Installation URL](#InstallationURL)

---

# Klient 43.7 Release Notes

This release introduces major changes to the Klient Permission set model, along with brand new exciting features such as the Onboarding Wizard, an improved new Global Workspace (opt-in) and other minor enhancements

---

# [Major Considerations]

## New Klient Permission Set Groups

- In an effort to improve flexibility, control, ease of onboarding and ongoing maintenance on its platform, Klient is now offering 4 new **Permission Set Groups** based on different personas. We recommend using them as is, but it is possible to add muting permission sets to these groups to hide certain fields/objects, or new custom permission permission sets to make additional custom fields visible to user assign these PS Groups.
- [Click here](https://klient.force.com/customer/s/article/Klient-Permission-Set-Groups) to view a detailed article on the new Permission Set Groups and the changes mentioned below.
- Please note that by releasing these new permission set groups, we will no longer be maintaining the **Klient User, Klient Admin, Klient Guest User, Klient Survey Scheduler and Klient Minimum Permission Set **permission sets. As such, all our current customers will need to start using the new permission set groups to benefit from future upgrades.
- New Permission Set Groups:

  - Klient User
  - Klient User No Currency
  - Klient User Read Only
  - Klient Admin

- Changed Oganization-Wide Default Sharing Settings. [Click here](https://klient.force.com/customer/s/article/Klient-Permission-Set-Groups#BMQACASjiDV)  for more details on the specific changes.

  - Note that if you are migrating from a previous version, you will keep your previous OWD as the upgrade does not change your sharing settings.

- Added 2 New Tabs:

  - Timesheet Splits Tab
  - Work schedules Tab

- Renamed Klient PM App to Klient PSA.

​

### Configuration Considerations

For customers migrating from a version prior to v43.7:

- For each user that has the Klient User permission set, we recommend to:

  - remove Klient User from the Permission Set Assignments in their User setup page.
  - Add Klient User permission set group to the Permission Set Group Assignments in their User setup page.
  - ![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047PwK)

- For each user that has the Klient Admin permission set, we recommend to:

  - Remove Klient Admin from the Permission Set Assignments in their User setup page.
  - Add Klient Admin permission set group to the Permission Set Group Assignments in their User setup page.
  - ![image (1).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047Pwe)

​

# New Features

## Onboarding Wizard

- The goal of this wizard is to accelerate the customer onboarding process by guiding new customers through a quick & streamlined data configuration path.
- You can open the wizard from a new tab called **Onboarding Wizard** in the Klient Config App.
- If you have already configured Klient, you can still leverage the Onboarding Wizard to review your configuration and keep your configuration data up to date.
- The Onboarding Wizard allows you to configure the following objects in Klient:

  - Holidays
  - Organizations
  - Practices
  - Regions
  - Locations
  - Project Roles
  - Project Rate Cards
  - Project Resources
  - Work Schedules
  - Time Off Types
  - Expense Types
  - Billing Types

- [Click here](https://klient.force.com/customer/s/article/Onboarding-Wizard)  for a more detailed overview of the Onboarding Wizard.

![image (2).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047Pwy)

![image (3).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047Px3)

![image (4).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047PxD)

​

### Configuration Considerations

To use this feature, you can assign the **Krow Admin** Permission Set Group to the user you want to be able to use the wizard.

Alternatively, you can also add specific permissions to a custom permission set as described [in this article](https://klient.force.com/customer/s/article/Onboarding-Wizard#LMLACAacgJo).

---

## Global Workspace on New Technology

- For better performance and enhanced UX while working with numerous projects, we have upgraded the tech stack of Global Workspace.
- Migrating to new Global Workspace is an opt-in feature, meaning Old Global Workspace will still be available to use and you can choose when to upgrade to new technology by following the configuration considerations below.

​

### Configuration Considerations

- To opt-in to use new Global Workspace, you can do the following:

  - Create a new custom list button named “Workspace” on Klient Project object

    - In the custom button link the page WorkspaceFwd
    - ![image (5).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047PxN)

  - In the List View Button Layout, Hide the existing Global Workspace button and add your newly created Workspace button

    - ![image (6).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047PxS)

  - Create a new custom Visualforce tab and link the new Visualforce page Workspace

    - ![image (7).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047Pxc)

  - Create a new permission set (PS) and add the new workspace tab in it as visible. Add this PS to the relevant PS Group(s).
  - Finally, create a muting PS to hide the previous Global Workspace tab from the PS Group.

    - ![Untitled.jpg](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047Pxm)

---

## Global Workspace - New Views & Right Click Fieldset

- Filter tasks quickly by using new views in Global Workspace:

  - **Task Only** - When this view is checked, it will hide the parent projects and will only show the tasks
  - **Milestone **- This view will show all the projects but only milestone task(s).
  - **Parent Project** - In this view, if checked, the expected behavior is that if any project has a parent project then it will get indented on the task level of that project.

- ![Views.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047Py1)

​

- Cosmetic improvements to the different modes selection:

  - ![Dropdown_layout.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047Py6)

- You can now personalize which project and task columns appear in Global Workspace grid by simply right clicking on the column headers to show/hide columns.

  - ![image (8).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047PyB)

- Re-order the columns in the Global Workspace by left clicking on the column and dragging it to the position you prefer. This will be saved the next time you load the page.

  - ![image (9).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047PyG)

​

### Configuration Considerations

- To configure which fields appear in the Other Project Columns, the field set to update is **Krow__GWorkspace_Project_Columns** in Klient Project object.

​

---

## Other Improvements & Updates

- No apex class in Klient Managed package is under API version 33 now.
- New Fields introduced to better calculate Cost Amounts and Margins.

  - New Fields on Project Object:

    - **Non-Billable Cost Amount (Logged) **= *Total project resource cost amount from all saved non-billable timesheets.*
    - **Total Cost Amount (Logged)* ***(Formula = Billable Cost Amount (Logged) + Non-Billable Cost Amount (Logged))
    - **Non-Billable Expense Cost (Logged)** =* The calculated Non-Billable Expense Costs for this project from all saved Non-Billable Expenses.*

  - Updated Field on the project:

    - **Margin (Logged)** =

      - **Old Formula:** Billable Amount(Logged) - (Billable Cost Amount(Logged) + Expense Cost)
      - **New Formula:** Billable Amount (Logged) - (Total Cost Amount (Logged) + Non-Billable Expense Cost (Logged))

  - **Utility for recalculating Non-Billable Expense Cost (Logged) field on a project**: A Utility is added on the Utility tab with "Recalculate Non-Billable Expense Cost (Logged) on the project".
  - **Note:** Non-Billable Expense Cost (Logged) is calculated from the "Pre-Tax Amount" of all saved Non-Billable Expenses as a similar Expense Line's "Pre-Tax Amount" field considering to calculate "Expense cost" on the project.

​

### Configuration Considerations

For customers migrating from a version prior to v43.7:

- The help text for Margin (Logged) has changed, but the upgrade will not update help text. We recommend you change it to the following new help text:

  - The project margin is calculated as the Billable Amount (Logged timesheets) - (Total Cost Amount (Logged timesheets) + Non-Billable Expense Cost (Logged)).

- Run the utility “Recalculate Non-Billable Expense Cost (Logged)” to recalculate the margins on your ongoing projects.

  - ![image (10).png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWA4&feoid=00N1P00000A2Spm&refid=0EM4z0000047Pya)

- We also recommend that you add the three new fields to your Project page layout.

​

## Bug Fixes

- “List index out of bounds: 1 error" on Survey Scheduler is now fixed.
- Now we will be able to execute Update task Parent track job for a single Project, also if parent and child task are not in sync we can execute this job for that project.
- Case [00006273](https://krowsoftware.lightning.force.com/lightning/r/5004z00001eYR6TAAW/view): Issue with not being able to modify tasks on a project when I'm the owner is the fixed.

# [Installation URL]

Contact Klient Support if you would like to upgrade to this version.​

-

  -
