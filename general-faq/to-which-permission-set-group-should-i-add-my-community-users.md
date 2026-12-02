---
title: "To which Permission Set Group should I add my Community users?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLQ3CAO"
keywords: "community user permissions, external user permission set, portal user access error, experience site user permissions, cannot assign permission set to community user, community license permissions, customer community setup, view all error community, external resource access, community psg error, partner user permissions"
---

# To which Permission Set Group should I add my Community users?

> > **Note:** The **Klient Customer** Permission Set Group, specifically designed for Community users, is available as of **Klient version 48**. See [Klient Permission Set Groups](https://krowsoftware.my.site.com/customer/

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LLQ3CAO)*

---

## Question

I am trying to assign a Permission Set Group to my community users, but I get an error message. To which Permission Set Group should I add my Community users?

## Answer

>

**Note:** The **Klient Customer** Permission Set Group, specifically designed for Community users, is available as of **Klient version 48**. See [Klient Permission Set Groups](https://krowsoftware.my.site.com/customer/s/article/Klient-Permission-Set-Groups) to learn more. Keep reading below if you are using a Klient version between v43.7 and v48.

As of **Klient version 43.7**, none of the managed Permission Set Groups will work for external resources such as Community users.

To give your external Community users access to the platform, you can create a new custom Permission Set Group containing the same permission sets as any of the following Klient Permission Set Group, **except **for the **Default Tabs** permission sets:

- Klient_User
- Klient_User_No_Currency Permission
- Klient_User_Read_Only

![Image_2022-12-27_17-48-14.png](https://krowsoftware.file.force.com/sfc/servlet.shepherd/version/download/0684z00000OdQxQ?asPdf=false&operationContext=CHATTER)

Alternatively, you can create a **muting permission set** within your new custom Permission Set Group.
In that muting permission set, remove the **View All** permission on **Project Rate Cards** that could be granted by the **Klient Project Management User XXX** Permission Set. Salesforce does not allow Community users to have View All permissions, which is why existing permission sets and permission set groups cannot be assigned to Community users.
