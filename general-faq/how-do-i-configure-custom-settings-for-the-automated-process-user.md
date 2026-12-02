---
title: "How do I configure custom settings for the Automated Process User?"
type: "FAQ"
feature: ""
category: ""
published: "2026-11-04"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LID4CAO"
keywords: "automated process user setup, hierarchical custom setting, platform event subscriber user, setupownerid, background user custom setting, project admin custom setting, non-owner delete project, apex running user settings, system context custom setting, automated process, platform event, queueable, integration user, running user, licence, license, project admin, sufficient permission"
---

# How do I configure custom settings for the Automated Process User?

> You might need some specific custom settings value sets for custom processes that run under the **Automated Process User**. For example, you may want to define the **Project Admin** custom settings allowing non-owners to

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LID4CAO)*

---

## Question

How do I configure custom settings for the Automated Process User?

## Answer

You might need some specific custom settings value sets for custom processes that run under the **Automated Process User**. For example, you may want to define the **Project Admin** custom settings allowing non-owners to delete a project.

**Note:** Platform Event subscribers run in the context of the Automated Process User.

**Which Klient checks apply to the Automated Process user?**
Klient does not check the running user’s Klient licence or permission sets. It checks that the running user can read, create or edit the records and fields involved. Owner and **Project Admin** checks apply to deletes only: deleting a project needs the project owner or Project Admin, and deleting a task needs the task owner, the project owner or Project Admin. Updating a project’s status or **Archived** flag and creating or updating project and task assignments are not limited to owners. So you only need a Project Admin row for the Automated Process user when your automation deletes projects or tasks. Without a user-level row, the Automated Process user takes the profile-level settings, then the organization defaults.

You need to follow a few steps in order to view the Automated Process User, as described below. Read [this article](https://salesforce.stackexchange.com/questions/256435/how-to-i-add-hierarchical-custom-setting-for-automated-process-user) for more details.

First, find the ID of the User record corresponding to the **Automated Process user**:
`SELECT Id, Name FROM User WHERE Name = 'Automated Process'`

Then insert a row as follows:

```

SetupOwnerId = theIdOfTheAutomatedProcessUser
Field1__c = ...
Field2__c = ...

```

In the Developer Console, this might look like this:

[![enter image description here](https://i.stack.imgur.com/OsbQt.png)](https://i.stack.imgur.com/OsbQt.png)

Once you do this, the entry will appear in the Setup UI and you can edit or delete it.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0JR000000DeCX&feoid=00N1P00000A2Sfm&refid=0EM4z00000467k6)
