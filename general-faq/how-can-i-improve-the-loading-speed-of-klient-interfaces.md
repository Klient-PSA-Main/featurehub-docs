---
title: "How can I improve the loading speed of Klient interfaces?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000000SVlKAM"
keywords: "improve klient loading speed, klient interfaces slow, optimize klient performance, my timesheets slow to load, kanban slow loading, archive completed projects for speed, data scaling best practices, run scheduled jobs off hours, hardware requirements salesforce"
---

# How can I improve the loading speed of Klient interfaces?

> Over time, as you keep using Klient for your day-to-day tasks, you might notice that some proprietary interfaces take longer to load. This can happen for two main reasons: hardware and web components, or issues related t

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000000SVlKAM)*

---

## Question

Some Klient interfaces take a lot of time to load and update in my environment. What I can do to improve the overall performance of the system?

## Answer

Over time, as you keep using Klient for your day-to-day tasks, you might notice that some proprietary interfaces take longer to load. This can happen for two main reasons: hardware and web components, or issues related to data scaling. Fortunately, there are a few best practices that users and system administrators can follow to keep things running smoothly.

Read on to discover some tips and tricks that will optimize the overall performance of your environment.

## Hardware and Web Components

Before looking at the actual data in your Klient environment, you should verify that your system and Salesforce configuration are properly set up to run the platform.

### Verify Your Equipment

First of all, you should make sure that the performance issues you experience are not coming from your equipment or Internet connection:

