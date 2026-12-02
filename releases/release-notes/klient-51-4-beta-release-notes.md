---
title: "Klient 51.4 - BETA Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009kDJKAY"
keywords: "snap workspace practice region filter, heat map hard to see light mode, snap comparison overlay wrong values, duplicate snap chart line, upgrade to 51.4 beta, snap workspace filters, snap heatmap contrast, snap overlay inflated numbers"
---

# Klient 51.4 - BETA Release Notes

> This release fixes issues with Snap Workspace and adds new enhancements "If you’d like to test this Beta version, email support@klient.com to request the upgrade link (subject: 'v51.2 Beta upgrade link needed')."

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009kDJKAY)*

---

Released on: April 11, 2026

# Snap Workspace Improvements & Fixes

## Filter Snap Workspace by Practice/Region

Added Resource Practice and Resource Region filter options to the Snap Workspace filter panel. Users can now filter the workspace charts and list view by the Practice and Region of the resources on each record. The filter panel has also been redesigned with a clean 3-column grid layout (responsive down to 1 column on mobile), white card wrappers per filter group, and hidden reorder arrows for a cleaner look. Additionally, fixed an underlying issue where Resource Practice and Region values were not being correctly stamped onto Daily Snap records for Project Snaps.

## Snap Workspace: Heat Map Color Contrast in Light Mode

Improved heatmap visibility in light mode. Low-value cells were previously rendered in near-white, making them invisible against the white background. Zero-value cells now display with a distinct neutral background color, low-value cells start at a visible saturation level, and cell borders are rendered in a contrasting color — all ensuring the heatmap is legible across the full value range.

## Snap Workspace: Comparison Overlay Lines Show Inflated/Incorrect Data

Fixed an issue where comparison snap overlay lines displayed significantly higher values than expected (often double or triple the correct numbers). The pipeline was summing all Daily Snap record types together without filtering by type, causing hours, revenue, and cost metrics to be over-counted. The system now correctly filters by Snap Type so each metric only counts the appropriate records.

## Duplicate Line When Primary Snap Is Also a Comparison Snap

Fixed an issue where enabling the comparison checkbox for the same snap that was selected as the primary snap caused the chart to render two identical lines in different colors. The system now excludes the primary snap from the comparison overlay list, and when only one project is selected, uses the correct rendering path to avoid the duplicate.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
