---
title: "Why can't users find the Klient PSA Console app?"
type: "FAQ"
feature: ""
category: ""
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LItvCAG"
keywords: "klient psa console app missing, app launcher can't find klient, lightning console license, console user permission, klient pm app not visible, assign console license, platform license console access, app not showing in launcher, enable console app, console license setup, default app, set default app on profile, users land on wrong app, make klient psa the default app, app manager profiles not working"
---

# Why can't users find the Klient PSA Console app?

> Klient PSA (Klient PM in earlier versions) is a console app. To view this app in their App Launcher, users need to be assigned a console license and a Permission Set containing the Console User system permission. Any use

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LItvCAG)*

---

## Question

Why can't users find the Klient PM/PSA console app?

## Answer

Klient PSA (Klient PM in earlier versions) is a console app. To view this app in their App Launcher, users need to be assigned a console license and a Permission Set containing the Console User system permission.

Any user assigned a Salesforce Platform license and wanting to have access to Klient PM/PSA will require the following:

- A **Lightning Console license** in the Permission Set License Assignments section of the User Settings
- A **Lightning Console User** permission (found in the System Permissions section) in at least one of the Permission Sets assigned to the user
- A **Klient PSA** license

To assign a Lightning Console license to a user:

1. From **Setup**, go to **Users** and click on the name of the user to whom you want to give access to the Klient PSA console app.
2. Scroll down to the **Permission Set License Assignments** section and click **Edit Assignments**.
3. In the list of add-on licenses offered by Salesforce, locate the one called **Lightning Console** and check the box next to it.
4. Click **Save**.

Now that you have assigned your user a console license, you need to assign them a **Permission Set** that includes the **Lightning Console User** permission (found under System Permissions). This permission can be added to an existing custom Permission Set, or you can create a new custom Permission Set that contains only this permission, for clarity and ease of use.

You may get an error message if you try to add the **Lightning Console User** permission to an existing custom Permission Set that has already been assigned to users who do not have a console license. You would also get a similar error message if you tried to assign a Permission Set that contains the **Lightning Console User** permission to a user who has not yet been given a console license. If this happens, make sure to first assign licenses (see the instructions above) to all users who must be assigned to a permission set that includes the **Lightning Console User** system permission.

You can verify how many Lightning Console licenses you have in total and available for use by navigating to **Setup** > **Company Information**. On this page, you'll find your various Salesforce licenses listed. The Lightning Console licenses are located under the **Permission Set Licenses** section.

Note that Lightning Console licenses are typically used for **Standard Platform Users**. If you have a combination of Salesforce Platform and Salesforce users, you may need to assign different types of console licenses and Permission Sets.

**Make Klient PSA the app your users open on**

Giving users access makes Klient PSA visible in their App Launcher, but it does not make it the app they land on. Choosing profiles in App Manager does not do this either, because that only controls who can see the app. The default app is a separate setting on each profile:

1. From **Setup**, go to **Profiles** and open the profile your users are on.
2. Click **Edit** and scroll to **Custom App Settings** (on the enhanced profile page: **Assigned Apps** > **Edit**).
3. Tick **Default** next to **Klient PSA**, keep **Visible** ticked, and click **Save**.

Salesforce reopens the last app each person used, so the default only decides where a user starts. A user who has already opened another app goes back to it until they switch once.
