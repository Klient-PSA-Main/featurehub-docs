---
title: "How do I upgrade my Community with the New Workspace?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000077xKAA"
keywords: "update workspace in community, community gantt not working, experience site workspace, replace legacy workspace portal, gantt lightning component community, community workspace upgrade, digital experience workspace, portal workspace update, fix community workspace, add workspace to community"
---

# How do I upgrade my Community with the New Workspace?

> As of **Klient v48.9**, a new and improved version of the [**Global Workspace**](https://klient.force.com/customer/s/article/Global-Workspace-Overview) and [**Project Workspace**](https://klient.force.com/customer/s/arti

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000077xKAA)*

---

## Question

I upgraded my environment to **Klient v48.9** and my Community uses the legacy Workspace. How do I replace it with the new version?

## Answer

As of **Klient v48.9**, a new and improved version of the [**Global Workspace**](https://klient.force.com/customer/s/article/Global-Workspace-Overview) and [**Project Workspace**](https://klient.force.com/customer/s/article/Project-Workspace-Overview) is available. While the transition from our legacy Workspace is done seamlessly in most cases, some configuration steps are required on certain custom pages such as Communities.

### Why should I upgrade to the new Workspace?

Moving forward, our software updates will only be supported on the new Workspace, meaning that you might miss out on exciting features and improved performance if you stick to the legacy Workspace.

A warning message will display anytime you access the legacy version of the Workspace:

!

### How do I update the Workspace in my Community?

You should update your Community as soon as you have made the upgrade to Klient v48.9.

1. Go to **Setup > Digital Experiences > All Sites**.
2. Click **Builder** next to the desired Site in the list.
3. Under **Home**, access the Page where the Workspace is visible.
4. Locate the `Gantt2` Visualforce Page and click the **trash can icon** to remove it.
5. In the **Components** menu, search for the `Gantt_Lightning` custom component, then drag and drop it in the desired position.

  - If you see a "Can't Access Resources" warning message, click **OK** to continue.

6. In the Properties popup, under **Base URL**, copy-paste the URL of your digital experience, as displayed in the Sites list:

!

1. Under **projectid**, enter the ID of the Klient Project record for which you want to display the Workspace.

  - This field supports dynamic IDs such as `{!recordId}`.
  - If you want to add the Global Workspace to a page, leave this field empty.

2. Click **Publish** to push your changes live.

As required, repeat these steps to update any additional Community page where the Workspace is exposed.
