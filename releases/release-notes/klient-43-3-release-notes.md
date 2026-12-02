---
title: "Klient 43.3 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI5PCAW"
keywords: ""
---

# Klient 43.3 Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI5PCAW)*

---

##### Table Of Contents

- [Table of Contents](#NeFACApBNxH)
- [Release Notes](#NeFACAefsYH)
- [New Features](#NeFACAMT5IH)

  - [Known Issues](#NeFACAqhYSR)

- [Installation URL](#NeFACAwBZmj)

---

# Klient 43.3 Release Notes

# Table of Contents

**Release Notes
New FeaturesBug Fixes
Known IssuesInstallation URL**

---

# Release Notes

This release introduces new enhancements related to Edit the Expense Line in LWC Component mode instead of the Standard Record page

# New Features

- Field “Total Approved Hours including Sub-Tasks” is now available to be added to the Grid Columns Field Set (Krow__Gantt_New_Task_Fields) which controls the columns that can be added to the grid portion of the Workspace.
- When users edit an Expense line record, they are now re-directed to the LWC component instead of the Standard record page to Edit that Expense line.

## Known Issues

- When an Expense Type status is set to Inactive or the Expense Type is deleted after the creation of an Expense Line with that Expense Type, it's showing a blank value in the Expense Type dropdown of the Expense LWC when the Expense Line is edited.

- When an Expense Rate status is set to Inactive or the Expense Rate is deleted after the creation of an Expense Line that uses this Expense Rate, it's showing the deleted rate and rate unit in the Expense Type dropdown of the Expense LWC when the Expense Line is edited.

- The behavior of Expense Amount calculation is different in Create Expense Line mode and Edit Expense Line mode, when the Expense Line & Expense Type- Expense currency is different from Expense currency, and when Expense Line, Expense Type- Expense currency, and Expense currency are different from Each other.

# Installation URL

Contact Klient Support if you would like to upgrade to this version.
