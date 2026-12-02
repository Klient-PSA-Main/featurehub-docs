---
title: "How can I prevent users from logging time against a Parent Task?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Px5JCAS"
keywords: "block time entry parent task, stop logging hours on phase, prevent timesheet on summary task, close time entry checkbox, project phase task no time, validation rule timesheet detail, disable time on parent, cant log time on phase, restrict time to leaf tasks"
---

# How can I prevent users from logging time against a Parent Task?

> While this isn't included in Klient out of the box, this is something that can be accomplished via two different options: **1. Validation Rule** First, it is important to know that the Klient Task field **Project Phase**

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Px5JCAS)*

---

## Question

How can I prevent users from logging time against a Parent Task?

## Answer

While this isn't included in Klient out of the box, this is something that can be accomplished via two different options:

**1. Validation Rule**

First, it is important to know that the Klient Task field **Project Phase** is set to true whenever a task has a sub-task. Knowing that, you can create a simple validation rule on the **Timesheet Detail** object that prevents resources from logging time on Parent tasks where Project Phase = TRUE.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMLf&feoid=00N1P00000A2Sfm&refid=0EM4z000006gvz8)

**2. Close Time Entry**
As of version 48, Klient also offers the **Close Time Entry** checkbox on Klient Tasks. When this field is checked, Project Resources are unable to log time against this specific task. The Close Time Entry checkbox can either be edited manually on all parent tasks or use a record-triggered flow. Have a look at our [release notes](https://krowsoftware.my.site.com/customer/s/release-notes?c__navigationid=613048347a3030303030735a786550454153) for additional information.
