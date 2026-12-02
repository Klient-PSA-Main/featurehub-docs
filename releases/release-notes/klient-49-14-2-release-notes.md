---
title: "Klient 49.14.2 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000004LqfKAE"
keywords: ""
---

# Klient 49.14.2 Release Notes

> This release brings key updates and fixes to enhance functionality and user experience. Project Forecast Amount behaviors have been reverted for better usability. Manual invoice creation now respects Start and End Dates,

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000004LqfKAE)*

---

Released on: January 17, 2025

# Operation Fix It v49.14.2

This release resolves minor bugs found in previous version of Klient.

## Issue with Project Forecast Amount - C-00012636 and C-00012725

Approved Billable Hours are considered in the field "Actual" when project type = Fixed Fee.

## Auto Save Survey Response -C-00012521

Auto-saving now enabled for the first survey question in embedded emails, even without submission on the redirect site.

## Quickbooks - Enhanced Grouping Line Description -C-00012704

Enhanced grouping descriptions in invoice line items: Replaced 'Line Item' with specific names such as Project, Project Resource, or Task when grouping option is used.

## Generate Invoice API Issue for Platform License Users Without CRM Object Access - C-00012428

Resolved an issue where the Generate Invoice API would crash if users with Platform Licenses lacked access to CRM standard objects like Product and Price Book

## Fix for Missing Scheduled Revenue in Assignment Gantt View - C-00012599

This release addresses an issue, where the scheduled revenue column was not displayed on the Assignment Gantt view when the Billing Type was renamed (e.g., from "Time & Expense" to "T&E") but retained the "Time & Expense" billing method. The update ensures that the Scheduled Revenue column is displayed correctly when the Billing Method on the Billing Type record is set to "Time & Expense" or when no Billing Type is defined (defaulting to "Time & Expense").

## Fix for Invoice Subtotal Calculation and Validation for Write-Offs - C-00012683 and C-00012739

This release addresses issues with invoice subtotal calculations and write-off handling. The invoice subtotal now accurately includes written-off invoice adjustments (IAIs), regardless of the "Include" field status. Additionally, a validation rule prevents users from unchecking the "Include" field on write-offs, ensuring consistency. These updates improve accuracy and enforce proper write-off handling within the invoicing process.

## Fixed Fee Item Deletion Updates Milestone Task Status -C-00012535

When an Invoice Fixed Fee Item is deleted, the associated milestone task now correctly updates to `Invoiced = FALSE` and becomes available for inclusion in a new invoice.

## Manual Invoice Creation Now Respects Date Range for Timesheet Splits -C-00011681

Only Timesheet Splits within the defined invoice date range are now included as Invoice Line Items when creating a new invoice manually.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