- [Click here](https://krowsoftware.my.site.com/customer/s/article/How-can-I-verify-that-my-hardware-and-internet-connection-meet-Salesforce-s-recommendations-for-optimal-performance) to verify that your work setup meets Salesforce's technical requirements.
- You should also check out Salesforce's [Recommendations and Requirements for All Browsers](https://help.salesforce.com/s/articleView?id=sf.getstart_browser_recommendations.htm&type=5).

### Pre-Load Klient Tabs

In order to uphold Salesforce's strict security standards, it may take a few extra seconds to load a specific interface for the first time after logging in.

On **Klient v49.3** and later versions, you can use the **Klient Preload** global action to quickly load all essential Klient tabs at the beginning of your work day and improve loading speeds througout your login session. [Click here](https://klient.force.com/customer/s/article/How-should-I-use-the-Klient-Preload-Global-Action) to learn more.

On earlier Klient versions, we propose a simple workaround that helps you run the platform smoothly until it's time to log off. [Click here](https://krowsoftware.my.site.com/customer/s/article/Why-does-Salesforce-take-longer-to-load-at-the-beginning-of-each-day-and-how-can-I-speed-it-up) for detailed instructions.

### Run Scheduled Jobs Outside Work Hours

**Scheduled Jobs** are a very efficient way to keep your records up to date with minimal effort. However, the operations performed in the background by some larger processes can affect the system's performance in your environment. When possible, we recommend that you plan your scheduled jobs to run outside peak work hours, for example, on weekends or at night.

!

## Data Scaling Best Practies

As a general rule, the more records the system has to comb through, the longer it takes tabs such as **My Timesheets** or the **Kanban** to load up. In consequence, you should make sure that your environment's configuration is not unnecessarily adding weight to your system's workload.

### Archive Completed Projects

Even when they are marked as **Completed**, Klient Projects may still appear in several Klient interfaces. As a result, the system may spend a lot of time loading data you no longer need. This is why it is a good practice to mark projects as **Archived** once they have been finalized, approved, and invoiced. Simply check the **Archive** field on the desired Klient Project record page:

!

Archiving projects is an excellent way to improve system performance while maintaining data integrity. Indeed, because they are not deleted from the platform, archived projects are still available for tracking and reporting purposes. You can also easily un-archive them as needed by unchecking the **Archive** field.

Archived projects no longer appear on the following Klient interfaces:

- My Timesheets
- Resource Planner
- Global Workspace
- Global Kanban

[Click here](https://krowsoftware.my.site.com/customer/s/article/What-happens-to-Archived-Projects) for more information about archiving Klient Projects.

### Use Filters and Presets

By default, the **Workspace**, **Kanban** and **Resource Planner** load all relevant records to which the logged-in user has access. If you notice slower loading times as your data builds up, you can try narrowing down displayed records with predefined or custom **filters**. For example, you could apply a filter on the Project Workspace to only see tasks to which you are assigned, limiting the number of Klient Task records the system has to load. You can even add your filter to a **preset** so that your preferred view is automatically applied anytime you open the interface.

[Click here](https://krowsoftware.my.site.com/customer/s/article/Filters-and-Presets) to learn more about filters and presets.

### Close Project Assignments

When you assign a Project Resource to a project, Klient creates a **Project Assignment** record to link that resource to the Klient Project. Among other things, these records are used to display data in certain interfaces such as **My Timesheets** and the **Resource Planner**.

If a User's timesheet takes time to load, it might be because they have too many open Project Assignments. It is worth noting that, when a Klient Task is marked as Completed, the parent Project Assignment does not close automatically. Instead, it remains open until the Project Assignment is closed deliberately. In other words, this means that long-term, ongoing projects may still be loading in a resource's Timesheet even if their work was completed long ago.

Closing a Project Assignment does not affect the status of the related Klient Project. You can do it manually from the **Project Assignment List View**. Make sure that the **Status** column is displayed, then change its value to **Closed** for the desired assignments.

!

>

**Note:** Checking the **Close Time Entry** field for a Project Assignment will also remove it from the **My Timesheets** interface.

### Schedule Resource Utilization Calculation

By default, in Klient, **Resource Utilization** records are created and updated in real time. This means that, whenever new hours are planned, scheduled or logged against a project, utilization for all related Project Resources is automatically recalculated in the background. This is ideal for smaller organizations, but if you have more than 20 active Project Resources, the process might cause some lagging that can affect your day-to-day operations.

If the platform takes a long time to refresh after you assign projects or tasks, schedule resources, or log hours in your timesheet, you can try disabling the real-time update of Resource Utilization and running the process through a scheduled job. Read [How to Schedule Resource Utilization](https://krowsoftware.my.site.com/customer/s/article/How-to-Schedule-Resource-Utilization) for detailed instructions.

### Update Your Organization's Holiday Schedule

Resource Utilization and other scheduling calculations take into account upcoming holidays and approved Time Off. In consequence, you should always make sure that future **Holiday Dates** are added to your Organization's **Holiday Schedule**, so that they are included in Project Resources' Work Schedule when the time comes to plan and schedule a new Klient Project. We recommend creating Holiday Dates in the system at least **two years** before they occur, but this may vary based on the type and duration of the projects you manage with Klient.

This method improves not only your environment's performance but also the overall integrity of your project data. Indeed, if you add Holiday Dates after a Klient Project or Task has been assigned, resources could end up being over-allocated on those dates.

>

**Note**: Task Assignment Schedules are automatically adjusted for added Time Off and Holidays when the related Klient Task uses the **% Actual Work Day** scheduling mode. [Click here](https://krowsoftware.my.site.com/customer/s/article/Scheduling-Modes#GIWACAVxoX5) to learn more.

### Review Your Default Sharing Settings

**Organization-wide default sharing settings** define the default access level for each object’s records in your Salesforce org, including Klient objects. These settings are customizable, however, changing the default access level to **Public** for too many objects can increase the volume of operations required to process and display data, which may, in turn, affect the performance of Klient interfaces.

Review our [Recommended Organization-Wide Default Sharing Settings](https://krowsoftware.my.site.com/customer/s/article/Recommended-Organization-Wide-Default-Sharing-Settings) to make sure that your environment's sharing settings are optimized for Klient's functionality and performance.
