---
title: "Can I view and edit timesheets for other team members?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-02-26"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N300000092iYKAQ"
keywords: "resource picklist, view other timesheets, manager view, team picklist"
---

# Can I view and edit timesheets for other team members?

> Yes, managers can use the Resource Picklist at the top of My Timesheets to select another resource. This is controlled by Enable_Project_Manager_Picklist and Enable_Team_Picklist custom settings, plus

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N300000092iYKAQ)*

---

## Question

Can I view and edit timesheets for other team members?

## Answer

Yes, managers can use the Resource Picklist at the top of My Timesheets to select another resource. This is controlled by Enable_Project_Manager_Picklist and Enable_Team_Picklist custom settings, plus appropriate sharing access.

Yes, managers can use the **Resource Picklist** at the top of My Timesheets to select another resource and view or edit their timesheet.

This capability is controlled by custom settings that your administrator must enable:

- **Krow__Enable_Project_Manager_Picklist__c:** Allows project managers to select resources assigned to their projects
- **Krow__Enable_Team_Picklist__c:** Allows team leads to select their team members

In addition to having the correct custom setting enabled, you must also have appropriate sharing access to the other user's timesheet records. Your administrator can enable this via the `Krow__Share_Timesheet_with_Manager__c` or `Krow__Share_Timesheet_with_Project_Manager__c` custom settings.
