---
title: "Why the hours on Resource Utilization not matching hours on timesheet?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJ3CCAW"
keywords: "utilization hours wrong, resource utilization mismatch, utilization not matching logged time, include in utilization project, recalculate utilization, utilization trigger disabled, why utilization off, refresh resource utilization"
---

# Why the hours on Resource Utilization not matching hours on timesheet?

> ***Possible cause: Resource Utilization record was created or last modified before time was logged.*** Solution: If the Resource Utilization trigger has been disabled in your org, Klient will not create/update Resource U

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJ3CCAW)*

---

## Question

Why the hours on Resource Utilization not matching hours on timesheet?

## Answer

***Possible cause: Resource Utilization record was created or last modified before time was logged.***
Solution: If the Resource Utilization trigger has been disabled in your org, Klient will not create/update Resource Utilization records when new time is logged. Manually recalculate Resource Utilization to refresh the data on the Resource Utilization records.

***Possible cause: The project on which resource logged time is not included in utilization.***
Solution: Klient gives you the ability to exclude some projects from the Resource Utilization calculations. Make sure the projects for which you expect to see hours on the Resource Utilization records are set to be included in utilization. Verify that the field "Include in Utilization" on your projects is checked and manually recalculate the Resource Utilization. This field can usually be found under the Config section of the Klient Project page. Ask your System Administrator to add the field if it is not on the page layout.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMQX&feoid=00N1P00000A2Sfm&refid=0EM4z0000047pX0)

**Manually recalculate Resource Utilization from the Klient Utilities tab**

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMQX&feoid=00N1P00000A2Sfm&refid=0EM4z0000047pWW)
If you don't specify a Start and End date, Klient will recalculate Utilization for the previous, current, and next 12 months. Use the Start and End Date to recalculate Resource Utilization for a different time period.

Recalculating Resource Utilization could take many minutes to complete depending on the number of projects and resources in your system.
