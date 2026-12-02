---
title: "Why does My Schedule show zero scheduled hours?"
type: "FAQ"
feature: "My Schedule"
category: "Resource Management"
published: "2026-03-12"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MkTKAU"
keywords: "my schedule, zero hours, work schedule, task assignment schedule, troubleshooting, Klient PSA"
---

# Why does My Schedule show zero scheduled hours?

> Scheduled hours depend on your Work Schedule record, which defines available hours per day (Monday-Sunday). If a day shows zero, it means that day has no hours configured in your Work Schedule, or no Task Assignment Sche

*FAQ · [My Schedule](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MkTKAU)*

---

## Question

Why does My Schedule show zero scheduled hours for some days?

## Answer

Scheduled hours depend on your Work Schedule record, which defines available hours per day (Monday-Sunday). If a day shows zero, it means that day has no hours configured in your Work Schedule, or no Task Assignment Schedules exist for that period.

Scheduled hours depend on your Work Schedule record (`Krow__Work_Schedule__c`), which defines your available hours per day (Monday through Sunday). If a day shows zero hours, it means that day has no hours configured in your Work Schedule, or no Task Assignment Schedule records exist for that period.

Common causes include:

- **Work Schedule not linked:** Your Project Resource record may not have an associated Work Schedule. Ask your administrator to verify the link.
- **Daily hours set to zero:** The Work Schedule may have zero hours for certain days (for example, weekends). Check with your administrator if you expect to see hours on those days.
- **No Task Assignment Schedules:** Schedule entries are created when tasks are assigned and scheduled. If no entries exist for your date range, the schedule will appear empty.

If you believe hours should be showing, contact your project manager to confirm that schedule entries have been created for your task assignments.
