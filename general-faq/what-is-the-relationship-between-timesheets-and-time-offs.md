---
title: "What is the relationship between Timesheets and Time Offs?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIXTCA4"
keywords: "time off and timesheet, pto on timesheet, how time off creates timesheet, include pto on timesheet setting, time off split, vacation on timesheet, timesheet detail time off, holiday timesheet record"
---

# What is the relationship between Timesheets and Time Offs?

> Time Off records (Krow__Time_Off__c) represents a period of time going from a Start date to an End date. When a Time Off record is created, Klient automatically creates Time Off Split records representing individual days

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIXTCA4)*

---

## Question

What is the relationship between Timesheets and Time-Offs?

## Answer

Time Off records (Krow__Time_Off__c) represents a period of time going from a Start date to an End date. When a Time Off record is created, Klient automatically creates Time Off Split records representing individual days off based on the time off period and the regular work schedule of the user.

Once a Time Off is approved, and depending on the Klient Configuration custom setting "'Include PTO on Timesheet', Klient then automatically creates a Timesheet Detail record linked to the Time Off record, as well as the necessary daily Timesheet Splits corresponding to each Time Off Splits.

Timesheet Detail records cannot exist on their own and are always part of a Timesheet. Klient therefore also creates a matching Timesheet record for Time Off time. Note that this Timesheet record is not linked to any project and is not automatically deleted if the approved Time Off is later rejected or deleted, or if the matching Timesheet Splits are deleted.
