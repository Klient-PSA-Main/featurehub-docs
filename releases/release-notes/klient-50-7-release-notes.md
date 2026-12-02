---
title: "Klient 50.7 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000079EfKAI"
keywords: ""
---

# Klient 50.7 Release Notes

> This release delivers improvements across Project Status Report, Financial tracking and resource management. The enhanced Project Status Report now ensures consistent formatting, professional presentation, and error-free

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000079EfKAI)*

---

Released on: September 5, 2025

# K - Improve It v50.7

## 💡Project Import : Task Owner Assignment Now Respects Custom Setting in Import Wizard - C - 00013743

We’ve resolved an issue where the custom setting **“Disable Default Task Owner Assignment”** was not being applied when importing tasks via the **Import Wizard** into a new or existing project. Previously, tasks were incorrectly assigned to the project owner rather than following the task template’s assignments. With this fix, task assignments now behave consistently with the custom setting—matching the expected behavior already present when using the import wizard on new or existing projects.

# K - Operation Fix it v50.7

## Project Status Report : Prevent Broken Logo Placeholder - C - 00013854

We’ve resolved an issue where Project Status Report PDFs displayed a broken image icon if the project was not linked to an organization, or if the linked organization had no logo. With this fix, the logo placeholder is now automatically hidden in such cases, ensuring that reports render cleanly without broken image icons.

# 💡Enhanced & Standardized Project Status Report

This release introduces a complete upgrade to the Project Status Report, ensuring consistent formatting, improved readability, and professional presentation across both on-screen and PDF versions.

### 1. Layout & Formatting Improvements

- **Header & Logo Spacing:** Refined for a clean, balanced look.
- **Font & Layout Standardization:** Fonts, spacing, and field alignment now match the approved reference design with no overlaps or truncations.
- **Dynamic Field Display:** Fields without values are hidden automatically in both the VF page and PDF, reducing clutter.
- **Text Area & Image Handling:** Rich Text, Long Text, and images render seamlessly—scaling properly, stacking vertically, and preserving aspect ratios without clipping or overflow.
- **Unified Preview & PDF Output:** On-screen preview and exported PDF now display identically, ensuring consistency and reliability.
- **Error-Free Rendering:** Long field values wrap automatically, with strict prevention of overflow or overlap.

### 2. Task List Sorting Improvements

We have optimized the ordering of tasks, milestones, risks, and issues so that the most urgent and relevant items are always surfaced first:

- **This Week’s Tasks, Next Week’s Tasks & Last Week’s Completed Tasks**

  - *Primary:* Due Date **DESC** (most urgent first)
  - *Secondary:* Priority/Severity **DESC**, then Task Name **ASC**
  - → Ensures urgent/overdue tasks appear at the top while keeping similar tasks neatly organized alphabetically.

- **Milestone Tasks**

  - *Primary:* Due Date **ASC** (chronological order, upcoming milestones first)
  - *Secondary:* Milestone Type or Priority **DESC**
  - → Provides clear visibility into project progression and upcoming deliverables.

- **Risks**

  - *Primary:* Impact **DESC** (5 → 1, with 5 being highest)
  - *Secondary:* Created Date **DESC** (most recent first within same impact)
  - → Ensures high-impact risks are highlighted prominently.

- **Issues**

  - *Primary:* Severity (**High → Medium → Low**)
  - *Secondary:* Created Date **DESC** (most recent first within same severity)
  - → Keeps critical issues visible and ensures new issues aren’t buried under older ones.

**Project Status Report VF page:**

![Screenshot 2025-09-08 at 2.53.03 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000jYsDl&d=%2Fa%2FN300000DHLGg%2F7TxdI3iTLsPgr3EmL78atSewmizmGiLIBZp3DohQSRY&asPdf=false)

![Screenshot 2025-09-08 at 2.57.37 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000jYs8x&d=%2Fa%2FN300000DHMO1%2Fk_995f44akcx2j_VfAq81LH1g2vPAcH9GMcMqkQAmN4&asPdf=false)

![Screenshot 2025-09-08 at 2.58.27 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000jYlVf&d=%2Fa%2FN300000DHJup%2FcZkCSiRc4YuzHtmiCDHgabOCfwf4STcoc2sUa.WCmg0&asPdf=false)

**﻿Project Status Report PDF Report:**

