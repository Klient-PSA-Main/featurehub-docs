---
title: "Can I sync Klient custom fields to my own Jira custom fields?"
type: "FAQ"
feature: "Jira Sync"
category: "Jira"
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4OvKAK"
keywords: "Custom field mapping, Jira customfield, Account Code Mapping, Jira Sync Direction, Jira Region, Jira Practice, Jira Picklist Value Mapping, task field mapping"
---

# Can I sync Klient custom fields to my own Jira custom fields?

> Yes. Create an Account Code Mapping record with your Jira field ID as Accounting System Field API Name and your Klient task field as Klient Field API Name.

*FAQ · [Jira Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A4OvKAK)*

---

## Question

Can I sync Klient custom fields to my own Jira custom fields?

## Answer

Yes. Create an Account Code Mapping record with Klient Object set to Krow__Task__c, Accounting System Field API Name set to your Jira field ID (for example customfield_10042) and Klient Field API Name set to your Klient task field. Choose a Jira Sync Direction (Both, Klient to Jira or Jira to Klient), optionally limit the mapping with Jira Region or Jira Practice, and add a Jira Picklist Value Mapping when picklist values differ between the two systems. To apply a mapping to certain Jira spaces only, enter their keys in Jira Space Keys, for example TLE, REVQ, or :TLE for every space except TLE; a blank value applies to every space. Mappings apply to Klient tasks only, and the Jira fields on a mapping can be edited only with the Klient Jira Sync Admin permission set or as a System Administrator. When a task is pushed to Jira, mapped Klient fields that the pushing user can't read are left out.

**Question:** Can I sync Klient custom fields to my own Jira custom fields?

**Answer:** Yes. Create an Account Code Mapping record with Klient Object set to Krow__Task__c, Accounting System Field API Name set to your Jira field ID (for example customfield_10042) and Klient Field API Name set to your Klient task field. Choose a Jira Sync Direction (Both, Klient to Jira or Jira to Klient), optionally limit the mapping with Jira Region or Jira Practice, and add a Jira Picklist Value Mapping when picklist values differ between the two systems. To apply a mapping to certain Jira spaces only, enter their keys in Jira Space Keys, for example TLE, REVQ, or :TLE for every space except TLE; a blank value applies to every space. Mappings apply to Klient tasks only, and the Jira fields on a mapping can be edited only with the Klient Jira Sync Admin permission set or as a System Administrator. When a task is pushed to Jira, mapped Klient fields that the pushing user can't read are left out.
