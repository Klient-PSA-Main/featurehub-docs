---
title: "Can I hide the Holiday and PTO (Time Off) rows on the Project Resource Plan or Resource Planner?"
type: "FAQ"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d0eT0AQ"
keywords: "hide time off rows resource plan, turn off holiday and pto lines, hide pto on project resource plan, disable time off rows planner, hide holidays resource planner, hide holiday/pto toggle, remove time off from resource plan, time off showing on resource plan, exclude time off from totals, hide pto for specific users, holiday pto rows planner"
---

# Can I hide the Holiday and PTO (Time Off) rows on the Project Resource Plan or Resource Planner?

> Yes, in 51.5 and later: turn on Hide Holiday/PTO in the planner’s Toggle Options menu, then save your view to keep it; each user sets it for themselves.

*FAQ · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d0eT0AQ)*

---

## Question

Can I hide the Holiday and PTO (Time Off) rows on the Project Resource Plan or Resource Planner?

## Answer

Yes, in 51.5 and later: turn on Hide Holiday/PTO in the planner’s Toggle Options menu, then save your view to keep it; each user sets it for themselves.

It works on the project **Resource Plan**, the **Resource Planner** and **My Schedule**, and each of the three keeps its own saved views. There is no admin setting that turns it on for other users or profiles.

1. Open the project and click **Resource Plan** (or open the Resource Planner or My Schedule).
2. Hover the **Toggle Options** button (toggle icon) in the toolbar and turn on **Hide Holiday/PTO**. In Comfy display density, click the **Holiday/PTO** pill under **HIDE:** instead.
3. Open the **Presets** menu (it shows your current view’s name once you have one). Click **Save As** to save a new view, which becomes your default, or **Save** to update the view you are on. Use Save As if you have no saved view yet or are on a view someone shared with you: Save does nothing then. If you don’t save, the toggle goes back to your saved view’s setting the next time the page loads.

When it is on, the Time Off and Holiday rows under each resource and their blocks are hidden in every view, and their hours are left out of the totals. It is off by default. A view saved on the Resource Plan is used on every project’s Resource Plan for that user.

To give other users the same view, save it and use **Share** in the **Presets** menu; they can then pick it from their own Presets menu.

To keep the rows visible but leave their hours out of the totals, use **Exclude Time Off from Totals** (the **Excl. Time Off** pill in Comfy) instead, in 51.11 and later. It applies to the Planned and Scheduled views.

**Include Holidays on Timesheets** (Krow__Include_Holidays_on_Timesheets__c) and **Include PTO on Timesheets** (Krow__Include_PTO_on_Timesheets__c) in Klient Timesheet Configuration don’t change the planner: they only decide whether holiday and approved PTO hours are added to timesheets.

Before 51.5 the rows can’t be hidden, so upgrade to get the toggle. In 51.5 and 51.6 the hidden hours can still count in the resource totals on the project Resource Plan; 51.7 fixes this.

For example, Arturo’s project managers only want project work on the Resource Plan. Each manager opens a project’s Resource Plan, turns on Hide Holiday/PTO and saves the view with **Save As**. The Time Off rows disappear for them on every project, while resource managers who leave it off still see who is away.

Question: Can I hide the Holiday and PTO (Time Off) rows on the Project Resource Plan or Resource Planner? Answer:

Yes, in 51.5 and later: turn on Hide Holiday/PTO in the planner’s Toggle Options menu, then save your view to keep it; each user sets it for themselves.

It works on the project **Resource Plan**, the **Resource Planner** and **My Schedule**, and each of the three keeps its own saved views. There is no admin setting that turns it on for other users or profiles.

1. Open the project and click **Resource Plan** (or open the Resource Planner or My Schedule).
2. Hover the **Toggle Options** button (toggle icon) in the toolbar and turn on **Hide Holiday/PTO**. In Comfy display density, click the **Holiday/PTO** pill under **HIDE:** instead.
3. Open the **Presets** menu (it shows your current view’s name once you have one). Click **Save As** to save a new view, which becomes your default, or **Save** to update the view you are on. Use Save As if you have no saved view yet or are on a view someone shared with you: Save does nothing then. If you don’t save, the toggle goes back to your saved view’s setting the next time the page loads.

When it is on, the Time Off and Holiday rows under each resource and their blocks are hidden in every view, and their hours are left out of the totals. It is off by default. A view saved on the Resource Plan is used on every project’s Resource Plan for that user.

To give other users the same view, save it and use **Share** in the **Presets** menu; they can then pick it from their own Presets menu.

To keep the rows visible but leave their hours out of the totals, use **Exclude Time Off from Totals** (the **Excl. Time Off** pill in Comfy) instead, in 51.11 and later. It applies to the Planned and Scheduled views.

**Include Holidays on Timesheets** (Krow__Include_Holidays_on_Timesheets__c) and **Include PTO on Timesheets** (Krow__Include_PTO_on_Timesheets__c) in Klient Timesheet Configuration don’t change the planner: they only decide whether holiday and approved PTO hours are added to timesheets.

Before 51.5 the rows can’t be hidden, so upgrade to get the toggle. In 51.5 and 51.6 the hidden hours can still count in the resource totals on the project Resource Plan; 51.7 fixes this.

For example, Arturo’s project managers only want project work on the Resource Plan. Each manager opens a project’s Resource Plan, turns on Hide Holiday/PTO and saves the view with **Save As**. The Time Off rows disappear for them on every project, while resource managers who leave it off still see who is away.
