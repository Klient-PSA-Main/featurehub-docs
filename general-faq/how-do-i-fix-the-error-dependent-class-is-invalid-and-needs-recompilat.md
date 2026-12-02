---
title: "How do I fix the error 'Dependent class is invalid and needs recompilation: Class Krow.UtilizationService ... does not support search'?"
type: "FAQ"
feature: ""
category: ""
published: "2026-11-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000007ocnKAA"
keywords: "Einstein Activity Capture event sync failing due to krow.eventtrigger/class error; Einstein Activity Capture; EAC; Event Sync Failure; Sync Failures; Custom Apex Trigger Issue; calendar sync; Krow.EventTrigger; Krow.EventService"
---

# How do I fix the error "Dependent class is invalid and needs recompilation: Class Krow.UtilizationService ... does not support search"?

> Search is turned off on the Resource Utilization object. An admin turns on Allow Search on that object, and New Project, My Timesheet and the other pages that failed work again.

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000007ocnKAA)*

---

## Question

How do I fix the error "Dependent class is invalid and needs recompilation: Class Krow.UtilizationService : entity type Krow__Resource_Utilization__c does not support search"?

## Answer

Search is turned off on the **Resource Utilization** object (`Krow__Resource_Utilization__c`) in your org. Klient PSA searches that object to keep utilization up to date, so while search is off, its code can't run and every page that uses it shows this error. You can see it when you click **New** on a Klient Project, open **My Timesheet**, or save a Time Off. The full message often names several classes, for example Krow.GanttService, Krow.Gantt2Ctrl and Krow.NewProjectController, followed by Krow.UtilizationService.

It can also stop **Einstein Activity Capture** from syncing calendar events into Salesforce. In that case **Setup > Einstein Activity Capture > Status & Metrics > Reports > Sync Failures** lists a **Custom Apex Trigger Issue** such as “apex trigger krow.eventtrigger caused an unexpected exception… dependent class is invalid and needs recompilation: class krow.eventservice”. That message does not mention Resource Utilization, but the cause and the fix are the same. Once search is back on, no new failures of this kind appear; older ones stay in the list with their original date.

A System Administrator fixes it in a minute:

1. In Setup, open **Object Manager** and select **Resource Utilization**.
2. On the **Details** page, click **Edit**.
3. Under **Search Status**, tick **Allow Search**, then click **Save**.
4. Reload the page that showed the error.

Klient PSA ships with search turned on for this object. Leave it on: turning it off brings the error back.

Search can also be switched off by an automated Salesforce process rather than by a person. In **Setup > View Setup Audit Trail** it shows as “Search KP permafrost index deleted”, made by **Automated Process**. If that entry appears, tick **Allow Search** again.

If the error is still there after Allow Search is ticked, contact Klient Support.
