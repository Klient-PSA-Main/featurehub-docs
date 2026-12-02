---
title: "Klient 51.2.3 - BETA Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008qmDKAQ"
keywords: "duplicate resource utilization records, ru created twice, cannot delete approved timesheet entry, invoiced time cannot be updated, submitted timesheet locked, side panel time edit blocked, resource utilization mid month, prevent editing approved time, version 51.2.3, zero hours showing blank, ru monthly duplicate"
---

# Klient 51.2.3 - BETA Release Notes

> ﻿If you’d like to test this Beta version, email support@klient.com to request the upgrade link (subject: 'v51.2 Beta upgrade link needed') This release fixes issues found in 51.2.2 testing

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008qmDKAQ)*

---

Released on: February 17, 2026

# Operation Fix it v51.2.3

## Resource Utilization : Duplicate Records Created for Same Monthly Period

Fixed an issue where running Resource Utilization multiple times in quick succession could produce duplicate records for the same resource and period. When a resource was configured with a mid-month Utilization Start Date, and the utilization was set to Monthly, re-running the process would create a second RU record for the same month instead of replacing the existing one. Additionally, the resulting records incorrectly spanned across month boundaries rather than staying within the expected month.

With this fix, the system now correctly deletes any existing RU record for a given resource and period before creating a new one, ensuring only one record exists per resource per period. Monthly RU records are also now guaranteed to have start and end dates that fall within the same calendar month.

## Klient Task: Prevent Deletion and Updates of Submitted/Approved/Invoiced Timesheet Entries

Fixed an issue where users could update or delete individual timesheet time entries from the Side Task Panel Time tab even when the parent timesheet had been Submitted, Approved, or when the time had been Invoiced. The system now validates the timesheet status and invoice state before allowing any modifications.

**Validation Rules:** When attempting to update or delete a time entry, the system now prevents the action with specific error messages based on the entry's status:

- **Invoiced time** (when Override Invoiced is disabled): "Invoiced time cannot be updated/deleted."
- **Approved timesheet**: "Approved timesheet cannot be updated/deleted."
- **Submitted timesheet**: "Submitted timesheet cannot be updated/deleted."

The invoiced check respects the existing Override Invoiced configuration setting in Klient Timesheet Configuration.

**Additional Improvements:**

- **Enhanced validation messages**: Error messages are now more specific—"Hours Cannot Be Empty", "Date Cannot Be Empty", or "Hours and Date Cannot Be Empty" instead of a generic combined message
- **Zero hours display**: Time entries with 0 hours now correctly display as "0" instead of appearing blank

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
