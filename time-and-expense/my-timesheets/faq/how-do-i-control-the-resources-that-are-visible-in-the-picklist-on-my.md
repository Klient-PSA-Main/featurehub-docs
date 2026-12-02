---
title: "How do I control the resources that are visible in the picklist on My Timesheets?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJHnCAO"
keywords: "enter time for other resources, log time on behalf of others, resource picklist my timesheets, team picklist, project manager picklist, see other people's timesheets, see my team in timesheet dropdown, timesheet user dropdown, combine team and project manager picklist, timesheet configuration settings, fill timesheet for another user, manager enter team time, restrict resource dropdown, who appears in timesheet picklist, delegate time entry, external resource missing from picklist, subcontractor not in resource picklist, project manager picklist not working, timesheet approval resource filter, approver resource list, self approval own name hidden"
---

# How do I control the resources that are visible in the picklist on My Timesheets?

> Three checkboxes in the Klient Timesheet Configuration (Krow__Krow_Timesheet_Configuration__c) custom setting control who appears in the Resource picklist at the top of My Timesheets.

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJHnCAO)*

---

## Question

How do I control the resources that are visible in the picklist on My Timesheets?

## Answer

Three checkboxes in the **Klient Timesheet Configuration** (Krow__Krow_Timesheet_Configuration__c) custom setting control who appears in the Resource picklist at the top of My Timesheets. You can turn on Enable Team Picklist and Enable Project Manager Picklist together, and the picklist then combines both lists.

**Enable Resource Picklist** (Krow__isManager__c): lists every active project resource, so the user can select and enter time for anyone.

**Enable Team Picklist** (Krow__Enable_Team_Picklist__c): lists the resources whose Salesforce user record has you in the **Manager** field (Setup > Users). Only your direct reports are listed, not the people who report to them.

**Enable Project Manager Picklist** (Krow__Enable_Project_Manager_Picklist__c): lists the resources who have a Project Assignment on a project you own, meaning your own Project Assignment on it has **Owner** (Krow__IsOwner__c) checked, or you are the project’s record owner. Project templates are not included.

The Project Manager rule depends on the person using the picklist, not on the people listed. You must have your own Project Resource, linked to your Salesforce user, with a Project Assignment on the project that has Owner (Krow__IsOwner__c) checked. From 51.9, being the project’s record owner is also enough. The listed resources need **Active** (Krow__Active__c) and **Timesheet User** checked, but they do not need a User lookup, so resources without a Salesforce user, such as external subcontractors, can appear. If someone is missing, check that Active and Timesheet User are checked on their Project Resource and that they have a Project Assignment on your project. The list includes resources from every project you own, including closed or archived projects and closed assignments. Enable Team Picklist, by contrast, relies on the user’s Manager field, so it never lists resources without a Salesforce user.

**How the settings combine**

- **Team and Project Manager on:** you see your direct reports, plus everyone on your projects, plus yourself.
- **Enable Resource Picklist plus Team or Project Manager:** the Team and Project Manager rules win, so the list narrows to your team and project members. To list every resource, turn on Enable Resource Picklist on its own.
- **None on:** the picklist shows only your own name and is greyed out.

In every case the picklist lists only active resources with **Timesheet User** (Krow__Timesheet_User__c) checked, sorted by name, and always includes you.

For example, Ryan is the Manager on Ana’s and Ben’s user records, and he owns the project Website Redesign, where Chris has a Project Assignment. With Enable Team Picklist and Enable Project Manager Picklist both on, Ryan’s picklist shows Ana, Ben, Chris and Ryan.

**Timesheet Approval tab**

The Resource filter on the **Timesheet Approval** tab uses the same settings. With Enable Team Picklist or Enable Project Manager Picklist on, it lists only your direct reports and/or the resources on projects you own. With neither on, it lists every active resource with Timesheet User checked. Your own resource is hidden unless **Allow Timesheet Self Approval** (Krow__Allow_Timesheet_Self_Approval__c) is checked. Enable Resource Picklist affects only My Timesheets. The **Mass Timesheet Operations** tab is not affected by these settings: its Resource search lists all active resources linked to a Salesforce user.

**Klient Timesheet Configuration** custom setting can be modified by a system administrator under Setup > Custom Settings > Klient Timesheet Configuration > Manage. This setting can include both organization-wide default values and profile-specific as well as user-specific values, letting you better control the timesheet experience of specific users. To create different sets of settings for specific users or profiles click **New** at the bottom of the custom setting’s **Manage** page. Note that new data sets include default values that are not based on your organization-wide default values. Carefully review each setting against the organization-wide default values data set when creating new profile or user data sets.
