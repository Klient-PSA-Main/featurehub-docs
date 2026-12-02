---
title: "How do I know if I am using Klient-managed Lightning Record Pages?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLNECA4"
keywords: "managed vs custom lightning page, am i using default record page, klient record page overwritten, custom copy record page, krow managed page, lightning app builder klient, org default page assignment, did upgrade change my page, record page not updating after upgrade"
---

# How do I know if I am using Klient-managed Lightning Record Pages?

> Most Klient objects come with a Lightning Record Page that assembles key information and components in a specific way. Klient Lightning Record Pages are managed, meaning that they cannot be modified. However, a system ad

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLNECA4)*

---

## Question

The Release Notes mention some changes that have been made to a Klient Lightning Record Page. I would like to upgrade to the new Klient version in order to benefit from these enhancements. How can I confirm that my environment is using the Klient-managed Lightning Record Pages described in the Release Notes?

## Answer

Most Klient objects come with a Lightning Record Page that assembles key information and components in a specific way. Klient Lightning Record Pages are managed, meaning that they cannot be modified. However, a system administrator has the possibility to *edit *the Lightning Record Pages that are part of the Klient package by clicking the **cog icon** in the top right corner of the screen.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMP6&feoid=00N1P00000A2Sfm&refid=0EM4z000005S7iE)

When your system administrator edits a page, Salesforce actually creates a new, *unmanaged *copy of the Lightning Record Page. Once saved and activated, this new custom copy of the page becomes the one that users see when they access records of that object.

When you upgrade Klient, managed Lightning Record Pages are sometimes automatically updated when the product team introduces new features, fields, buttons, or components. Changes can be significant, as was the case with the **Klient Project** page in version 47.0.1.

It is important that you know which page – either the Klient-managed page or a custom copy – your users are seeing. You need to inform users of the upcoming changes if the managed page is in use, so that they are not overly disturbed when you perform the upgrade to a newer version of Klient. On the other hand, if you are using a custom copy, you may want to review the changes on the managed page and see if it would be beneficial to replicate any of the enhancements on your custom page.

To determine whether you are using a managed Lightning Record Page or a custom copy, a system administrator can go to **Setup > Object Manager > *Any Klient Object* > Lightning Record Pages**.

If there is only one page listed, this confirms that the Klient-managed Lightning Record Page is the one in use for this object in your environment.

If there are multiple pages, with Desktop and/or Phone, click the **View Page Assignments** button and go to the** Org Default** tab. Then, look at the **API name** of the Phone and Desktop Org Defaul pages listed.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMP6&feoid=00N1P00000A2Sfm&refid=0EM4z000005S7ma)

> **Note:** You may have assigned different pages to different Apps, Record Types of Profiles. If that is the case, review the other tabs and page assignments as well.
In the example illustrated above, the Klient-managed Lightning Page is used as the org default page when users are accessing Klient Projects from a desktop. Klient-managed Lightning Record Pages API name all start with **Krow:** (see #1 in the image above), and if you were to click the page label, you would see that the managed Lightning Record Page names are followed by **(Managed)** and don't have any **Edit **button.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMP6&feoid=00N1P00000A2Sfm&refid=0EM4z000005S7kP)

Back to the above example, we can also see that a custom copy of the Klient Project Record Page is currently in use when users access Projects from their phone. Custom, unmanaged Lightning Record Pages include an **Edit** button. If the page was created from the cog icon **Edit page** option and was not renamed, it typically has a number at the end of its API name (#2 in the example image above).

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dMP6&feoid=00N1P00000A2Sfm&refid=0EM4z000005S7kU)

Learn more about Lightning record page assignments in the [Activate Lightning Experience Record Pagesles](https://help.salesforce.com/s/articleView?id=sf.lightning_app_builder_customize_lex_pages_activate.htm&type=5) Salesforce help article.
