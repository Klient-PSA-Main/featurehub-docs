---
title: "Why do I get an error when assigning a resource to a task?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL7aCAG"
keywords: "apex cpu timeout assign resource, error assigning resource task, timeout adding resource, change resource button, large task assignment error, too many resources task, long task assignment timeout, cpu limit task assignment, can't add resource to task"
---

# Why do I get an error when assigning a resource to a task?

> You may get an **Apex CPU Timeout** error when you try to assign a Project Resource to a Klient Task from the Workspace Assignment view, or from the Scheduled tab of the Task Side Panel. When this occurs, it is usually o

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL7aCAG)*

---

## Question

Why do I get an **Apex CPU Timeout** error when I try to assign a Project Resource to a Klient Task?

## Answer

You may get an **Apex CPU Timeout** error when you try to assign a Project Resource to a Klient Task from the Workspace Assignment view, or from the Scheduled tab of the Task Side Panel. When this occurs, it is usually on large internal projects in which tasks span multiple years and/or have more than 50 resources assigned to them.

When a Project Resource is added to a Task, Klient revisits the weekly Task Assignment Schedule records of each assigned resource. For exceptionally long tasks (> 1 year in duration), or tasks with an exceptionally large number of assigned resources (> 50 Task Assignments), the operation might not run completely within the alloted timeframe, and returns a CPU Timeout error.

To avoid running into this CPU Timeout error, use the **Change Resource** button of the Workspace (Klient version 40+) to add new contributors to tasks without any rescheduling.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMS8&feoid=00N1P00000A2Sfm&refid=0EM4z000005RZoQ)

This workaround might not work with complex auto-scheduling settings, but will work when assigning resources to tasks where there are no **Estimated Hours** to split between assignees.

Alternatively, you can consider creating annual internal projects instead of infinite internal projects with project-long tasks that span decades.
