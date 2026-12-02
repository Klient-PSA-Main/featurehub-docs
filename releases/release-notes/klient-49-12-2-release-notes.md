---
title: "Klient 49.12.2 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000043nJKAQ"
keywords: ""
---

# Klient 49.12.2 Release Notes

> This release updates the functionality of Remove Unworked Hours to Align Schedule with Logged Hours ensuring schedule and logged hours stay aligned.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000043nJKAQ)*

---

Released on: December 11, 2024

# Align Schedule with Logged Hours

This update enhances the alignment between scheduled and logged hours. The “Remove Unworked Scheduled Hours” action icon has been replaced with the “Align Scheduled with Logged” action icon in the Schedule tab of the Task Side Panel.

![image (39).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Q2QPF&d=%2Fa%2FN3000004dpgH%2FObO6vg.m1nJJQcSbmBtEza8Gsb9b_9nMJ5uaLXZQOXE&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Q2QQr&d=%2Fa%2FN3000004dpht%2FKyyoPVYkx5ZzoFngvG14Yj7BPS96I7rl1wJAkDYsRUI&asPdf=false)

Key changes include:

- Scheduled hours now automatically update to reflect logged hours within the defined date range.
- Start and end dates are determined by the earliest logged time or TA start date, and the latest logged time or TA end date.
- If no TA exists, one will be created, ensuring scheduled hours align with logged time accurately.

This ensures better synchronization and consistency between scheduled and logged hours.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
