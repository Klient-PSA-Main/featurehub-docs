---
title: "How can I hide apps and tabs from users assigned to a Permission Set Group?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKjTCAW"
keywords: "muting permission set, restrict user access, limit what users see, remove tab visibility, hide navigation items, take away permissions, mute app visibility, reduce access for a group, hide timesheet approval tab, hide invoices tab, control menu items, remove unnecessary permissions, lock down user view"
---

# How can I hide apps and tabs from users assigned to a Permission Set Group?

> You can add a **Muting Permission Set** to a Permission Set Groups in order to remove some unnecessary permissions. To do so, go to **Setup** and navigate to the Permission Set Group you want to modify. Click **Muting Pe

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKjTCAW)*

---

## Question

Users assigned to a specific Permission Set Group have access to too many apps and tabs. How can I limit what they can see?

## Answer

You can add a **Muting Permission Set** to a Permission Set Groups in order to remove some unnecessary permissions.

To do so, go to **Setup** and navigate to the Permission Set Group you want to modify. Click **Muting Permission Set in Group**, then click the **New **button.

![Mantel1.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMSC&feoid=00N1P00000A2Sfm&refid=0EM4z000005RRgO)

Salesforce will create a new Permission Set for you and give it a default name (usually meaningful enough). Click **Save**, then go to this new Muting Permission Set.

Muting Permission Sets are structured the same way as regular Permission Sets, except that their muting checkboxes for pretty much any app, object, and field let you remove permissions that are granted by Klient out-of-the-box. However, be mindful of what you are muting, because removing too many permissions could break the functionality of Klient. Areas where you can safely remove as much as you want are **Assigned Apps** and **tabs **visibility.

To remove apps visibility, click **Assigned Apps** within your new Muting Permission Set.

There, you'll see the combined permissions that this Permission Set Group is granting to assigned users. Click **Edit **and check the **Muted **checkboxes next to the Klient Tab and Klient PM apps as needed.

![Mantel2.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMSC&feoid=00N1P00000A2Sfm&refid=0EM4z000005RRgT)

Back on the Muting Permission Set overview, use the search box to find specific tabs that you don't want users to see, such as Timesheet Approval, and mute the access to those tabs.

![Mantel3.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMSC&feoid=00N1P00000A2Sfm&refid=0EM4z000005RRgn)

**Object tabs** can also be safely muted. If you search for *Invoices*, for example, you'll see a **Muted** checkbox in the Tab Settings section of that object. The Object page shows you the combined permissions granted by the various Permission Sets in a Permission Set Group for an object and all of its fields. In the case of Invoices, for example, you'll be reassured to see that while the **Klient User No Currency** group has Read access to the Invoice object, users assigned to this Permission Set Group cannot see much besides system fields (Created By, Last Modified Date, etc.).

![Mantel4.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMSC&feoid=00N1P00000A2Sfm&refid=0EM4z000005RRgx)

**WARNING:** You should never remove object permissions in Muting Permission Sets. The **Read**, **Create**, **Edit**, and **Delete** permissions that have been granted are required for the system to work properly. We cannot guarantee that Klient will continue working if you mute these permissions. The same goes for most of the fields. If removing tab visibility and adjusting page layouts isn't enough, and there are still objects or field permissions that you must absolutely remove/mute, try it in a Sandbox first with exhaustive, system-wide testing. System-wide tests would also need to be conducted in a Sandbox every time you want to upgrade to a newer version, as users could be getting errors and calculations and processes could be unable to complete as expected due to objects and fields muted permissions. We maintain out-of-the-box Permission Set Groups provided by Klient with every new version of the Klient package, but we cannot guarantee the good functioning of your custom Permission Sets.
