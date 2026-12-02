---
title: "How can we prevent the Estimated Hours from being transferred to Scheduled Hours once assigned to a task?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJrCCAW"
keywords: "disable task scheduling, stop auto scheduling hours, prevent estimated hours becoming scheduled, manual hour scheduling, auto-schedule estimated hours off, klient configuration setting, do not schedule hours automatically, control task assignment hours, estimated vs scheduled hours, turn off automatic scheduling"
---

# How can we prevent the Estimated Hours from being transferred to Scheduled Hours once assigned to a task?

> The custom setting **Disable Task Scheduling** disables the auto-scheduling of estimated hours. If checked, when a Project Resource is first assigned to a Klient Task, the system will not auto-schedule the Estimated Hour

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJrCCAW)*

---

## Question

How can we prevent the Estimated Hours from being transferred to Scheduled Hours once assigned to a task?

## Answer

The custom setting **Disable Task Scheduling** disables the auto-scheduling of estimated hours. If checked, when a Project Resource is first assigned to a Klient Task, the system will not auto-schedule the Estimated Hours for this task to the resource. No hours will be scheduled until they are manually assigned to each resource.

Here is how to ensable this setting:

1. First, launch **Setup** and search for **Custom Settings** in the Quick Find box.
2. In the list of Custom Settings, look for **Klient Configuration** and click **Manage** on the left.

![Image_2022-11-29_14-02-32.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000L63Qe?asPdf=false&operationContext=CHATTER)

1. On the next screen, click **Edit**.

![Image_2022-11-29_14-06-50.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000L63SQ?asPdf=false&operationContext=CHATTER)

1. Check the **Disable Task Scheduling** box and click **Save**.

![Image_2022-11-29_14-07-21.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000L63Sp?asPdf=false&operationContext=CHATTER)

This will change the default behaviour for your entire organization and prevent Estimated Hours from being automatically transferred to Scheduled Hours once they are assigned to a Klient Task.