![Screenshot 2025-09-08 at 3.07.08 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000jYsGz&d=%2Fa%2FN300000DHMPd%2FIMzz.6vp1MwhZaj_QnTo6ETcP.xkTUBj9MIZhCsAvkk&asPdf=false)

![Screenshot 2025-09-08 at 3.08.04 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000jYqf1&d=%2Fa%2FN300000DHMRF%2FYx4E9rzjb5aYBtyvAbE5uas2GEN_PR8ELErMRasVS80&asPdf=false)

﻿![Screenshot 2025-09-08 at 3.08.29 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000jYlp0&d=%2Fa%2FN300000DHKKc%2FJ9BQCFO_p47NXNRmYEyBMs29egLMNxlUlWgSgiB0G2M&asPdf=false)

These updates deliver a polished, easy-to-read format with intelligent sorting, ensuring project teams and stakeholders can quickly focus on urgent tasks, upcoming milestones, and high-priority risks.

# Enhanced Cost & Revenue Fields Across Projects, Tasks, and Task Assignments

We’ve expanded and improved how costs and revenues are tracked across all levels—Projects, Tasks, and Task Assignments. This enhancement introduces clearer breakdowns of scheduled, logged, estimated, and remaining values, helping you better monitor performance at every stage.

Key highlights include:

- **New and updated fields** for Scheduled, Logged, Estimated, and Remaining Costs & Revenues at Project, Task, and Assignment levels.

![Screenshot 2025-09-04 at 6.45.41 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000jOwYr&d=%2Fa%2FN300000DBTbu%2FwOKcMDXRhwT8cjlj6IPEGx976QfMVQsZtdCQI5nNtlk&asPdf=false)

![Screenshot 2025-09-04 at 6.46.52 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000jOrvp&d=%2Fa%2FN300000DBaNF%2F.px3i9xUpOCOKztQqwtp5R7Oqx0ZmBzV6Uc7ZWs3SaU&asPdf=false)

- **Automatic calculations** for variances and completion metrics for a more accurate picture of progress.
- **Consistent roll-ups** that aggregate values from assignments → tasks → projects.
- **Simplified tracking** of hours, billable rates, and cost rates, ensuring financials are always clear and up to date.

![Screenshot 2025-08-29 at 5.33.32 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000j94SH&d=%2Fa%2FN300000D2I6D%2FD.9bQi9pq8XkQdCe17s0k376UhqtI45cutjd_SJlMHY&asPdf=false)

![Screenshot 2025-08-29 at 5.35.13 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000j8iRm&d=%2Fa%2FN300000D2I7p%2F0brg1HqBzFMDl4qeuJNM7qYJIu5FKg3WWINvCTba4nA&asPdf=false)

This update gives teams and managers complete visibility into costs and revenues, making project financial management more accurate and efficient.

🚨 Upgrade Consideration

Existing Customers need to add these fields to the respective page layouts in order to use them.

# Resource Planner & Requests: Standardized Availability Color Coding, Defaults, and Presets

This update standardizes color-coding and defaults across the Resource Planner and Resource Request pages.

- **Availability** View now supports explicit ranges for **Less Than 0** and **Equals 0**, plus a new **“Less Than & Equals”** mapping option. Values **< 0 display Red**, **= 0 display Yellow**, and **> 0 display Green** in both **Resource (Availability)** and **Resource (Remaining Availability)** views.
- ![Screenshot 2025-08-25 at 12.40.30 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000isTAA&d=%2Fa%2FN300000CsW0n%2FkqGCGpseyaMqQ9b1GD7wAKbxybtYel9AkICSGxMAAso&asPdf=false)

﻿![Screenshot 2025-08-25 at 1.03.19 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000isUCf&d=%2Fa%2FN300000CsW2P%2FD0d5MPlQWKff1Ap_LFqzyQF_X5t_qXJaN2bdX5l12NE&asPdf=false)

- The Resource Request page defaults to **Resource (Remaining Availability)**; the label is updated to **“Resource Color Coding (in %)”** across all planner views; threshold edits show an **Apply** action, can be **saved as presets**, and **Reset** returns to system defaults—ensuring consistent use of default color-code values throughout.![Screenshot 2025-08-25 at 12.43.48 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000isTTY&d=%2Fa%2FN300000CsW41%2F0strs1fox3hlCErUdYwL0pTN_oWWkEfzNRljl1VdNGs&asPdf=false)

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
