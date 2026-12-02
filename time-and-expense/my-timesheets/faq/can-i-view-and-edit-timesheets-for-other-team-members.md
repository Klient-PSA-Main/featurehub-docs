---
title: "Can I view and edit timesheets for other team members?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092iYKAQ"
keywords: "resource picklist, view other timesheets, manager view, team picklist"
---

# Can I view and edit timesheets for other team members?

> Yes, managers can use the Resource Picklist at the top of My Timesheets to select another resource and view or edit their timesheet.

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092iYKAQ)*

---

## Question

Can I view and edit timesheets for other team members?

## Answer

Yes, managers can use the Resource Picklist at the top of My Timesheets to select another resource and view or edit their timesheet. This is controlled by the Enable Project Manager Picklist (Krow__Enable_Project_Manager_Picklist__c) and Enable Team Picklist (Krow__Enable_Team_Picklist__c) settings in Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c), plus appropriate sharing access. Enable Team Picklist lists the resources whose Salesforce user record has you in the Manager field. For example, if Priya's user record has Sam in the Manager field and Enable Team Picklist is on, Sam can select Priya in the Resource Picklist on My Timesheets.

Yes, managers can use the **Resource Picklist** at the top of My Timesheets to select another resource and view or edit their timesheet.

This capability is controlled by settings in the **Klient Timesheet Configuration** (`Krow__Krow_Timesheet_Configuration__c`) custom setting that your administrator must enable:

- **Enable Project Manager Picklist** (`Krow__Enable_Project_Manager_Picklist__c`): Allows project managers to select resources assigned to their projects
- **Enable Team Picklist** (`Krow__Enable_Team_Picklist__c`): Lists the resources whose Salesforce user record has you in the **Manager** field (Setup > Users). Only active resources with **Timesheet User** checked are listed.

For example, if Priya's user record has Sam in the **Manager** field and **Enable Team Picklist** is on, Sam can select Priya in the **Resource Picklist** on My Timesheets.

In addition to having the correct custom setting enabled, you must also have appropriate sharing access to the other user's timesheet records. Your administrator can enable this via the **Share Timesheet with Manager** (`Krow__Share_Timesheet_with_Manager__c`) or **Share Timesheet with Project Manager** (`Krow__Share_Timesheet_with_Project_Manager__c`) settings. These settings share a timesheet when it is submitted.
