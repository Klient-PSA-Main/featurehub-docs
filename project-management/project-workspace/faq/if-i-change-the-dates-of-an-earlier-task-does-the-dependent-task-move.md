---
title: "If I change the dates of an earlier task, does the dependent task move automatically, and how do I stop a task’s dates from moving?"
type: "FAQ"
feature: "Project Workspace"
category: "Project Management"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cR7F0AU"
keywords: "dependent task, task dependency, predecessor, successor task, task dates moving, stop dates changing, auto schedule tasks, manual scheduling mode"
---

# If I change the dates of an earlier task, does the dependent task move automatically, and how do I stop a task’s dates from moving?

> Yes, a dependent task moves automatically when its predecessor’s dates change, whether you edit the predecessor in the Project Workspace or on the Klient Task record.

*FAQ · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cR7F0AU)*

---

## Question

If I change the dates of an earlier task, does the dependent task move automatically, and how do I stop a task’s dates from moving?

## Answer

Yes, a dependent task moves automatically when its predecessor’s dates change, whether you edit the predecessor in the Project Workspace or on the Klient Task record. It keeps its duration and lag, and it moves earlier as well as later.

For example, *Build* has a **finish to start** dependency on *Design*. If you push Design’s end date from Friday to the next Wednesday, Build moves to start on Thursday.

To stop a task from following another task, delete the dependency:

- In the **Timeline** view, double-click the orange arrow between the two tasks and click **Delete**.
- Or open the dependent task’s **Task Side Panel**, go to the **Predecessor** tab and click the **Delete** icon on that row.

Setting **Scheduling Mode** (Krow__Scheduling_Mode__c) to **Manual** does not stop these moves. It only stops Klient PSA from recalculating assigned hours and from changing the due date to fit them.

Learn more in [Workspace Timeline View](https://krowsoftware.my.site.com/featurehub/article?urlName=Workspace-Timeline-View) and [Scheduling Modes](https://krowsoftware.my.site.com/featurehub/article?urlName=Scheduling-Modes).

Question: If I change the dates of an earlier task, does the dependent task move automatically, and how do I stop a task’s dates from moving? Answer: Yes, a dependent task moves automatically when its predecessor’s dates change, whether you edit the predecessor in the Project Workspace or on the Klient Task record. It keeps its duration and lag, and it moves earlier as well as later. For example, Build has a finish to start dependency on Design. If you push Design’s end date from Friday to the next Wednesday, Build moves to start on Thursday. To stop a task from following another task, delete the dependency: - In the Timeline view, double-click the orange arrow between the two tasks and click Delete. - Or open the dependent task’s Task Side Panel, go to the Predecessor tab and click the Delete icon on that row. Setting Scheduling Mode (Krow__Scheduling_Mode__c) to Manual does not stop these moves. It only stops Klient PSA from recalculating assigned hours and from changing the due date to fit them. Learn more in Workspace Timeline View (https://krowsoftware.my.site.com/featurehub/article?urlName=Workspace-Timeline-View) and Scheduling Modes (https://krowsoftware.my.site.com/featurehub/article?urlName=Scheduling-Modes).
