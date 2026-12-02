---
title: "How is weekly Resource Utilization calculated?"
type: "FAQ"
feature: "Resource Utilization"
category: "Resource Management"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRGv0AM"
keywords: "weekly utilization, utilization calculation, billable utilization, work week hours, target utilization, resource capacity, weekly resource utilization records, utilization formula"
---

# How is weekly Resource Utilization calculated?

> Each weekly Resource Utilization record divides the resource’s hours for the week by their capacity, which is Work Week Hours × Target Utilization %.

*FAQ · [Resource Utilization](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRGv0AM)*

---

## Question

How is weekly Resource Utilization calculated?

## Answer

Each weekly Resource Utilization record divides the resource’s hours for the week by their capacity, which is **Work Week Hours** × **Target Utilization %**.

- **Utilization %** (Krow__Utilization__c) = **Total Hours** (billable plus non-billable timesheet hours) ÷ capacity.
- **Billable Utilization** (Krow__Billable_Utilization__c) = **Billable Hours** ÷ capacity; **Billable Utilization Including PTO** also adds **Time-off Hours** and **Holiday Hours**.
- **Work Week Hours** adds up each day’s hours from the Resource Schedule, or else the Work Schedule, without subtracting holidays or time off. **Target Utilization %** comes from the Work Schedule (100% if blank).
- Hours on projects without **Include in Utilization** checked don’t count.

Weekly records exist only when **Create Resource Utilization by Week** is checked in Klient Configuration; each week starts on the **Week Start Day** (Monday if blank). If **Create Resource Utilization by Month** is also checked, weekly records refresh only when the scheduled job or **Run Utilization** runs.

For example, 8 hours Monday to Friday and a 90% target give a capacity of 36 hours (40 × 90%). Logging 27 billable and 9 non-billable hours gives 100% Utilization % and 75% Billable Utilization.

For every formula, see the [Resource Utilization](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-utilization-object-reference) object reference.

Question: How is weekly Resource Utilization calculated? Answer: Each weekly Resource Utilization record divides the resource’s hours for the week by their capacity, which is Work Week Hours × Target Utilization %. - Utilization % (Krow__Utilization__c) = Total Hours (billable plus non-billable timesheet hours) ÷ capacity. - Billable Utilization (Krow__Billable_Utilization__c) = Billable Hours ÷ capacity; Billable Utilization Including PTO also adds Time-off Hours and Holiday Hours. - Work Week Hours adds up each day’s hours from the Resource Schedule, or else the Work Schedule, without subtracting holidays or time off. Target Utilization % comes from the Work Schedule (100% if blank). - Hours on projects without Include in Utilization checked don’t count. Weekly records exist only when Create Resource Utilization by Week is checked in Klient Configuration; each week starts on the Week Start Day (Monday if blank). If Create Resource Utilization by Month is also checked, weekly records refresh only when the scheduled job or Run Utilization runs. For example, 8 hours Monday to Friday and a 90% target give a capacity of 36 hours (40 × 90%). Logging 27 billable and 9 non-billable hours gives 100% Utilization % and 75% Billable Utilization. For every formula, see the Resource Utilization (https://krowsoftware.my.site.com/featurehub/article?urlName=resource-utilization-object-reference) object reference.
