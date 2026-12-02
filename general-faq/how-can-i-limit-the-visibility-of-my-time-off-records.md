---
title: "How can I limit the visibility of My Time Off records?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI97CAG"
keywords: "hide time off records, time off privacy, restrict pto visibility, who can see time off, private time off sharing, org wide default time off, share time off with manager, vacation record visibility, limit access time off, time off sharing settings, view all time off permission, pto confidential"
---

# How can I limit the visibility of My Time Off records?

> There are different settings that determine who can view and edit Time Off records within your Klient environment. **Organization-wide Sharing settings** You can control the visibility of My Time Off using the Organizati

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI97CAG)*

---

## Question

I want to make My Time Off records only visible to the Project Resource who requests the Time Off. How can I do that in Klient?

## Answer

There are different settings that determine who can view and edit Time Off records within your Klient environment.

**Organization-wide Sharing settings**
You can control the visibility of My Time Off using the Organization-Wide Sharing settings of Salesforce. To verify and adjust the visibility of an object, a system administrator can go to **Setup **> **Security **> **Sharing Settings** and look at the **Default Internal Access** for each object.

The Default Internal Access should be set to **Private **if you want to limit access to the record owner and the users above them in the users' Role hierarchy. [Click here](https://trailhead.salesforce.com/en/content/learn/modules/data_security/data_security_roles) to learn more about Salesforce Role Hierarchy on the Salesforce support site.

As of Klient version 43.7, it is recommended to set the Default Internal Access of My Time Off to Private. If you are running an older version or upgrading from an older version and wish to change the Default Internal Access, make sure to run a thorough analysis of the potential impacts of restricting the access to My Time Off. Always test changes to the Sharing Settings in a sandbox environment to ensure users do not lose access to key records and that custom automations still work as expected.

**Permission Sets**
Custom Permission Sets assigned to users could include the capability to **View All** or **Modify All** records of an object. Users assigned **View All*** *or **Modify All** through a permission set are able to view all Time Off records, regardless of the Organization Wide Sharing setting for Time Offs.

As of Klient version 43.7, only the **Klient Execution And Delivery Admin** Permission Set includes **View All*** *Time Off records. It also includes **Modify All*** *Time Off records.

**Klient Configuration Custom Settings**
Klient offers the ability to automatically share Time Off records with the appropriate manager when a Time Off request is submitted for approval. The custom setting **Share Time-Off with Manager** ensures that the user identified as the Manager of the user submitting a Time Off request has access to that Time Off even when the Organization-wide sharing settings is set to Private.

A system administrator can go to **Setup **> **Custom Settings** >** Klient User Configuration** > **Manage **> **Edit **and check the box next to **Share Time-Off with Manager** to ensure that managers can view Time Off records.

Note that the sharing is triggered when a Time Off record is moved to the **Submitted** Approval Status. Enabling the setting does not add visibility to existing Time Off records already submitted or approved. Similarly, adding or changing the Manager on a user record does not automatically share existing Time Off request with the newly identified Manager.
