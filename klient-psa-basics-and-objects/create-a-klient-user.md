---
title: "Create a Klient User"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g09bCAA"
keywords: "add a new user, onboard an employee, set up a new team member, create salesforce user for klient, assign klient license, new user setup, add someone to klient, provision a user, give a person access, create login, add user and project resource, user provisioning"
---

# Create a Klient User

> The following will walk you through the steps on creating a new user record for Klient

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000g09bCAA)*

---

##### Table Of Contents

- [Overview](#VdOACA5LvJw)
- [Prerequisites](#VdOACAw5ADq)

  - [Required Version ](#VdOACAv1Nf3)
  - [User Permissions ](#VdOACAkLWpF)
  - [Existing Data](#VdOACAi5aNB)

- [How to Create](#VdOACAchazl)

  - [Navigating to Users](#VdOACAHaE6I)
  - [Filling in the Required Fields](#VdOACAB0zYy)

    - [Creating Multiple Users](#VdOACAoFai1)

  - [Adding a Klient User License](#VdOACAkO4S9)

    - [Add a Klient license to a single user](#VdOACAA9xhg)
    - [Add a Klient license to multiple users ](#VdOACAydLrd)

  - [Adding a Lightning Console License](#AddingLightningConsoleLicence)
  - [Adding a Permission Set Group](#VdOACAHr3eR)

    - [Add a Permission Set Group to a single user](#VdOACAp8hE1)
    - [Add a Permission Set Group to multiple users](#VdOACAJLrvU)

  - [Creating a Project Resource](#VdOACAGVzx7)

    - [Creating Multiple Project Resources with the Onboarding Wizard](#VdOACAyq2OV)
    - [Creating a Single Project Resource](#VdOACAWP3gS)

---

# Create a Klient User

# Overview

A **User** represents an individual who logs into Salesforce to access Klient PSA. Each User has a unique ID that keeps track of the actions they perform and the records they interact with. They are also assigned a specific Profile and permissions that determine what they can see and do in the system.

This article walks you through the steps to create a new user for your Klient environment.

# Prerequisites

## **Required Version**

This process is available on all Klient versions.

## **User Permissions**

To create a User record, you must have the following Profile:

    - System Administrator

##
Existing Data

Before you can create a new Klient User, make sure you have the following information:

    - The **first and last name** of the new user
    - The **email address** of the new user

#
How to Create

## Navigating to Users

New Users are created from the Salesforce **Setup **interface.

    1. Click the **cog icon** in the top right corner to access Salesforce Setup.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBqE&d=%2Fa%2F4z000000UuEu%2FzxFK9gCwK69QVfVDOKyGgQVmlRNw1XmmpXf6E3SClP0&asPdf=false)

​

    1. Then, search for `Users` in the Quick Find Menu.

![Screen Shot 2022-01-14 at 8.33.15 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBqJ&d=%2Fa%2F4z000000UuEz%2F5WrmRwl.D4iO1gspqUDZpgXz1eUsxGQsGwqDWVMNYbc&asPdf=false)

​

    1. Click **New User**.

##
Filling in the Required Fields

    1. Under **General Settings**, fill in all required fields, including Name, Email, Username etc.

> **Note:** By default, the username is the user’s email address. It must be unique across all Salesforce environments.

    1. The **Role** field can be left as <None Specified> since it is not used within Klient.
    2. Select a **User License** and a **Profile**:

    - The User license provisioned by Klient is **Salesforce Platform**.
    - The Profile associated with the Salesforce Platform licenses provisioned by Klient is **Standard Platform User**.

![Screen Shot 2022-01-14 at 8.54.27 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBqO&d=%2Fa%2F4z000000UuF4%2F7nEhVHdCD2oTq9he_sO4Mi269MUg8huGk1rwdjgd9m4&asPdf=false)

​

    1. Scroll down to the Approver Settings section and select an existing User to be **Manager** of this User. You can navigate back to add or change the Manager later on, but this field is typically required for approval requests to be properly routed to the right user.

> **Note:** A User cannot be their own Manager.

    1. Check **Generate new password and notify user immediately** to have the user’s login name and a temporary password immediately emailed to the new user.

    - If you are not quite ready to let the new user access the Klient platform, leave the box unchecked. Once you are ready, simply use the **Reset Password** button on the User page to send them an auto-generated email containing a link to log into Salesforce. Keep in mind that the Reset Password email is not as pretty as the official Welcome to Salesforce email so we recommend checking the box for a better user experience.

> **Note:** The Welcome email link sent to the user is only valid for 48 hours, so it’s not recommended to create new users right before the weekend. Password reset links expire 24 hours after they are triggered.

![Screen Shot 2022-01-14 at 8.59.20 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBqT&d=%2Fa%2F4z000000UuF9%2F0f6G0POXcoT6ilZKzVPjjmHUJ1uyxRCYfk40XJ3lVfw&asPdf=false)

​

    1. Click **Save**.

There are other settings you can tailor to your needs when creating a new User. To learn more, see [User Fields](https://help.salesforce.com/s/articleView?id=sf.user_fields.htm&type=5) on the Salesforce Support site.

###
**Creating Multiple Users**

You can add several users of the same license type at once. You will only have to fill in the required fields, which can help you save time when setting up your organization.

For more information, read [Add Multiple Users](https://help.salesforce.com/s/articleView?id=sf.users_adding_multiple.htm&type=5) on the Salesforce Support Site.

## Adding a Klient User License

For a User to benefit from Klient’s many features, they must be assigned a **Klient User License**.

You can assign a Klient license to a single user directly from the user record. This is convenient as you routinely create new users as your team grows. You can also assign licenses to several users at once to speed up the process, especially during the initial installation of Klient.

### **Add a Klient license to a single user**

    1. From a User record page, scroll down to the **Managed Packages** section and click** Assign Licenses**.
    2. Check the box next to **Klient PSA** and click **Add**.

###
**Add a Klient license to multiple users**

    1. Navigate to **Installed Packages** from the Quick Find menu.

![Screen Shot 2022-01-14 at 9.26.57 AM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBqY&d=%2Fa%2F4z000000UuFE%2Ft0QAp27_4Nozro4.WW_LEQ_xQr.a9wNhlmZvqNIslkw&asPdf=false)

​

    1. Find the **Klient PSA **packageand click **Manage Licenses**.

![Snag_61073bc.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBqd&d=%2Fa%2F4z000000UuFJ%2FDzSNX7VmlU4uQ7fvvZfg5CW5G7c6mlVU8JTvw49rHcI&asPdf=false)

    1. Under Licensed Users, click **Add Users**.

![Snag_61083d9.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBqi&d=%2Fa%2F4z000000UuFO%2FP_Sf5ub2rj.wNrXFFZ7WSOAZco6nX1G.jiUtwKxr7FA&asPdf=false)

    1. In the list of Available Users, select the ones to whom you want to give a Klient license and click **Add**.

## []Adding a Lightning Console License

  - The **Lightning Console** license gives the user access Klient’s console apps, such as **Klient PSA** and **Klient Config**, from the App Launcher. Here is how to assign this license:

    1. From a User record page, scroll down to **Permission Set License Assignments** section and click **Edit Assignments**.
    2. In the list of add-on licenses offered by Salesforce, locate the one called **Lightning Console** and check the box next to it.
    3. Click **Save**.

  -
  - Read [Why can’t users find the Klient PSA Console App?](https://krowsoftware.my.site.com/customer/s/article/Why-can-t-users-find-the-Klient-PSA-Console-app) to learn more about Lightning Console Licenses.
  -
  -
  -
  -

## Adding a Permission Set Group

Access to specific objects and fields in Klient is managed with permissions. If you do not give a User any permissions, they will not be able to view or create any data on the platform.

Klient permissions are arranged into Permission Sets, which are in turn assembled together to form Permission Set Groups. Klient has created various Permission Set Groups that correspond to the different user personas. Once your new Users are created, you will need to add them to the appropriate **Klient Permission Set Group**.

You can assign Klient Permission Set Groups to a single user, from the user record. This is convenient as you routinely create new users as your team grows. You can also assign Klient Permission Set Groups to many users at once to speed up the process, especially during the initial installation of Klient.

​

### **Add a Permission Set Group to a single user**

    1. From a User record page, scroll down to the **Permission Set Group Assignments** section and click** Edit Assignments**.
    2. Using the **Add** and **Remove** buttons, move the desired Permission Set Group(s) to the **Enabled Permission Set Groups** section.

> **Note:** If your company uses custom Permissions Set Groups, the available options may vary from the ones illustrated below.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBqn&d=%2Fa%2F4z000000UuFT%2FHvYBfsS65osYYyBSr8DswzLiCGhmmWXzt4nWV1GYZJk&asPdf=false)

​

    1. Click **Save**.

###
**Add a Permission Set Group to multiple users**

    1. Navigate to **Permission Set Groups** from the Quick Find menu.
    2. Click the name of the Permission Set Group you want to assign to users.
    3. On the Permission Set Group page, click on **Manage Assignments**

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBqs&d=%2Fa%2F4z000000UuFY%2FfMreoxeiz4Z3yjudZgnZ717f1m4Hc2hknGanNnH9ymc&asPdf=false)

    1. On the list of users currently assigned to the Permission Set Group, click **Add Assignment** on the right side of the screen.
    2. Search for the desired users and check the box next to their names. When you are done, click **Next**.
    3. On the following page, leave the default value of `No expiration date` and click **Assign**.

##
Creating a Project Resource

A [**Project Resource**](https://krowsoftware.my.site.com/customer/s/article/Project-Resources-Object) is a Klient record that represents any person involved in the delivery of services for your organization. In Klient, it is Project Resources, not Users, that are assigned to projects and tasks. This means that Users must be linked to a Project Resource record in order to have access to the projects they are working on.

### **Creating Multiple Project Resources with the Onboarding Wizard**

If you have just completed [Onboarding Wizard](https://krowsoftware.my.site.com/customer/s/article/Onboarding-Wizard), then you should have already created all your Project Resources through that process. All you have left to do is associate each Project Resource record with the corresponding User.

The simplest way to do this is from a list view on the Project Resources tab:

    1. Go to the **Project Resources** tab.
    2. Make sure you are displaying the **All** list view.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBqx&d=%2Fa%2F4z000000UuFd%2Ftq72DV.lsOFT8IP3jYyjr4qDGggIOgrtWn_RpVi0cwQ&asPdf=false)

​

    1. Click the pencil icon in the **User** column of the desired Project Resource, then select the corresponding User in the list; you can also type their name in the lookup bar.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBr2&d=%2Fa%2F4z000000UuFi%2F3vcIMolIvVE3j1WZJyBPDS.yiLYWvYzON5WMsOzWqlU&asPdf=false)

​

    1. Repeat this step for all Project Resources, as required.
    2. Click **Save** at the bottom of the page to confirm your changes.

> **Note: **We highly recommend that you DO NOT link users to **Placeholder **Project Resources.

###
**Creating a Single Project Resource**

Here is how you can create a single Project Resource and associate it with a User:

    1. Navigate to the **Project Resources** tab.
    2. Click **New** in the top right corner.
    3. Fill in or review the following fields:

      - Project Resource Name *(required)*
      - Project Role *(required)*
      - User* - This is where you should add the User you just created.*
      - Active - *Check this box if you want to be able to assign the Project Resource to projects and tasks.*
      - Timesheet User - *Check this box if the Project Resource needs access to Timesheets to log time in Klient.*
      - Organization - *If you choose an Organization here, the Project Resource will inherit the default Work Schedule and Holiday schedule setup for this Organization.*

![Screen Shot 2022-01-14 at 12.17.49 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBr7&d=%2Fa%2F4z000000UuFn%2FWVarg83P1E1ZtgtviQiTPFetBDuXf3yqjAyVMAYxe74&asPdf=false)

​

    1. Click **Save**.
    2. From the new Project Resource’s detailed page, navigate to the **Work Schedule** related list.
    3. Click **New**.
    4. For each day of the week, enter the appropriate working hours.
    5. Assign a **Holiday Schedule**.

> **Note: **If you specified an Organization upon creation of the Project Resource, this information should already be populated with the Organization’s defaults.

![Screen Shot 2022-01-14 at 12.54.52 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=0684z00000OfBoY&d=%2Fa%2F4z000000UuFs%2FJuif4SYJdHM4v509cYFBqFVA1FkBzqXQ5khTSSfQTWo&asPdf=false)

​

    1. Click **Save**.

Once a User is linked to a Project Resource, they are able to use the Klient platform as per the permissions you defined for them and view projects based on their project assignments.
