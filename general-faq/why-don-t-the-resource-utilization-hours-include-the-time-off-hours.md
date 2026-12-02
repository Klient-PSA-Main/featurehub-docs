---
title: "Why don't the Resource Utilization hours include the Time Off Hours?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJbsCAG"
keywords: "time off not in utilization, pto missing utilization, vacation hours utilization, include in utilization time off type, holiday not counted utilization, time off type record, utilization excluding time off, why is pto not showing utilization"
---

# Why don't the Resource Utilization hours include the Time Off Hours?

> If you notice that Resource Utilization hours do not take Time Off into account, verify the following elements: - Make sure that the corresponding **Time off Type** has been created. - Verify that the **Include in Utiliz

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJbsCAG)*

---

## Question

Why aren't the Time Off hours taken into consideration in Resource Utilization hours?

## Answer

If you notice that Resource Utilization hours do not take Time Off into account, verify the following elements:

- Make sure that the corresponding **Time off Type** has been created.
- Verify that the **Include in Utilization** field is set to TRUE (checked) for the Time off Type.
- Verify that for, each picklist value in the **Type** picklist field of the **Time Off **object, there is a matching **Time Off Type **record.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMP1&feoid=00N1P00000A2Sfm&refid=0EM4z000005SGMe)

- Verify the **Include in Utilization** flag on each individual **Time Off Type** records.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMP1&feoid=00N1P00000A2Sfm&refid=0EM4z000005SGMy)
