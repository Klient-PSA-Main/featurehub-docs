---
title: "Klient 51.3.2 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009djhKAA"
keywords: "enable team picklist help text, enable schedule on timesheet setting, invoice pdf preview blank page, invoice pdf heap error large invoice, upgrade to 51.3.2, my timesheet resource dropdown setting, my schedules section timesheet"
---

# Klient 51.3.2 Release Notes

> This release fixes issues found in v51.3.1 testing

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009djhKAA)*

---

Released on: April 3, 2026

# K - Operation Fix it v51.3.2

## Klient Configuration: Corrected Help Text for Timesheet Custom Settings

Fixed an issue where multiple custom settings in the Klient Timesheet Configuration were displaying incorrect or duplicate help text. The help text for "Enable Team Picklist" and "Enable Schedule On Timesheet" settings were not accurately describing their respective functionality, causing confusion about what each setting controls.

The help text has been corrected to accurately describe each setting purpose:

- **Enable Team Picklist**: Now correctly explains that this setting opens the Resource drop-down on My Timesheet, displaying only Active Resources where the User Manager matches the logged-in user
- **Enable Schedule On Timesheet**: Now correctly explains that this setting controls whether the "My Schedules" section renders on My Timesheet

## Invoice PDF Preview: Resolved loading time and heap limit issues for large invoices

This fix resolves critical issues with the Invoice PDF Preview page, where large invoices would either render a blank page or fail with heap size errors. To fix this, large invoice data collections are no longer stored in the view state, which significantly reduces memory usage and speeds up page loads. The "Save to Files" action now runs asynchronously, doubling the available heap limit from 6 MB to 12 MB so large invoices can be saved without hitting governor limits. After saving, the page redirects cleanly back to the preview to prevent blank page issues on reload. The Download PDF button has also been updated to use a direct link instead of a server postback, avoiding data loss that previously caused blank renders.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
