---
title: "Can I assign tasks to a client who has no Salesforce license?"
type: "FAQ"
feature: "User Management"
category: "Klient PSA Basics"
published: "2026-11-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000e8Rt0AI"
keywords: ""
---

# Can I assign tasks to a client who has no Salesforce license?

> Yes. Create a Project Resource for the client and leave its User field blank. Only people who log in to Klient PSA need a Salesforce User.

*FAQ · [User Management](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000e8Rt0AI)*

---

## Question

Can I assign tasks to a client who has no Salesforce license?

## Answer

Yes. A Project Resource does not need a Salesforce User. A Salesforce User is only required for resources who will access Klient PSA, so a client or subcontractor can be a Project Resource without one.

**Set it up**

1. Create a Project Resource for the client and leave **User** blank (the field is meant to be left blank for placeholders and people without a Salesforce login).
2. Give it a **Work Schedule**. A Task Assignment cannot be saved for a resource without one.
3. Give it a default **Project Role**, or set the Role on its Project Assignment. A Task Assignment needs a Role.
4. Untick **Timesheet User** if the client will not log time. The resource is then left out of missing timesheet notifications and gets no holiday time.
5. Staff it on the project and assign it to tasks as you would anyone else.

**What the client cannot do without a login**: log their own time or see their own assignments in Klient PSA. Someone on your team does that for them. If the client only needs to follow progress, share the Public Project Workspace: it needs no Salesforce license.

If the client must log in (for example to log their own time), they need a Salesforce User: for an external person that is a Community user with the Klient Customer Permission Set Group. See [To which Permission Set Group should I add my Community users?](https://krowsoftware.my.site.com/featurehub/article?urlName=To-which-Permission-Set-Group-should-I-add-my-Community-users)

See [Project Resource](https://krowsoftware.my.site.com/featurehub/article?urlName=project-resource-object-reference).
