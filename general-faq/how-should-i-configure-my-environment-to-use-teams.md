---
title: "How Should I Configure My Environment to Use Teams?"
type: "FAQ"
feature: ""
category: ""
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000001wzKAA"
keywords: "set up teams, team configuration, primary team field, project resource teams, assign task to whole team, team management setup, configure team page layout, enable teams feature, team lead setup, group resources into teams, team object configuration, project resources related list missing members, team members not showing, project resources list shows primary team only, project resource teams related list, show resource role on team page, formula field project resource team"
---

# How Should I Configure My Environment to Use Teams?

> In **Klient v48.8**, we made some improvements to our team management features, namely by fine-tuning the synchronization between the Team lookup on Project Resources and and the Project Resource Team object. As a result

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000001wzKAA)*

---

## Question

I recently upgraded to **Klient version 48.8**. How should I configure my environment in order to get the most out of the new Team features?

## Answer

In **Klient v48.8**, we made some improvements to our team management features, namely by fine-tuning the synchronization between the Team lookup on Project Resources and and the Project Resource Team object. As a result, you can now benefit from a seamless team management experience. You can now also save time by assigning a task to all members of a team at once. To learn more about using teams in Klient, read Create and Manage Teams.

Before your organization can benefit from these new enhancements, a system administrator should go over the steps described here to make sure your page layouts display the right information.

[Click here](https://krowsoftware.my.site.com/customer/s/article/Add-an-element-to-a-Page-Layout) for detailed instructions about updating page layouts.

## Update the Project Resource Page Layout

Verify the page layout of the **Project Resource** object for the following elements:

- Verify that the **Primary Team** field appears in the **Details** tab
- Add the **Project Resource Teams** related list

The screenshots below illustrates our recommended layout:

!

!

## Update the Team Page Layout

Verify the page layout of the **Team** object for the following elements:

- Replace the **Owner** field with **Team Lead**
- Remove unnecessary buttons from the toolbar
- Adjust the columns and buttons of the **Project Resource Teams** related list
- Remove the **Project Resources** related list

The screenshot below illustrates our recommended layout:

!

Why: a **Project Resources** related list on a Team uses the resource’s **Primary Team** (Krow__Team__c) lookup, so it shows only resources whose Primary Team is this team. A resource can belong to more teams through **Project Resource Team** (Krow__Project_Resource_Team__c) records. The **Project Resource Teams** related list shows every member, primary or not, and its **Primary** (Krow__Primary__c) column shows which team is the resource’s Primary Team. The Team page layout that Klient PSA ships has only the Project Resource Teams list.

Setting a resource’s Primary Team creates the matching Project Resource Team record with Primary checked, or checks Primary on an existing one. Changing the Primary Team keeps the old record with Primary unchecked. For example, Ana’s Primary Team is Energy Modeling and she is also on the Policy team: she appears in the Project Resource Teams list of both teams, but in the Project Resources list of Energy Modeling only.

To show resource details such as role or region in the Project Resource Teams list, create cross-object formula fields on Project Resource Team that read the resource’s fields (for example `Krow__Project_Resource__r.Krow__Project_Role__r.Name`), then add them as columns.

## Update the Team Lightning Page

If you are using a custom **Lightning record page** for the Team object, you may need to update its layout to match the above screenshot, as per the following recommendations:

- Use the **Header and Left Sidebar** template
- Add the **Details** and **Klient Advisor** tabs under the left sidebar

  - Add the **Advisory Bar** custom component under the Klient Advisor tab

- Add the **Team Members** tab in the main section

  - Add the **Project Resource Teams** related list under the Team Members tab

For more information on updating Lightning record pages, read [Create and Configure Lightning Experience Record Pages](https://help.salesforce.com/s/articleView?id=sf.lightning_app_builder_customize_lex_pages.htm&type=5) on the Salesforce support site.
