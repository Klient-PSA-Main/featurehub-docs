---
title: "Workspace Timeline View"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJqdCAG"
keywords: "gantt chart view, timeline view workspace, chart view tasks, task dependencies gantt, project timeline, calendar view days weeks months, visual schedule tasks, predecessors gantt, workspace chart, timeline navigation"
---

# Workspace Timeline View

> Learn how to navigate through your project using the Chart View of the Klient Workspace.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJqdCAG)*

---

##### Table Of Contents

- [Overview](#BIfACAhwAgC)
- [Prerequisites](#BIfACAoW41y)

  - [User Permissions](#BIfACAntspk)
  - [Existing Data](#BIfACAOeM8Q)

- [How to Access](#BIfACAkREgr)

  - [From the Project Workspace](#BIfACAQTfwc)
  - [From the Global Workspace](#BIfACAyadXU)

- [Navigation](#BIfACAh0gTk)

  - [Timeline elements](#BIfACAsyHyC)

    - [Tasks and Subtasks](#BIfACAAG9aQ)

      - [What the colors mean](#WhatTheColorsMean)

    - [Project Workspace View Options](#BIfACABgEuv)

  - [Task Actions](#BIfACA0q3jY)
  - [Predecessors](#BIfACAd8bG4)

- [Related Articles](#BIfACAtK7Ur)

---

# Workspace Timeline View

> **Note:** The **Timeline View** is named **Chart View** in earlier Klient versions using the legacy Workspace.

# Overview

In Klient, the Workspace is an interface that gives you an overview of your tasks and the relationship between them. It is a highly customizable view with a click-and-drag design that makes it easy to organize your work the way you like it.

The Workspace offers different viewing modes, including the **Timeline view**, where tasks and subtasks are laid out in a Gantt chart. This gives you a visual overview of your Klient Task dependencies and their progress over time.

# Prerequisites

## **User Permissions**

The Workspace Timeline view is available to users in all default Klient Permission Set groups.

## **Existing Data**

- In order to use the Workspace Timeline view from the **Project Workspace**, you need access to at least one Klient Project.
- If you use the **Project Workspace** to view a Klient Project without any related Klient Tasks, then the Workspace Timeline View will display as empty.
- If you use the **Global Workspace** without access to any projects, or if those projects have no related Klient Tasks, then the Workspace Timeline View will display as empty.

# How to Access

The Workspace Timeline view is available in both the Project Workspace and the Global Workspace. Unless specified otherwise, the navigation tips given in this article will work in both Workspaces.

### From the Project Workspace

To open the Project Workspace, simply go to a Klient Project’s detailed page and click the **Workspace** button in the project toolbar:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHrqM&d=%2Fa%2FN3000001P9HF%2FId5BMEF7nd1evMi.JNDZGhgnTo2AuU3BtLdXb49q204&asPdf=false)

Then, expand the **Views menu** and select **Timeline**:

![image.png](https://klient.quip.com/-/blob/SJSAAAD0381/3BZpume_Rv10XTvEpbho-w)

​

### **From the Global Workspace**

To view the Global Workspace, select **Global Workspace** in the main navigation menu:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHOzr&d=%2Fa%2FN3000001P9Ir%2F58S0Dw1CG28r_NajIplweKz0hXp7YdQTrSQNDdqoB54&asPdf=false)

Then, expand the **Views menu** and select **Timeline**:

![image.png](https://klient.quip.com/-/blob/SJSAAAD0381/gks9Bewkycb_kPEi_sWuyg)

​

# Navigation

> **Note:** The elements presented in this section reflect Klient’s default page layouts. Customizations added by your organization will not be shown here.

## **Timeline elements**

In the Timeline view, all Klient Tasks are presented across a Gantt chart. You can adjust the scale of the Timeline by selecting the desired option from the Calendar View menu present in the toolbar:

!

The **Days**, **Weeks,Months, Quarters, and Years** option will display the corresponding timeframes in the Timeline top row. The **Default** option displays all three timeframes (**Days**, **Weeks,andMonths)** on separate lines, with weekends in grey. The current date is indicated with a red line that goes across the entire chart.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHXGd&d=%2Fa%2FN3000001P9M5%2FL2uxNtvUQyQ.lzAo7RW4gI8IMTPdM8Fga7wT50T.nQk&asPdf=false)

### **Tasks and Subtasks**

Each row of the Timeline represents a **Klient Task** within the Klient Project. In the Global Workspace, each **Klient Project** is also displayed on a row. The selected Klient Task is highlighted in yellow.

#### **What the colors mean**

Apart from the yellow highlight on the selected Klient Task, the timeline colours (colors) show what kind of Klient Task each bar is (Phase, task or Milestone) and, for Milestones, whether a payment is specified and whether the Milestone is completed. Bar colors do not otherwise change with the task’s Status (Krow__Status__c). To see each task’s status on its bar, turn on the **Timeline Status** toggle described in [Project Workspace View Options](#BIfACABgEuv) below, where the **Critical Path**, **Baseline** and **Slack Time** toggles add their own colors. The colors described here are those of the default **Terrace** theme. The **Dark** and **Material** themes, available from the **Theme** menu in the toolbar, change some of them, such as the highlight on the selected Klient Task.

Parent Tasks, also called **Phases**, are presented in green, while their respective subtasks appear in blue. **Milestone** tasks are illustrated with a black diamond if they have a specified **Milestone Payment** amount, and a pink diamond if no payment is specified. If a Milestone with a Milestone Payment is completed, it appears green with a black border. If a Milestone without a **Milestone payment** is completed, it appears in green. A task with **Milestone? (Krow__Milestone__c)** selected is drawn as a diamond only when its **Duration (Krow__Duration__c)** is 1 day or less and it has no subtasks. A Milestone task with a longer Duration appears as a regular blue bar, and a Milestone task with subtasks appears as a green Phase.

The orange arrows represent dependency relationships between the Klient Tasks. See the [Predecessors](#Predecessors) section below for more details.

Once the work is started, the **Completion %** is indicated in a darker shade on the Klient Task line:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHx4Y&d=%2Fa%2FN3000001P9Nh%2FYGc153sG2lyFDUPKwnkhPb7Qts1TIhWWgCoqzHbbhik&asPdf=false)

​

The expanded and collapsed phases and tasks will mimic the layout you set up for the Grid view. To change this layout, switch to the **Grid **or **Gantt **viewing mode and click the **+ or - icons** next to the desired folders.

![EEA57803-FBD1-4AEA-BE12-125F4520FB92.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IGp17&d=%2Fa%2FN3000001P5dS%2FivaOEWFAusG4VG4qjffsapAntP3dH55YwxrtBuNANzU&asPdf=false)

​

In the Project Workspace, you can also use the **Expand/Collapse All** button in the options toolbar to quickly show or hide all subtasks:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHgzm&d=%2Fa%2FN3000001P9PJ%2FrcpGKJ.njlzO9_9xCWZ6MiqkFvyD1M6Z2AyzBrIRrYU&asPdf=false)

### **
Project Workspace View Options**

The Project Workspace offers a few options that can display additional information in the Timeline view.

!

Use the **Timeline Status** toggle option in the Toggle Options menu to display the task statuses within the taskbar on the timeline
![image.png](https://klient.quip.com/-/blob/SJSAAAD0381/bLos4q6duX68s9dFV2pWKw)

With the **Critical Path** toggle option present in the Toggle Options menu, you can highlight in red the Klient Tasks that are part of the project’s critical path. A task is considered part of the project’s critical path if changing its end date would have an effect on the project’s end date.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHOOi&d=%2Fa%2FN3000001P9Qv%2FOJo4WA_33T1r540PjmXuNexVYUpoxEs07nAPZ1Y1l3s&asPdf=false)

The** Baseline** toggle option present in the Toggle Options menu adds the Klient Project Baseline in orange under each Klient Task:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHiIR&d=%2Fa%2FN3000001P9SX%2FCHndy7ocu5.2nF8Ujsu_1BXD1kCFAL_r1WxAGa53k9I&asPdf=false)

If your project does not have a baseline, you can create one by selecting the Create Baseline option from the Actions Menu present in the toolbar.

Use the **Slack Time** toggle option in the Toggle Options menu to display each Klient Task’s slack time in gray stripes. Slack Time is defined as the time frame in which you can move the Klient Task’s end date without delaying the tasks that depend on it or, for a task with no dependent tasks, the project’s end date.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHjuT&d=%2Fa%2FN3000001P2UI%2FJ5u1K3Htk_ZF72Q0ecYkXR83xk6XRuIFg.tdRdeNoQw&asPdf=false)

​

## **Task Actions**

Double-click any Klient Task in the Timeline to view its details in the **Task Side Panel**.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHxNt&d=%2Fa%2FN3000001P9U9%2FZe8DgJkvkUtEq2XfSGHR_1WCEVjhmFimt_JqdQyWE3g&asPdf=false)

Read our [Task Side Panel Overview](https://krowsoftware.my.site.com/customer/s/article/Task-Side-Panel-Overview) help article for more information about the Task Side Panel.

The cursor at the base of each Klient Task allows you to manually update the **Completion percentage**:

![F40E0149-C98C-4C82-86DC-31E317F2CCA5.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHwDK&d=%2Fa%2FN3000001P9Vl%2FRXUisFIbZ07yfM3NhCLz7YrbzEXf8xKHHVC41IUr08A&asPdf=false)

You can also edit the **Start Date** of a Klient Task directly from the timeline by moving it horizontally. The End Date will be updated accordingly so that the task duration remains unchanged. Moving a Klient Task will also move its successors if required.

![13BD0C6A-B42F-4510-91A4-0ED4AD860DD0.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHiaC&d=%2Fa%2FN3000001P5aE%2FF0kL8HeX3Kg6fJusVLAfRp957HsI8LzJWLsUkSrytCY&asPdf=false)

If you want to change the **Duration** of a Klient Task, hover over either edge of the Task Duration bar until your cursor becomes an arrow. Then, simply drag the start or end of the Klient Task at the desired position. Predecessor Tasks will not change durations, but they will be moved accordingly.

![929ABC58-98FD-4610-A38B-B45299E00AD0.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHYiu&d=%2Fa%2FN3000001P9XN%2FNvtmFs7T2FMfRESLkFrpUabeqYoEnTUVPB9bbcZ94nA&asPdf=false)

​

## **[Predecessors]**

The concept of **Task predecessors** is at the heart of Gantt chart based project management. It allows you to establish a dependency relationship between tasks, creating a natural flow from one task to the next.

There are four types of Klient Task relationships:

- **Finish to start:** Task A must be completed before Task B can start.
- **Start to start:** Task A must be started before Task B can start.
- **Finish to finish:** Task A must be completed before Task B can be completed.
- **Start to finish:** Task A must be started before Task B can be completed.

For example, you might want your client to review and approve your project plan before the actual production begins. To make sure that order is respected, you could create a **“Client Sign Off” task** (Task A) and a **“Production” task** (Task B), then create a **finish to start** relationship between the two tasks. That way, your production team will know when they can start the work, because their start date will be updated to the Client Sign Off’s end date, even if that end date is pushed forward.

At a later stage, your project could go through some back and forth between review rounds as the client asks for some final edits before approving the work. This is a great example of a **finish to finish** relationship: the “**Client Approval” task** (Task A) begins after the **“Final Review” task** (Task B), and both tasks can run simultaneously. However, the Final Review cannot be completed until Client Approval is completed.

The simplest way to create a relationship between two Klient Tasks in the Timeline view is to click and drag from the beginning or end of one Klient Task, to the beginning or end of another:

The relationship will be represented with an orange arrow and, if relevant, the dependent task’s Start Date will be updated.

> **Note:** You cannot establish a relationship between a Phase and another Phase or Task.

To edit a Klient Task relationship, double-click the orange arrow.

​In the popup window, you can add a **lag**, which is the delay, in days, between both ends of the arrow. Don’t forget to click **Save **to confirm the changes, or click **Delete** to remove the relationship.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHDGL&d=%2Fa%2FN3000001P9Yz%2Fi1iAgrFFdhxn9bWEWXUFgwIqAV8Tslugi.FadzoUP1g&asPdf=false)

> **Note:** If a dependent task’s Start Date was changed upon creating the predecessor relationship, it will not be changed back if the relationship is deleted. You will need to readjust the date manually if desired.

For a more detailed view, you can create predecessor relationships from the **Task Side Panel**:

1. Double-click the dependent Klient Task to open the **Task Side Panel**. This will be Task B in your predecessor relationship.
2. In the Task Side Panel, go to the Predecessor tab.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHTGJ&d=%2Fa%2FN3000001P9ab%2FIh5mgfyW2oQ.YEA2Hb6P2S01wtKSvpn8emzP8ckIH0s&asPdf=false)

![2D61B276-9F55-4127-88C4-66D22D1B8A4D.GIF](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000IHraE&d=%2Fa%2FN3000001P9dp%2FXl931gsBpB5JIn53Drof3cnnxGNuGMERMpsyGBjgtus&asPdf=false)

1. Click the **Add Row** button.
2. Select the predecessor Klient Task in the **Task** drop-down. This will be Task A in your predecessor relationship.
3. Under **Type**, select the desired Task relationship (see the descriptions above).
4. Optionally, under **Lag**, you can add a delay between the first and second parts of the relationship. For example, in a *finish to start* relationship, the Lag value would define the number of days between the completion of Task A and the start of Task B.
5. Click the **Save **button next to the row you created.

You can click the **pencil icon** to edit a predecessor relationship, or the **trash can icon** to delete it.

# Related Articles

[Project Workspace Overview](https://krowsoftware.my.site.com/customer/s/article/Project-Workspace-Overview)

[Workspace Assignment View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Assignment-View)

[Workspace Grid View](https://krowsoftware.my.site.com/customer/s/article/Workspace-Grid-View)
