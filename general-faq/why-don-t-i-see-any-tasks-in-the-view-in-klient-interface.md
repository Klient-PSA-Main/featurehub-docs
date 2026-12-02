---
title: "Why don't I see any tasks in the View in Klient interface?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIQrCAO"
keywords: "view in klient no tasks, tasks blank view in klient, gantt shows tasks but view empty, task section renamed, first task section name, view in klient not working, missing tasks view in klient, task section label project name"
---

# Why don't I see any tasks in the View in Klient interface?

> Ensure that the top row header of the View in Klient matches the name of the project. This comes from Klient Task Section records related on the klient project. We are noted some cases from customer that edited the task 

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIQrCAO)*

---

## Question

The project has a set of existing tasks and they can be seen in the Gantt chart.

When we press View in Klient, no tasks are being display even if the filter is set to see all project tasks.

## Answer

Ensure that the top row header of the View in Klient matches the name of the project.

This comes from Klient Task Section records related on the klient project.

We are noted some cases from customer that edited the task section to change the label of the first row but this breaks an internal mechanic and then no tasks are found for the faulty Task Section, explaining why no task show in View in Klient.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMQh&feoid=00N1P00000A2Sfm&refid=0EM4z0000046nJb)

By default, the 1st Klient Task Section should match the exact name of the project.
![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMQh&feoid=00N1P00000A2Sfm&refid=0EM4z0000046nJl)
