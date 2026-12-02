---
title: "Filters and Presets"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Py8kCAC"
keywords: "create custom filter, save preset, filter tasks, view preferences, filter logic conditions, active tasks filter, workspace filters, kanban filters, resource planner filters, saved views, filter by due date, filter assigned to me, custom view"
---

# Filters and Presets

> Find out how to define filters and presets that control your view in the Workspace, Kanban and Resource Planner.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Py8kCAC)*

---

##### Table Of Contents

- [Overview](#XVIACApcxjJ)
- [Prerequisites](#XVIACArY5FL)

  - [Required Version](#XVIACARKQxO)
  - [User Permissions](#XVIACAFkGPH)

- [What Are Filters and Presets?](#XVIACAhI1HI)

  - [Good to Know](#XVIACAntqnV)

- [Create a Filter](#XVIACANoepc)

  - [Adding Conditions](#XVIACARsWqR)

    - [Operators](#XVIACAHJKOk)
    - [Values](#XVIACALCFki)

  - [Filter Logic](#XVIACA4S1rR)

    - [Tips and tricks](#XVIACAHEPcQ)

  - [Resource Planner Filters](#XVIACAealne)

- [Create a Preset](#XVIACAqibGM)
- [Related Articles](#XVIACA70SA4)

---

# Filters and Presets

# Overview

Klient has designed an array of proprietary interfaces that help you work efficiently and access all the information you need at a glance. One of the main benefits of these interfaces is that they are easy to customize thanks to **filters and presets**.

While Klient offers some predefined options, you can create your own filters and presets to view exactly what you need to see at all times. You can create custom filters and presets for the following Klient interfaces:

- [Global Workspace](https://krowsoftware.my.site.com/customer/s/article/Global-Workspace-Overview)
- [Project Workspace](https://krowsoftware.my.site.com/customer/s/article/New-Project-Workspace-Overview)
- [Global Kanban](https://krowsoftware.my.site.com/customer/s/article/Global-Kanban-Overview)
- [Project Kanban](https://krowsoftware.my.site.com/customer/s/article/Project-Kanban-Overview)
- [Resource Planner](https://krowsoftware.my.site.com/customer/s/article/Resource-Planner-Overview)

​

Keep reading to learn more about creating custom filters and presets that exactly fit your needs.

​

# Prerequisites

## Required Version

This feature is available as of **Klient v41**. However, some elements presented in this article may not be available in earlier versions. See **Notes for earlier Klient versions** below for more details.

## User Permissions

Filters and presets are available to users in all default Klient Permission Set Groups.

​

# What Are Filters and Presets?

**Filters** determine which records are displayed in an interface based on specified criteria. You can combine several filters and apply conditional logic to create precise views of your data. This is particularly useful if you have access to a large number of records and want to hide the information you don’t need at the moment.

For example, you could create a Kanban filter that only shows tasks whose **Due Date** is this week. You could then combine it with another filter that displays all tasks **assigned to you**, so that the Kanban would show your assigned tasks that are due this week.

Klient offers predefined filters for common use cases, such as the **Active Tasks** filter that hides tasks whose status is set to **Completed**. These options can even be combined with your own custom filters, making them adaptable to virtually any situation.

**Presets** help you define the way the information is presented to you on the page. A preset can include predefined or custom filters, but also other settings such as the order of columns in the Workspace or the selected grouping option in the Kanban. You can even create multiple presets to adjust your view to different types of work.

## Good to Know

- The custom filters and presets you create are only accessible to you; other users in your environment will not be able to select them.
- Task filters created from the Project Workspace are also available to use in the Global Workspace, and vice-versa.
- Similarly, presets and task filters created from the Project Kanban are also available to use in the Global Kanban, and vice-versa.

# Create a Filter

Each interface allows you to create filters for a specific object, depending on the information it displays.

In the **Global Workspace** and **Global Kanban**, you can create **project filters** and **task filters** by clicking the corresponding filter menu and selecting **New**:

![EAA60C13-BF2B-4FFE-B582-08AC6104AC3B.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GYHen&d=%2Fa%2FN3000000e7PN%2FS55KyTcZhMfTKF0f7oSKvQsyrPiEBhCkcn98dWXRmis&asPdf=false)

​

​

In the **Project Workspace** and **Project Kanban**, only **task filters** are available:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GYD1r&d=%2Fa%2FN3000000e04Y%2FHnP_J.a5E773Xbf0JfguNmQ.udwKuumMLHCHT4.iCE8&asPdf=false)

​

In the **Resource Planner**, you can filter **Project Resources** or **Klient Projects** by clicking the filter icon:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GYOI6&d=%2Fa%2FN3000000e7Qz%2FGdImpWyxdMVAL2vML_3RfJ__fuxzGrEmdJZ6QJx2msY&asPdf=false)

> **Note:** The Resource Planner offers different filter options than other Klient interfaces. See [Resource Planner Filters](#Resource_Planner_Filter) below for more information.

​

Here is how to create a new custom filter:

1. Click the desired **Filter menu** and select **New**.
2. Click **Add filter** and create the desired condition. See [Adding Conditions](#Addition_conditions) below for more details.
3. Repeat the previous step as desired to specify additional conditions.
4. As required, click **Add Filter Logic** to specify the filters’ conditional logic. See [Filter Logic](#Filter_Logic) below for more details.
5. Click **Save**, enter a filter Name in the popup, then click **Save** again.

Your new filter is now available in the filter menu. The content of the interface will change whenever you select a different filter.

![7384FACF-76F4-43F9-B2CD-15A0B773C3DB (1).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMCG&feoid=00N1P00000A2Spm&refid=0EMN300000BD1hV)

​

To edit an existing filter, simply select it, then click **Edit** in the filter menu. Don’t forget to click **Save** in the filter side panel after making the changes.

## [Adding Conditions]

In the filter side panel, the first option allows you to **Filter by owner**. This displays tasks based on related **Task Assignments** and their ownership status for the resource associated with the logged in user.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GXrkM&d=%2Fa%2FN3000000e7Vp%2FyuZIGrzFpDha2fZ2OuJ0BpoDCiOoQ2t6JbIZ6otTeYQ&asPdf=false)

​

Next, by clicking **Add Filter**, you can select a **field**, an **operator** and a **value** to specify a condition. For all accessible records, the system will look for the specified value in the given field and compare it to the operator to determine whether the record should be displayed or filtered out.

**Example:** Roxanne Green wants to create a Workspace view where only billable tasks are visible. She creates a task filter using the **Billable** checkbox field with the **Equals** operator and the value **True**. Klient will then go through all tasks in Roxanne’s Workspace and show only those for which the Billable box is checked.

All existing **fields **of the relevant object are available as filter options, but available operators and values vary depending on the selected field’s type.

### Operators

There are many types of operators that can help you capture different sets of records.

- **Equals** or **Does not equal**: Captures records that either exatcly match or do not match the field value entered.
- **Contains** or **Does not contain**: Captures records whose field value either contains or does not contain the specified text.
- **Greater than** or **Less than**: Only used with numerical values; captures records whose field value is larger than the specified number.

  - For date fields, **Greater than** means “later” and **Less than** means “earlier”.

- **Greater or equal** or **Less or equal**: Similar to Greater Than/Less Than, but also includes field values equal to the specified number.

### Values

The values you can enter depend on the filtering field’s type:

- **Text fields:** Enter any text value.
- **Lookup fields:** Enter a record ID.

  - The simplest way to get a record’s ID is to open the record page and copy the ID from the page URL:
  - ![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GYLya&d=%2Fa%2FN3000000e7XR%2FwN8U7dLpEqptlFZOpgk94k7CYxzz2cDf6Gn_e8aSTpo&asPdf=false)

- **Number, Percentage, Currency or Formula fields:** Enter any numerical value.
- **Date and Date/Time:** Select a date in the calendar tool.

  - You also have the possibility to select a **relative date** option that adjusts to the current date. For example, if you select **This Week**, the filtered view will keep updating to display records whose field value is in the current workweek.

- **Picklist or Multi-Select:** Select any number of picklist options in the drop-down menu.
- **Checkbox:** Select either **True** (checked) or **False** (unchecked).

​

> **Note:** If you want to look for null values, select the desired field and the **Equals** operator, then leave the **Value** field empty.

​

## [Filter Logic]

With filter logic, you have the possibility to craft complex filters using simple formulas. In this context, each filter is treated as a **condition** with a value of either True or False, to which one or several **logical operators** are applied.

A logical operator is a word used to alter the value of a condition, often based on its relation with other surrounding conditions. In Klient filter logic, the following operators are available to you:

- **AND:** Captures records for which conditions on both sides are true. This typically *reduces* the number of visible records.
- **OR:** Captures records for which at least one of the conditions on either side is true. This typically *increases* the number of visible records.
- **NOT:** Captures records for which the condition is false.

To apply logic to your filters, simply click **Add Filter Logic** in the filter side panel. Then, create a formula using operators, and, as needed, parentheses. The first filter in the list becomes Filter 1, the second one becomes Filter 2, and so on. Place each filter number between curly brackets, then use these numbers to apply your filter logic.

Let’s look at the example below:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GY0Nx&d=%2Fa%2FN3000000dwP9%2FBT6YN_XXLd44rJuZir1DZppmvo99ezxRoCqQ2ZtGK_0&asPdf=false)

​

In this case, there are three conditions: two that are separated by the **OR** operator, and a third one appended with **AND**. With this logic, the filter will display records whose **Due Date** is either this week OR next week, AND whose **Status** is not set to Completed.

### Tips and tricks

- As in any mathematical formula, elements inside parentheses are treated first.
- Your conditional logic must include all defined filters at least once.
- Double-check your logical statement to make sure you are not combining mutually exclusive conditions (for example, Status = In Progress AND Status = Completed), which would automatically filter out all data.

​

## [Resource Planner Filters]

The Resource Planner offers a set of predefined filters that you can combine to display specific projects and resources.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GYaXh&d=%2Fa%2FN3000000e7cH%2FcueR_JxoSt3HZJYL.Nay2OQWQy.2SV9kks5LtJRL1Rw&asPdf=false)

Resource Planner filters are based on records created within your environment. As you begin typing, a list of corresponding values appears and you can select any number of records to use as filters.

​

You will find below a description of all available filters:

- **Resources:** Enter the name of the **Project Resource(s)** whose Project Assignments you want to view in the list.

  - Check the **Unassigned** box to show assignments made for Placeholder resources.

- **Project:** Enter the name of the **Klient Project(s)** for which you want to view related Project Assignments.
- **Project Status:** Only projects with one of the selected **Status** values will be displayed in the list.
- **Account:** Only projects related to one of the selected **Accounts** will be displayed in the list.
- **Team:** If you have grouped resources into Teams in your Klient environment, select them here to display only the resources that are members of the selected team(s).

  - Read [Create and Manage Teams](https://krowsoftware.my.site.com/customer/s/article/Create-and-Manage-Teams) to learn more.

- **Queue:** If you use queues in your Salesforce environment, select them here to only display resources that are members of specific queues.

  - Read [Set Up Queues](https://help.salesforce.com/s/articleView?id=sf.queues_overview.htm&type=5) on the Salesforce support site to learn more.

- **Project Role:** Only Project Assignments for the selected **Roles** will be displayed in the list.
- **Skill:** Only resources with the selected **Skills and Certifications** will be displayed in the list.
- **Region:** Only resources associated with the selected **Regions** will be displayed in the list.
- **Practice:** Only resources associated with the selected **Practices** will be displayed in the list.
- **Location:** Only resources associated with the selected **Locations** will be displayed in the list.

​

# Create a Preset

In Klient interfaces, almost all view options can be saved in a **preset**. However, there are a few exceptions, as described in the following table:

| Interface | Saved in Presets | NOT Saved in Presets |
| --- | --- | --- |
| Workspace | Viewing modeTimeline scaleWork Breakdown Structure and task orderVisible Grid columnsColumn width and orderApplied filters | Rows’ Expand/Collapse statusBaseline toggle statusSlack time toggle statusFull Screen mode |
| Kanban | Group By valueSort By valueSort orderCompact View toggle statusApplied filters | Hide Empty Columns toggle status |
| Resource Planner | Viewing modeDate scaleSummary percentage rangesNumber/percentage toggle statusSort orderNumber of columnsBillable toggle statusActual hours toggle statusResource/Project view toggle statusApplied filters | Rows' Expand/Collapse statusLoad More view stateDate range |

> **Note for earlier Klient versions:** Presets are available on the Resource Planner as of **Klient v47.0.1**.

​

The first step in the creation of a preset for a Klient interface is to configure all the desired filters and view options as desired.

- To learn more about the **Workspace** view options, refer to our help articles about the [Project Workspace](https://krowsoftware.my.site.com/customer/s/article/Project-Workspace-Overview) and the [Global Workspace](https://krowsoftware.my.site.com/customer/s/article/Global-Workspace-Overview).
- To learn more about the **Kanban** view options, refer to our help articles about the [Project Kanban](https://krowsoftware.my.site.com/customer/s/article/Project-Kanban-Overview) and the [Global Kanban](https://krowsoftware.my.site.com/customer/s/article/Global-Kanban-Overview).
- To learn more about the **Resource Planner** view options, refer to our help article about the [Resource Planner](https://krowsoftware.my.site.com/customer/s/article/Resource-Planner-Overview).

​

Once your view is set up, click the **Preset** button in the interface toolbar and select **Save As**:

![Screenshot 2024-07-23 165434.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GY5ia&d=%2Fa%2FN3000000e7fV%2FkrV9BD59c8GAuVgNQTBfO0PEc2HgRufJkA63ejqVCx8&asPdf=false)

​

Next, enter a name for your preset and click **Save**:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GXYeb&d=%2Fa%2FN3000000dnFQ%2FVigbFeVBPGu6SVaulCfwGLgPBAQk2Gr8ebDeJUzC_OA&asPdf=false)

​

The preset you just created is now available for selection in the **Preset** menu:

![Screenshot 2024-07-23 165649.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GY0hS&d=%2Fa%2FN3000000e1Bv%2FhFrVwJAevl05LhBAmHrUTiuPmfFd_t0VBM22gR3Zm1Y&asPdf=false)

​

You can create as many presets as desired to easily switch between views. Once a new preset has been created, it becomes the default view when you open the corresponding interface. Simply select a different preset to change this default view.

To **edit** an existing preset:

1. Click the **Preset** menu and select a preset.
2. Make all the desired changes (view options, filters, etc.) directly in the interface.
3. When you are happy with what’s on screen, go back to the **Preset** menu and click **Save**.

The Preset menu also has options allowing you to **rename** or **delete** the selected preset.

To **Share **a Preset:

1. Click the **Preset** menu and select a preset.
2. Click on Share.

![Screenshot 2024-07-23 171225.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000GXwkP&d=%2Fa%2FN3000000e7ij%2FuQYF.y4cTbNxNQS90zTpy9gDEequPSVEd6.dknHwh7M&asPdf=false)

​

1. Share Preset with the list of Project Resources will provide the option to select resources.
2. Click on save.

​

# Related Articles

[Project Workspace](https://krowsoftware.my.site.com/customer/s/article/Project-Workspace-Overview)

[Global Workspace](https://krowsoftware.my.site.com/customer/s/article/Global-Workspace-Overview)

[Project Kanban](https://krowsoftware.my.site.com/customer/s/article/Project-Kanban-Overview)

[Global Kanban](https://krowsoftware.my.site.com/customer/s/article/Global-Kanban-Overview)

[Resource Planner](https://krowsoftware.my.site.com/customer/s/article/Resource-Planner-Overview)

​

​
