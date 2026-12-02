---
title: "Why does the standard Home Page still show after I set the Klient Home Page as the org default?"
type: "FAQ"
feature: "Delivering Your Work"
category: "eLearning Courses"
published: "2026-10-21"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dHiX0AU"
keywords: "home page not showing, standard home page still shows, Klient Home Page not default, org default home page, app default, profile assignment, homepage, set default page"
---

# Why does the standard Home Page still show after I set the Klient Home Page as the org default?

> Salesforce shows the most specific home page assignment: an app and profile assignment beats an app default, which beats the org default. Assign the Klient Home Page with Set App Assignments or Set App and Profile Assign

*FAQ · [Delivering Your Work](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dHiX0AU)*

---

## Question

Why does the standard Home Page still show after I set the Klient Home Page as the org default?

## Answer

Salesforce shows the most specific home page assignment, so an app default or an app and profile assignment overrides the org default you set.

Salesforce checks home page assignments in this order:

1. **App and profile assignment:** a page assigned to a profile in a specific app.
2. **App default:** a page assigned to the app.
3. **Org default:** the page set with Set Default Page.

The Klient PSA, Klient Config and Klient Tab apps already use the Klient Home Page as their app default. If the standard home page still shows, the app you are in has its own app default, or your profile has an app and profile assignment that points to another page.

To assign the Klient Home Page to an app:

1. In Setup, enter **Home** in the Quick Find box.
2. Click **Set App Assignments**.
3. Select the apps that should show the Klient Home Page, then click **Next**.
4. Choose **Klient Home Page**, then click **Next**.
5. On the Review Assignments page, click **Assign**.

If a profile still sees another page in that app, replace its app and profile assignment:

1. In Setup, enter **Home** in the Quick Find box.
2. Click **Set App and Profile Assignments**.
3. Select the app, then click **Next**.
4. Select the profiles, then click **Next**.
5. Select **Klient Home Page**, then click **Next**.
6. Review the assignments, then click **Assign**.

For the full setup, including the org default, see [How do I set the Klient Home Page as the default home page or assign it to apps and profiles?](/articles/Knowledge/How-do-I-upgrade-to-add-new-Klient-Home-Page)

**Question:** Why does the standard Home Page still show after I set the Klient Home Page as the org default?

Salesforce shows the most specific home page assignment, so an app default or an app and profile assignment overrides the org default you set.

Salesforce checks home page assignments in this order:

1. **App and profile assignment:** a page assigned to a profile in a specific app.
2. **App default:** a page assigned to the app.
3. **Org default:** the page set with Set Default Page.

The Klient PSA, Klient Config and Klient Tab apps already use the Klient Home Page as their app default. If the standard home page still shows, the app you are in has its own app default, or your profile has an app and profile assignment that points to another page.

To assign the Klient Home Page to an app:

1. In Setup, enter **Home** in the Quick Find box.
2. Click **Set App Assignments**.
3. Select the apps that should show the Klient Home Page, then click **Next**.
4. Choose **Klient Home Page**, then click **Next**.
5. On the Review Assignments page, click **Assign**.

If a profile still sees another page in that app, replace its app and profile assignment:

1. In Setup, enter **Home** in the Quick Find box.
2. Click **Set App and Profile Assignments**.
3. Select the app, then click **Next**.
4. Select the profiles, then click **Next**.
5. Select **Klient Home Page**, then click **Next**.
6. Review the assignments, then click **Assign**.

For the full setup, including the org default, see [How do I set the Klient Home Page as the default home page or assign it to apps and profiles?](/articles/Knowledge/How-do-I-upgrade-to-add-new-Klient-Home-Page)
