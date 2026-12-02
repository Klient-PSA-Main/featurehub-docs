---
title: "Assign Project Resources"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL5ZCAW"
keywords: "assign team member to task, add resource to project, task assignment, project assignment, staff a project, allocate work, assign work to people, who works on what, add assignee, book resource, assign from workspace, task side panel assign"
---

# Assign Project Resources

> Now that you have modelized the project in your Klient environment, learn how to assign the work to the right team members with Task Assignments.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL5ZCAW)*

---

##### Table Of Contents

- [Overview](#CHKACAPRHrj)
- [Prerequisites](#CHKACAaWzOV)

  - [Required Version](#CHKACAmj7rR)
  - [User Permissions](#CHKACARr2IF)
  - [Existing Data](#CHKACAuZ9qR)

- [What Are Project Assignments and Task Assignments?](#CHKACAYE1Tz)

  - [Working with Task Assignments](#CHKACALjSUW)
  - [Example](#CHKACAgsXbN)

- [Assign Klient Tasks to Project Resources](#CHKACAv2Nvx)

  - [From the Assignment View](#CHKACAL5YDm)

    - [Create a Project Assignment](#CHKACAznmzi)
    - [Assign a Klient Task to a Project Resource](#CHKACAE6uG3)

  - [From the Task Side Panel](#CHKACAoXGGj)

    - [Assign a Project Resource](#CHKACAJI5zM)
    - [Editing Task Assignments](#CHKACAdQ8M2)

  - [From the Workspace toolbar](#CHKACAdKfTx)

- [Related Articles](#CHKACAJJG7r)

---

# Assign Project Resources

# Overview

Once you have created your project and divided it into tasks, the next step is to assign each task to the relevant team members. Assignments are one of the most important concepts when working with Klient. They help you define who works on what, and determine the projects and tasks each Project Resource can view, work with, and select when filling in their timesheets.

In this article, we will take you through the fundamentals of Project Assignments and Task Assignments. Then, you will learn how to assign Project Resources to your Klient Tasks from the Workspace.

# Prerequisites

## **Required Version**

This process is available on all Klient versions. However, please note that some specific features mentioned in this article may not be available on earlier versions of Klient.

## **User Permissions**

To assign a Project Resource to a Klient Task, the user needs to be added to one of the following permission groups:

- Klient User
- Klient User No Currency
- Klient Admin

## **Existing Data**

In order to assign a resource to a task, you will need the following data in your Klient system:

- At least one active Klient Project
- At least one active Klient Task within that Klient Project
- At least one active Project Resource with a Work schedule

# What Are Project Assignments and Task Assignments?

As their names indicate, Project Assignments are used to assign a Project Resource to a specific Klient Project, and Task Assignments establish a link between a Project Resource and a Klient Task record. While they both use key information from related records to generate schedules, Project Assignments are mostly used during the planning phase of a project when tasks haven’t been defined yet. As such, we will focus on Task Assignments for now.

For more details, read our help articles about the [Project Assignment](https://krowsoftware.my.site.com/customer/s/article/Project-Assignment-Object) and [Task Assignment](https://krowsoftware.my.site.com/customer/s/article/Task-Assignment-Object) objects.

## **Working with Task Assignments**

A Task Assignment is the association of a Project Resource to a Klient Task. Klient automatically creates a Task Assignment record when you assign a resource to a task. This record contains all of the details of the assignment, such as the start and end date of the assignment, and the number of hours the resource is expected to work on the task.

When you assign a Project Resource to a task, Klient looks for an existing Project Assignment for that resource on the Klient Project, and automatically creates one if it does not exist. A Project Assignment gives the specified Project Resource access to the Klient Project, so the resource can view the project record, contribute to the project and log time against it.

You can assign multiple resources to a single task if the work requires more than one team member. You can also assign the same Project Resource to different Klient Tasks within a project.

## Example

Roxanne Green is taking the lead on your website design project. She will be working with Jenny Red, the solution architect, and Jules Birdie, the designer.

All three resources will be working together in the initial brainstorm, but then, tasks will be split among the team. Jenny will work on the back end, Jules will design the layout, and Roxanne will write the content.

Let’s assume that the Klient Project and related Klient Tasks already exist in Klient. In this scenario, the following would be created :

- Three Project Assignment records related to the** website design Klient Project**: one each for Roxanne, Jenny and Jules.
- Three Task Assignment records related to the **brainstorm Klient Task**: one each for Roxanne, Jenny and Jules.
- One Task Assignment record related to the **back-end Klient Task** for Jenny.
- One Task Assignment record related to the **design Klient Task** for Jules.
- One Task Assignment record related to the **content writing Klient Task** for Roxanne.

# Assign Klient Tasks to Project Resources

You can assign Project Resources to tasks from the **Project Workspace**. To access it, simply type the name of the desired Klient Project name in the search bar, or select it from a Klient Projects list view. Then, click the **Workspace** button in the toolbar:

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/o3yL80ARqGQ7mHje_L7FEQ)

## **From the Assignment View**

The Workspace **Assignment View** provides a quick overview of all the Project Resources already assigned to the project and offers a quick and convenient way to assign additional Project Resources to the project. It also shows the number of hours assigned to each Project Resource for tasks, and lets you quickly assign additional hours.

To display the Assignment view, simply select **Assignment** in the Workspace Views menu:

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/0gdbamjk2GNOvGgmdzdbFw)

In the Assignment view, the Workspace is divided into two sections. On the left side are the Klient Tasks represented as cascading folders. On the right side, you will see a column for each Project Resource assigned to the Klient Project:

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/kyucaFiffj0bw-IRvXUxtQ)

For example, in the illustration above, we can see three Project Assignments:

- Roxanne Green with the role of Enagement Lead
- Jenny Red with the role of Solution Admin
- Vic Marlowe with the role of Solution Admin

Whenever there are values in a Task row, it means that the resource has been assigned to that Klient Task. The **Hours** assigned to a resource can be entered and edited directly in this interface. The **Scheduled Revenue** field is automatically calculated using the hours and Bill Rate (indicated the column header, below the Project Resource name and role).

### **Create a Project Assignment**

In order to assgn a Project Resource to a specific task from the Assignment view, the resource must already be assigned to the project. If you see a column for the desired Project Resource and Role you want to assign to a Klient Task, then the Project Assignment has already been created, and you can move on to the next step: assigning a Klient Task to the Project Resource.

If the Project Resource does not appear as a column on the right side of the screen, or if the Assignment view is empty, you will need to assign the desired resource to the project by creating a new Project Assignment.

1. Right-click anywhere on the right side of the screen and select **Add Project Assignment**.

![image](https://klient.quip.com/-/blob/dcMAAA88rlO/CINJb8Zs4rl-ItybpCO0_w)

1. In the popup window, under **Project Resource**, type the name of the Project Resource you want to assign.
2. The **Role** and **Bill Rate** fields will auto-populate with the default values associated with this Project Resource; verify this information and change it as required.

  - If there is a Project Rate Card associated with your project, you can select a different role from the Project Resource’s default role and Klient will retrieve the Bill Rate associated with that role on the Project Rate Card and use it for this Project Assignment. The Project Resource, its Role and Bill Rate associated with a Klient Project are saved in the Project Assignment record.

3. Click **Save**.

The Project Assignment is now added to the list. You can move on to the next step and start assigning Klient Tasks to the Project Resource.

### **Assign a Klient Task to a Project Resource**

Now that the Project Resource has its own Project Assignment, you can assign them some hours on specific Tasks.

To assign a resource to a task:

- Locate the desired **Task row** and the desired **Project Resource column**.
- **Double-click** the Hours cell and enter the number of hours you want the Project Resource to work on the task.
- Press the **Enter key** to save.

![89D5C817-D9EA-4A48-9E7F-4A1A7E2F83CE (1).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMAf&feoid=00N1P00000A2Spm&refid=0EMN300000HD4jx)

When the **green checkmark** appears in the top left corner, the Task Assignment and related details has been properly created.

> **Note:** You can use the same method to *edit* the hours from an existing Task Assignment.

## **From the Task Side Panel**

The **Schedule** tab of the **Task Side Panel** gives you access to additional settings when assigning Project Resources to tasks.

To access it, click the **pencil icon** next to the relevant Klient Task, then select the **Schedule** tab at the top of the panel.

![Screenshot 2024-09-09 170146.png](https://klient.quip.com/-/blob/dcMAAA88rlO/_meusvBTkA6p8q2bOpFyOA)

### **Assign a Project Resource**

If you know the name of the Project Resource you want to assign to the Klient Task, type it in the **Add Resource** search bar, then click the name of the resource in the search results. This will create a new row under Assigned Resources:

![903E3D91-AAB4-46EB-81E6-B7E4A6D86A30 (2).gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMAf&feoid=00N1P00000A2Spm&refid=0EMN300000HD4dV)

​If you are not sure which Project Resource to assign, click the **Search for Resources** button in the **Available Resource** section. This tool allows you to find available Project Resources based on the specified **Roles**, **Skills** and **Booking Statuses**:

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/WjHRX6YOhXiqCsZxLy63Vw)

Simply enter the desired criteria and click **Search**. You will be presented with a list of available Project Resources that match your search parameters. You can also click **Display All** to view a list of all available Project Resources.

Review the list of available Resources to identify the best fit given the work to be done and the resources available hours. Then, click the **+ icon** next to the desired resource to add them to the **Assigned Resources** list:

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/vGdsmR21o0bBOz87wB57hg)

When assigning resources from the Task Side Panel, you cannot specify the Role and Bill Rate of the Project Resources for which Klient automatically creates a new Project Assignment. Make sure to revise the details of the Project Assignments from the Workspace Assignment view before the project starts to ensure that all Roles and Bill Rates are accurate.

### **Editing Task Assignments**

There are several assignment parameters that you can set within the Schedule tab.

The checkbox on the right side of the **Assigned Resources** section indicates the current **Owner** of the Klient Task. The first resource assigned to a task is automatically set as the task owner. You can check the box next to another resource to change the task Owner.

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/jZQ3EpILBJMzfziAeTDH4A)

​While you can add as many assignees as you want, a Klient Task can only have **one Owner**. Consequently, choosing a new Owner will remove the previous ownership. All assigned Project Resources are able to edit the task’s **Status** as the work progresses, but only the Task Owner and Project Owner can mark the task it as **Completed** or delete it.

Next, you can edit the assignment’s **Start Date** and **End date**. The default values are the Klient Task’s Start Date and Due Date, but you can pick different dates manually for each Project Resource by double-clicking the date you want to change.

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/HFSUbSeT_VqyFGSQ1-hMAw)

​The **Klient Task**’s Start Date and Due Date will automatically adjust based on the earliest Task Assignment Start Date and the latest Task Assignment End Date. This means that if you change the date range of an assignment, it might affect the Start Date or Due Date of the Klient Task.

You can specify the involvement of a resource on a task either by entering the number of hours to be worked or a percentage of the Project Resource’s Work Schedule (Work Schedules are normally defined as part of the Onboarding Wizard). Klient automatically calculates the **%** field when you enter **Hours**, and automatically calculates **Hours **when you enter a **%** value.

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/YhErGt408v-85bM6FOvotg)

​Adding hours (or a percentage) to a Task Assignment is optional. When you do, Klient creates **Task Assignment Schedule** records that distribute the work hours over the assignment period. These are used to forecast workload and revenues, and to calculate the remaining availability of resources.

To learn more, read the Schedule tab section of our [Task Side Panel](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview) help article.

## **From the Workspace toolbar**

As you assign Project Resources to Klient Tasks, you will see their avatar appear in the Assignees column of the Workspace grid.

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/qtrB52KzpmUHLnTP1lVeOA)

In this column, the Task Owner is indicated with an **orange circle**. To quickly change the Owner or add assignees to a Klient Task, click on the desired row to highlight it, then click the **Choose Assignee** option present in the Actions Menu button on the Workspace toolbar or right-click on the task(s) and click on Choose Assignee option:

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/jRCx4DrMKUVuntgiMA3lzw)

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/nMc4V4GIDQqcNl2JvC641A)

> **Note:** You can also use this button to add assignees to a Klient Task that doesn’t have any yet.

​This will open a popup window with two different fields:

- **Assigned to:** The Project Resource selected here will be marked as Task Owner.
- **Contributors:** Select as many Project Resources as you need to create additional Task Assignments for them.

![image.png](https://klient.quip.com/-/blob/dcMAAA88rlO/sdOWj9JWcaKbMJ0VMG7Geg)

​If the **Add To Existing Contributor(s)** box is checked, the contributors will be *added* to the list of resources assigned to the task. If the box is unchecked, the new contributors will *replace* the resources currently assigned to the task.

When you click **Save**, you will instantly see the changes in the **Assignees** column of the Workspace.

You can also use the **Choose Assignee** option to edit assignments for several Klient Tasks at once. All you need to do is select multiple rows in the grid before clicking the button. Simply hold the **Control key** on your keyboard to select rows individually, or hold the **Shift key** to select a range of rows:

![FE58490C-7F85-44D2-9FBB-801A0D1A74FF11211.gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMAf&feoid=00N1P00000A2Spm&refid=0EMN300000HD4VR)

Assigning resources using this method does not typically set any hours or percentage of the Project Resource’s Work Schedule. You may want to open the Schedule tab of the Task Side Panel (click the green pencil icon) to further refine the details of the Task Assignments created from the Workspace toolbar button.

# Related Articles

[Project Assignment - Object](https://krowsoftware.my.site.com/customer/s/article/Project-Assignment-Object)

[Task Assignment - Object](https://krowsoftware.my.site.com/customer/s/article/Task-Assignment-Object)

[Workspace Assignment View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Assignment-View)

[Task Side Panel Overview](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview)
