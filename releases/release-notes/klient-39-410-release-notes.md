---
title: "Klient 39.410 - Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kA9jCAE"
keywords: ""
---

# Klient 39.410 - Release Notes

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000kA9jCAE)*

---

# **Klient 39.410 Release Notes**

# Table of Contents

#### [**Release Notes**](#Release_Notes)
[**Improvements**](#Improvements)

- [Gantt Assignment View](#Gantt_Assignment_View)
- [Quick Time Entry and My Timesheets](#Time_Entry)
- [Jira Sync](#Jira_Sync)
- [Invoice Format Options](#Invoice_Format)

#### [**B**](#Bug_Fixes)**[ug Fixes](#Bug_Fixes)**
[**Installation URL**](#Installation_URL)

---

# [Release Notes]

The Klient experience is improving as we work to bring your ideas to fruition and squash those bugs! In version 39.410.1 you can expect highly anticipated bug fixes for the LWC Tasklist, Calendar Events and the Resource Planner, as well all enhancements to the new Assignment UI, Time entry and Vendor Invoices. We have a little something for our Jira Users in this release, too.

# [Improvements]

## [Gantt Assignment View]

- We added to the Assignment UI born in our last release. Now you can edit the WBS grid and use Presets in the Assignment View!
- We also caught wind of a few less-than-optimal behaviors and made adjustments:

  - The width of the center divider panel between the WBS and Assignment UI won’t reset, which means you no longer need to adjust the spacing when you refresh
  - The Gantt doesn’t need to reload when you switch between views
  - Warning messages and custom validations are now better handled in Assignment UI

**Known Issue(s):**

- You may experience intermittent issues creating a new Task using the new Task placeholder in the Gantt. We are working to resolve it in a subsequent release. Until then, you can create the new Task using the **+** icon.

## [Quick Time Entry and My Timesheets]

**Quick Time**

- **Account **got promoted to the top of the form and took on new responsibility to control filtering. Now, when you select the Account, the Project list is filtered to include only Projects associated to the selected Account. If you don’t see Account, check Klient Timesheet Configuration Custom Setting **Disable Account**. If set to True (checked), the Account field is disabled and you won’t see it on My Timesheets or the Quick Time Entry utility.
- **Date **defaults to TODAY () - fewer click are in your future!
- **Global Projects** can be selected now in the Quick Time Entry Component when custom setting **Disable Task** and **Split Project/Task Fields** is enabled

**My Timesheets**

- Similar to Quick Time Entry, Account now helps to filter Projects based on the Account chosen in My Timesheets, even when custom setting **Disable Task** and **Split Project/Task Fields** are enabled.

## [Jira Sync]

- Now you can control the sync from Jira to Klient by adding a prefix to the Jira project name. Then, only projects with the defined prefix sync to Klient.
- When a Task Assignment Owner is added or changed in Klient, you’ll see that update the task assignee (owner) in Jira
- Task comments are now included in the sync and “/” are supported

**Jira to Klient**
When a comment is posted in Jira on the task, it gets appended to **Details **on the corresponding Klient Task. Along with the comment, you’ll also get the name of the posting User and a timestamp to indicate when it was posted.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9l&feoid=00N1P00000A2Spm&refid=0EM4z000000lqTD)

**Klient to Jira**
When a comment (Chatter post) is made in Klient on the Task, the reverse it true and it gets posted to the Jira task feed with the name of the posting User.

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9l&feoid=00N1P00000A2Spm&refid=0EM4z000000lqSe)

**Notes**

- In the comment sync between Jira and Klient, files and images are not supported
- In the comment sync from Klient to Jira, style formatting is not supported

###
**Configuration Considerations**

To enable the new features, these configuration settings and field level permissions must be granted to Users:

**Custom Setting:** JIRA Integration (**Krow__JIRA_Integration__c**)
**Field: **Enable Prefix Sync from Jira (**Krow__Enable_Prefix_Sync_from_Jira_ c**) - Determines whether to sync only configurable names or all Projects. Value should be True for a prefix-based sync.
**Field: **Jira Project Prefix (**Krow__Jira_Project_Prefix__c**) - This field holds the Jira Project prefix value.

**Object:** Klient Task (**Krow__Task__c**)
**Field:** Details (**Krow_Details__c**) should be added to Task layout and access given to desired profiles

## [Invoice Format Options]

- **Group by Task **had some work done to revert back to “original,” high-level formatting:

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9l&feoid=00N1P00000A2Spm&refid=0EM4z000000lqT8)

- While **Group by Task with Subtotal **provides a more granular view grouped by Task, with Resource and Date details, and Subtotal roll-ups:

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9l&feoid=00N1P00000A2Spm&refid=0EM4z000000lqT9)

### **Configuration Considerations**

Add the new Picklist Value** Group by Task with Subtotal **to the **Formatting **field on the **Invoice **object.

# [Bug Fixes]

- The LWC Tasklist bug when adding an assignee or clicking the edit option from the drop down is eradicated
- Organizations with multi-currency enabled were reporting challenges with Payment currency. Payments now adopt the Invoice currency, rather than the User currency. And, you can override the currency on the Payment if necessary. When creating a payment manually in Klient, via the new button, the currency of the payment will be the same currency as the Invoice currency. User can override the currency if needed
- We corrected a problem with Events running over the weekend on the Calendar. We follow the rules now and respect the weekend when a Task spans over a weekend and **Include Weekend** is False/unchecked:

  - If Include Weekend = true AND duration < 14 days = a single Event is created to spanning all days, including the weekend
  - If Include Weekend = true AND duration > 14 days = Multiple events which include weekends are created
  - If Include Weekend = false AND duration > 5 days = Multiple events with gaps on the weekends are created
  - Example - for an Event starting 6/28 ending 7/28 with Include Weekend (false), five multi-day Events are created, excluding weekend dates:

![image](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dW9l&feoid=00N1P00000A2Spm&refid=0EM4z000000lqSo)

- When you create or update Planned and Scheduled assignments in the month view on the Resource Planner, the entered value is distributed evenly across available work days for the month without including additional weekend days when the month ends on a Saturday or Sunday. Remaining hours are assigned to the last Friday of the month. This resolves a pesky issue whereby Klient was overriding entered values due to incorrectly including additional weekend days when the month ended on a Saturday or Sunday.
- Task Assignment Schedule(s) deleted from the Task on the Resource Planner Week view now update the respective Resource Project Assignment Schedule(s) when **Sync Project/Task Schedules** is True/checked. At times, Planned and Scheduled Hours were misaligned due to the deletion of Task Assignment Schedules in the Resource Planner.

# [Installation URLs]

Production: [https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000NBw4](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000NBw4)
Sandbox: [https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000NBw4](https://test.salesforce.com/packaging/installPackage.apexp?p0=04t1P000000NBw4)
