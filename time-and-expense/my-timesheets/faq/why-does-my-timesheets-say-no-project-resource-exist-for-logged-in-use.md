---
title: "Why does My Timesheets say “No Project Resource exist for logged in user”?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dFtd0AE"
keywords: "No Project Resource Logged for this user, No Project Resource exist for logged in user, getRoleByProject, timesheet error, My Timesheets blank"
---

# Why does My Timesheets say “No Project Resource exist for logged in user”?

> My Timesheets only opens for a user with their own Project Resource that is linked to their user, Active, and has Timesheet User checked.

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dFtd0AE)*

---

## Question

Why does My Timesheets say “No Project Resource exist for logged in user”?

## Answer

My Timesheets opens a timesheet only for a user who has their own **Project Resource** that is:

- linked to their Salesforce user (the **User** field),
- **Active**, and
- has **Timesheet User** checked.

If any of the three is missing, the page shows “No Project Resource exist for logged in user” instead of the timesheet.

**To fix it**, an admin opens the **Project Resources** tab and finds the user’s record (or clicks **New** to create one; **Project Role** is also required). Set **User** to that person, check **Active** and **Timesheet User**, and save. The user then refreshes My Timesheets.

For the full setup of a new user, see [Create a Klient User](https://krowsoftware.my.site.com/featurehub/article?urlName=How-to-Onboard-a-Klient-User).

Question: Why does My Timesheets say “No Project Resource exist for logged in user”? Answer:

My Timesheets opens a timesheet only for a user who has their own **Project Resource** that is:

- linked to their Salesforce user (the **User** field),
- **Active**, and
- has **Timesheet User** checked.

If any of the three is missing, the page shows “No Project Resource exist for logged in user” instead of the timesheet.

**To fix it**, an admin opens the **Project Resources** tab and finds the user’s record (or clicks **New** to create one; **Project Role** is also required). Set **User** to that person, check **Active** and **Timesheet User**, and save. The user then refreshes My Timesheets.

For the full setup of a new user, see [Create a Klient User](https://krowsoftware.my.site.com/featurehub/article?urlName=How-to-Onboard-a-Klient-User).
