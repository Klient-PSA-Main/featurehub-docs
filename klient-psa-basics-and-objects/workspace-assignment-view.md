---
title: "Workspace Assignment View"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJqJCAW"
keywords: "assignment view, hours per resource column, workspace views, project assignment columns, breakdown of assigned hours, subtotals workspace, add project assignment, view assigned hours by person, workspace grid assignment, scheduled revenue column, assignment view field set, assignment view fields, assignment view header, AssignmentUI"
---

# Workspace Assignment View

> Learn how to navigate through your project using the Assignment View of the Klient Workspace.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJqJCAW)*

---

##### Table Of Contents

- [Overview](#TBfACA5ACPd)
- [Prerequisites](#TBfACAOSFTB)

  - [User Permissions](#TBfACAMsVvc)
  - [Existing Data](#TBfACAaE0o1)

- [How to Access](#TBfACAM7HXw)
- [Navigation](#TBfACAwWoeU)

  - [Assignments](#TBfACAXyObo)

- [Related Articles](#TBfACAKNU0j)

---

# Workspace Assignment View

# Overview

In Klient, the Workspace is an interface that gives you an overview of your tasks and the relationship between them. It is a highly customizable view with a click-and-drag design that makes it easy to organize your work the way you like it.

The Workspace offers different viewing modes, including the **Assignment view**, which presents a breakdown of assigned hours for each Project Resource related to the Klient Project, alongside the Workspace Grid.

# Prerequisites

## **User Permissions**

The Workspace Assignment view is available to users in all 4 default Klient Permission Set groups.

## **Existing Data**

- In order to use the Workspace Assignment view from the **Project Workspace**, you need access to at least one Klient Project.
- If you use the **Project Workspace** to view a Klient Project without any related Klient Tasks, then the Workspace Assignment View will display as empty.

# How to Access

The Workspace Grid view is available from the Project Workspace. It is not available on the Global Workspace.

To open the Project Workspace, simply go to a Klient Project’s detailed page and click the **Workspace** button in the project toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHwbc&d=%2Fa%2FN3000001PGaT%2FQQCamuWiJkjfIEDvbi1JdPergej2Hw63mucNpzrypSM&asPdf=false)

Then, expand the **Viewsmenu** and select **Assignment**:

![image.png](https://klient.quip.com/-/blob/VMBAAAGZeCG/xb9_5nJJVDwyOq8U_w-gTA)

# Navigation

> **Note:** The elements presented in this section reflect Klient’s default page layouts. Customizations added by your organization will not be shown here.

## **Assignments**

In the Assignment view, the Workspace is divided in two sections. On the left side is the Grid view’s cascading folders (click here to learn more about the Workspace Grid View). On the right side, you will see a column for each Project Assignment within the Klient Project:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHQ2O&d=%2Fa%2FN3000001Ov4c%2F3IaDsyWE6095_inTpQCReAD9djLBaNXcfd_109YQDSM&asPdf=false)

Right-click anywhere within the Assignment view to display some additional options:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHoZB&d=%2Fa%2FN3000001PGgv%2FPXlusivTvqXR9A__DnHx3jRAu301BqxNBtstLCqrq34&asPdf=false)

- **Move Column Left/Right:** Changes the order of the columns in the view.
- **Add Project Assignment:** Launches a popup window where you can select a Project Resource to create a new Project Assignment.
- **Delete Project Assignment:** Deletes the selected Project Assignment. This can only be done if there are no Task Assignments added to the Project Assignment.
- **Subtotals:** Check this box to add a row under each Parent Task that displays the sum of all Hours and Scheduled Revenue for this Task and all its Child Tasks.

The header of each Assignment view column displays the fields of the **AssignmentUI_Fields** field set on the Project Assignment object — in most orgs, the **Project Resource**, the **Role** and the **Bill Rate**. Your Salesforce administrator can change these fields in **Setup > Object Manager > Project Assignment > Field Sets > AssignmentUI_Fields**. We recommend keeping 3 to 5 fields so the column headers stay readable. Click the **pencil icon** to edit those fields directly from the Workspace.

Each column shows two numbers:

- **Hours:** The total assigned hours, taken from the Task Assignment related to this Klient Task. To edit this number, double-click it, enter the new value and press **Enter**.
- **Scheduled Revenue:** The expected revenue of this Task Assignment, calculated from the assigned Hours and the Bill Rate. This value cannot be edited directly; it will recalculate each time you update the Task Assignment.

The top row is read-only and indicates the totals for all Task Assignments in each Project Assignment. Moreover, the values in rows with Parent Tasks do not include Child Tasks.

Another way to make changes to the scheduled hours is from the Task Panel:

1. Click the **pencil icon** next to the desired Klient Task’s name to open their Task panel:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHwjf&d=%2Fa%2FN3000001PGiX%2Fdk.7KpbK363AaRmlcgdrKoDiVDyagsxUUyhVHP11h.U&asPdf=false)

​

1. In the Task panel that opens, go to the **Schedule **tab.
2. In the Assigned Resources table, edit the value in the **Hours or % columns** for the desired rows, then press **Enter**.

> **Note:** If you make an assignment based on percentage, the hours will be calculated based on the Project Resource’s Work Schedule in the defined date range, and vice-versa.

The values under Hours and Scheduled Revenue will be recalculated based on the changes you made. You may need to refresh the Workspace to see the updated values:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IIEzr&d=%2Fa%2FN3000001PBSl%2FFQHUInK5Ts8lI042u36nnyDuq_8BOB8uknd5w_r0T34&asPdf=false)

# Related Articles

[Project Workspace Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Workspace-Overview)

[Workspace Grid View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Grid-View)

[Workspace Timeline View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Timeline-View)
