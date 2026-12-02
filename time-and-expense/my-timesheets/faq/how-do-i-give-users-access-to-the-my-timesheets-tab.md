---
title: "How do I give users access to the My Timesheets tab?"
type: "FAQ"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-10-21"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dHfJ0AU"
keywords: "my timesheets tab missing, can't see my timesheets, give access to my timesheets, my timesheets tab not visible, timesheet tab permission, enable timesheets for user, timesheet user checkbox, Krow__Timesheet_User__c, Klient User permission set group, app launcher my timesheets"
---

# How do I give users access to the My Timesheets tab?

> Assign a Klient permission set group that includes the My Timesheets tab, such as Klient User, and give the user an active Project Resource with Timesheet User checked.

*FAQ · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dHfJ0AU)*

---

## Question

How do I give users access to the My Timesheets tab?

## Answer

Assign the user a Klient permission set group that includes the My Timesheets tab, then make sure the user has an active Project Resource with **Timesheet User** checked.

1. In Setup, go to **Users** and open the user who needs access.
2. In the **Permission Set Group Assignments** section, click **Edit Assignments**.
3. Select **Klient User** (or **Klient Admin**) under **Available Permission Set Groups** and click **Add**.
4. Click **Save**.
5. Open the user's **Project Resource** (Krow__Project_Resources__c) record.
6. Confirm that **Active** (Krow__Active__c) and **Timesheet User** (Krow__Timesheet_User__c) are both checked, and save the record.
7. Ask the user to open **My Timesheets** from the **Klient PSA** app, or search for it in the **App Launcher**.

The tab is included in the **Klient User**, **Klient User No Currency**, **Klient User Read Only** and **Klient Admin** permission set groups. If you build your own permission set group, add one of these permission sets to show the tab: **Klient Project Management Default Tabs** (Krow__Klient_PS2_Default_Tabs), **Klient Execution And Delivery Default Tabs** (Krow__Klient_PS3_Default_Tabs) or **Klient Billing And Invoicing Default Tabs** (Krow__Klient_PS4_Default_Tabs).

The tab alone is not enough: without an active Project Resource with Timesheet User checked, the user cannot use My Timesheets.

**Question:** How do I give users access to the My Timesheets tab?

Assign the user a Klient permission set group that includes the My Timesheets tab, then make sure the user has an active Project Resource with **Timesheet User** checked.

1. In Setup, go to **Users** and open the user who needs access.
2. In the **Permission Set Group Assignments** section, click **Edit Assignments**.
3. Select **Klient User** (or **Klient Admin**) under **Available Permission Set Groups** and click **Add**.
4. Click **Save**.
5. Open the user's **Project Resource** (Krow__Project_Resources__c) record.
6. Confirm that **Active** (Krow__Active__c) and **Timesheet User** (Krow__Timesheet_User__c) are both checked, and save the record.
7. Ask the user to open **My Timesheets** from the **Klient PSA** app, or search for it in the **App Launcher**.

The tab is included in the **Klient User**, **Klient User No Currency**, **Klient User Read Only** and **Klient Admin** permission set groups. If you build your own permission set group, add one of these permission sets to show the tab: **Klient Project Management Default Tabs** (Krow__Klient_PS2_Default_Tabs), **Klient Execution And Delivery Default Tabs** (Krow__Klient_PS3_Default_Tabs) or **Klient Billing And Invoicing Default Tabs** (Krow__Klient_PS4_Default_Tabs).

The tab alone is not enough: without an active Project Resource with Timesheet User checked, the user cannot use My Timesheets.
