---
title: "What happens to in-flight timesheets when a resource's manager changes?"
type: "FAQ"
feature: "Timesheet Approval"
category: "Time & Expense"
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093hpKAA"
keywords: "manager change timesheet, deactivated manager approval, recall resubmit timesheet, approval routing change"
---

# What happens to in-flight timesheets when a resource's manager changes?

> Nothing moves automatically: a timesheet that is already submitted stays with the approver it was assigned to at submission, until it is approved, rejected, recalled or reassigned.

*FAQ · [Timesheet Approval](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093hpKAA)*

---

## Question

What happens to in-flight timesheets when a resource's manager changes?

## Answer

Nothing moves automatically: a timesheet that is already submitted stays with the approver it was assigned to at submission, until it is approved, rejected, recalled or reassigned.

Who approves is set by your org's approval process on the Timesheet (Krow__Timesheet__c) object. When that process routes to the manager, it uses the standard **Manager** field on the person's Salesforce user record (**Setup > Users**). Project Resource records have no Manager field; a Project Resource points to the person through its **User** (Krow__User__c) field.

To send an in-flight timesheet to the new manager, have the resource recall it (requires **Enable Timesheet Recall** (Krow__Enable_Timesheet_Recall__c)) and resubmit it. If **Share Timesheet with Manager** (Krow__Share_Timesheet_with_Manager__c) is on, resubmitting also shares the timesheet with the new manager, because sharing is granted at submission. Before resubmitting, make sure the **Manager** field names an active user. Afterwards, check that **Approval History** shows a pending step for the new manager.

The same **Manager** field decides who you manage in My Deadlines Manager View. To become someone's manager, set the **Manager** field on their user record to you. They appear in your view picker when **Enable My Deadline Manager View** (Krow__Enable_My_Deadline_Manager_View__c) is on for you and they have an active Project Resource.

Example: Priya moves from Sam's team to Lee's. An admin changes Priya's Manager from Sam to Lee. Her timesheet submitted last Friday still waits for Sam, so she recalls and resubmits it, and it goes to Lee. Lee now also sees Priya in the My Deadlines picker.

Nothing moves automatically: a timesheet that is already submitted stays with the approver it was assigned to at submission, until it is approved, rejected, recalled or reassigned.

Who approves is set by your org's approval process on the Timesheet (Krow__Timesheet__c) object. When that process routes to the manager, it uses the standard **Manager** field on the person's Salesforce user record (**Setup > Users**). Project Resource records have no Manager field; a Project Resource points to the person through its **User** (Krow__User__c) field.

To send an in-flight timesheet to the new manager, have the resource recall it (requires **Enable Timesheet Recall** (Krow__Enable_Timesheet_Recall__c)) and resubmit it. If **Share Timesheet with Manager** (Krow__Share_Timesheet_with_Manager__c) is on, resubmitting also shares the timesheet with the new manager, because sharing is granted at submission. Before resubmitting, make sure the **Manager** field names an active user. Afterwards, check that **Approval History** shows a pending step for the new manager.

The same **Manager** field decides who you manage in My Deadlines Manager View. To become someone's manager, set the **Manager** field on their user record to you. They appear in your view picker when **Enable My Deadline Manager View** (Krow__Enable_My_Deadline_Manager_View__c) is on for you and they have an active Project Resource.

Example: Priya moves from Sam's team to Lee's. An admin changes Priya's Manager from Sam to Lee. Her timesheet submitted last Friday still waits for Sam, so she recalls and resubmits it, and it goes to Lee. Lee now also sees Priya in the My Deadlines picker.
