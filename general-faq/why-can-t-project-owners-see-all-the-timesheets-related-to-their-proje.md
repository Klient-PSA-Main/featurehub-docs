---
title: "Why can't project owners see all the Timesheets related to their projects?"
type: "FAQ"
feature: ""
category: ""
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LICGCA4"
keywords: "project owner can't see timesheets, private timesheets, share timesheet with project manager, timesheet visibility for managers, manager missing timesheets, timesheet sharing setting, view team timesheets, submitted timesheet sharing, project manager timesheet access, why timesheets hidden, project manager cannot see timesheet, timesheet sharing missing, apex sharing, approved without submitting, Manage Sharing, Recalculate Sharing, project manager cannot see timesheets role hierarchy, Enable Project Based Timesheet, timesheet without project"
---

# Why can't project owners see all the Timesheets related to their projects?

> Timesheets are typically private, which means that only the owner of the Timesheet record (i.e. the Project Resource who logged time in it), system administrators and users with a **View All** or **Modify All** permissio

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LICGCA4)*

---

## Question

Why can't project owners see all the Timesheets related to their projects?

## Answer

Timesheets are typically private, which means that only the owner of the Timesheet record (i.e. the Project Resource who logged time in it), system administrators and users with a **View All** or **Modify All** permission for the Timesheet object can see them.

Klient includes a setting that lets the project owner view relevant timesheets even though they are private, even if this project owner does not have **View All** or **Modify All** permissions on Timesheets.

A system administrator can adjust this special setting:

1. From **Setup**, enter Custom Settings in the Quick Find box, then select **Custom Settings**.
2. Click **Manage **next to **Klient Timesheet Configuration**.
3. Click **Edit **and check **Share Timesheet with Project Manager**.
4. Click **Save**.

When **Share Timesheet with Project Manager** is checked, visibility will be granted to the project owner when Timesheets are submitted for approval.

**IMPORTANT: **Custom settings have Default Organization Level Values, which apply to all users. A system administrator can create additional custom setting configurations specific to profiles or to individual users. Make sure to adjust those profiles and user-specific configurations, in addition to the Default Organization Level Values if **Share Timesheet with Project Manager** should apply to everyone.

**NOTES**
The sharing is created when a timesheet's Approval Status is set to **Submitted**. A timesheet whose Approval Status is changed straight to **Approved**, without being submitted, is not shared with the project owner or with the resource's manager.

To share existing timesheets, whether submitted before the setting was enabled or approved without being submitted, you do not need to resubmit them. Open the timesheet and click **Manage Sharing**, or open the Klient Project and click **Recalculate Sharing** to share every timesheet of that project at once. If you do not see these buttons, add them to the **Timesheet** and **Klient Project** page layouts.

Timesheets are shared with the user identified on the **Project Owner** field of the Timesheet record. This field may be outdated if the ownership of the project has been transferred to a new user after the creation of the timesheet.

Project owner sharing only applies to timesheets linked to a Klient Project. A timesheet is linked to a project when **Enable Project Based Timesheet** is checked in **Klient Timesheet Configuration**, which creates one timesheet per project and per week. Without it, each resource has one timesheet per week for all projects: its **Klient Project** and **Project Owner** fields are blank, so it is never shared with a project owner, and **Recalculate Sharing** on a project does not include it.
