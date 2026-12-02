---
title: "Why do users hit a snag when trying to edit a Klient Project?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIHfCAO"
keywords: "we hit a snag error, cannot edit project, insufficient privileges project, permission denied editing project, project read only, sharing settings project, modify all klient projects, edit button greyed out, pencil icon not working, org wide defaults project, who can edit a project, project owner edit access, missing privileges error"
---

# Why do users hit a snag when trying to edit a Klient Project?

> When trying to make changes to a Klient Project, users may get an error message saying that they don't have the necessary privileges to edit the record. ![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?e

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIHfCAO)*

---

## Question

Why do users see an error message that says **"We hit a snag"** when trying to edit a Klient Project?

## Answer

When trying to make changes to a Klient Project, users may get an error message saying that they don't have the necessary privileges to edit the record.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMVU&feoid=00N1P00000A2Sfm&refid=0EM4z0000046Ozr)

When Projects are globally set as Private, or accessible to all in read-only (see **Setup > Sharing Settings > Organization-Wide Defaults**), the owner of the project is the only user who can modify it. System administrators, users with a special permission to **Modify All Klient Projects** (usually granted through a permission set) and users who are assigned to the project can also edit the project. Anyone else has a read-only access and will get a missing privileges error when trying to edit.

Users who have the **Edit **permission on the Klient Project object see an **Edit** button in the toolbar and the pencil icon when hovering over project fields regardless of their ability to edit the specific project record they are viewing. The Edit button and the pencil icons are displayed based on the object permission (i.e. the user can edit Klient Projects), not based on the access a user has to a specific record (i.e. the user has read-only access to Klient Project **ACME Implementation Services**).

Note that users who do not have Edit permission on specific fields cannot edit those fields altogether. Salesforce displays such fields in a read-only, un-editable manner on the edit page of a record.

You can verify who has access to a project, and whether this access is read-only or read/write by clicking the **Sharing **button on the project record. If the sharing button isn't available, a system administrator can add it to the project page layout.
