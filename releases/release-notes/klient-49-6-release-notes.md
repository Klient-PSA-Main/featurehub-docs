---
title: "Klient 49.6 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002RH3KAM"
keywords: ""
---

# Klient 49.6 Release Notes

> Our latest release introduces improvements to enhance the integration capabilities between Klient and Sage Intacct and many other bug fixes and enhancements! Read the details below to learn more.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002RH3KAM)*

---

Released on: 6 June 2024

# Sage Intacct Integration with Order Entry

This release introduces several new features and improvements to enhance the integration capabilities between Klient and Sage Intacct. Below are the detailed updates included in this release.

#### **New Setting to Choose an Integration Option for Sage Intacct**

- A new custom setting named **Sync Klient Invoice with Order Entry** has been added to allow system administrators to choose between two integration options: syncing with Order Entry or AR Invoices in Sage Intacct.
- When this custom setting is TRUE, the new integration option is used. When FALSE, the existing AR Invoices integration is used. This new custom setting is considered only when Sync Invoices is TRUE.

#### **Seamless Integration with Sage Intacct Order Entry Module**

- Automatically Create Order Entries in Sage Intacct When Invoices are Posted

#### **Custom Field Mapping for Klient Invoices and Sage Intacct Order Entry**

- Map Custom Fields from Klient Invoices to Intacct Order Entry Transactions via "Account Code Mapping" object
- Watch a video demonstration: https://klient.hippovideo.io/s/XL19O3Ak

#### **Validation Checks for Accurate Custom Field Mappings**

- Validation checks ensure all required fields are filled in the custom field mapping records on record save
- Validate Custom Field Mappings with a Single Click for Accurate Data Sync

# K - Improve It v49.6

We are constantly improving our product, and adding enhancements communicated to our customer success team. You will find below the list of improvements brought to you with this release.

## % Effort field on New Resource window - C00011289

** % Effort **field is now added to the New Resource pop-up window in the Project View of** Resource Planner**

## Project Filter Option in Resource Planner - C00010878

In the **Global Resource Planner**, when in the Project view, the filter component will now show an option to filter by Project Owner(s)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000BydbI&d=%2Fa%2FN3000000Bxsn%2FLLWCef661BCKyXXedzYwPJ2SC3zFZOXEXRB0zki4jys&asPdf=false)

## Revenue Recognition UI Improvement - C00011406

**Description **field is now added in the pop up window that shows when hovering on the Contract fields in **Revenue Recognition** page

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Bymt4&d=%2Fa%2FN3000000BxpZ%2F3ZXf_87jte9a4kPCIcrdyGEBPfw1duBiUFIAwFZgrQY&asPdf=false)

Follow the guideline [here ](https://help.salesforce.com/s/articleView?id=000385225&language=en_US&type=1#:~:text=At%20the%20top%20right%20of,included%20in%20the%20hover%20detail)to configure

## Timesheet Custom Message Improvement - C00011600

**Timesheet Custom Message** custom setting now supports **HTML tags** allowing you to format the message users see on **My Timesheet Page.﻿**![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Bmmgk&d=%2Fa%2FN3000000Bkif%2FVrMMZbEwfT_1r.55.r2WvEs1rN2hZqDbc3A_4X0jr1c&asPdf=false)

# K - Operation Fix it v49.6

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Delete Button on Record Pages - C00011622

Admins will now be able to add the **Delete **button to their lightning and mobile page layouts on **Klient Task, Project Resource, Project Assignment** and **Teams **object

## Deprecate Krow__Planned_Hours__c on task - C00011535

**Krow__Planned_Hours__c **field on **Klient Task** object is now deprecated

## Send Survey Permission Error - C00011537

Permission Error while sending surveys if users don't have access **Documents** object where survey logos are stored is now resolved

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
