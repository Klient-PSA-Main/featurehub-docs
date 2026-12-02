---
title: "Klient 48.7 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QsrKAE"
keywords: ""
---

# Klient 48.7 Release Notes

> We are still working hard on improving our Timesheet-related features! Keep reading below to discover what has been introduced in this new release.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000002QsrKAE)*

---

Released on: 18 October 2023

# Timesheet Approval Enhancements

Our **Timesheet Approval** and **My Timesheets** interfaces are now more flexible than ever! With some additional field sets on key object and powerful new capabilities, you can truly take control of your timesheet submission and approval processes.

Review the details below to learn more. For additional information about approving timesheets, read [Configure a Timesheet Approval Process](https://krowsoftware.my.site.com/customer/s/article/Configure-a-Timesheet-Approval-Process) and [Review and Approve Timesheets](https://krowsoftware.my.site.com/customer/s/article/Review-and-Approve-Timesheets).

## Customizable Fields in Grouping Header

Thanks to the new **MassTimeSheetRollupFieldSet** added to the **Timesheet** and **Timesheet Split objects**, you can now customize the header for each grouping of the **Mass Timesheet Approval** search results:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xa4Vu&d=%2Fa%2F4z00000069JE%2FBHh2CPNinjKV789BD9iBM0fBpZjSYd75T7jZw3BXXQc&asPdf=false)

This gives you more control over the information available to your users, allowing you to hide or display data about billable hours and amounts.

We also added two fields to the **Timesheet Split** object, allowing you to display **Billable Hours** and **Non-Billable** hours in the grouping header if the **Mass Timesheet Approval By Split** custom setting is enabled in your environment. Read [Timesheet Split Object](https://krowsoftware.my.site.com/customer/s/article/Timesheet-Split-Object) for more details.

## Save Last Used Search Values

To help you find what you need faster, the search criterias that you set to filter timesheets on the **Timesheet Mass Approval** page are now saved for your next search.

We also added a **Reset** button that allows you to restore default values for all search fields:

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000Xa4Dy&d=%2Fa%2F4z00000069J4%2FKasrtfIzAPo_G35_r641z_alo.iJsCOvAMmZ8w_QADU&asPdf=false)

## Formula Fields Supported in Timesheet Detail Field Sets

You can now include **formula-type fields** in the **Timesheet Detail Fieldset** and **Mobile Timesheet Detail Fieldset** field sets of the **Timesheet Detail** object. This allows you to add data such as the **Bill Rate Amount**, the **Total Cost** and more – including custom fields – right in the Timesheet grid.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000XaAlQ&d=%2Fa%2F4z00000069K2%2F9XK4KHxfaNjC6GBJjkozoeZOk.jznP0oW3YnGDZEUyk&asPdf=false)

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version.](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
