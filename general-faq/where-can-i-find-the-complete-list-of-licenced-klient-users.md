---
title: "Where can I find the complete list of licenced Klient users?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIEHCA4"
keywords: "list of licensed users, who has klient license, count klient users, package license users, guest user license, user package license query, licensed seats klient, export licensed user list, developer console user license"
---

# Where can I find the complete list of licenced Klient users?

> Click the gear icon and select **Developer Console**. In the Developer Console window, click **Debug **> **Open Execute Anonymous Window.** Delete any content already in that popup window and paste the following code. ``

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIEHCA4)*

---

## Question

Where can I get the full list of users that are licensed for our Klient package, including site guest users?

## Answer

Click the gear icon and select **Developer Console**.
In the Developer Console window, click **Debug **> **Open Execute Anonymous Window.**

Delete any content already in that popup window and paste the following code.

```

String APP_NAMESPACE_PREFIX = 'Krow';

List<User> licensedUsers = [
SELECT Name
FROM User
WHERE Id in (
SELECT UserId
FROM UserPackageLicense
WHERE (PackageLicense.NamespacePrefix = :APP_NAMESPACE_PREFIX)
)
];

System.Debug(licensedUsers);

string s = '';
for (User r : licensedUsers) s += '\n' + r;
system.debug(s);
```

Click **Execute **at the bottom of the Apex Code window.

The list of users is being returned for review. You can export this list to easily search, sort and reorganize in Excel. Click File > Download Log. Le log is saved as a text file which can be opened in Excel or copy pasted as needed.

Licenses assigned to users where name contains 'Guest User' are typically the ones you are searching for since they don't show up under Installed Package > Manage Klient PSA.
