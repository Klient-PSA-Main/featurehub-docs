---
title: "Why does Apply Target Utilization % seem to do nothing on the Resource Planner?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-21"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dHgv0AE"
keywords: "apply target utilization, target utilization not working, toggle does nothing, availability view, capacity, available hours, work schedule target, 80% utilization, resource planner capacity wrong"
---

# Why does Apply Target Utilization % seem to do nothing on the Resource Planner?

> The toggle only works in the Availability view, where it sets capacity to scheduled hours times the Work Schedule's Target Utilization %. A target of 100%, blank or 0, or no Work Schedule, leaves capacity unchanged.

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dHgv0AE)*

---

## Question

I turned on Apply Target Utilization % on the Resource Planner but the hours did not change. Why?

## Answer

The **Apply Target Utilization %** toggle only changes capacity in the Availability view, and only for resources whose Work Schedule has a **Target Utilization %** below 100%.

With the toggle on, capacity in the Availability view is the resource’s scheduled hours multiplied by the **Target Utilization %** (`Krow__Target_Utilization__c`) on their Work Schedule. With it off, capacity is the full scheduled hours. Available hours are capacity minus the hours already scheduled.

The toggle seems to do nothing when:

- You are not in the Availability view. The toggle is shown only there, and the Planned, Scheduled and Utilization views do not use it.
- The resource’s Work Schedule has **Target Utilization %** set to 100%, left blank or set to 0. Blank and 0 count as 100%, so capacity does not change.
- The resource has no Work Schedule. Klient PSA then uses 100%.

**Example:** a Work Schedule of 8 hours Monday to Friday (40 hours a week) with **Target Utilization %** at 80%. With the toggle on, weekly capacity is 32 hours, so with 30 hours already scheduled, 2 hours remain available. With the toggle off, 10 hours remain available.

A Resource Schedule changes a resource’s hours for its dates but not the target. The Work Schedule’s **Target Utilization %** is applied to those hours too.

#### Steps

1. Open the Resource Planner.
2. Click **Availability** in the view toggle bar.
3. In Compact display density, open the **Toggle Options** menu and turn on **Apply Target Utilization %**. In Comfy display density, click the **Target Utilization %** pill next to **Apply:**.
4. To change a resource’s target, open their Work Schedule record.
5. Edit **Target Utilization %** and save.

**Question:** I turned on Apply Target Utilization % on the Resource Planner but the hours did not change. Why?

The **Apply Target Utilization %** toggle only changes capacity in the Availability view, and only for resources whose Work Schedule has a **Target Utilization %** below 100%.

With the toggle on, capacity in the Availability view is the resource’s scheduled hours multiplied by the **Target Utilization %** (`Krow__Target_Utilization__c`) on their Work Schedule. With it off, capacity is the full scheduled hours. Available hours are capacity minus the hours already scheduled.

The toggle seems to do nothing when:

- You are not in the Availability view. The toggle is shown only there, and the Planned, Scheduled and Utilization views do not use it.
- The resource’s Work Schedule has **Target Utilization %** set to 100%, left blank or set to 0. Blank and 0 count as 100%, so capacity does not change.
- The resource has no Work Schedule. Klient PSA then uses 100%.

**Example:** a Work Schedule of 8 hours Monday to Friday (40 hours a week) with **Target Utilization %** at 80%. With the toggle on, weekly capacity is 32 hours, so with 30 hours already scheduled, 2 hours remain available. With the toggle off, 10 hours remain available.

A Resource Schedule changes a resource’s hours for its dates but not the target. The Work Schedule’s **Target Utilization %** is applied to those hours too.

#### Steps

1. Open the Resource Planner.
2. Click **Availability** in the view toggle bar.
3. In Compact display density, open the **Toggle Options** menu and turn on **Apply Target Utilization %**. In Comfy display density, click the **Target Utilization %** pill next to **Apply:**.
4. To change a resource’s target, open their Work Schedule record.
5. Edit **Target Utilization %** and save.
