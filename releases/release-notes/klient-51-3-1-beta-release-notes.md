---
title: "Klient 51.3.1 - BETA Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009a2fKAA"
keywords: "side task panel slow loading fix, invoice pdf preview blank heap, display density coachmark, compact comfy resource planner, upgrade to 51.3.1 beta, side panel performance, resource planner display density"
---

# Klient 51.3.1 - BETA Release Notes

> If you’d like to test this Beta version, email support@klient.com to request the upgrade link (subject: 'v51.3 Beta upgrade link needed') This release fixes issues found in 51.3 testing

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009a2fKAA)*

---

Released on: March 27, 2026

# K - Operation Fix It v51.3.1

## Side Task Panel: Improved Loading Performance

Enhanced the Side Task Panel performance to provide faster loading times and more responsive behavior. Previously, the Side Task Panel experienced slow and unresponsive behavior due to performance issues during panel rendering. These issues have been resolved, resulting in a significantly improved user experience when opening and interacting with the Side Task Panel.

**Performance Improvements:**

- Eliminated redundant operations that were executing on every panel refresh, streamlining the panel activation process
- Optimized rendering to prevent unnecessary operations, reducing lag and improving responsiveness
- Enhanced overall panel stability and speed across all usage scenarios

**Applies To:** The performance improvements apply to the Side Task Panel across all views where it is accessible.

## Invoice PDF Preview: Resolved loading time and heap limit issues for large invoices

This fix resolves critical issues with the Invoice PDF Preview page, where large invoices would either render a blank page or fail with heap size errors. To fix this, large invoice data collections are no longer stored in the view state, which significantly reduces memory usage and speeds up page loads. The "Save to Files" action now runs asynchronously, doubling the available heap limit from 6 MB to 12 MB so large invoices can be saved without hitting governor limits. After saving, the page redirects cleanly back to the preview to prevent blank page issues on reload. The Download PDF button has also been updated to use a direct link instead of a server postback, avoiding data loss that previously caused blank renders.

## Resource Planner: Display Density Coachmark

Added an onboarding coachmark to introduce users to the new Display Density feature in Resource Planner. When users first access Global Resource Planner or Project Resource Planner after the upgrade, a coachmark appears near the Display Density icon, explaining the Compact and Comfy viewing modes and reminding users to save their preferences in a Preset when using Comfy view.

**Where It Appears:** The coachmark displays in both Global Resource Planner and Project Resource Planner, positioned near the Display Density icon in the toolbar.

![Screenshot 2026-03-25 at 5.38.31 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000wlrag&d=%2Fa%2FN300000JtNym%2FToKklSOgteH10CMtZe_cexeeiMRSVr5uElpzXrbsF9E&asPdf=false)

**User Experience:**

- The coachmark appears automatically on the user's first visit to Resource Planner after upgrade
- Users can dismiss the coachmark by clicking the X icon or checking "Don't show again"
- The dismissal preference is saved separately for Global Resource Planner and Project Resource Planner

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
