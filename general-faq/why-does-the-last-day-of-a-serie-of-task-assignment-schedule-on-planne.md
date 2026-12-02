---
title: "Why does the last day of a serie of Task Assignment Schedule on planner show different % or hours ?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIElCAO"
keywords: "rounding error schedule, hours off on last day, percent work schedule rounding, uneven scheduled hours, last day higher hours, task assignment schedule discrepancy, work schedule calculation, planner hours not matching, decimal rounding hours, why is december higher, scheduled hours rounding, percentage work schedule"
---

# Why does the last day of a serie of Task Assignment Schedule on planner show different % or hours ?

> When Scheduling over a long period using % Work Schedule, the missing value from accumulated rounding error will be added on the last day of task assignment schedule potentially making the % for that month to appear a ta

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIElCAO)*

---

## Question

Why does the last day of a series of Task Assignment Schedule on planner show different % or hours ?

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMVX&feoid=00N1P00000A2Sfn&refid=0EM4z0000046Fyz)

## Answer

When Scheduling over a long period using % Work Schedule, the missing value from accumulated rounding error will be added on the last day of task assignment schedule potentially making the % for that month to appear a tad higher then other months.

Per example,

If my work schedule is 7.5 hours a day 5 days a week,

**Here is the calculation for 3% work schedule**

52 weeks x 5 work days/week x 7.5h/day = 1950h
0.03 x 1950 = 58.5 hours ( value that we see on the Schedule tab on task)
58.5 hours / ( 52 weeks x 5 days/week ) = 0.225 hours per work day

We do not support 3 digits so this is rounded down to 0.22h per Task Assignment Scheduled day

At the end of the year, we would have 260 x 0.22 = 57.2 hours scheduled out of the desired 58.5h

*The missing 1.3h to offset the rounding error is added to the 0.22h on the last day of the year.

We then see 1.52h on the last day of December, therefore making the % just a tad higher for that month.

**Here is the calculation for 4% work schedule**

52 weeks x 5 work days/week x 7.5h/day = 1950h
0.04 x 1950 = 78 hours ( value that we see on the Schedule tab on task)
78 hours / ( 52 weeks x 5 days/week ) = 0.3 hours per work day **<---- No Rounding required**

At the end of the year, we would have 260 x 0.3 = 78 hours scheduled out of the desired 78h

**No** need to add anything on the last day of the year to offset any rounding.

--------------

The % of works schedule that do not cause rounding issue depend on the work schedule.
If your work schedule is fixed and common to all employee, it should then be possible to determine % values that would not cause any rounding issues.
