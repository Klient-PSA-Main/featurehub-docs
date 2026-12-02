---
title: "Project Board"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA01P000000MMWDSA4"
keywords: "kanban, kanban board, task board, card view, board view, agile board, sprint board, drag and drop tasks, move task between columns, group tasks by status, group tasks by sprint, group by priority, sort task cards by date, task cards, swimlanes, update task status quickly, create task from board, task panels, checklist on task card, log time from task card, load more tasks, task column view"
---

# Project Board

> The Project Board is an easy way to manage your tasks from the Klient Projects tab. It allows you to group task cards into columns by a number of different attributes, easily access information about tasks, and update th

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA01P000000MMWDSA4)*

---

## Table of Contents

[**Prerequisites**](#Prerequisites)

[Required Version](#Required_Version)

[User Permissions](#User_Permissions)

[Existing Data](#Existing_Data)

[**How to Configure**](#How_to_Configure)

[Add the Project Board to Your Klient Project Record Page Layout](#Add_the_Project_Board_to_Your_Klient_Projects_Page)
[Edit Values in Project Board “Sort Fields” Field](#Edit_Values_in_Project_Board_Sort_Fields_Field)
[Select Which Fields Show on Task Cards and the New Task Window](#Select_Which_Fields_Show_on_Task_Cards_and_the_New_Task_Window)
[Choose Which Panel View Details Icon Opens by Default](#Choose_Which_Panel_View_Details_Icon_Opens_by_Default)
[Enable Task Card Status Updates Only](#Enable_Task_Card_Status_Updates_Only)

[**How to Use**](#How_to_Use)

[Access the Project Board](#Access_the_Project_Board)
[Group Tasks by Project Attribute](#Group_Tasks_by_Project_Attribute)
[Sort Task Cards with Date Fields](#Sort_Task_Cards_with_Date_Fields)
[Search the Project Board](#Search_the_Project_Board)
[Update a Task’s Status Directly from the Task Card](#Update_a_Tasks_Status_Directly_from_the_Task_Card)

[Default Icons](#Default_Icons)
[Contextual Icons](#Contextual_Icons)

[Use Task Card Icons to Access Task Information Panels](#Use_Task_Card_Icons_to_Access_Task_Information_Panels)
[Load More Tasks in a Column](#Load_More_Tasks_in_a_Column)
[Create New Tasks from the Project Board](#Create_New_Tasks_from_the_Project_Board)

---

# [Prerequisites]

## [Required Version]

This feature is available as of Klient 39.2.

## [User Permissions]

| <br> To create new tasks on the **Project Board** | <br> Requires the create object level permission on the **Klient Task** object |
| --- | --- |
| <br> To configure which fields appear on task cards | <br> Requires access to the **Project Task Board Fields** fieldset in the **Klient Task **object |
| To configure which fields appear on the **Create New Task** window | Requires access to the **Project Task Board Add**fieldset in the **Klient Task**object |
| To configure which date-based fields appear in the **Sort Fields **drop-down list | Requires access to the **ProjectTaskBoard-SortFields** field set in the **Klient Task** object |
| To **Enable task status updates only** and, optionally, give project administrators the ability to edit tasks when this is true | Requires access to the **Klient User Configuration** custom setting |

## [Existing Data]

Using the **Project Board** requires the following data to be in your Klient system:

- **Project record** - To view the project board, a project needs to exist
- **Task records** - Since project board displays the list of tasks related to a project
- **Project Resources** - Since tasks can be assigned to project resources

  - Project resource roles should be **Active** so that they appear

# [How to Configure]

## [Add the Project Board to Your Klient Project Record Page Layout]

If you’re upgrading from a version of Klient earlier than 39.2 and are using the `projectBoardComponent` component as part of your page layout in **Klient Projects, **it will automatically be upgraded to the new **Project Board**.

If you don’t have the `projectBoardComponent` component in your **Klient Projects **page layout, or are using the `Project_Board_View_Lightning` component, please take the following steps to add the **Project Board** to your page layout:

1. As a **System Administrator**, click the ! icon and click **Edit Page**.

!

This will bring you to the **Lightning App Builder** to edit the **Klient Project **record page.

!

1. Click **Add Tab** and add a component tab that you name `Board`.

!

1. From the **Components** list, drag and drop `projectBoardComponent` to the area where it says **Add Component(s) Here**. (Do not confuse this with `Project_Board_View_Lightning`, which is a different component.)

!

Now, when you visit your a project record page, you will see your **Project Board** under the **Board **tab.

!

###

## [Edit Values in Project Board “Sort Fields” Field]

To add, remove, or reorder available options in the **Sort Fields** drop-down list:

1. Click ! and click **Setup**.
2. Navigate to the **Object Manager** tab.
3. Search for the `klient task` and click on the **Klient Task** object.
4. Click **Field Sets**.
5. Click **ProjectTaskBoard-SortFields**.
6. Drag and drop the fields you would like to have in this field set. (Note: You only use date-related fields tied to a task record for the **Sort Fields** drop-down list.)

  1. You only use date-related fields tied to a task record for the **Sort Fields** drop-down list.

7. Reorder them as you like.
8. Click **Save**.

## [Select Which Fields Show on Task Cards and the New Task Window]

In order to add the fields you wish to see on **Project Board** task cards and the **New Task** window that appears when you click the !icon in a column, a **System Administrator** must:

1. Click ! and click** Setup**.
2. Navigate to the **Object Manager** tab.
3. Navigate to the **Klient Task **object after searching for `klient task`.

!

1. Select **Field Sets** on the sidebar.

!

1. Click **Project Task Board Fields** to edit the fields that will show on **Project Board** task cards.

!

!

The following fields are required and will always appear on a task card:

- **Task Name**
- **Account*** (will be removed as a requirement in a later version)*
- **Due Date**
- **Owner/Task Assignee**

1. Click **Project Task Board Add** to edit the fields that appear in the **New Task** window.

!

!

## [Choose Which Panel View Details Icon Opens by Default]

When you click the ! icon on a project board task card, you can choose to have the **Schedule **panel or **Time **panel open by default instead of the **Details **panel. To make this change, you will need to modify one of two fields in the **Klient User Configuration** custom settings.

!

***Default to the Schedule Panel***

Make sure that the **Default to Task Schedule Tab** field is checked in the **Klient User Configuration** custom settings, and that **Default to Task Time Tab **is unchecked.

***Default to the Time Panel***

Similarly, make sure that the **Default to Task Time Tab **field is checked in the **Klient User Configuration** custom settings, and that **Default to Task Schedule Tab **is unchecked.

## [Enable Task Card Status Updates Only]

To activate a setting where only task status updates will be allowed on task cards, check the **Enable Task Status Updates Only** field in the **Klient User Configuration** custom setting.

!

If the **Project Admin **field is checked in the **Klient User Configuration** custom setting, it will supersede the **Enable Task Status Updates Only** field—allowing project admins to do more than just update task cards’ statuses, even if this setting is checked.

!

# [How to Use]

## [Access the Project Board]

You can access the Project Board from the **Klient Projects** tab.

1. Click the **App Launcher** and search for `klient projects`. click **Klient Projects**.
2. Click the name of the project that you want to access in a **Project Board** view.
3. Click the **Board** tab in the project record.

!

## [Group Tasks by Project Attribute]

The **Group By** allows you to choose which attribute you would like to use to group tasks into columns on the **Project Board**.
!

The following options are available by default:

| **Group By Attribute** | **Details** |
| --- | --- |
| ``` Constraint Type ``` | Group tasks by whether they need to start or end by a certain date. |
| ``` Duration Scale ``` | Group tasks by the duration scale (hour/minute/day). |
| ``` Item Id ``` | Group tasks by their item ID. |
| ``` Priority ``` | Group tasks by Low/Normal/High priorities. |
| ``` Scheduling Mode ``` | Group tasks by Normal, Fixed Effort, and Fixed Duration. |
| ``` Sprint ``` | Group tasks by the sprint number assigned to them. |
| ``` Status ``` | Group tasks in a standard Kanban task status view. |
| ``` Task Type ``` | Group tasks by Time & Material, Fixed Fee, Milestone, and any other task types. |
| ``` Visibility ``` | Group tasks by who can see them (All, Internal, or Customer). |
| ``` Currency ISO Code ``` | Group tasks by the ISO code of the country whose currency applies to the task (appears only when multi-currency is enabled) |

The **Group By **drop-down on the **Project Board** will automatically include all picklist-type fields on the **Klient Task** object.

## [Sort Task Cards with Date Fields]

You can sort task cards based on a number of different date fields.

**Sort Fields** allows you to select which date field you would like to use to sort task cards.

!
By default, task cards are sorted by `Created Date. `

Here is the default list of options:

| **Sort Fields** | **Details** |
| --- | --- |
| `Created Date` | Sort tasks by the date the task was created. |
| `Start Date` | Sort tasks by the date the task is scheduled to start. |
| `Due Date` | Sort tasks by the date the task is due for completion. |

You may wish, for example, to add the `Last Modified Date` option. [Read how here.](#Edit_Values_in_Project_Board_Sort_Fields_Field)

The **Sort Order** field allows you to choose sort task cards in ascending (`ASC`) or descending (`DESC`) order.

!

## [Search the Project Board]

The **Find** search box allows you to search for tasks cards based on the text that appears in their field values.

Type your search text in the **Find **field to search all fields values on visible task cards. *(Note: The fact that you cannot yet search for all task cards—both visible and not-yet-loaded—is a known issue that will be addressed in a future release. For now, a workaround is to use the **Load All Tasks** buttons at the bottom of every column before performing your search.)*

Use **Find **to narrow in on the tasks cards you’re looking for.

!

## [Drag and Drop Task Cards]

You can drag and drop task a card from one column to another to update its value for the related **Group By **attribute (task record field).

!

###

## [Update a Task’s Status Directly from the Task Card]

If the **Status **field is included on the task card field set, you can update a task’s status using the drop-down list on the task card itself.

!

## [Use Task Card Icons to Access Task Information Panels]

Task cards on the **Project Board** display a set of icons that allow you to quickly access more information tied to your task.

!

### [Default Icons]

The following icons are shown on **Project Board** task cards by default:

- The !icon allows you to quickly access a task’s **Details** panel on the right side of the Project Board view.
- The ! icon allows you to navigate directly to the task record in Salesforce. (This opens in a new tab in the Salesforce console.)

***The View Edit Panel Icon ***!

Click on the !icon, to see the **Details** panel for your task.

!

***The View in Salesforce Icon ***!

Click the ! icon to navigate directly to the task record, which will open in a new browser tab.

!

### [Contextual Icons]

The following icons are contextual—they only shown when the relevant information exists in a task:

- The ! icon allows quick access to task checklists.
- The ! icon shows past time entries and allows you to also track more time.
- The !icon gives you access to all files attached to a task and the ability to upload new files.

***The Checklist Icon ***!

Click the ! icon to see the **Checklist** panel for your task.

!

***The Time Icon ***!

Click the !icon to see the **Time** panel for your task.

!

***The Attachments Icon ***!

Click the !icon to see the **Files** panel for your task.

!

## [Load More Tasks in a Column]

For performance, we’ve set the **Project Board **to load just 25 task cards per column by default. You can use two buttons at the bottom of each column you can use to load any remaining tasks: **Load More Tasks** and **Load All Tasks**.

!

These buttons will not appear when there are no remaining tasks to load in a column.

## [Create New Tasks from the Project Board]

Use the !icon at the top of one of the project board columns to create a new task. A **Create New Task** window will appear where you can enter the task details.

[Read how you can select which fields show on task cards and the New Task Window](#Select_Which_Fields_Show_on_Task_Cards_and_the_New_Task_Window).
