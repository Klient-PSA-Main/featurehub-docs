---
title: "🔥 Jira Time Tracker - Multiple Project Roles Support - Release Notes - 51.7"
type: "Release Notes"
feature: "Jira Time Tracker"
category: "Jira"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AFaTKAW"
keywords: "log time by role in jira, pick project role jira time tracker, multiple roles same project jira, role picker jira app, stamp role on time entry, choose role when logging time jira, enable multiple project roles, jira log time role selection"
---

# 🔥 Jira Time Tracker - Multiple Project Roles Support - Release Notes - 51.7

*Release Notes · [Jira Time Tracker](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AFaTKAW)*

---

51.7 Release — Update

# 🔥 Jira Time Tracker: Multiple Project Roles Support

**What's new:** The Jira Time Tracker now supports resources who hold **multiple roles** on the same project or task. When `Krow__Enable_Multiple_Project_Roles__c` is enabled on the Timesheet Configuration, users can pick which role to log time against from the Jira app, and the role is stamped on the resulting Time Entry.

### What changed

- **Roles on projects and tasks.** When multi-role mode is on, `getProjectsByAssignment` and `getTasksForProject` now include a `roles[]` array on each project/task wrapper. The array is sourced from the current user's open Project Assignments / Task Assignments and contains the Role Id and Name for each distinct role the user holds.
- **Role on time-log submission.** The Jira time-log endpoint now accepts an optional `roleId`. When provided, it is stored on the new Time Entry as `Krow__Project_Role__c`.
- **Multi-role flag in week view.** `getTimesheetWeekView` returns `timesheetConfig.enableMultipleProjectRoles` so the Jira app can conditionally render the role picker.

#### 🚨 Upgrade Considerations 🚨

- **Response shape change:** `getProjectsByAssignment` and `getTasksForProject` now return data via `response.data` (a JSON-serialized array of wrappers) instead of `response.records` (raw SObject list). The Jira Time Tracker app must read from `data` for these endpoints. `totalSize` is unchanged.
- **Configuration required:** Customers who want the role picker must turn on `Krow__Enable_Multiple_Project_Roles__c` (Setup → Custom Settings → Klient Timesheet Configuration). With the setting off, behavior is unchanged — `roles[]` is omitted and `roleId` is ignored.
- **Permissions:** Resources need read access to `Project_Assignment__c.Role__c`, `Task_Assignment__c.Role__c`, and `Krow_Role__c.Name` for the roles list to populate (SOQL runs `WITH SECURITY_ENFORCED`).

*Release 51.7*
