---
title: "Klient 47.2 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QcjKAE"
keywords: ""
---

# Klient 47.2 Release Notes

> This release includes the bug fixes and improvements described below.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QcjKAE)*

---

Released on: 8 May 2023

# Operation Fix it - V47.2

We are constantly improving our product and fixing issues found by our developers or communicated to our customer success team. Starting with Klient version 46 and continuing up to version 48, we are doing a correction blitz in our systems. This is the list of fixes brought to you with this release.

## Invoice grouping in Generate Invoice API - C00008090

A new parameter **invoicesGroupedBy** has been added to the **GenerateInvoiceAPI** Apex Action, allowing you to group the generated Invoices by Project or by Account. See [Generate Invoice API](https://krowsoftware.my.site.com/customer/s/article/Generate-Invoice-API) for more details.

## All fields must be included in Generate Invoice API - C00008259

When using the **GenerateInvoiceAPI** Apex Action in a flow, the **Include** toggle must be enabled for all fields, otherwise the flow will not run properly. See [Generate Invoice API](https://krowsoftware.my.site.com/customer/s/article/Generate-Invoice-API) for more details.

## Error messages on Add Expense Line component - C00008384

An error message now displays when a required value in the **Add Expense Line** component is missing or invalid.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
