---
title: "What happens to Archived Projects?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKDDCA4"
keywords: "archive project effect, archived project hidden, what does archiving do, unarchive project, auto archive 100 percent complete, disable auto archive, show archived projects planner, archived project resource planner, cleanup old projects"
---

# What happens to Archived Projects?

> Archiving projects helps with general cleanliness by removing older projects from the various interfaces. Archived Projects aren't displayed on any of Klient's proprietary interfaces such as the Resource Planner, unless 

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LKDDCA4)*

---

## Question

### What happens to a Klient Project when I check the **Archived** checkbox?

## Answer

Archiving projects helps with general cleanliness by removing older projects from the various interfaces. Archived Projects aren't displayed on any of Klient's proprietary interfaces such as the Resource Planner, unless a custom setting to always show Archived projects is enabled.

You will find below details about Archived Projects in each Klient interface.

###
**Time Entry**

Archived Projects are not displayed in the **My Timesheets** Project drop-down.

###
**Resource Planner**

Archived Projects are not displayed in the **Planned**, **Scheduled**, and **Availability** views unless the following custom setting is enabled:

- Setup > Custom Settings > Klient User Configuration > Show Archived Projects on Planner

*Exceptions:*

- Archived Projects with the **Canceled** Status are not shown on the Resource Planner even if the above custom setting is enabled.
- Archived Projects with the **Completed** status are shown and/or considered in calculations on the Utilization view of the Resource Planner, unless the **Exclude from planner** field is checked at the Klient Project level.

### **Global Workspace**

Archived Projects are not displayed unless the following custom setting is enabled:

- Setup > Custom Settings > Klient User Configuration > Show Archived Projects on Planner

*Exception:*

- Archived Projects with the **Canceled **Status are not shown on the Global Workspace, even if the above custom setting is enabled.

### **Global Kanban Board**

Archived Projects are not displayed.

###
**Project Kanban Board**

Archived projects display normally.

###
**Project Workspace **

Archived projects display normally.

###
**Exclusion from Certain Calculations**

Archived Projects are excluded from certain calculations and processes. **Project Forecasting**, **Resource Utilization** and **Project Assignment Utilization** do not consider Archived Projects.

###
**Auto-Archive Projects**

Klient automatically archives a Project when its **% Complete** field reaches 100%. This automation can be disabled with the following custom setting:

- Setup > Custom Settings > Klient Configuration > Disable Auto Archive

Starting with Klient version 44.2 (November 2022), a post-installation script automatically sets the value of the **Disable Auto Archive** custom setting to TRUE, so that projects aren't auto-archived when they reach 100% completion.

### **Additional notes**

- You can still search and report on Archived Projects.
- Archiving a Project does not update data on related records, such as **Project Assignments **and **Task Assignments** statuses.
- All existing related records are maintained in your environment, but the system will prevent you from creating new Task or Project Assignments once a project is Archived. If you want to start using a project again, you can simply uncheck the **Archived **box.
