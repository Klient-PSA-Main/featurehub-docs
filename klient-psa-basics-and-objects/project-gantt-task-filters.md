---
title: "Project Gantt - Task Filters"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kA45CAE"
keywords: "create task filter on gantt, filter tasks in project, custom filter logic gantt, standard task filters, milestone tasks filter, sprint tasks filter, save filter to preset, filter by owner my tasks, active completed tasks filter, workspace task filter, filter tasks by section, filter tasks by status"
---

# Project Gantt - Task Filters

> Task Filters level-up your Project Gantt display. Apply a standard filter option, or leverage custom filter logic to create your own, bespoke criteria, refining the view and sharpening your focus on what matters most.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kA45CAE)*

---

## Table of Contents

[Create a Custom Task Filter](#Create_Custom_Task_Filter)
[Apply Task Filters](#Apply_Task_Filters)
[Rename Task Filters](#Rename_Task_Filters)
[Edit Task Filters](#Edit_Task_Filters)
[Save Task Filters to a Preset](#Save_to_Preset)
[Delete a Task Filter](#Delete_Task_Filter)
[Configuration Considerations](#Configuration_Considerations)

Task Filters provide logic to control which Tasks display on the Project Gantt. They are per-User, and can be saved as part of a Preset. Klient offers these standard Task Filters:

- **All Tasks** - Display all Tasks on the Project
- **Completed Tasks** - Display Tasks with Status **Completed**
- **Milestone Tasks** - Display Tasks with Milestone = TRUE
- **Sprint Tasks** - Display Tasks within a defined Sprint(s)
- **Active Tasks **- Display all Tasks in a Status other than **Completed**
- **Task Status** - Display Tasks by specific Task Status indicator(s)
- **Project Section** - Display Tasks which belong to selected Section(s)

Users can also leverage custom filter logic to further refine Task Filter criteria, returning a bespoke set of Tasks important to their work.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMYc&feoid=00N1P00000A2Spm&refid=0EM4z000000lcvH)

### [**Create a Custom Task Filter**]

1. From the Project Gantt, click **Task Filter**, **New**
2. Klient displays a Filter Pane
3. Click on **Filter by Owner**, select **All Tasks** (all Project Tasks) or **My Tasks** (Tasks to which you are assigned as Owner or Contributor), click **Done**

![Filter by Owner.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMYc&feoid=00N1P00000A2Spm&refid=0EM4z000000lcvM)

1. Click **Add Filter**
2. Select a **Field**, apply an **Operator** and **Value **as applicable, then **Save**

![Add Filter.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMYc&feoid=00N1P00000A2Spm&refid=0EM4z000000lcvN)

1. Create additional Filters and **Add Filter Logic** as/if needed, **Save**

![Add Filter and Logic.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMYc&feoid=00N1P00000A2Spm&refid=0EM4z000000lcvO)

1. Klient displays a Save Filter modal
2. Enter a **Name **for the Filter, click **Save**

![Save Filter.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMYc&feoid=00N1P00000A2Spm&refid=0EM4z000000lcvP)

1. Klient reloads the Gantt to display Tasks according to selected Task Filter criteria

### [**Apply Task Filters**]

1. From the Project Gantt, click **Task Filter** and select the desired option
2. Klient reloads the Gantt per Task Filter parameters

### [**Rename Task Filters**]

1. From the Project Gantt using the target Task Filter, click **Task Filter**, **Rename**
2. Enter a new **Name **in the Rename Filtermodal, click **Save**

### [**Edit Task Filters**]

1. From the Project Gantt using the target Task Filter, click the **Task Filter** button, select**Edit**
2. Edit **Filters **and **Filter Logic** as desired, **Save**

### [**Save Task Filters to a Preset**]

1. From the Project Gantt using the target Task Filter, click **Presets**, **Save As** to create a new Preset
2. Enter a new Name in the Save View modal, click **Save**

```

**Tip**: You may already be viewing the Project Gantt from a Preset. To update the current Preset with the applied Task Filter, click **Presets**, then **Save**.
```

### [**Delete a Task Filter**]

1. From the Project Gantt using the target Task Filter, click the **Task Filter **button, then **Delete**
2. Klient displays the Delete Filter modal to confirm, click **Delete **to remove the Filter

### [**Configuration Consideration(s)**]

**Lightning Web Components (LWC):**

1. KlientFilterSection
2. KlientFilterComponent

To add this feature, permissions must be granted to the object and all object fields.
**Object: **Krow__Klient_Filter_Settings__c
**Classes:**

1. KlientFilterComponentController
2. KlientFilterComponentControllerTest
3. Gantt2Ctrl
4. GanttDataProviderHandler

**Visualforce Pages:**

1. Gantt2
2. GanttDataProvider

**Version: **39.403 and above
