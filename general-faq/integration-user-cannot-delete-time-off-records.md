---
title: "Integration user cannot delete Time Off records"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000023kzKAA"
keywords: "integration user cannot delete time off, error deleting time off record, access activities edit events permission, delete time off split, permissions to delete time off, salesforce event blocks time off delete, custom profile missing permission"
---

# Integration user cannot delete Time Off records

> Klient has the ability to create Salesforce Events that match approved Time Off records. When deleting a Time Off record, Klient checks that the user performing the deletion can also delete matching Salesforce Events. As

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000023kzKAA)*

---

## Question

We built an integration with another system and receive an error when the integration user attempts to delete Time Off records. What permissions are required besides ***Delete ***permission on Time Off and Time Off Split objects?

## Answer

Klient has the ability to create Salesforce Events that match approved Time Off records. When deleting a Time Off record, Klient checks that the user performing the deletion can also delete matching Salesforce Events. As such, any user deleting a Time Off requires the following two System Permissions:

- **Access Activities**
- **Edit Events**

Note: These System Permissions are part of the standard Salesforce Profiles so most users should have them by default. If you create custom user profiles from scratch instead of cloning standard profiles, ensure that the users assigned to these custom profiles have those two permissions, either by adding the permissions to the custom profile directly or through a custom permission set.
