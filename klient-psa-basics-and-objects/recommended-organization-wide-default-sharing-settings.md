---
title: "Recommended Organization-Wide Default Sharing Settings"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxpmCAC"
keywords: "sharing settings for klient, org wide defaults, record visibility settings, who can see records, owd recommended, private public read write, data access levels, sharing rules klient objects, record sharing configuration, users cannot see records, permissions vs sharing, external access settings"
---

# Recommended Organization-Wide Default Sharing Settings

> Review Klient's recommended default settings for Organization-Wide sharing of custom objects.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000GxpmCAC)*

---

##### Table Of Contents

- [Overview](#ZMJACANoJBC)
- [Prerequisites](#ZMJACAC9BBW)

  - [Required Version](#ZMJACAy4GoE)
  - [User Permissions](#ZMJACArOvEA)

- [Edit the Organization-Wide Defaults](#ZMJACAFogq1)
- [Recommended Settings](#ZMJACAIgklz)
- [Related Articles](#ZMJACAs6VuW)

---

# Recommended Organization-Wide Default Sharing Settings

# Overview

**Organization-wide default sharing settings** define the default access level for each object’s records in your Salesforce org, including Klient objects. While you can customize them to suit your needs, Klient recommends using specific settings for your organization-wide defaults, as detailed below, for optimal functionality.

The organization-wide defaults are basic sharing settings that apply to everyone in your organization. You can then use sharing rules, roles, permission set groups and other mechanisms to restrict or expand record access for specific users.

Read on to discover Klient’s recommended organization-wide sharing defaults, or go to [Set Your Internal Organization-Wide Defaults](https://help.salesforce.com/s/articleView?id=sf.admin_sharing.htm&type=5) on the Salesforce help site for more information.

# Prerequisites

## Required Version

The settings presented in this article are up to date as of **Klient version 43.7**. Default settings may vary on earlier versions.

## User Permissions

Users need a **System Administrator** profile to review and edit the Organization-wide default sharing settings for their organization.

# Edit the Organization-Wide Defaults

There are three levels of record access in Salesforce:

- **Private:** Only the record owner can see it.
- **Public Read Only:** All records of this object can be viewed, but not edited, by any user.
- **Public Read/Write:** Users can view and edit all records of this object.

Generally speaking, broadening the access to more users by going from Private to Public is unlikely to cause issues. However, going the other way around and restricting the access to an object that we recommend to be publicly accessible could have impacts on the good functioning of Klient. Restricting access to public objects should be accompanied by rigorous testing.

Here is how you can review and edit your organization-wide default sharing settings:

1. In **Setup**, search for **Sharing Settings**.
2. Under **Organization-Wide Defaults**, click **Edit**.
3. Review the settings for the desired objects:

  - The settings under **Default Internal Access** apply to users within your organization.
  - The settings under **Default External Access** apply to external users who do not belong to your organization. These are typically customer users who log into an Experience Site (also referred to as a community) that you created for them using Salesforce Experience Builder.
  - If **Grant Access Using Hierarchies** is checked, any user above the record owner in the role hierarchy automatically has access to the record. For additional information, read [Controlling Access Using Hierarchies](https://help.salesforce.com/s/articleView?id=sf.security_controlling_access_using_hierarchies.htm&type=5) on the Salesforce help site.

4. Click **Save** to confirm any changes made.

#
Recommended Settings

When you initially install Klient, your environment is automatically configured with our recommended settings. However, upgrading to a newer version will not change your sharing settings; if required, you will need to update them manually.

The table below details the Organization-Wide default sharing settings recommended for Klient objects.

​

> **Note:** The information below reflects Klient’s latest update of its organization-wide default sharing settings, which occurred in **Klient version 43.7**.

| Object | API Name | Organization-Wide Defaults |
| --- | --- | --- |
| Account Code Mapping | Krow__Account_Code_Mapping__c | Public Read Only |
| Application | Krow__Application__c | Private |
| Assignment Rate | Krow__Assignment_Rate__c | Controlled by Parent |
| Baseline Task | Krow__Baseline_Task__c | Controlled by Parent |
| Billing Type | Krow__Billing_Type__c | Public Read Only |
| Candidate | Krow__Candidate__c | Private |
| Contract Line | Krow__Contract_Line__c | Controlled by Parent |
| Department | Krow__Department__c | Public Read Only |
| Expense | Krow__Expense_Krow__c | Private |
| Expense Line | Krow__Expense_Line__c | Controlled by Parent |
| Expense Rate | Krow__Expense_Rate__c | Controlled by Parent |
| Expense Type | Krow__Expense_Type__c | Public Read Only |
| Holiday Dates | Krow__Holiday_Dates__c | Controlled by Parent |
| Holiday Schedule | Krow__Holiday_Schedule__c | Public Read Only |
| Integration Log | Krow__Integration_Log__c | Private |
| Invoice | Krow__Invoice__c | Private |
| Invoice Additonal Item | Krow__Invoice_Additional_Item__c | Controlled by Parent |
| Invoice Expense Item | Krow__Invoice_Expense_Item__c | Controlled by Parent |
| Invoice Fixed-Fee Item | Krow__Invoice_Fixed_Fee_Item__c | Controlled by Parent |
| Invoice Line Item | Krow__Invoice_Line_Item__c | Controlled by Parent |
| Issue | Krow__Issue_Krow__c | Public Read/Write |
| Job Order | Krow__Job_Order__c | Private |
| Klient Filter Settings | Krow__Klient_Filter_Settings__c | Private |
| Klient Metadata | Krow__Krow_Metadata__c | Public Read/Write |
| Klient Preset | Krow__Klient_Presets__c | Private |
| Klient Project | Krow__Project__c | Private |
| Klient Survey | Krow__Survey__c | Public Read Only |
| Klient Survey Answers | Krow__Survey_Question_Response__c | Controlled by Parent |
| Klient Survey Configuration | Krow__Survey_Question_Response__c | Controlled by Parent |
| Klient Survey Question | Krow__Survey_Question__c | Controlled by Parent |
| Klient Survey Response | Krow__Survey_Response__c | Controlled by Parent |
| Klient Survey Schedule | Krow__Klient_Survey_Schedule__c | Public Read Only |
| Klient Survey Schedule Dates | Krow__Scheduled_Klient_Survey__c | Controlled by Parent |
| Klient Survey Schedule Recipients | Krow__Scheduled_Klient_Survey_Recipient__c | Controlled by Parent |
| Klient Task | Krow__Task__c | Private |
| Klient Task Link | Krow__Task_Link__c | Controlled by Parent |
| Klient Task Section | Krow__Task_Section__c | Public Read/Write |
| Klient Task Section Junction | Krow__Task_Section_Junction__c | Controlled by Parent |
| Klient Task Time | Krow__Task_Time__c | Controlled by Parent |
| Location | Krow__Location__c | Public Read Only |
| Log | Krow__Log__c | Private |
| Missing Timesheet | Krow__Missing_Timesheet__c | Public Read Only |
| Organization | Krow__Organization__c | Public Read Only |
| Payment | Krow__Payment__c | Private |
| Practice | Krow__Practice__c | Public Read Only |
| Proficiency Rating | Krow__Proficiency_Rating__c | Public Read Only |
| Project Assignment | Krow__Project_Assignment__c | Controlled by Parent |
| Project Assignment Schedule | Krow__Project_Assignment_Schedule__c | Controlled by Parent |
| Project Assignment Utilization | Krow__Project_Assignment_Utilization__c | Controlled by Parent |
| Project Baseline | Krow__Project_Baseline__c | Controlled by Parent |
| Project Billing | Krow__Project_Billing__c | Controlled by Parent |
| Project Billing Line | Krow__Project_Billing_Line__c | Controlled by Parent |
| Project Forecast | Krow__Project_Forecast__c | Controlled by Parent |
| Project Notes | Krow__Project_Notes__c | Public Read/Write |
| Project Rate Card | Krow__Krow_Rate_Card__c | Private |
| Project Rate Card Role | Krow__Krow_Rate_Card_Role__c | Controlled by Parent |
| Project Resource | Krow__Project_Resources__c | Public Read Only |
| Project Resource Skill | Krow__Resource_Skills__c | Controlled by Parent |
| Project Resource Team | Krow__Project_Resource_Team__c | Public Read Only |
| Project Risk | Krow__Risk__c | Public Read/Write |
| Project Role | Krow__Krow_Role__c | Public Read Only |
| Project Role Skill | Krow__Project_Role_Skill__c | Controlled by Parent |
| Project Timeline | Krow__Project_Activity__c | Public Read/Write |
| Proposal | Krow__Proposal__c | Public Read/Write |
| Proposal Line | Krow__Proposal_Line__c | Controlled by Parent |
| Purchase Order | Krow__Purchase_Order__c | Private |
| QB Integration Detail | Krow__QB_Integration_Detail__c | Public Read Only |
| Region | Krow__Region__c | Public Read Only |
| Request | Krow__Request__c | Public Read/Write |
| Resource Request | Krow__Resource_Request__c | Public Read Only |
| Resource Role Rate | Krow__Resource_Role_Rate__c | Controlled by Parent |
| Resource Schedule | Krow__Resource_Schedule__c | Controlled by Parent |
| Resource Utilization | Krow__Resource_Utilization__c | Controlled by Parent |
| Revenue Recognition Detail | Krow__Revenue_Recognition_Detail__c | Controlled by Parent |
| Revenue Recognition Summary | Krow__Revenue_Recognition_Summary__c | Private |
| Revenue Template | Krow__Revenue_Template__c | Public Read Only |
| Sage Dimension Mapping | Krow__Sage_Dimension_Mapping__c | Public Read Only |
| Scheduler Criteria | Krow__Scheduler_Criteria__c | Controlled by Parent |
| Service Contract | Krow__Contract__c | Public Read/Write |
| Skill & Certification | Krow__Resource_Skills__c | Public Read Only |
| Task Assignment | Krow__Task_Assignment__c | Controlled by Parent |
| Task Assignment Schedule | Krow__Task_Assignment_Schedule__c | Controlled by Parent |
| Task Checklist | Krow__Task_Checklist__c | Controlled by Parent |
| Task Skill | Krow__Task_Skill__c | Controlled by Parent |
| Team | Krow__Team__c | Public Read Only |
| Time Off | Krow__Time_Off__c | Private |
| Time-Off Split | Krow__Time_Off_Split__c | Controlled by Parent |
| Time Off Type | Krow__Time_Off_Type__c | Public Read Only |
| Timesheet | Krow__Timesheet__c | Private |
| Timesheet Detail | Krow__Timesheet_Detail__c | Controlled by Parent |
| Timesheet Split | Krow__Timesheet_Split__c | Controlled by Parent |
| User Preference | Krow__User_Preference__c | Public Read/Write |
| Vendor Additional Item | Krow__Vendor_Additional_Item__c | Controlled by Parent |
| Vendor Expense Item | Krow__Vendor_Expense_Item__c | Controlled by Parent |
| Vendor Invoice | Krow__Vendor_Payment__c | Public Read/Write |
| Vendor Line Item | Krow__Vendor_Line_Item__c | Controlled by Parent |
| Work Schedule | Krow__Work_Schedule__c | Public Read Only |
| Xero Integration Detail | Krow__Xero_Integration_Detail__c | Public Read Only |

#
Related Articles

[Record Sharing and Visibility](https://krowsoftware.my.site.com/customer/s/article/Record-Sharing-and-Visibility)
[Klient Permission Set Groups](https://krowsoftware.my.site.com/customer/s/article/Klient-Permission-Set-Groups)
