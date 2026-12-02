---
title: "How Can I Reassign a Licence Without Losing Data?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJHsCAO"
keywords: "reassign a license, free up a license, employee left company, deactivate a user, remove klient psa license, transfer license to new employee, keep historical timesheets, inactive user, replace departed employee, assign license to new hire, salesforce and klient license, deactivate project resource, offboard user"
---

# How Can I Reassign a Licence Without Losing Data?

> It is important to understand there are 2 types of licenses involved when using Klient: a **Salesforce license** and a **Klient license**. Think of those licences like desks within an office space: when an employee leave

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LJHsCAO)*

---

## Question

**I need to reassign a license to a new employee without losing the former employee's data/timesheets. How can I do this?**

## Answer

It is important to understand there are 2 types of licenses involved when using Klient: a **Salesforce license** and a **Klient license**. Think of those licences like desks within an office space: when an employee leaves your company, their license becomes "vacant" and available for use by a new employee.

**Warning:** Do not update the User record of an employee to replace their name and email address with the name and email of the new employee! This would badly impact historical data. Salesforce also prevents you from deleting Users for this same reason. Instead, simply mark the former employee's User profile as Inactive and create a new one.

**PREREQUISITE **
You must be a System Administrator to reassign a user license.

**STEP 1 - Salesforce User License**

1. Go to **Setup **and either search for the former employee's name directly in the top search bar, or type *Users* in the Quick Find Bar to access the list of users.
2. On the User record page, click **Edit**
3. Uncheck the **Active **checkbox and click **Save**.

You have freed up **1 Salesforce license** to assign to a new user.

**STEP 2 - Klient PSA License**

1. While still on the record page of the User you just deactivated, scroll all the way down to **Managed Packages**.
2. Locate Klient PSA in the list and click **Remove**.

You have freed up **1 Klient PSA license** to assign to a new user.

**STEP 3 - Create a new Salesforce User (optional)**

1. Refer to [this help article](https://help.salesforce.com/s/articleView?id=sf.adding_new_users.htm&type=5) from Salesforce for detailed instructions.
2. Then, go to the newly created User's record page to assign the a Klient license
3. Scroll down to **Manage Packages** and click **Assign Licenses.**
4. Add the **Salesforce** and **Klient PSA** licenses that you freed up at the previous steps.

Klient users also need to be assigned Permission Sets or Permission Set Groups in order to view Klient tabs and functionalities. If you are unsure which permissions to assign, we recommend you to verify the permissions of existing users with a similar role.

**STEP 4 - Project Resources**

1. Back on **Klient PSA**, navigate to the **Project Resources** tab.
2. Create a new **Project Resource** for the User you just created.

> **Note:** Don't forget to link the Project Resource to the new User and check the **Active** checkbox.
3. Go through the few settings to configure when creating Project Resources, such as defining a Work Schedule.
4. Next, go to the **Project Resource** record page associated with the User you just deactivated and click **Edit**.
5. Uncheck the **Active** checkbox to deactivate the Project Resource.
