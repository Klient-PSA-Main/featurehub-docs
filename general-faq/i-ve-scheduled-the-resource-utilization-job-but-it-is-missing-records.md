---
title: "I've scheduled the Resource Utilization job but it is missing records, how can I generate more?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Pxt6CAC"
keywords: "resource utilization job missing records, utilization not generating enough records, utilization scheduler only 12 months, recalculate utilization for all resources utility, generate more utilization records, utilization missing months, delete and recreate utilization records, resourceutilizationscheduler apex, custom date range utilization"
---

# I've scheduled the Resource Utilization job but it is missing records, how can I generate more?

> While the Apex class **ResourceUtilizationScheduler** can be scheduled to automate the creation of Resource Utilization records, the Apex class only generates records for the last month and the next twelve months. If you

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Pxt6CAC)*

---

## Question

I've scheduled the Resource Utilization job but it is missing records, how can I generate more?

## Answer

While the Apex class **ResourceUtilizationScheduler** can be scheduled to automate the creation of Resource Utilization records, the Apex class only generates records for the last month and the next twelve months.

If you require a broader timeframe, you can configure the Klient Utility **Recalculate Utilization for all resources** to calculate and create Resource Utilization records for a specific period. There is also a checkbox on the far right to delete outside-of-range records.

![Utility.jpg](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMFU&feoid=00N1P00000A2Sfm&refid=0EM4z000007mryL)

Remember that running the Utility will delete already created records for the same period to recalculate and recreate them. In other words, you can delete and recreate records at any time using this Utility if needed.
