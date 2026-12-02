---
title: "How can I automatically set the Project Assignment Status to another value than 'Booked'?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Px5TCAS"
keywords: "change default assignment status, dont want booked status, default project assignment status setting, set assignment status automatically, new project assignment default value, override booked default, assignment status picklist default, stop using booked"
---

# How can I automatically set the Project Assignment Status to another value than "Booked"?

> **1. Modify the Default Picklist Value ** Out of the box, Klient assigns the **Booked** status by default to all Project Assignments. To select a different default value: 1. Navigate to **Setup > Object Manager > Project

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000Px5TCAS)*

---

## Question

We don't want to use the "Booked" Status on Project Assignments. How can I automatically set it to another value for my organization?

## Answer

**1. Modify the Default Picklist Value **
Out of the box, Klient assigns the **Booked** status by default to all Project Assignments. To select a different default value:

1. Navigate to **Setup > Object Manager > Project Assignment > Fields & Relationships > Status**.
2. Scroll down to the **Values** section and click **Edit** next to the desired value.
3. Check the box next to **Default**.
4. Click **Save**.

![DefaultCheckbox.gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMLe&feoid=00N1P00000A2Sfm&refid=0EM4z000006gxFq)

**2. Define the Default Project Assignment Status**
When a Project is created using the standard interface, the system also creates the corresponding Project Assignments based on the specified fields. The status of these Project Assignments is determined by the custom setting **Default Project Assignment Status**, found under **Klient Configuration. **By default and when left blank, this custom setting will set all Project Assignments created along with a new Project to **Booked**. You can use any of your Status picklist values to modify the default Project Assignment Status.

![DefaultPA.gif](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMLe&feoid=00N1P00000A2Sfm&refid=0EM4z000006gxq3)
